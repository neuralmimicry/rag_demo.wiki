# Refiner — Wiki Home

**Refiner** is the LLM workflow engine and public API gateway at the heart of the NeuralMimicry platform. It orchestrates agentic delivery pipelines, Jira/Confluence analysis, retrieval-augmented generation (RAG), Model Context Protocol (MCP) integrations, a project solver, and concurrent multi-provider AI orchestration — all from a single deployable Python/Flask service.

> ☕ **[Support NeuralMimicry on Crowdfunder](https://www.crowdfunder.co.uk/p/qr/aWggxwPW?utm_campaign=sharemodal&utm_medium=referral&utm_source=shortlink)** — independent open-source project, community-backed.

---

## Contents

- [What Refiner does](#what-refiner-does)
- [Quick start](#quick-start)
- [Package layout](#package-layout)
- [Service delegation](#service-delegation)
- [Key API surface](#key-api-surface)
- [Workflows](#workflows)
- [Configuration](#configuration)
- [Running tests](#running-tests)
- [Container and Kubernetes](#container-and-kubernetes)
- [Get involved](#get-involved)

---

## What Refiner does

Refiner is the **single public API origin** for the NeuralMimicry platform. Every browser request and backend call arrives here; Refiner either handles it directly or delegates to specialist sibling services over authenticated internal HTTP.

Core capabilities:
- **Jira & Confluence workflows** — discovery-driven JQL, timeline/leaderboard CSVs, interactive HTML quality reports, LLM-backed insights, comment posting
- **Topic research** — iterative plan→draft→critique→refine loop across LLMs, Jira, Confluence, and configurable web search engines
- **Project solver** — scan a codebase for requirement signals, derive a plan with an LLM, apply file edits and run commands
- **Delivery pipeline** — staged sandbox→dev→integration→staging→UAT→deploy pipeline with approval gates and artefact capture
- **RAG** — per-user document indexes, chunk-and-embed, semantic retrieval, context injection into assistant prompts
- **MCP** — register external MCP servers, call tools, read resources; all via the `/api/mcp/*` surface
- **Assistant (Aaron)** — omni-channel conversation endpoint, Telegram/WhatsApp webhooks, first-arrival cross-channel dedupe
- **Voice STT** — routes browser audio through the `nmstt` backend when `REFINER_STT_BACKEND=server`

---

## Quick start

```bash
cd rag_demo/
pip install -r requirements.txt
pip install -e .                        # installs the 'refiner' CLI entry point

# Run the backend API + web UI
python -m refiner.refiner_web           # http://127.0.0.1:5001

# Or run the CLI workflow selector
refiner                                 # default: Jira statistics
refiner --topic-research req.txt --output report.md --llm-provider openai
refiner --project /path/to/project --llm-provider openai
```

**Useful local URLs after start:**

| URL | Purpose |
|---|---|
| http://127.0.0.1:5001/api/docs | Swagger UI |
| http://127.0.0.1:5001/api/health | Health check |
| http://127.0.0.1:5001/api/version | Build metadata |
| http://127.0.0.1:5001/metrics | Prometheus metrics |

---

## Package layout

```
refiner/runtime/       Flask app factory, API wiring, config, logging, env helpers
refiner/workflows/     Jira stats, Jira analysis, Confluence, research, delivery, solver
refiner/integrations/  Atlassian, MCP, platform, search (Google/Brave/Tavily), STT, VCS
refiner/ai/            Provider adapters, orchestration engine, RAG, model inventory
```

Top-level compatibility shims (`refiner/refiner_web.py`, `refiner/run_refiner.py`) preserve existing `python -m refiner.*` entry points while the real implementation lives in the domain packages.

---

## Service delegation

| Concern | Delegates to | Env var to enable |
|---|---|---|
| Auth / identity | [Customers](https://github.com/neuralmimicry/customers) `:5010` | `REFINER_CUSTOMERS_API_BASE` |
| Token / billing | [Billing](https://github.com/neuralmimicry/billing) `:5020` | `REFINER_BILLING_API_BASE` |
| Speech-to-text | [nmstt](https://github.com/neuralmimicry/nmstt) `:7079` | `REFINER_STT_BACKEND=server` |
| LLM completions | [Gail](https://github.com/neuralmimicry/gail) | `REFINER_GAIL_ENABLED=1` |
| Token ledger | [nmchain](https://github.com/neuralmimicry/nmchain) `:9080` | `REFINER_CHAIN_API_BASE` |

---

## Key API surface

| Group | Endpoints |
|---|---|
| Auth | `POST /api/login`, `POST /api/logout`, `GET /api/session`, `POST /api/register` |
| Profile | `GET /api/profile`, `POST /api/profile`, MFA/passkey sub-routes |
| Assistant | `POST /api/assistant/aaron/respond`, `/api/assistant/rag-mcp`, webhooks |
| Jobs | `POST /api/jobs`, `GET /api/jobs/{id}/logs`, `/workspace`, `/actions` |
| Voice | `POST /api/voice/stt`, `/api/voice/capture`, Alexa/Siri/Google adapters |
| RAG | `POST /api/rag/index`, `POST /api/rag/query`, `GET /api/rag/indexes` |
| MCP | `POST /api/mcp/servers`, `POST /api/mcp/servers/{name}/call` |
| Tokens | `GET /api/tokens`, `POST /api/tokens`, `GET /api/tokens/ledger` |
| Admin | `GET /api/admin/stats`, `GET /api/admin/ai-orchestration` |

Full OpenAPI spec: [`openapi_refiner.yaml`](https://github.com/neuralmimicry/rag_demo/blob/main/openapi_refiner.yaml)

---

## Workflows

| Workflow | CLI trigger | Primary output |
|---|---|---|
| Jira statistics | _(default)_ | CSVs, leaderboard, Gantt PNG |
| Jira quality analysis | `--analyze-jira` | `jira_report.html` |
| Confluence analysis | `--analyze-confluence --space KEY` | `confluence_report.html` |
| Topic research | `--topic-research req.txt` | `researched_document.md` |
| Delivery pipeline | `--delivery --project PATH` | JSON pipeline report |
| Project solver | `--project PATH` | `project_solution.json` |

---

## Configuration

**`rag_demo/config.json`** — Jira/Confluence instances, custom field IDs, discovery keywords, search engine credentials, LLM orchestration weights.

**Key environment variables:**

| Variable | Purpose |
|---|---|
| `JIRA_USERNAME` / `JIRA_PASSWORD` | Atlassian credentials |
| `OPENAI_API_KEY` | OpenAI provider |
| `GEMINI_API_KEY` | Google Gemini provider |
| `REFINER_SECRET_KEY` | Flask session secret (required in production) |
| `REFINER_GAIL_ENABLED` | Route LLM completions through Gail |
| `REFINER_CUSTOMERS_API_BASE` | Delegate auth to Customers service |
| `REFINER_STT_BACKEND` | `server` to use nmstt, `command` for local binary |
| `REFINER_HOST` / `REFINER_PORT` | Bind address (default `127.0.0.1:5001`) |
| `REFINER_CORS_ORIGINS` | Allowed frontend origins for cross-origin deployments |

---

## Running tests

```bash
pytest                                  # full offline suite (no Jira/Confluence needed)
pytest tests/test_foo.py::test_bar      # single test
pytest -k "keyword"                     # filter

# Inside container:
podman run --rm refiner:latest tests
podman run --rm refiner:latest smoke    # fast smoke checks only
```

---

## Container and Kubernetes

```bash
# Build
export BUILD_NUMBER="$(git rev-list --count HEAD)"
export GIT_COMMIT="$(git rev-parse HEAD)"
podman build --format docker \
  --build-arg BUILD_NUMBER="$BUILD_NUMBER" \
  --build-arg GIT_COMMIT="$GIT_COMMIT" \
  -t refiner:latest -f Containerfile .

# Run (backend-only mode)
podman run --rm -p 5001:5001 \
  -v "$(pwd)/job_data:/app/job_data:Z" \
  refiner:latest backend

# Kubernetes — see refiner-k8s.yaml in the repo root
kubectl apply -f refiner-k8s.yaml
kubectl -n refiner rollout status deployment/refiner
```

---

## Get involved

- 🐛 [Report a bug or request a feature](https://github.com/neuralmimicry/rag_demo/issues)
- 💬 [Join the discussion](https://github.com/neuralmimicry/rag_demo/discussions)
- 📖 [API docs README](https://github.com/neuralmimicry/rag_demo/blob/main/API_DOCS_README.md)
- 🌐 [neuralmimicry.ai](https://neuralmimicry.ai) — architecture sessions and direct support
- 📧 Direct support from Paul Isaac's (Founder & CTO): [info@neuralmimicry.ai](mailto:info@neuralmimicry.ai) · **£1,000/day + VAT**
