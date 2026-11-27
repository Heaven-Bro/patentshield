# Configuration

The root `.env.example` is the template; copy it to `.env`. Never commit `.env`.

## Required to start the local stack

| Variable | Rule enforced at startup |
|---|---|
| `DJANGO_SECRET_KEY` | At least 50 characters; template placeholders are rejected (`django-insecure-`, `replace-this`, `replace-with`, `change-me`, `dev-only`, `your-secret`). |
| `POSTGRES_PASSWORD` | At least 16 characters; placeholders rejected. |
| `POSTGRES_DB`, `POSTGRES_USER` | Database name and user. Keep `DATABASE_URL`, if set, consistent with these. |

`PATENTSHIELD_EXTERNAL_QUERY_HASH_KEY` must be at least 32 characters when external patent search is enabled, and must differ from the Django secret.

## Variable groups

| Category | Variables |
|---|---|
| Django | `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `ALLOWED_HOSTS`, `LOG_LEVEL` |
| Database | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `DATABASE_URL`, `DB_CONN_MAX_AGE` |
| Redis / Celery | `REDIS_URL`, `REDIS_CACHE_URL`, `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`, `CHANNELS_REDIS_URL` |
| Browser security | `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS`, `SESSION_COOKIE_SAMESITE`, `CSRF_COOKIE_SAMESITE` |
| Embeddings | `BGE_MODEL_NAME`, `PATENTSHIELD_BGE_MODEL_REVISION`, `PATENTSHIELD_BGE_MODEL_PATH`, `PATENTSHIELD_MODEL_CACHE_DIR` |
| Reranking | `PATENTSHIELD_RERANKER_MODEL_NAME`, `PATENTSHIELD_RERANKER_MODEL_REVISION`, `PATENTSHIELD_RERANKER_MODEL_PATH` |
| Meta LLM | `META_LLM_ENABLED`, `META_LLM_API_KEY`, `META_LLM_BASE_URL`, `META_LLM_MODEL`, `META_LLM_TIMEOUT_SECONDS`, `META_LLM_ALLOW_SENSITIVE_DATA`, `PATENTSHIELD_META_LLM_CONTEXT_MAX_CHARS` |
| Patent connectors | `PATENTSHIELD_CONNECTOR_SYNC_ENABLED`, `USPTO_ODP_API_KEY`, `EPO_OPS_CLIENT_ID`, `EPO_OPS_CLIENT_SECRET` |
| Surveillance | `PATENTSHIELD_SURVEILLANCE_ENABLED`, `PATENTSHIELD_SURVEILLANCE_ENCRYPTION_KEY`, `PATENTSHIELD_SURVEILLANCE_WEBHOOK_ALLOWED_HOSTS` |
| Translation | `PATENTSHIELD_TRANSLATION_ENABLED`, `PATENTSHIELD_TRANSLATION_URL`, `PATENTSHIELD_TRANSLATION_API_KEY`, `PATENTSHIELD_TRANSLATION_ALLOWED_TENANTS` |
| Enterprise identity | `PATENTSHIELD_ENTERPRISE_ENCRYPTION_KEY`, `PATENTSHIELD_IDP_ALLOWED_HOSTS`, `PATENTSHIELD_OIDC_CALLBACK_URL`, `PATENTSHIELD_SAML_ACS_BASE_URL`, `PATENTSHIELD_SAML_METADATA_BASE_URL` |
| Storage | `PATENTSHIELD_STORAGE_BACKEND`, `AWS_STORAGE_BUCKET_NAME`, `AWS_S3_ENDPOINT_URL`, `PATENTSHIELD_OBJECT_STORAGE_KMS_KEY_ID` |
| Frontend (`frontend/.env`) | `VITE_APP_URL`, `VITE_API_BASE_URL`, `VITE_WS_BASE_URL` |

`backend/config/settings.py` reads additional tuning variables that are not in `.env.example`. They are optional and have defaults in code; consult `settings.py` before overriding them.

## Model provisioning

The BGE-M3 embedder and the BGE reranker import `FlagEmbedding`, which is installed only when the backend image is built with `INSTALL_ML_DEPS=1`:

```bash
docker compose -f docker-compose.local.yml build --build-arg INSTALL_ML_DEPS=1
```

Model weights must also be available to the workers, either through a cache directory (`PATENTSHIELD_MODEL_CACHE_DIR`) or a pre-installed bundle (`PATENTSHIELD_BGE_MODEL_PATH`, `PATENTSHIELD_RERANKER_MODEL_PATH`). Pin revisions for reproducibility. For offline installation, follow `deploy/airgap/README.md`.

## Meta Muse Spark

Disabled by default. The client is an OpenAI-compatible `httpx` client in `backend/patents/ai_services.py`.

```dotenv
META_LLM_ENABLED=True
META_LLM_API_KEY=<server-side key>
META_LLM_BASE_URL=<api root, without /chat/completions>
META_LLM_MODEL=Muse Spark 1.3
META_LLM_TIMEOUT_SECONDS=60
META_LLM_ALLOW_SENSITIVE_DATA=False
PATENTSHIELD_META_LLM_CONTEXT_MAX_CHARS=60000
```

Sensitive tenant data reaches the provider only when `META_LLM_ALLOW_SENSITIVE_DATA=True` **and** the tenant's external-AI processing policy (configurable in Django admin) permits it. Context size is bounded, responses are validated as structured JSON, and provider response bodies and credentials are not logged.

## Rules

- Keep API keys out of `frontend/.env` and every `VITE_*` variable; they are bundled into browser assets.
- Keep the Django secret, database password, encryption keys, and provider credentials independent.
- Keep external patent search, translation, and surveillance disabled until the tenant has authorized disclosure to the configured provider.
