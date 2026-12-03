# Integration contract — Approved CRM lead action (ZapLite-India)

Status: **proposed; CRM product, endpoint, authentication, field mapping and idempotency behavior not yet confirmed**. Owner: Client agency + Studio lead. Close ZL-02/ZL-04 before build.

| Item | Contract |
|---|---|
| Provider / direction | One client-approved CRM HTTPS API; outbound create/update of one lead from the IndiaMART event. No arbitrary CRM objects, code or connector. |
| Sandbox vs live | CRM sandbox/test object and synthetic lead first; live only after endpoint, mapping and client approval. |
| Credentials / scopes | Server-side credential reference with minimum lead create/update scope; rotate at handover. |
| Callback | No inbound callback is required. The CRM response supplies record ID and write evidence. |
| Idempotency | Unique execution + CRM node + source lead key, mapped to the CRM's idempotency/external-ID field where supported; retry cannot create a duplicate lead. |
| Failure / timeout | Authentication denial, validation error, timeout or rate limit leaves the CRM node failed with sanitized error and no false success. |
| Retry | Bounded backoff for transient failures; permanent mapping/validation failures stop for operator review. Manual retry reuses the same key. |
| Security | HTTPS and the approved CRM host must be allowlisted; redirects/private-network targets are blocked to prevent SSRF. |
| Data limits | Send only the approved mapped lead fields; logs and history exclude credentials and unnecessary payload data. |
