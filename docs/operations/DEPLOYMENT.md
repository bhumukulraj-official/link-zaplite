# Deployment, integrations and operations — ZapLite India

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, provider accounts or production URL exists yet. Runtime: one Next.js full-stack application with a bounded workflow worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private backup storage.
- One approved IndiaMART lead source, one approved CRM HTTPS API and one approved WhatsApp provider account with template/sender and delivery/status access (ZL-01/ZL-02/ZL-03). Client agency supplies all credentials, mappings, consent and test contacts.
- Client and studio approve the exact fixed workflow: **New IndiaMART lead → create/update CRM lead → send approved WhatsApp template**. Client supplies outbound-host allowlist inputs, retry classification/backoff/max attempts and history retention (ZL-04/ZL-05), representative synthetic lead/CRM/WhatsApp fixtures and acceptance signatory (ZL-07).
- The client pays IndiaMART, CRM, WhatsApp, hosting and message fees directly. No unlimited connector, arbitrary-code or public multi-tenant SaaS infrastructure is required.

## Provider-specific readiness

Close ZL-01 to ZL-05 and ZL-07 before activation. Verify all three contracts in `../architecture/` in test mode: IndiaMART webhook/API/poll authentication and dedup, CRM create/update mapping and idempotent write, WhatsApp template/consent/status and idempotent send. Verify HTTPS allowlisting, blocked redirects/private-network targets, node order and retry using the same keys. A provider failure must remain visible and never cause duplicate CRM/WhatsApp effects.

## Environment separation

Use separate synthetic development, staging and production agencies, databases and provider credentials. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `CREDENTIAL_ENCRYPTION_KEY` — application origin, PostgreSQL and operator/credential protection.
- `WORKFLOW_FIXED_DEFINITION`, `WORKFLOW_VERSION_RULE`, `OUTBOUND_HOST_ALLOWLIST`, `BLOCK_PRIVATE_NETWORK_TARGETS=true`, `OUTBOUND_REDIRECT_POLICY` — fixed nodes and SSRF controls.
- `INDIAMART_EVENT_MODE`, `INDIAMART_API_BASE_URL`, `INDIAMART_CREDENTIAL_REF`, `INDIAMART_WEBHOOK_SECRET`, `INDIAMART_DEDUP_KEY_RULE`, `INDIAMART_POLL_CURSOR` — trigger.
- `CRM_PROVIDER`, `CRM_API_BASE_URL`, `CRM_CREDENTIAL_REF`, `CRM_LEAD_MAPPING`, `CRM_IDEMPOTENCY_RULE` — CRM action.
- `WHATSAPP_PROVIDER`, `WHATSAPP_API_BASE_URL`, `WHATSAPP_CREDENTIAL_REF`, `WHATSAPP_SENDER`, `WHATSAPP_TEMPLATE_VERSION`, `WHATSAPP_WEBHOOK_SECRET`, `WHATSAPP_CONSENT_RULE`, `WHATSAPP_IDEMPOTENCY_RULE` — WhatsApp action.
- `EXECUTION_RETRY_CLASSIFICATION`, `EXECUTION_BACKOFF_RULE`, `EXECUTION_MAX_ATTEMPTS`, `EXECUTION_HISTORY_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — execution and retention.

Never commit real lead/contact data, provider credentials, webhook secrets, encryption keys or session secrets. Use synthetic leads and provider test modes until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private backup storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and database access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed worker with `npm run worker`. Configure IndiaMART test input, CRM sandbox and WhatsApp test mode. Run F1–F4 smoke and failure cases: invalid config, non-allowlisted/private host, duplicate lead event, CRM timeout, WhatsApp denial, exhausted retry and unauthorized retry.
4. Verify one synthetic lead executes trigger → CRM → WhatsApp with ordered provider evidence. Replay the event and failed nodes; confirm the same idempotency keys prevent duplicate CRM records/messages and a successful CRM node is not repeated after a WhatsApp-only retry.
5. Deploy production only after client approval. Record version, migration, workflow/mapping/template/retry versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client agency/technical contact owns database backups, provider recovery and execution-history retention. Proposed baseline until ZL-05/ZL-07 close: daily encrypted PostgreSQL backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Workflow/execution/provider-evidence retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe trigger lag, CRM/WhatsApp failures, retry exhaustion, duplicate-event suppression, allowlist denials, worker health, database health and backup age. Alert through one client-approved channel without lead/contact payloads or secrets. Track IndiaMART/CRM/WhatsApp/hosting usage against the approved cap and pause execution on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **IndiaMART/CRM/WhatsApp outage or expired credential:** pause affected execution, preserve queued/failed state, rotate/re-authorize and replay idempotently; verify no duplicate CRM record or message and no false success.
- **SSRF/allowlist or credential exposure:** stop outbound execution, disable affected credentials/hosts, preserve sanitized evidence and notify the agency owner under the approved response process.
- **Incorrect mapping/template or duplicate external effect:** pause the workflow, preserve execution/version evidence, obtain operator correction and reconcile affected provider records before replay.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
