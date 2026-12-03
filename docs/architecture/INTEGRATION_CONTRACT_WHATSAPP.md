# Integration contract — WhatsApp lead action (ZapLite-India)

Status: **proposed; WhatsApp provider, business number, template, consent and recipient mapping not yet confirmed**. Owner: Client agency + Studio lead. Close ZL-03/ZL-04 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp provider; outbound fixed-template message to the lead after the CRM node succeeds, with delivery/failure status where supported. No inbound bot or bulk campaign. |
| Sandbox vs live | Provider sandbox/test recipient first; live only after business number, template and client approval. |
| Credentials / scopes | Server-side token/secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider message ID and persist before acknowledging. |
| Idempotency | Unique execution + WhatsApp node + source lead + template version key; retry/callback cannot send a duplicate message. |
| Failure / timeout | Denied template, missing consent, invalid recipient, timeout or rate limit leaves the WhatsApp node failed with sanitized retry state and no false sent status. |
| Retry | Bounded backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same key and does not repeat a successful CRM node. |
| Consent | Send only with the approved lead consent/opt-out and recipient mapping; honor opt-out and stop on policy failure. |
| Data limits | Message contains only approved lead/template fields; logs and history exclude provider secrets and unnecessary phone/contact data. |
