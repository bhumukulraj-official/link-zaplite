# Cost — ZapLite India

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹35,000
- Total in paise for payment APIs: 3500000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹7,000 | 700000 |
| Implement the approved pilot workflow | ₹19,250 | 1925000 |
| Acceptance tests and defect corrections | ₹5,250 | 525000 |
| Deployment instructions and handover | ₹3,500 | 350000 |
| **Total** | **₹35,000** | **3500000** |

## Payment schedule
- Advance, on accepted quote: ₹17,500 (1750000 paise)
- Final, on the agreed review gate: ₹17,500 (1750000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Unlimited connectors, arbitrary scripting, public multi-tenant SaaS, drag-drop condition language. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| ZL-01 IndiaMART event source, payload, authentication and deduplication key | Client agency + provider | Open — blocker | M1; blocks F1/F3 |
| ZL-02 approved CRM product/endpoint, authentication, lead mapping and idempotency | Client agency + provider | Open — blocker | M1; blocks F1/F3 |
| ZL-03 WhatsApp provider, business number, template/language, consent/opt-out and recipient mapping | Client agency + provider | Open — blocker | M1; blocks F1/F3 |
| ZL-04 outbound-host allowlist, credential storage/rotation and SSRF controls | Studio lead + Client agency | Open — blocker | M1; blocks F2/F3 security acceptance |
| ZL-05 execution order, retry classification/backoff/max attempts and history retention | Studio lead + Client agency | Open — blocker | M1; blocks F3/F4 |
| ZL-07 named acceptance signatory and representative lead/CRM/WhatsApp fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| ZL-06 exact fixed workflow is New IndiaMART lead → CRM → WhatsApp; no arbitrary nodes/conditions | Studio lead + Client owner | Resolved for this pilot | Named in PRD/SCOPE/request/architecture |
| ZL-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
