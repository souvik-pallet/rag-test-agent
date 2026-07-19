# QA Test Case RAG Pipeline

A RAG (Retrieval-Augmented Generation) pipeline that ingests mixed QA artifacts —
requirements/user stories, API specs (Swagger/OpenAPI), and existing test cases
(Zephyr/Xray exports) — and uses them as grounding context to generate new,
comprehensive test cases for a given requirement.

## Why RAG for this?

Generating test cases from a requirement alone misses two things an LLM can't know
on its own:
1. **The actual API contract** (exact field names, validation rules, status codes).
2. **What's already been tested**, so new cases complement rather than duplicate
   existing coverage, and follow your team's existing style/format.

This pipeline retrieves both, alongside the relevant requirement text, before
asking Claude to write the test cases — instead of relying purely on the model's
general knowledge.

## Architecture

```
┌─────────────┐     ┌───────────┐     ┌─────────────┐     ┌────────────┐
│   Loaders    │ --> │ Chunking  │ --> │  Embedding  │ --> │  ChromaDB  │
│ (PDF/DOCX/   │     │(type-aware)│    │ (MiniLM,    │     │ (persisted │
│ MD/JSON/YAML/│     │            │     │  local/CPU) │     │  locally)  │
│ XLSX/CSV)    │     │            │     │             │     │            │
└─────────────┘     └───────────┘     └─────────────┘     └─────┬──────┘
                                                                  │
                                                          hybrid retrieval
                                                       (balanced mix per
                                                        source_type)
                                                                  │
                                                                  v
                          ┌──────────────────────────────────────────────┐
                          │  Claude (generation)                          │
                          │  requirement + retrieved context -> JSON      │
                          │  test cases (happy path, negative, edge,      │
                          │  API-level checks)                            │
                          └──────────────────┬─────────────────────────┘
                                              │
                                   ┌──────────┴──────────┐
                                   v                     v
                            Excel (.xlsx)         Gherkin (.feature)
                          (Zephyr-importable)      (BDD frameworks)
```

### Why this design

- **Type-aware chunking**: API specs are chunked per-endpoint and existing test
  cases per-row — splitting these mid-unit would destroy their meaning. Only
  prose (requirements) gets recursive overlap-based splitting.
- **Hybrid retrieval, not plain top-K**: a single semantic search over a mixed
  corpus tends to be dominated by whichever source type has the most chunks
  (usually prose requirements), starving out API spec or past-test-case context.
  `hybrid_retrieve_for_test_generation()` pulls a balanced mix from each
  source type (configurable in `config/settings.py`), then tops up with
  unfiltered results if any type is sparse.
- **Local embeddings**: uses `sentence-transformers/all-MiniLM-L6-v2` (free,
  runs on CPU, no API key) so ingestion has zero ongoing cost. Swap in a hosted
  embedding model in `src/vectorstore/embedder.py` if you want higher quality
  at the cost of an API dependency.
- **Structured JSON output from the LLM**: the generator forces Claude to return
  schema-conformant JSON (no prose, no markdown fences) so it can be reliably
  parsed and exported — no regex-scraping of free text.

## Project structure

```
rag-test-agent/
├── config/settings.py              # all tunable knobs in one place
├── src/
│   ├── loaders/document_loader.py  # PDF/DOCX/MD/JSON/YAML/XLSX/CSV -> tagged docs
│   ├── chunking/chunker.py         # type-aware chunking
│   ├── vectorstore/
│   │   ├── embedder.py             # embedding model wrapper
│   │   └── store.py                # Chroma + hybrid retrieval
│   └── generation/
│       ├── test_case_generator.py  # prompt + Claude call -> structured JSON
│       └── exporter.py             # JSON -> Excel / Gherkin
├── data/sample_docs/                # example requirement + API spec + test cases
├── ingest.py                        # CLI: index documents
├── generate_tests.py                # CLI: generate test cases for a requirement
├── requirements.txt
└── .env.example
```

## Setup

```bash
cd rag-test-agent
python3 -m venv venv && source venv/bin/activate     # optional but recommended
pip install -r requirements.txt

cp .env.example .env
# edit .env and set ANTHROPIC_API_KEY=sk-ant-...
```

> Note: the first run downloads the embedding model (~90MB) from Hugging Face,
> so you'll need outbound internet access at least once. After that, ingestion
> runs fully offline/locally.

## Usage

### 1. Add your documents

Drop your files into `data/sample_docs/` (or point `--dir` elsewhere):
- Requirements/PRDs/user stories: `.pdf`, `.docx`, `.md`, `.txt`
- API specs: `.json` or `.yaml`/`.yml` (OpenAPI/Swagger format)
- Existing test cases: `.xlsx` or `.csv` (e.g. a Zephyr/Xray export — any
  columns work, but `Title`, `Steps`, `Expected Result`, `Module` are recognized)

Sample files are already included so you can try it immediately.

### 2. Ingest

```bash
python ingest.py
# or: python ingest.py --dir /path/to/your/docs
```

This loads, chunks, embeds, and stores everything in a local Chroma DB
(`./chroma_db/`, persisted across runs — re-running `ingest.py` adds/updates
without duplicating, since each chunk gets a stable ID).

### 3. Generate test cases

```bash
python generate_tests.py --requirement "As a user, I want to reset my password via email OTP"

# or from a file:
python generate_tests.py --file my_requirement.txt

# Gherkin/BDD output instead of Excel:
python generate_tests.py --requirement "..." --format gherkin
```

This prints what context was retrieved (for transparency), calls Claude to
generate test cases grounded in that context, and saves the result to
`output/generated_test_cases.xlsx` (or `.feature`).

## Running as a service

The same pipeline (`src/pipeline.py`) is also exposed over HTTP (`api/main.py`,
FastAPI) so it can be called remotely instead of run by hand — same vector
DB, same `ANTHROPIC_API_KEY`, same output files.

```bash
# local dev
pip install -r requirements.txt
cp .env.example .env   # set ANTHROPIC_API_KEY and SERVICE_API_KEY
uvicorn api.main:app --reload
```

| Endpoint | Auth | Body | Does |
|---|---|---|---|
| `GET /health` | none | — | `{"status": "ok", "chunks_indexed": <n>}` |
| `POST /ingest` | `X-API-Key` | `{"dir": "data/sample_docs"}` | Same as `python ingest.py --dir ...` |
| `POST /generate` | `X-API-Key` | `{"requirement": "...", "format": "tabular"}` | Same as `python generate_tests.py --requirement ...`, returns test cases as JSON |

`SERVICE_API_KEY` (set via `.env` locally, or `fly secrets` in prod) is
required on `/ingest` and `/generate` — both mutate the shared vector DB or
call the paid Anthropic API, so the service must not be open to anyone who
can reach it.

### Deploying (Fly.io)

Chroma here is embedded/local-disk, not a network service, so the vector DB
needs a persistent volume and the app must run as a **single machine** (no
autoscaling — concurrent writers aren't safe against an embedded Chroma DB).
`fly.toml` is already set up for this (`min_machines_running = 1`, volume
mounted at `/app/chroma_db`).

```bash
fly apps create <your-app-name>          # update `app` in fly.toml to match
fly volumes create rag_chroma_data --size 1 --app <your-app-name>
fly secrets set ANTHROPIC_API_KEY=sk-ant-... SERVICE_API_KEY=... --app <your-app-name>
fly deploy
```

Local Docker build/run (useful to sanity-check before deploying):

```bash
docker build -t rag-test-agent .
docker run -p 8000:8000 -e ANTHROPIC_API_KEY=... -e SERVICE_API_KEY=... rag-test-agent
curl localhost:8000/health
```

## Test automation (Playwright + TypeScript)

This pipeline's output feeds directly into a full Playwright/TypeScript
automation suite — UI + API tests, execution, tracing, and Allure/HTML/JSON
reporting, with CI wired up. See `playwright-automation/README.md`.

```bash
python generate_tests.py --requirement "..."   # produces output/generated_test_cases.json
cd playwright-automation
npm run convert -- --input ../output/generated_test_cases.json   # JSON -> .spec.ts
npm test                                                          # run everything
npm run report:dashboard                                          # quick HTML summary
```

## Extending this

- **Add a new source type**: add a loader function in `document_loader.py`,
  register it in `LOADER_MAP`, and add a weight for it in
  `config/settings.RETRIEVAL_MIX`.
- **Swap the LLM**: `test_case_generator.py` uses the Anthropic SDK directly —
  swap the `client.messages.create(...)` call for any other provider.
- **Swap the vector DB**: `store.py` is a thin wrapper; swapping Chroma for
  Pinecone/Weaviate/pgvector means changing this one file.
- **Hook into JIRA/Confluence/Zephyr directly** instead of file exports: add a
  loader that calls their REST APIs and yields `LoadedDocument` objects with
  the same metadata shape — everything downstream (chunking, storage,
  retrieval, generation) stays the same.

## Known limitations

- Local embeddings (MiniLM) are good but not state-of-the-art; for higher
  retrieval accuracy on large/nuanced corpora, consider a hosted embedding API.
- The OpenAPI loader handles standard `paths`-based specs; deeply nested
  `$ref` schemas are included as raw JSON rather than fully resolved/flattened.
- No automatic dedup of near-identical chunks across re-ingested files with
  the same content but different filenames.
