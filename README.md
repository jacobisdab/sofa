# Context Graph

Claim-level retrieval and outcome tracking service. Agents call `POST /context` to get ranked technical claims before a task, then report results via `POST /outcome`. Bayesian confidence scores update continuously from outcomes.

## Prerequisites

- Python 3.11+
- Pinecone account + index named `context-graph`
- OpenAI API key
- Anthropic API key

## Deploy to Railway (production)

**1. Push to GitHub**

Commit the codebase to a GitHub repo.

**2. Create a new Railway project**

Go to [railway.app](https://railway.app), create a new project, and add three services:
- **PostgreSQL** — click "Add Service" → Database → PostgreSQL
- **Redis** — click "Add Service" → Database → Redis
- **App** — click "Add Service" → GitHub Repo → select your repo

**3. Set environment variables on the App service**

Railway auto-injects `DATABASE_URL` and `REDIS_URL` from the linked databases. Add the rest manually under the App service's Variables tab:

```
PINECONE_API_KEY=...
PINECONE_INDEX_NAME=context-graph
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
```

**4. Deploy**

Railway builds from the `Dockerfile` and runs `alembic upgrade head` before starting the server. Check `GET /health` once it's live — it should return `{"status": "ok", "postgres": "ok", "redis": "ok", "pinecone": "ok"}`.

**5. Seed your first API key**

```bash
# Point at the live DATABASE_URL from Railway's dashboard
DATABASE_URL=postgresql+asyncpg://... python scripts/seed_api_key.py \
  --email partner@company.com \
  --use-case "payment agent"
```

---

## Setup

**1. Clone and install**

```bash
cd context-graph
pip install -e ".[dev]"
```

**2. Configure environment**

```bash
cp .env.example .env
```

Fill in the three required secrets in `.env`:

```
PINECONE_API_KEY=...
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
```

Everything else has sensible defaults.

**3. Start Postgres and Redis**

```bash
docker-compose up -d
```

**4. Run migrations**

```bash
alembic upgrade head
```

**5. Create an API key**

```bash
python scripts/seed_api_key.py --email you@example.com --use-case "local dev"
```

Save the printed key — it's shown once.

**6. Start the server**

```bash
uvicorn app.main:app --reload
```

Server runs at `http://localhost:8000`. Background jobs (rescore every 15 min, outbox sync every 60 sec) start automatically.

Check health: `GET http://localhost:8000/health`

## Load claims

### Option A — Fetch from chub corpus (recommended for initial seed)

Install the chub CLI, then run the fetch script to pull all 500+ entries into a JSONL file:

```bash
npm install -g @context-hub/cli
python scripts/fetch_chub_corpus.py --output docs.jsonl --dry-run  # preview first
python scripts/fetch_chub_corpus.py --output docs.jsonl
```

Then run extraction on the output (see below).

### Option B — Bring your own docs

Claims are extracted from source documents via the claim extraction pipeline. Prepare a JSONL file where each line is:

```json
{"origin_url": "https://docs.stripe.com/webhooks", "title": "Stripe Webhooks", "text": "...doc content..."}
```

Run extraction (dry run first to verify):

```bash
python scripts/run_extraction.py --input docs.jsonl --dry-run
python scripts/run_extraction.py --input docs.jsonl
```

The pipeline:
1. Sends each doc to Claude for claim extraction
2. Validates each claim with GPT-4o (claims scoring below 0.6 are held for review)
3. Inserts valid claims into Postgres with `sync_status=pending`
4. The outbox worker picks them up, generates embeddings, and upserts to Pinecone

## API

### POST /context

Retrieve ranked claims for a task.

```bash
curl -X POST http://localhost:8000/context \
  -H "Authorization: Bearer <your-key>" \
  -H "Content-Type: application/json" \
  -d '{
    "task_description": "Handle incoming Stripe payment webhooks",
    "tools": ["stripe", "webhooks"],
    "task_category": "payment_integration",
    "max_claims": 20
  }'
```

Response includes a `retrieval_id` — pass it to `/outcome` for correlation.

### POST /outcome

Report task outcome for the claims that were used.

```bash
curl -X POST http://localhost:8000/outcome \
  -H "Authorization: Bearer <your-key>" \
  -H "Content-Type: application/json" \
  -d '{
    "retrieval_id": "<from /context response>",
    "claim_ids": ["<claim-uuid>", "<claim-uuid>"],
    "task_success": true,
    "task_category": "payment_integration",
    "agent_model": "claude-sonnet-4-6"
  }'
```

Valid `task_category` values: `payment_integration`, `auth_oauth`, `auth_api_key`, `api_client_http`, `database_query`, `database_migration`, `ml_inference`, `ml_training`, `cloud_storage`, `cloud_compute`, `webhook_integration`, `sdk_setup`, `testing_unit`, `testing_integration`, `devops_ci`, `devops_deployment`

## Tests

```bash
pytest
```

Requires a running Postgres instance at `postgresql://postgres:postgres@localhost:5432/context_graph_test` (created automatically by the test fixtures). Redis is mocked via `fakeredis`. Pinecone is mocked.

Run a specific test file:

```bash
pytest tests/integration/test_context_api.py -v
pytest tests/unit/test_confidence.py -v
```

## Configuration

All tuning parameters are env vars. No restarts needed if using a process manager that supports env reloads.

| Variable | Default | Description |
|---|---|---|
| `CONFIDENCE_PRIOR` | `0.7` | Bayesian prior for claims with < 10 outcomes |
| `MIN_OUTCOME_THRESHOLD` | `10` | Outcomes required before real confidence is used |
| `RETRIEVAL_SIMILARITY_WEIGHT` | `0.6` | Weight for vector similarity in ranking (must sum to 1.0 with confidence weight) |
| `RETRIEVAL_CONFIDENCE_WEIGHT` | `0.4` | Weight for confidence score in ranking |
| `RETRIEVAL_DEFAULT_MAX_CLAIMS` | `20` | Default number of claims returned |
| `EXTRACTION_SUPPORT_SCORE_THRESHOLD` | `0.6` | Minimum validator score to accept a claim |
| `RESCORE_JOB_INTERVAL_MINUTES` | `15` | How often the Bayesian rescore job runs |
| `OUTBOX_WORKER_INTERVAL_SECONDS` | `60` | How often the outbox sync worker runs |
| `REDIS_CLAIM_CACHE_TTL_SECONDS` | `900` | Claim metadata cache TTL |
| `API_KEY_DEFAULT_DAILY_LIMIT` | `1000` | Default daily outcome submissions per key |
# sofa
