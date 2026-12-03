# Pilot specification — ZapLite India

Status: **Proposed for client confirmation**. Price: **₹35,000**. Buyer: Digital Marketing Agency. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Zapier's dollar pricing is costly for Indian SMBs. The buyer is one digital marketing agency operating one fixed lead workflow. The buyer pays the studio **₹35,000**; tax treatment is unconfirmed. The client pays IndiaMART, CRM, WhatsApp, hosting and message fees directly.

### Current workflow and cost baseline

Today staff download or read IndiaMART leads, retype them into the CRM and then send the WhatsApp follow-up manually. Cost sits in repetitive entry, delayed first response, missed leads and any dollar-denominated automation subscription. Before M1, confirm leads per day, minutes per lead, current automation/CRM/WhatsApp spend and failure/rework rate; no lead-conversion uplift or general Zapier replacement is claimed.

### Jobs to be done

1. Configure one fixed workflow: **New IndiaMART lead → Add to approved CRM → Send approved WhatsApp template**.
2. Validate required node configuration before activation.
3. Execute one event through the fixed nodes in order with deduplication and execution history.
4. Retry failed actions safely without arbitrary code or unlimited connectors.

### Client-showable outcome

The client can activate one named workflow, send a test IndiaMART lead, see a CRM record and an approved WhatsApp message with provider status, and inspect/retry the execution. Duplicate lead events do not create duplicate CRM/WhatsApp effects, and outbound hosts/node types are allowlisted.

### Constraints and assumptions

- One agency, one fixed trigger and two fixed action types, one CRM endpoint, one WhatsApp number/template and one production environment. No unlimited connectors, arbitrary scripting, public multi-tenant SaaS or drag-drop condition language.
- Trigger: approved IndiaMART new-lead event source (webhook if available, otherwise the approved polling/API method). Action 1: create/update one lead in the client-approved CRM through its HTTPS API. Action 2: send one approved WhatsApp template to the lead with consent/opt-out handling.
- The client supplies IndiaMART access/event format, CRM endpoint/auth/field mapping, WhatsApp provider/template/consent, deduplication key, retry/idempotency, outbound-host allowlist and history retention.
- Success means F1–F4 pass, invalid config cannot activate, execution order and history are correct, duplicate events are idempotent and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Agency operator:** the only human role. Configures the fixed workflow, validates/activates/pauses it, views executions and retries failed actions.
- **Worker/service:** receives/polls the trigger, executes the two actions in order and records history; cannot change workflow/configuration or mark success without provider evidence.
- **IndiaMART/CRM/WhatsApp providers:** external systems with approved credentials; no interactive app access.
- **Anonymous/public:** no access to workflow, credentials, executions or retry.

### F1 — Create the fixed visual workflow

- **Actor:** Agency operator.
- **Input:** one IndiaMART trigger configuration, one CRM action configuration and one WhatsApp action configuration with fixed field mappings.
- **Output:** `Workflow` in `draft` with three ordered nodes and a version.
- **Validation:** only the named trigger/action types are allowed; required fields, credential references, outbound hosts and mappings are checked; no arbitrary code/conditions/loops.
- **Empty state:** a new workflow shows the three fixed node slots and cannot activate until configured.
- **Error state:** invalid node/mapping/host preserves the draft and shows node-level errors.
- **Permission failure:** worker/anonymous cannot create/edit; cross-agency workflow access is denied.

### F2 — Validate required configuration before activation

- **Actor:** Operator requests; worker/server validates.
- **Input:** workflow version, credential references, IndiaMART event source, CRM endpoint/mapping and WhatsApp template/recipient/consent settings.
- **Output:** `validated` workflow or a list of blocking configuration errors.
- **Validation:** credential presence (not value in logs), HTTPS and allowlisted hosts, required mappings, template approval and a successful approved connection test for each provider where available.
- **Empty state:** no workflow/config means no validation or activation.
- **Error state:** failed provider test or missing field leaves the workflow `draft` with a visible retryable error.
- **Permission failure:** worker cannot activate; anonymous/cross-agency validation is denied.

### F3 — Run an event through the fixed nodes

- **Actor:** Worker.
- **Input:** verified/deduplicated IndiaMART lead event and the active workflow version.
- **Output:** `Execution` with ordered node attempts: trigger received → CRM result → WhatsApp result, ending `succeeded_or_failed`.
- **Validation:** event source/dedup key, required lead fields/consent, CRM HTTPS allowlist and WhatsApp template/recipient; actions execute in order and stop on failure unless the approved retry policy applies.
- **Empty state:** no events shows an empty execution history and the active workflow status.
- **Error state:** invalid event, CRM denial/timeout or WhatsApp denial/timeout leaves a visible failed node with sanitized error and retry state; no false success.
- **Permission failure:** worker cannot alter workflow; anonymous/cross-agency execution access is denied.

### F4 — Execution history and safe retry

- **Actor:** Operator views/retries; worker records.
- **Input:** execution/node attempt, error classification and retry action.
- **Output:** history with event ID, workflow version, node order, attempts, provider references, timestamps and sanitized errors; retry uses the same idempotency keys.
- **Validation:** retry only failed/eligible nodes; bounded attempts/backoff; CRM idempotency key and WhatsApp idempotency key prevent duplicate external effects.
- **Empty state:** no executions shows a true empty history.
- **Error state:** exhausted retries leaves a visible failed execution; manual retry uses the same event/node keys and cannot duplicate CRM/WhatsApp effects.
- **Permission failure:** only operator can retry; anonymous/cross-agency retry/export is denied.

### State and action rules

`draft → validated → active → paused`; execution: `queued → running → succeeded_or_failed`

- Successful validation: `draft → validated`; operator activation: `validated → active`; pause: `active → paused`; edits create a new draft version and require revalidation.
- Active trigger event: creates `queued` execution; worker claims it as `running` and executes nodes in order.
- Both actions succeed: `running → succeeded_or_failed` with success; any failed node leaves `failed` with the failed node and retry state.
- Retry of a failed action uses the same event/node idempotency keys and cannot duplicate CRM records or WhatsApp messages.
- Pausing prevents new executions but does not delete history or interrupt an already-running execution unless the approved cancellation rule applies.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| ZL-01 | IndiaMART event source (webhook/API/poll), payload, authentication and deduplication key | Client agency + provider | **Open — blocker** | Blocks F1/F3 and M1 |
| ZL-02 | Approved CRM product/endpoint, authentication, lead create/update mapping and idempotency | Client agency + provider | **Open — blocker** | Blocks F1/F3 |
| ZL-03 | WhatsApp provider, business number, template/language, consent/opt-out and recipient mapping | Client agency + provider | **Open — blocker** | Blocks F1/F3 |
| ZL-04 | Outbound-host allowlist, credential storage/rotation and SSRF controls | Studio lead + Client agency | **Open — blocker** | Blocks F2/F3 security acceptance |
| ZL-05 | Execution order, retry classification/backoff/max attempts and history retention | Studio lead + Client agency | **Open — blocker** | Blocks F3/F4 |
| ZL-06 | Exact fixed workflow is New IndiaMART lead → CRM → WhatsApp; no arbitrary nodes/conditions | Studio lead + Client owner | **Resolved for this pilot** | Named in PRD/SCOPE/request/architecture |
| ZL-07 | Named acceptance signatory and representative lead/CRM/WhatsApp fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| ZL-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved provider, CRM, WhatsApp, allowlist, retry and acceptance-owner items must be closed before a development prompt is treated as build-ready.
