# Enterprise identity and governance

Rooted at `/api/v1/enterprise-auth/`.

- **OIDC** — tenant-scoped provider configuration, login initiation, callback handling.
- **SAML 2.0** — login initiation, Assertion Consumer Service, and service-provider metadata.
- **SCIM 2.0** — service-provider configuration, schemas, resource types, and user provisioning/deprovisioning under `scim/v2/<tenant_slug>/`.
- **Managed sessions** — list, revoke one, or revoke all sessions for a user.
- **Matter-level authorization** — policies and grants scoped to a matter, at `READ`, `EDIT`, `REVIEW`, and `ADMIN` levels, for roles `OWNER`, `ADMIN`, `ATTORNEY`, `ANALYST`, `REVIEWER`, and `READ_ONLY`.
- **Audit export** — export audit records for compliance review.

## Configuration

```dotenv
PATENTSHIELD_ENTERPRISE_ENCRYPTION_KEY=<deployment-managed Fernet key>
PATENTSHIELD_IDP_ALLOWED_HOSTS=login.example.com,accounts.example.com
PATENTSHIELD_OIDC_CALLBACK_URL=https://patentshield.example.com/api/v1/enterprise-auth/oidc/callback/
PATENTSHIELD_SAML_ACS_BASE_URL=https://patentshield.example.com/api/v1/enterprise-auth/saml
PATENTSHIELD_SAML_METADATA_BASE_URL=https://patentshield.example.com/api/v1/enterprise-auth/saml
PATENTSHIELD_SCIM_MAX_PAGE_SIZE=100
```

Configure issuer URLs, client identifiers, certificates, secrets, and SCIM tokens through the tenant administration workflow. Never commit real values. Identity-provider setup is deployment-specific and is not exercised by the local quick start.
