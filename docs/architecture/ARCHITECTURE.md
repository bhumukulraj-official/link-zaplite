# Architecture — ZapLite India

Status: proposed minimal design for the ₹35,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded fixed-workflow worker.** Modules: operator identity/fixed workflow editor → configuration validation/connection tests → IndiaMART trigger intake/dedup → ordered CRM action → ordered WhatsApp action → execution history/retry → credential/allowlist/audit controls. Every mutation passes server-side validation and agency-scope authorization. No arbitrary code, condition language or connector SDK exists.

Data flow: verified/deduplicated IndiaMART event → queued execution → CRM HTTPS action → WhatsApp template action → node attempts/provider references → success/failure history. Execution is sequential and queued with bounded retries; configuration/validation is synchronous. A provider failure leaves visible retryable state and never false success.

## Conceptual data model and access

- `Workflow(id,businessId,name,status,activeVersionId,createdBy)` — Operator read/write/activate/pause; Worker read active.
- `WorkflowVersion(id,workflowId,version,status,validatedAt,createdBy)` — Operator read/create; Worker read.
- `NodeConfig(id,workflowVersionId,nodeType,order,config,credentialRef,mappingVersion)` — Operator read/write; Worker read. Only the three approved node types.
- `Execution(id,workflowVersionId,triggerEventId,status,startedAt,finishedAt)` — Operator read/retry; Worker create/update. Unique trigger event/dedup key.
- `NodeAttempt(id,executionId,nodeType,order,attempt,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)` — Operator read; Worker create/update. Unique idempotency key per node effect.
- `ProviderEvent(id,businessId,provider,providerEventId,payloadHash,processedAt)` — Worker create; unique provider + event ID.
- `CredentialRef(id,businessId,provider,secretRef,status)` — Operator read/write reference; Worker read secret at runtime only.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact credentials and lead/message payloads.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-agency/workflow/execution relationships. Workflow version is stored with each execution. Exact constraints/indexes/retention are implemented after ZL-01 to ZL-05 close.

## State flow and invariants

`draft → validated → active → paused`; execution: `queued → running → succeeded_or_failed`

- Successful validation: `draft → validated`; operator activation: `validated → active`; pause: `active → paused`; edits create a new draft version and require revalidation.
- Active trigger event creates `queued` execution; worker claims it as `running` and executes nodes in order.
- Both actions succeed: `running → succeeded_or_failed` with success; any failed node leaves `failed` with the failed node and retry state.
- Retry of a failed action uses the same event/node idempotency keys and cannot duplicate CRM records or WhatsApp messages.
- Pausing prevents new executions but does not delete history or interrupt an already-running execution unless the approved cancellation rule applies.

Reject actions that do not apply to the current state and use version/transaction guards on activation/execution/retry mutations. A failed provider action preserves retryable state and visible evidence. No preview or validation executes the workflow.

## Security and privacy model

- Single-agency scope. Every workflow, credential reference, execution and attempt query checks business ownership; no public routes.
- Use one maintained operator auth mechanism with secure sessions. Worker may execute the active workflow but cannot edit/activate it. Anonymous access is denied.
- Store credentials as server-side secret references and rotate at handover. Allowlist only approved IndiaMART/CRM/WhatsApp HTTPS hosts; block private-network targets and revalidate redirects/DNS.
- Never evaluate arbitrary user code, conditions or loops. Validate node types, mappings, lead fields, template/recipient and retry inputs; parameterize database access.
- Record audit entries for validation, activation, execution, retry and denied attempts; redact credentials and lead/message payloads from logs/history.
- Use provider test accounts and synthetic leads until production approval. Agree retention/backup and provider terms before live leads/messages.

## Product-specific safety / design decisions

- The only workflow is New IndiaMART lead → approved CRM → approved WhatsApp template.
- Node types and outbound hosts are allowlisted; arbitrary scripting and private-network access are blocked.
- Execution is ordered and idempotent; retries cannot duplicate CRM records or WhatsApp messages.
- No Zapier-clone, unlimited-connector or public multi-tenant claim is made.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
