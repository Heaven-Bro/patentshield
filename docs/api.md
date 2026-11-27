# API overview

The backend API is versioned under `/api/v1/`. The serializers and views are the authoritative contract; this page is an orientation.

| Prefix | Purpose |
|---|---|
| `/api/v1/auth/` | CSRF bootstrap, login, current session, logout |
| `/api/v1/tenants/` | Tenant memberships for the signed-in user |
| `/api/v1/patents/` | Upload, list, detail, claims, authorized PDF access, reprocessing, index-stage retry, semantic search, AI workflows, surveillance |
| `/api/v1/analyses/` | Create, list, inspect, retry, and review analyses |
| `/api/v1/reports/` | Report generation and status, PDF and JSON downloads, claim charts and exports |
| `/api/v1/office-actions/` | Office actions, processing, drafts, revisions, review |
| `/api/v1/multilingual-search/` | CJK search and translation records |
| `/api/v1/fto/` | Products, versions, features, studies, heatmaps, evidence, annotations |
| `/api/v1/landscapes/` | Publications, studies, analytics, annotations, export |
| `/api/v1/valuation/` | Studies, assets, snapshots, scenarios, revisions, annotations |
| `/api/v1/enterprise-auth/` | OIDC, SAML, SCIM, matter policies and grants, sessions, audit export |
| `/ws/v1/analyses/<id>/` | WebSocket progress stream |

Not available in this snapshot: endpoints to edit or delete a patent, add a document version to an existing patent, or cancel an analysis.

## Session flow

The browser uses Django session cookies with CSRF protection. Unsafe requests send the token in `X-CSRFToken` and include credentials. Tenant-scoped requests also send `X-Tenant-ID`, which only *selects* the tenant; membership and object access are verified server-side.

```text
GET  /api/v1/auth/csrf/    -> set CSRF cookie, return csrfToken
POST /api/v1/auth/login/   -> establish session
GET  /api/v1/auth/me/      -> inspect session
POST /api/v1/auth/logout/  -> revoke session
```

## Analysis lifecycle

```http
POST /api/v1/analyses/
X-Tenant-ID: <tenant-uuid>
X-CSRFToken: <token>

{
  "patent_id": "<uuid>",
  "document_version_id": "<uuid>",
  "claim_id": "<uuid>",
  "analysis_type": "PRIOR_ART_OVERLAP"
}
```

The patent must be `INDEXED` and the document version `EXTRACTED`. The response returns the analysis in `QUEUED` state; it then moves through `RUNNING` to `COMPLETED`, `COMPLETED_WITH_WARNINGS`, or `FAILED`. Use `GET /api/v1/analyses/<id>/` for authoritative state, and `POST /api/v1/analyses/<id>/retry/` to re-run a failed analysis.

Reports: `POST /api/v1/reports/<id>/generate/`, `GET /api/v1/reports/<id>/status/`, then download from `/api/v1/reports/<id>/pdf/` or `/json/`.

## WebSocket events

`/ws/v1/analyses/<id>/` is authorized against tenant and matter access and emits `job.progress`, `node.completed`, `job.completed`, `report.progress`, `report.completed`, and `claim_chart.export.*`. Treat events as progress hints; the REST API holds the authoritative state, so a dropped connection never loses a result.
