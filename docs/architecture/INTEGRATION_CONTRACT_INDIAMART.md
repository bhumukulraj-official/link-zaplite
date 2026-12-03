# Integration contract — IndiaMART new-lead trigger (ZapLite-India)

Status: **proposed; IndiaMART event source, payload, authentication and deduplication key not yet confirmed**. Owner: Client agency + Studio lead. Close ZL-01/ZL-04 before build.

| Item | Contract |
|---|---|
| Provider / direction | Approved IndiaMART new-lead source; inbound webhook if available, otherwise the approved polling/API method. No scraping or unapproved endpoint. |
| Sandbox vs live | Provider test lead/account and synthetic payload first; live only after access, event format and client approval. |
| Credentials / scopes | Server-side credential reference with minimum lead-read scope; rotate at handover. |
| Webhook/callback | If webhook is used, verify signature/authentication over the required payload, validate account and persist before acknowledging. Polling records the provider cursor/checkpoint. |
| Idempotency | Unique provider + lead/event ID (or approved polling cursor + lead ID); replay cannot create a second execution. |
| Failure / timeout | Invalid authentication, malformed payload, timeout or provider outage leaves a visible failed/retry state and no fabricated lead. |
| Retry | Bounded backoff for transient webhook/API/polling failures; permanent failures stop for operator review. Replay uses the same event key. |
| Data limits | Store only approved lead fields, event ID and payload hash; logs exclude credentials and unnecessary contact data. |
| Boundary | The trigger only starts the fixed workflow. CRM and WhatsApp effects are governed by their own contracts. |
