# Testing and acceptance — ZapLite India

Status: **cases defined; execution not yet recorded**. Use approved IndiaMART/CRM/WhatsApp test accounts and synthetic leads. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| ZL-F1-P / ZL-F1-F | Fixed workflow | **Pass:** the operator configures the three named nodes with valid mappings/credential references and saves a versioned draft. | **Fail:** unknown node type, arbitrary code/condition, invalid mapping or non-allowlisted host is rejected with node-level errors; worker/anonymous cannot edit; cross-agency access is denied. |
| ZL-F2-P / ZL-F2-F | Validate/activate | **Pass:** required fields, credential references, HTTPS allowlist, template approval and approved connection tests pass; the operator activates the validated version. | **Fail:** missing credential/mapping, failed provider test or unapproved template leaves the workflow draft and cannot activate; worker cannot activate; anonymous access is denied. |
| ZL-F3-P / ZL-F3-F | Execute fixed nodes | **Pass:** a valid deduplicated IndiaMART lead creates/updates the CRM record and sends the approved WhatsApp template in order with provider references. | **Fail:** invalid event, CRM denial/timeout or WhatsApp denial/timeout stops at the failed node with sanitized evidence and no false success; no arbitrary host/code is executed. |
| ZL-F4-P / ZL-F4-F | History/retry | **Pass:** history shows event ID, workflow version, node order, attempts, provider references and sanitized errors; retrying a failed node succeeds safely. | **Fail:** exhausted retries remains visible; manual retry uses the same idempotency keys and creates no duplicate CRM/WhatsApp effect; anonymous/cross-agency retry is denied. |

## State, provider and idempotency checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including validation, activation/pause, queued/running/success/failure and retry.
- Replay the same IndiaMART event and confirm one execution and one CRM/WhatsApp effect; verify event authentication and persist-before-acknowledge where applicable.
- Simulate CRM and WhatsApp timeouts after acceptance, then retry with the same keys; confirm no duplicate CRM record or message.
- Test outbound-host allowlist, redirects/DNS to private networks, credential redaction and rejection of arbitrary scripts/conditions/loops.

## Security and operational checks

- Worker cannot edit/activate workflow; anonymous/cross-agency cannot view credentials, executions or retry; provider secrets are absent from logs/history.
- Only approved IndiaMART/CRM/WhatsApp hosts are reachable; private-network and unapproved redirects are blocked.
- Staging smoke, backup restore and one representative lead/CRM/WhatsApp/execution verification are recorded before M3. Provider test versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, SSRF, duplicate-action or data-loss defect is accepted. The business owner approves F1–F4, provider mappings/allowlist/retry policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Execution evidence | Event ID, workflow version, node order, attempts and sanitized provider references |
| Retry/security evidence | Idempotency result, allowlist/SSRF test and credential-redaction result |
| Handover | Accepted limitations, credential/retention owner and client signatory |
