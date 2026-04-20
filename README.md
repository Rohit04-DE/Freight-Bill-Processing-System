# Freight Bill Processing System

An automated freight bill verification system built with **FastAPI**, **PostgreSQL**, **Neo4j** (graph database), and **LangGraph** (stateful agent with human-in-the-loop).

## Architecture Overview

```
┌─────────────┐     ┌──────────────────────────────────────────────────┐
│  POST /      │     │              LangGraph Agent                     │
│  freight-    │────▶│                                                  │
│  bills       │     │  ingest ─▶ resolve_carrier ─▶ find_matches      │
└─────────────┘     │      ─▶ validate ─▶ decide ─▶ [review] ─▶ final │
                     └──────────┬───────────────────────┬──────────────┘
                                │                       │
                     ┌──────────▼──────┐    ┌───────────▼──────────┐
                     │   PostgreSQL     │    │      Neo4j Graph     │
                     │  (persistence)   │    │  (entity traversal)  │
                     └─────────────────┘    └──────────────────────┘
```

## How to Run Locally

### Prerequisites

- **Python 3.11+**
- **PostgreSQL** (running locally on port 5432)
- **Neo4j** (running locally on bolt://localhost:7687)
- **OpenAI API key**

### Setup Steps

```bash
# 1. Create the PostgreSQL database
psql -U postgres -c "CREATE DATABASE freight_db;"

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Configure .env
#    Edit .env and set your OPENAI_API_KEY
#    Update PostgreSQL/Neo4j credentials if different from defaults

# 4. Run the app (from project root directory)
uvicorn app.main:app --reload --port 8000
```

On startup, the app will:
- Create all PostgreSQL tables automatically
- Seed carriers, contracts, shipments, and BOLs from `seed data logistics.json`
- Build the Neo4j knowledge graph with all entity relationships

API available at `http://localhost:8000`. Docs at `http://localhost:8000/docs`.

### Run Tests

```bash
pytest tests/ -v
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/freight-bills` | Ingest a freight bill → triggers agent |
| GET | `/freight-bills/{id}` | Get bill state, decision, evidence chain |
| GET | `/review-queue` | List bills awaiting human review |
| POST | `/review/{id}` | Submit reviewer decision (approve/dispute/modify) |
| GET | `/health` | Health check |

### Example: Ingest a freight bill

```bash
curl -X POST http://localhost:8000/freight-bills \
  -H "Content-Type: application/json" \
  -d '{
    "id": "FB-2025-101",
    "carrier_id": "CAR001",
    "carrier_name": "Safexpress Logistics",
    "bill_number": "SFX/2025/00234",
    "bill_date": "2025-02-15",
    "shipment_reference": "SHP-2025-002",
    "lane": "DEL-BLR",
    "billed_weight_kg": 850,
    "rate_per_kg": 15.00,
    "base_charge": 12750.00,
    "fuel_surcharge": 1020.00,
    "gst_amount": 2479.00,
    "total_amount": 16249.00
  }'
```

### Example: Submit a review

```bash
curl -X POST http://localhost:8000/review/FB-2025-110 \
  -H "Content-Type: application/json" \
  -d '{"decision": "approve", "notes": "Verified with carrier offline"}'
```

---

## Schema Design

### Why PostgreSQL

Relational DB is the natural fit for:
- **Transactional integrity** — freight bill decisions must be atomic
- **Audit trail** — append-only log of every agent step
- **Querying** — review queue, filtering by status, date ranges
- **Referential integrity** — carriers → contracts → shipments → BOLs

### Tables

| Table | Purpose |
|-------|---------|
| `carriers` | Master carrier data (name, GSTIN, bank account) |
| `carrier_contracts` | Contract terms with JSON rate_card (supports per-kg, FTL, revisions) |
| `shipments` | Shipment records linked to carrier + contract |
| `bills_of_lading` | Proof of delivery with actual weights |
| `freight_bills` | Incoming invoices — the primary input |
| `freight_bill_decisions` | Agent's verdict: decision, confidence, matched entities, evidence |
| `audit_trail` | Step-by-step log of agent processing |

### Why JSON for rate_card

Rate cards have heterogeneous structures (per-kg, FTL, air freight with revisions). A JSON column avoids over-normalization while keeping the contract row as the single source of truth.

---

## Graph Model

### Why Neo4j

- **Native graph database** — purpose-built for relationship traversal
- **Cypher queries** — expressive pattern matching for multi-hop traversals
- **Production-ready** — scales beyond in-memory solutions
- **Visual exploration** — Neo4j Browser for debugging entity relationships

### Graph Structure

```
Carrier ──HAS_CONTRACT──▶ Contract ──COVERS_LANE──▶ Lane
   │                         │
   ├──HAS_SHIPMENT──▶ Shipment ──ON_LANE──▶ Lane
   │                     │
   │                     └──HAS_BOL──▶ BillOfLading
```

### How It's Used

1. **Contract matching**: `MATCH (c:Carrier)-[:HAS_CONTRACT]->(ct)-[:COVERS_LANE]->(l:Lane)` — find all candidate contracts for a carrier/lane
2. **Shipment matching**: `MATCH (c:Carrier)-[:HAS_SHIPMENT]->(sh:Shipment)` — find shipments by carrier + lane or reference
3. **BOL lookup**: `MATCH (sh)-[:HAS_BOL]->(bol)` — get delivery proof from matched shipment
4. **Carrier resolution**: `MATCH (c:Carrier) WHERE toLower(c.name) CONTAINS ...` — fuzzy name search

---

## Confidence Scoring

Confidence is a **weighted average** of deterministic validation scores:

| Check | Weight | What It Measures |
|-------|--------|-----------------|
| Weight validation | 25% | Billed weight vs BOL actual / shipment total |
| Rate validation | 25% | Billed rate vs contracted rate (2% tolerance) |
| Charge validation | 20% | Base + fuel + GST + total arithmetic |
| Date validation | 15% | Bill date within contract effective/expiry |
| Duplicate check | 10% | Same bill_number + carrier already exists? |
| FTL reconciliation | 5% | Unit-of-measure alignment for FTL contracts |

### Decision Thresholds

| Confidence | Decision |
|-----------|----------|
| ≥ 0.85 | `auto_approved` |
| 0.50 – 0.84 | `flagged_for_review` (agent pauses) |
| < 0.50 | `disputed` |

### Ambiguity Penalty

When multiple overlapping contracts match, confidence is multiplied by 0.9 to reflect uncertainty in contract selection.

---

## Human-in-the-Loop (Interrupt/Resume)

This is a **real LangGraph interrupt pattern**, not a workaround:

1. Agent runs through: `ingest → resolve_carrier → find_matches → validate → decide`
2. If decision = `flagged_for_review`, the `decide` node routes to `wait_for_review`
3. `wait_for_review` calls `langgraph.types.interrupt()` — this **suspends the agent's execution** and persists state to the checkpointer
4. The freight bill status is set to `flagged_for_review` in Postgres
5. Bill appears in `GET /review-queue`
6. Human submits `POST /review/{id}` with `{decision: "approve/dispute/modify", notes: "..."}`
7. `resume_agent()` calls `graph.astream(Command(resume=review_data))` — this **resumes from the interrupt point**
8. The `finalize` node maps the reviewer's decision to a final status and persists it

The `MemorySaver` checkpointer stores agent state in-memory, keyed by `thread_id` (= freight_bill_id).

---

## LLM Usage

The LLM (OpenAI GPT-4o-mini) is used **only where deterministic rules can't work**:

| Task | Why LLM |
|------|---------|
| Carrier name normalization | "Gati KWE Logistics" → no exact match → LLM fuzzy matches against known carriers |
| Explanation generation | Summarize validation results into human-readable text for reviewers |

All charge/weight/date/rate validation is **purely deterministic** — no LLM involved.

---

## Scenario Coverage

| Bill | Scenario | Expected Handling |
|------|----------|-------------------|
| FB-101 | Clean match | Auto-approve (high confidence) |
| FB-102 | 3 overlapping contracts, no shipment ref | Flag — ambiguity penalty |
| FB-103 | Partial delivery (800 kg of 2000 kg) | Validate against remaining weight |
| FB-104 | Over-billing (1500 kg billed, 1200 kg BOL) | Dispute — weight exceeds BOL + prior bills |
| FB-105 | Rate drift (8.75% above contract) | Flag — rate mismatch detected |
| FB-106 | Expired contract | Flag/dispute — date validation fails |
| FB-107 | FTL vs per-kg unit mismatch | Flag — FTL reconciliation check |
| FB-108 | Mid-contract fuel surcharge revision | Auto-approve if revised rate used correctly |
| FB-109 | Duplicate bill (same bill_number as FB-101) | Dispute — duplicate detected |
| FB-110 | Unknown carrier | Flag for review — carrier not in system |

---

## Trade-offs Made Deliberately

1. **Neo4j for graph layer**: Provides native graph traversal with Cypher, visual debugging via Neo4j Browser, and production scalability. Trade-off is requiring a running Neo4j instance.

2. **In-memory checkpointer**: LangGraph's `MemorySaver` loses state on restart. For production, would use `PostgresSaver` or `RedisSaver`. Acceptable since we also persist decisions to Postgres.

3. **GPT-4o-mini**: Fast, cheap, sufficient for name matching and explanation generation. The system works without LLM too (falls back to deterministic matching and template explanations).

4. **JSON rate_card column**: Avoids a separate `rate_card_lines` table. Trade-off is no SQL-level querying of individual rates, but the agent loads the full card anyway.

5. **Synchronous agent execution on POST**: The agent runs inline with the API request. For production, would use a task queue (Celery/Cloud Tasks) to avoid request timeouts on complex bills.

---

## What I'd Do With More Time

- **PostgresSaver** for durable LangGraph checkpointing
- **Background task queue** for agent execution
- **More granular confidence** — per-field confidence breakdown in the API response
- **Batch ingestion endpoint** — ingest all 10 bills in one call
- **Dashboard endpoint** — agent performance metrics (approval rate, avg confidence, common issues)
- **Integration tests** with a real Postgres instance
- **Rate card versioning** — track rate changes over time as separate records
# Freight-Bill-Processing-System
