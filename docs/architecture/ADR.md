# Architecture Decision Records — ZapLite India

These records cover the ₹35,000 bounded pilot for one agency and the fixed IndiaMART → CRM → WhatsApp workflow.

## ADR-001 — Next.js full-stack application with a fixed workflow worker

- **Status:** Accepted
- **Context:** The request named a concrete IndiaMART → CRM → WhatsApp flow, but the original requirements only said “fixed supported nodes.” A general Zapier clone is outside the price.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded worker. Implement exactly one trigger (new IndiaMART lead) and two actions (create/update lead in the approved CRM, send one approved WhatsApp template). Use fixed node types and mappings; no arbitrary scripting, conditions or connector SDK.
- **Consequences:** The pilot has three named provider contracts and no general automation platform. The client must close provider access and mappings. Additional triggers/actions/conditions require a new ADR and scope/price review.

## ADR-002 — PostgreSQL for workflow versions, executions and attempts

- **Status:** Accepted
- **Context:** Provider events can repeat and actions can time out after success. Execution history and safe retry must not duplicate CRM or WhatsApp effects.
- **Decision:** Use PostgreSQL for `Workflow`, `WorkflowVersion`, `NodeConfig`, `Execution`, `NodeAttempt`, `ProviderEvent`, `CredentialRef` and `AuditEntry`. Enforce unique trigger event/dedup keys, unique CRM idempotency keys and unique WhatsApp idempotency keys. Store workflow version with each execution and sanitized errors/provider references per attempt.
- **Consequences:** Execution order and retries are auditable and idempotent. The client must approve retention and provider mappings. Exact constraints/indexes are set after ZL-01 to ZL-05 close.

## ADR-003 — Single-operator authorization and allowlisted outbound access

- **Status:** Accepted
- **Context:** The pilot is operated by one agency, but it stores provider credentials and makes outbound requests. SSRF and credential leakage are the main risks.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and agency-scoped authorization. Worker may execute the active workflow but cannot edit it. Store credentials as server-side secret references, allowlist only the approved IndiaMART/CRM/WhatsApp HTTPS hosts, validate redirects/DNS and block private-network targets. Never evaluate arbitrary user code or templates beyond the fixed mappings.
- **Consequences:** No public workflow builder or multi-tenant access is built. The client must own credential rotation and provider offboarding. A public connector platform needs a new ADR, sandboxing and price.

## ADR-004 — Ordered execution with bounded, idempotent retries

- **Status:** Accepted
- **Context:** CRM and WhatsApp calls can fail transiently or after acceptance. The workflow must preserve order and avoid duplicate external effects.
- **Decision:** Execute nodes sequentially in the fixed order using a PostgreSQL-backed execution queue. Persist the verified/deduplicated trigger before acknowledging. Use bounded exponential backoff and idempotency keys: trigger event ID for the execution, event + CRM mapping version for the CRM action, and event + WhatsApp template version for the message. Stop on permanent failure for operator review; manual retry reuses the same keys.
- **Consequences:** Provider outages leave visible failed/retryable executions rather than false success. The operator reviews permanent failures. Higher volume, parallel branches or additional nodes require new scope, provider approval and capacity review.
