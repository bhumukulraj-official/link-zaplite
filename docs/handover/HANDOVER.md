# Handover — ZapLite India

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹35,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 fixed workflow | Not implemented | Sanitized demonstration and pass/fail evidence for configuration validation, ordered execution, history and safe retry |
| Live/staging application and worker | Not deployed | HTTPS URL, agency access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| IndiaMART, CRM and WhatsApp credentials | Not configured | Client-owned provider access, test/live evidence and rotated secrets |
| Security controls | Proposed only | Fixed-node enforcement, HTTPS allowlist, SSRF/redirect/private-network denial and credential-redaction evidence |
| Operational transfer | Not performed | Commands, worker, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named agency signatory and approval date |

## Product-specific artifacts to verify

- One fixed workflow: New IndiaMART lead → create/update approved CRM lead → send one approved WhatsApp template, with named node/version and no arbitrary nodes/code/conditions.
- Activation validation for required mappings, credential references, provider tests and outbound-host allowlist.
- Ordered execution with deduplication, provider evidence and visible failed-node state.
- Execution history and bounded retry using the same idempotency keys; successful nodes are not repeated after a downstream failure.
- Permission evidence: anonymous/cross-agency configuration, execution and retry are denied; worker cannot alter the workflow or mark success without provider evidence.

## Open integration/compliance gates

- ZL-01: IndiaMART event source, payload, authentication and deduplication key — Client agency + provider — **Open — blocker**.
- ZL-02: approved CRM product/endpoint, authentication, lead mapping and idempotency — Client agency + provider — **Open — blocker**.
- ZL-03: WhatsApp provider, business number, template/language, consent/opt-out and recipient mapping — Client agency + provider — **Open — blocker**.
- ZL-04: outbound-host allowlist, credential storage/rotation and SSRF controls — Studio lead + Client agency — **Open — blocker**.
- ZL-05: execution order, retry classification/backoff/max attempts and history retention — Studio lead + Client agency — **Open — blocker**.
- ZL-06: exact fixed workflow is New IndiaMART lead → CRM → WhatsApp; no arbitrary nodes/conditions — Studio lead + Client owner — **Resolved for this pilot**.
- ZL-07: named acceptance signatory and representative lead/CRM/WhatsApp fixtures — Client owner — **Open — blocker**.
- ZL-08: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, workflow/mapping/template/retry versions, synthetic fixtures and known limitations. Invite the client to its own hosting and provider accounts rather than emailing passwords. Rotate temporary IndiaMART/CRM/WhatsApp/session/encryption secrets and remove developer access only after the client verifies validation, ordered execution, history, safe retry and restore. Confirm workflow/execution/provider-evidence retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live mode, event/execution/node IDs, provider references, idempotency replay results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed ZapLite India fixed IndiaMART-to-CRM-to-WhatsApp pilot for one agency**. Do not call it built, a general Zapier replacement or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed lead/contact data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm IndiaMART/CRM/WhatsApp access and mappings, deduplication, allowlist/SSRF controls, retry/idempotency, history retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
