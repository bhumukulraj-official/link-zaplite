# Product requirements — ZapLite India

Status: proposed for client confirmation. Budget envelope: ₹35,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business problem
Zapier $30/mo too costly for Indian SMBs. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Digital Marketing Agency; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Create one fixed visual workflow: New IndiaMART lead → create/update lead in the approved CRM → send one approved WhatsApp template.
2. **F2:** Validate required node configuration, credential references, provider tests and outbound-host allowlist before activation.
3. **F3:** Run a deduplicated event through the fixed nodes in order, with execution state and provider evidence.
4. **F4:** Show execution history and retry failed actions with the same idempotency keys.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `draft → validated → active → paused;queued → running → succeeded_or_failed`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- This is not a Zapier clone. The only workflow is New IndiaMART lead → approved CRM → approved WhatsApp template.
- Allowlist node types and outbound hosts. Never evaluate arbitrary user code, conditions or loops.
- The client supplies IndiaMART event source/dedup, CRM endpoint/auth/mapping, WhatsApp provider/template/consent, retry/idempotency, outbound-host allowlist and history retention (`PILOT_SPEC.md` §3).

## Non-functional baseline
Use HTTPS, server-side secret references, least-privileged operator access, outbound-host allowlisting with private-network blocking, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens. Baseline workload is one business and the explicit limits above, not a public multi-tenant automation SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3. ZL-01 through ZL-05 and ZL-07 are unresolved build/acceptance blockers; ZL-08 is a commercial gate. ZL-06 records the resolved fixed IndiaMART → CRM → WhatsApp workflow at ₹35,000.
