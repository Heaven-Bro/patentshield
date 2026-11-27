<div align="center">

# PatentShield

### Evidence Atlas

**An evidence-first enterprise IP intelligence platform that transforms patent documents, technical claims, and portfolio data into traceable, reviewable intelligence.**

[![Meta Global AI Developer Hackathon](https://img.shields.io/badge/Built%20for-Meta%20Global%20AI%20Developer%20Hackathon-0866FF?logo=meta&logoColor=white)](https://cerebralvalley.ai/e/meta-ai-developer-hackathon)
![Status](https://img.shields.io/badge/status-hackathon%20release-orange)
[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![LLM](https://img.shields.io/badge/LLM-Meta%20Muse%20Spark%20(optional)-0866FF?logo=meta&logoColor=white)](#ai-architecture)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](#quick-start)
[![License](https://img.shields.io/badge/License-not%20specified-lightgrey)](#license)

[Demo](#product-demo) ·
[Screenshots](#screenshots) ·
[Product](#what-patentshield-does) ·
[Modules](#core-modules) ·
[AI architecture](#ai-architecture) ·
[Quick start](#quick-start) ·
[Security](#security-and-trust) ·
[Docs](#documentation)

</div>

---

## Product Demo

<div align="center">

[![PatentShield Demo](https://img.youtube.com/vi/oINb5KH1neY/maxresdefault.jpg)]([https://youtu.be/oINb5KH1neY](https://youtu.be/oINb5KH1neY))

**[Watch the demo on YouTube](https://youtu.be/oINb5KH1neY)**

</div>

Watch the narrated walkthrough with English captions covering PatentShield's core workflows and enterprise IP intelligence interface.

## Screenshots

<div align="center">

<img src="assets/screenshots/01-dashboard.png" alt="PatentShield main dashboard: patent, version and claim selection, recent analyses, execution status and report export" width="92%">

<sub><b>Main dashboard</b> — patent, version, and claim selection, recent analyses, live execution status, and report export.</sub>

<br><br>

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/02-patent-workspace.png" alt="Patent library with indexed documents, search, and status filter"><br><sub><b>Patent intelligence workspace</b> — indexed documents with extraction status, search, and filters.</sub></td>
    <td width="50%"><img src="assets/screenshots/03-ai-analysis.png" alt="Completed analysis with execution status and screening overview priority score"><br><sub><b>AI analysis workspace</b> — completed analysis with execution status and a screening-overview priority score.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/04-claim-chart-fto.png" alt="Freedom-to-Operate workspace with decomposed product features awaiting confirmation"><br><sub><b>Freedom-to-Operate</b> — product features extracted with source quotes and page offsets, awaiting reviewer confirmation; heatmaps guide triage only.</sub></td>
    <td width="50%"><img src="assets/screenshots/05-multilingual-search.png" alt="Multilingual patent search showing a detected Japanese query and original-language passages"><br><sub><b>Multilingual search</b> — detected query language, BGE-M3 dense plus original-language BM25 retrieval, source text preserved.</sub></td>
  </tr>
</table>

</div>

---

## What PatentShield does

Patent diligence is slow because evidence is scattered: PDFs in one place, claims in another, spreadsheets for assumptions, and no dependable way to see *why* a reviewer concluded that a limitation is or isn't disclosed.

PatentShield brings that work into one tenant-aware workspace. A user uploads a patent, selects a claim, and PatentShield splits it into limitations, retrieves candidate passages, assesses each limitation with explainable rules, verifies every cited quote against the stored source text, and lets the reviewer jump from any piece of evidence to the exact page in the PDF.

**Who it is for:** patent attorneys and agents, in-house IP and legal teams, R&D and product teams checking freedom to operate, and investors or M&A teams performing technical diligence.

**Why traceability matters.** IP conclusions get challenged. A result that cannot be traced to a specific document, version, and passage cannot be reviewed, defended, or corrected. PatentShield treats provenance as a requirement, not a feature: source documents, extracted data, retrieval results, model output, user assumptions, and review decisions stay distinguishable.

### How the pieces differ

| Concept | The question it answers | In PatentShield |
|---|---|---|
| **Patent search** | Which documents are relevant? | Semantic, lexical, and multilingual search over tenant documents; optional live patent-office lookups. |
| **Patent intelligence** | What is happening across a technology or competitor set? | Landscape analytics, surveillance alerts, and optional LLM summaries. |
| **Technical claim mapping** | Where, if anywhere, is each claim limitation disclosed? | The analysis graph and editable claim charts, with verified quotes and page links. |
| **FTO assessment** | Could a product feature fall within a patent's claims? | Feature-to-limitation candidate matching with evidence and a risk heatmap. A screening aid, not an opinion. |
| **IP due diligence** | What is a portfolio worth, on which assumptions, with what evidence? | Valuation scenarios, diligence snapshots, append-only revisions, and audit trails. |

> PatentShield is decision support. It does not provide legal advice, claim construction, or an infringement determination. See [Security and trust](#security-and-trust).

### Evidence-first by design

- **Quotes are verified, not trusted.** A cited quote counts as verified only if a groundedness guardrail finds it in the stored text of a chunk belonging to the same tenant, patent, and document version. The guardrail fails closed on database errors, and results are persisted as verified only when that check passed.
- **The verdict path is deterministic.** Limitation assessment is rule-based. It does not call an LLM.
- **Confidence is a heuristic, not a probability.** The score reflects lexical evidence coverage. It is not a likelihood of infringement, novelty, or validity.
- **Missing evidence stays missing.** If retrieval fails, a limitation is `UNCERTAIN`. Absence of evidence is never treated as a contradiction.

---

## Core modules

*Implemented* means the capability exists in the code with backend tests. It does not mean certified for production use, and this table is not an end-to-end test report.

| Module | Purpose and workflow | Status |
|---|---|---|
| **Patent library and ingestion**<br>`/patents/search`, `/patents/:id` | Upload a PDF → asynchronous text extraction (OCR fallback) → claim parsing → text and schematic indexing. Inspect extracted claims, view the PDF through an authorized endpoint, re-process, and retry failed index stages. | Implemented. The data model is versioned, but this snapshot's API creates version 1 on upload; editing or deleting a patent and adding a version to an existing patent are **not implemented**. |
| **Analysis console and claim matrix**<br>`/dashboard` | Choose patent, version, and claim → run → follow live progress → review limitations with verified quotes → open the evidence in the PDF → export JSON and PDF. | Implemented; needs the ML build (see [Quick start](#quick-start)). A backend endpoint records reviewer decisions on assessments, but **the matrix UI does not expose it yet**. |
| **Claim chart workspace** | Create claim charts, edit limitation rows, keep revisions, export. | Implemented. |
| **Freedom-to-Operate**<br>`/fto/analysis` | Define products, versions, and features → match features to claim limitations → attach evidence → review a risk heatmap and annotations. | Implemented. Candidate matching is a versioned, weighted **lexical-overlap** heuristic (no embeddings, no LLM), so human review is essential. |
| **Office action assistant**<br>`/office-actions` | Parse an office action → build an evidence-grounded draft → check amendment support → submit revisions for human review. | Implemented. Drafting is rule-based; it does not call the Meta LLM client in this snapshot. |
| **Multilingual patent search**<br>`/search/multilingual` | Search Chinese, Japanese, Korean, and English text using BGE-M3 vectors and original-script lexical tokens. Optional translation. | Implemented. Translation is disabled by default and needs a configured provider and tenant allowlist. |
| **Patent landscape analytics**<br>`/landscapes` | Select publications → analyze assignees and classifications → inspect deterministic k-means clusters over embeddings → annotate and export. | Implemented. Needs a populated, embedded publication set (management commands `import_patents`, `generate_patent_embeddings`). |
| **Surveillance and notifications**<br>`/surveillance` | Configure watchlists, rules, and destinations → scheduled polling → review alerts → track delivery (email, Slack, Teams) with retries. | Implemented, **disabled by default**. Needs provider credentials (USPTO ODP, EPO OPS connectors). |
| **Portfolio valuation**<br>`/portfolio/valuation` | Build an asset set → save diligence snapshots → compare income, market, and cost scenarios with append-only revisions. | Implemented. Outputs are assumption-driven indicated values, not valuation opinions. See [docs/valuation.md](docs/valuation.md). |
| **Enterprise administration**<br>`/admin` | Configure OIDC and SAML providers, SCIM provisioning, managed sessions, matter policies and grants, and audit export. | Implemented; needs identity-provider setup. See [docs/enterprise-identity.md](docs/enterprise-identity.md). |
| **LLM-assisted patent analysis** | Landscape summaries, preliminary infringement-risk analysis, and Q&A grounded in user-selected patent records. | Implemented, **optional and off by default**. Needs Meta credentials and tenant policy. |

---

## AI architecture

PatentShield separates **retrieval models**, a **generative LLM**, and **deterministic logic**, so each can be reviewed on its own.

```mermaid
flowchart LR
    subgraph ING [Ingestion - Celery]
        A[Upload PDF] --> B[Extract text<br/>PyMuPDF, OCR fallback]
        B --> C[Parse claims]
        B --> D[Chunk with offsets]
        D --> E[Embed: BGE-M3<br/>store in pgvector]
    end
    subgraph GRAPH [Analysis graph - LangGraph]
        direction LR
        G1[Deconstruct<br/>claim] --> G2[Hybrid retrieval<br/>dense + BM25 + RRF<br/>+ BGE reranker]
        G2 --> G3[Limitation<br/>evaluator<br/>rule-based]
        G3 --> G4[Groundedness<br/>guardrail]
        G4 --> G5[Scoring]
    end
    C --> G1
    E --> G2
    G5 --> P[Persist<br/>verified evidence]
    P --> UI[Claim matrix +<br/>PDF highlight]
    P --> R[Report export<br/>JSON / PDF]
    LLM[[Meta Muse Spark<br/>optional]] -.-> S[Landscape summary,<br/>risk analysis, Q&A]
```

### Stage by stage

| # | Stage | Implementation |
|---|---|---|
| 1 | **Document ingestion** | A Celery task validates the PDF and its digest and stores an immutable document version. State is tracked per stage. |
| 2 | **Text extraction** | PyMuPDF page text. Pages that need OCR are flagged (`OCR_REQUIRED`) and processed with Tesseract. |
| 3 | **Chunking** | Offset-aware chunks, so any passage can be mapped back to its source location. |
| 4 | **Embedding** | `BAAI/bge-m3` (1,024-dimensional) for tenant document chunks, stored in PostgreSQL with pgvector. `BAAI/bge-large-en-v1.5` (FastEmbed) for public patent publication records. |
| 5 | **Hybrid retrieval** | Dense cosine search over pgvector plus an in-memory BM25 index (`rank-bm25`, original-script tokens) over tenant-scoped chunks, combined with reciprocal rank fusion. |
| 6 | **Reranking** | `BAAI/bge-reranker-v2-m3` cross-encoder (FlagEmbedding) reranks the fused candidates. |
| 7 | **LLM analysis** | Meta Muse Spark powers landscape summaries, preliminary risk analysis, and Q&A over *user-selected* patent records. Q&A is grounded generation over those records, not vector-retrieval RAG. The claim-analysis graph itself makes **no LLM call**. |
| 8 | **Evidence association** | The limitation evaluator links each limitation to retrieved chunks, carrying document, version, and source-location metadata. |
| 9 | **Verification** | The groundedness guardrail checks each quote against canonical stored text and fails closed. Evidence is persisted as verified only when that check passed. |
| 10 | **Human review** | Office-action revisions go through a review decision in the UI, and claim charts are editable. Reviewer decisions on analysis assessments exist at the API level (with audit logging) but are not yet exposed in the matrix UI. |

### What requires configuration

| Component | Runs when |
|---|---|
| BGE-M3 embeddings and BGE reranker | The backend image is built with `INSTALL_ML_DEPS=1` **and** the model weights are available to the workers. The default local build does not install these dependencies. |
| Meta Muse Spark (`Muse Spark 1.3` by default) | `META_LLM_ENABLED`, a server-side API key and base URL are set, and tenant policy allows external AI processing. Off by default. |
| Live patent-office connectors, translation, surveillance | Each is disabled by default and needs its own credentials and flags. |

The repository is configured for Muse Spark through an OpenAI-compatible client. It is not a Llama 3 integration. The embedding and reranking models are retrieval components, not chat LLMs.

---

## Enterprise architecture

```mermaid
flowchart TB
    U[Browser] --> N[Nginx + React SPA]
    N -->|/api| A[Django REST Framework<br/>Daphne / ASGI + Channels]
    N <-->|/ws| A
    A <--> PG[(PostgreSQL 16<br/>pgvector)]
    A <--> RD[(Redis 7)]
    RD --> W[Celery worker<br/>ingestion, analysis, exports]
    RD --> EW[Embedding worker]
    BT[Celery Beat] --> RD
    W <--> PG
    EW <--> PG
    A -.->|optional| MX[Meta Muse Spark API]
    W -.->|optional| EXT[Patent-office connectors,<br/>translation provider]
```

| Service (`docker-compose.local.yml`) | Role | Exposure |
|---|---|---|
| `postgres` | PostgreSQL with pgvector | internal |
| `redis` | Celery broker, cache, Channels layer | internal |
| `api` | Django on Daphne (ASGI) | `127.0.0.1:8000` |
| `worker` | Ingestion, analysis, and export queues | internal |
| `embedding_worker` | Isolated embedding and indexing queue | internal |
| `beat` | Scheduled jobs | internal |
| `frontend` | React build on Nginx; proxies `/api/` and `/ws/` to `api` | `127.0.0.1:8080` |

- **Multi-tenancy.** Tenant-scoped models and queries. `X-Tenant-ID` only *selects* a tenant; the backend independently verifies active membership on every request.
- **Role-based access.** Tenant roles (`OWNER`, `ADMIN`, `ATTORNEY`, `ANALYST`, `REVIEWER`, `READ_ONLY`) gate what a member can do, for example who may start an analysis.
- **Matter-level authorization.** Policies and grants restrict access per matter, enforced server-side, including on WebSocket progress streams.
- **Audit trail.** Sensitive operations write tenant-scoped audit records, and administrators can export them.
- **Document security.** PDFs are served only through an authorized endpoint, with `no-store` caching, `nosniff`, and a restrictive content-security policy.
- **Background processing.** Long-running work runs on Celery queues. Progress is pushed over WebSockets, while the REST API remains the source of truth.

## Technology stack

| Category | Technologies |
|---|---|
| **Frontend** | React 19, Vite, React Router 6, Tailwind CSS 3, Zustand, react-pdf / PDF.js, Playwright |
| **Backend** | Python 3.12, Django 6.0, Django REST Framework, Django Channels, Daphne |
| **Database** | PostgreSQL 16, pgvector |
| **AI and retrieval** | Meta Muse Spark (OpenAI-compatible client via `httpx`), BAAI BGE-M3, BGE-large-en-v1.5 (FastEmbed), BGE-reranker-v2-m3 (FlagEmbedding), `rank-bm25`, LangGraph |
| **Background processing** | Celery, Redis, Celery Beat |
| **Documents** | PyMuPDF, pypdf, Tesseract OCR, ReportLab (PDF reports) |
| **Identity** | OIDC (Authlib), SAML 2.0 (python3-saml), SCIM 2.0 |
| **Infrastructure** | Docker, Docker Compose, Nginx, Helm chart, Kyverno policy examples |

---

## Quick start

This runs the local development stack. It is not a production deployment.

### Prerequisites

Git, Docker Engine, and Docker Compose v2, with enough memory and disk for PostgreSQL, Redis, Django, two Celery workers, and the model weights.

### 1. Clone and configure

```bash
# Replace OWNER/REPOSITORY with your GitHub owner and repository name.
git clone https://github.com/OWNER/REPOSITORY.git patentshield
cd patentshield
cp .env.example .env
```

Set unique values in `.env`:

```bash
python -c "import secrets; print(secrets.token_urlsafe(64))"   # DJANGO_SECRET_KEY
python -c "import secrets; print(secrets.token_urlsafe(32))"   # POSTGRES_PASSWORD
```

```dotenv
DJANGO_SECRET_KEY=<at least 50 characters>
POSTGRES_PASSWORD=<at least 16 characters>
POSTGRES_DB=patentshield
POSTGRES_USER=patentshield
```

Startup validation rejects short values and template placeholders (for example anything containing `replace-with` or `change-me`). Never commit `.env`. All other settings are described in [docs/configuration.md](docs/configuration.md).

### 2. Build and start

Build with the ML dependencies so the BGE-M3 embedder and reranker are available. The default image omits them.

```bash
docker compose -f docker-compose.local.yml build --build-arg INSTALL_ML_DEPS=1
docker compose -f docker-compose.local.yml up -d
docker compose -f docker-compose.local.yml ps -a
```

The Celery `worker`, `embedding_worker`, and `beat` services start with the stack. The embedding and reranking models also need their weights available to the workers (a model cache directory or a pre-installed bundle). See [docs/configuration.md](docs/configuration.md) and [`deploy/airgap/README.md`](deploy/airgap/README.md).

### 3. Initialize the database

```bash
docker compose -f docker-compose.local.yml exec api python manage.py migrate
docker compose -f docker-compose.local.yml exec api python manage.py createsuperuser
```

PatentShield is tenant-scoped, so a new user needs a tenant before the app is usable. In Django admin (<http://localhost:8000/admin/>), create a **Tenant**, then a **Tenant membership** linking your user to it with the `OWNER` role.

### 4. Open the application

| Service | URL |
|---|---|
| Web application | <http://localhost:8080> |
| API | <http://localhost:8000> |
| Admin | <http://localhost:8000/admin/> |
| Health probes | <http://localhost:8000/health/live/> · <http://localhost:8000/health/ready/> |

Ports bind to `127.0.0.1` only. Stop the stack with `docker compose -f docker-compose.local.yml down`. **Do not add `-v`** unless you intend to delete the database and Redis volumes.

### Optional: Meta Muse Spark

Disabled by default. Add server-side values to `.env`:

```dotenv
META_LLM_ENABLED=True
META_LLM_API_KEY=<your-server-side-provider-key>
META_LLM_BASE_URL=<openai-compatible-api-root>    # do not append /chat/completions
META_LLM_MODEL=Muse Spark 1.3
META_LLM_ALLOW_SENSITIVE_DATA=False
```

Sending confidential tenant data to an external model also requires `META_LLM_ALLOW_SENSITIVE_DATA=True` **and** the tenant's external-AI processing policy to permit it. Do not enable either without customer approval and a data-processing review. Details: [docs/configuration.md](docs/configuration.md).

### Production deployment

Production deployment assets exist, but this repository does not claim a certified or deployed production environment.

| Mode | Use | Reference |
|---|---|---|
| Offline / air-gapped | Restricted networks; pre-imported, digest-pinned images | [`deploy/airgap/README.md`](deploy/airgap/README.md) |
| Kubernetes | Cluster deployment | Helm chart in [`deploy/helm/patentshield/`](deploy/helm/patentshield/), Kyverno examples in `deploy/policies/kyverno/` |

Release and operations tooling lives in `scripts/` (for example `release_gate.sh`, `sign_release_images.sh`, `backup_database.sh`). Production readiness still depends on your infrastructure, secrets handling, backups, monitoring, and acceptance testing.

<details>
<summary><strong>Manual development setup (without Docker)</strong></summary>

Requires Python 3.12, Node.js, PostgreSQL 16 with pgvector, and Redis 7, configured through `.env`.

```bash
# Backend
cd backend
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\Activate.ps1
python -m pip install --require-hashes -r ../requirements.txt
python -m pip install --require-hashes -r ../requirements-ml.txt   # embeddings + reranker
python manage.py migrate
daphne -b 0.0.0.0 -p 8000 config.asgi:application
```

```bash
# Frontend
cd frontend
cp .env.example .env
npm ci
npm run dev
```

Celery workers must run separately for ingestion and analysis; the queue names and commands are in `docker-compose.local.yml`. `VITE_*` values are bundled into browser assets, so never put secrets in them.

</details>

---

## Security and trust

**Implemented in the application**

- Django session authentication with CSRF protection and login throttling; no credentials in `localStorage`.
- Tenant isolation, active-membership checks, and matter-level authorization on API and WebSocket access.
- OIDC, SAML 2.0, and SCIM 2.0 support, managed sessions, and audit export.
- Authorized, tenant-scoped PDF access with defensive response headers.
- Evidence traceability: every verified quote ties back to a document, version, and stored chunk.
- Opt-in controls for external disclosure to the Meta LLM, patent-office lookups, and translation.
- Allowlists for identity-provider and webhook hosts.

**Before you deploy**

1. Rotate any credential that has ever appeared in an archive, commit, log, or screenshot.
2. Audit the full Git history, not just the working tree. The repository includes `scripts/secure_repository_hygiene.py` and `scripts/purge_secret_git_history.py`.
3. Keep production secrets in a secret manager, and configure TLS, trusted origins, allowed hosts, and CORS for your real origin.
4. Obtain customer authorization before sending confidential text to any external model or data provider.
5. Scan container images, Python and npm dependencies, and model artifacts.

> **AI and legal disclaimer.** PatentShield provides research assistance and preliminary technical analysis. Similarity scores, candidate matches, FTO heatmaps, landscape suggestions, and LLM output may be incomplete or wrong. Nothing in this project is legal advice, a legal opinion, a claim-construction determination, or a conclusion that a product does or does not infringe a patent. Qualified patent counsel must verify source documents, claim interpretation, jurisdiction, prosecution history, product facts, and legal status before anyone relies on the output.

## Testing and quality

| Check | Command | Notes |
|---|---|---|
| Backend tests | `docker compose -f docker-compose.local.yml exec api python manage.py test` | About 270 test functions across 16 apps, including tenant isolation, WebSocket authorization, ingestion, and valuation. Needs PostgreSQL with pgvector and Redis. |
| Frontend lint | `cd frontend && npm run lint` | ESLint. |
| Frontend build | `cd frontend && npm run build` | Production Vite build. |
| End-to-end | `cd frontend && npx playwright install chromium && npm run test:e2e` | One Playwright spec today (`e2e/pdf-unavailable.spec.js`). |

**Last verified (2026-11-26, on the snapshot documented here):** frontend lint passes with 0 errors and 3 warnings, and the production build succeeds. The backend suite and the Playwright spec were **not run** for this verification, and the frontend has no unit tests. Re-run the checks in your own environment before relying on them.

## Roadmap

| Stage | Items |
|---|---|
| **Implemented** | Ingestion and indexing pipeline, LangGraph analysis with guardrail, claim matrix and PDF evidence viewer, report export, claim charts, FTO, office-action, landscape, valuation, and surveillance workspaces, enterprise identity and governance. |
| **In progress** | Reviewer sign-off in the claim matrix UI (the backend endpoint exists). Broader Playwright coverage. |
| **Planned** | Patent edit, delete, and add-version workflows. Evaluation datasets for retrieval quality, multilingual recall, and claim-element extraction. CI pipeline. Queue-health and model-latency dashboards. |

Roadmap items are directions, not completed work.

<details>
<summary><strong>Repository structure</strong></summary>

```text
.
├── backend/
│   ├── accounts/  ai_engine/  analyses/  audit/  config/  data/
│   ├── enterprise_identity/  fto/  indexing/  ingestion/  landscapes/
│   ├── multilingual_search/  office_actions/  patents/
│   ├── portfolio_valuation/  reports/  retrieval/  tenants/  tests/
├── frontend/                 # React SPA, Playwright tests, nginx.conf
├── deploy/                   # airgap/, helm/patentshield/, policies/kyverno/
├── scripts/                  # release, backup, repository-hygiene tooling
├── docs/                     # configuration, API, identity, valuation
├── assets/screenshots/       # README images
├── docker-compose.local.yml  # local source-build stack
├── docker-compose.yml        # digest-pinned offline runtime
├── Dockerfile
└── requirements*.txt         # hash-locked dependency sets
```

</details>

## Documentation

| Document | Contents |
|---|---|
| [docs/configuration.md](docs/configuration.md) | Environment variables, startup validation rules, model provisioning, Meta LLM setup |
| [docs/api.md](docs/api.md) | API prefixes, session flow, analysis lifecycle, WebSocket events |
| [docs/enterprise-identity.md](docs/enterprise-identity.md) | OIDC, SAML, SCIM, sessions, matter grants |
| [docs/valuation.md](docs/valuation.md) | Valuation methods and example payloads |
| [`deploy/airgap/README.md`](deploy/airgap/README.md) | Offline deployment |

## License

No `LICENSE` file is present. Until the owner adds one, treat the code as **all rights reserved**: public visibility does not grant permission to reuse, modify, or redistribute it.

## Acknowledgments

Built on Meta AI and Muse Spark; React, Vite, Tailwind CSS, and PDF.js; Django, Django REST Framework, Channels, Daphne, Celery, and LangGraph; PostgreSQL and pgvector; the BGE embedding and reranking models; PyMuPDF, pypdf, and Tesseract; and Docker, Nginx, Kubernetes, Helm, and Kyverno. Check each upstream project's license before redistributing its code, weights, or assets.

---

<div align="center">

**PatentShield — Evidence Atlas** · Built for the Meta Global AI Developer Hackathon

</div>