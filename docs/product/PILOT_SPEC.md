# Pilot specification — QueueLess

Status: **Proposed for client confirmation**. Price: **₹26,500**. Buyer: one authorized service center. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Service centers manage walk-in queues with paper tokens and repeated verbal calls. The buyer is the manager of one authorized center; the buyer pays the studio **₹26,500** and pays SMS, hosting and message fees directly. Today visitors take a paper number and wait for staff to call it. The job is to issue one center's tokens, let a counter operator call/skip/complete, show an anonymous live display and send one opt-in SMS. The buyer can show an orderly queue and a single turn alert without government/site integration. Success means F1–F4 pass, token/reset/recall rules hold, public fields contain no visitor identity and SMS is consented/idempotent.

Current cost baseline to confirm before M1: daily visitors, counter calls/queue-management minutes, paper-token/SMS spend and peak waiting-time evidence. No numeric waiting-time, staffing or visitor-satisfaction improvement is claimed.

### Constraints and assumptions

One authorized center, one queue, one counter role, one public display, one SMS sender/template and one production environment. No government/site integration, payment, appointment booking or guaranteed service time. The client supplies token reset/recall, SMS sender/template registration, public fields, site authorization, consent and counter permissions.

## 2. FRD-level behavior

### Roles and permissions

- **Counter operator:** configures/opens the queue, issues tokens, calls/skips/recalls/completes tokens and views SMS status.
- **Public display viewer:** sees only approved token numbers/status; no visitor name, phone or service details.
- **Visitor/token holder:** receives one opt-in SMS and views the public display; cannot operate the queue.
- **Worker/service:** sends approved SMS and updates display projections; cannot call/skip/complete or change queue configuration.
- **Anonymous/public:** no counter or SMS administration.

### F1 — Issue one center's tokens

- **Actor:** Counter operator.
- **Input:** queue/date, optional visitor mobile for SMS, consent flag and issue action.
- **Output:** unique token in `waiting` with sequence/issued time and optional SMS subscription.
- **Validation:** queue is open, token reset/prefix/sequence and contact/consent are valid; duplicate issue follows QL-01.
- **Empty state:** no tokens shows an empty queue and an issue action.
- **Error state:** closed queue, invalid contact or duplicate issue is rejected with a visible reason and no unintended token.
- **Permission failure:** visitor/public/worker cannot issue tokens or read contacts; cross-center access is denied.

### F2 — Counter call, skip and complete

- **Actor:** Counter operator.
- **Input:** token ID, action `call`, `skip`, `recall` or `complete`, optional reason and queue version.
- **Output:** token in `called`, `serving`, `completed`, or `skipped` with the approved recall path and audit.
- **Validation:** only valid transitions, counter permission and version guard; one active serving token per counter under QL-05.
- **Empty state:** no waiting tokens shows no call action and a true empty queue.
- **Error state:** stale token/version or invalid transition leaves the prior state unchanged and asks for refresh.
- **Permission failure:** visitor/public/worker cannot operate; cross-center token actions are denied.

### F3 — Show anonymous live display

- **Actor:** Public display viewer; worker publishes projection.
- **Input:** current called/serving token and approved waiting/status fields.
- **Output:** live anonymous display with token number/status and last-updated/reconnect state.
- **Validation:** only approved public fields, ordered queue version and authoritative reload on reconnect.
- **Empty state:** no active tokens shows “No active tokens” and the approved center message.
- **Error state:** connection loss shows reconnecting/stale state; stale data is not presented as live.
- **Permission failure:** public cannot access visitor contact, counter controls or other centers; hidden fields are not sent to the browser.

### F4 — Send one opt-in SMS

- **Actor:** Worker sends after the approved trigger; counter may retry under QL-02.
- **Input:** consented token/mobile, approved sender/template, trigger/queue position and idempotency key.
- **Output:** `SmsNotification` in `queued`, `sent`, `delivered`, `failed` or `opted_out`.
- **Validation:** consent, sender/template registration, recipient and one SMS per token/trigger under QL-02; no guaranteed service time.
- **Empty state:** no consented/eligible token means no send and no fabricated notification.
- **Error state:** provider timeout/denial/invalid recipient leaves `failed` with sanitized retry state and no false success.
- **Permission failure:** worker cannot change consent/queue state; public cannot send/retry; opted-out contacts are suppressed.

### State and action rules

`waiting → called → serving → completed`; `waiting/called → skipped → waiting` only through approved recall.

- Token issue creates `waiting`; daily sequence/reset follows QL-01.
- Counter call: `waiting → called`; start: `called → serving`; complete: `serving → completed`.
- Skip: `waiting/called → skipped`; approved recall returns `skipped → waiting` with the same token and audit, not a duplicate token.
- SMS state is separate from token state. The approved trigger creates one queued SMS; provider status updates SMS only.
- Reconnect reads the current queue version. Duplicate issue/SMS requests use idempotency keys and cannot create duplicate tokens/messages.
- Completed/skipped tokens are not callable without the approved recall path; all transitions are audited.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| QL-01 | Token prefix, daily reset/sequence, duplicate issue and recall rules | Client center manager | **Open — blocker** | M1; blocks F1/F2 |
| QL-02 | SMS sender ID, template registration, provider, trigger, retry and delivery webhook | Client center manager + provider | **Open — blocker** | M1; blocks F4 |
| QL-03 | Public display fields, reconnect/stale behavior and center branding | Client center manager | **Open — blocker** | M1; blocks F3 |
| QL-04 | Government/site authorization, visitor consent/notice and data retention | Client center manager | **Open — blocker** | M1; blocks F1/F4 |
| QL-05 | Counter permissions, concurrent counters and serving/skip/complete rules | Client center manager | **Open — blocker** | M1; blocks F2 |
| QL-06 | Representative queue/contacts, acceptance signatory and provider test mode | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| QL-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved token, SMS, display, authorization, consent, counter and acceptance-owner items must be closed before a development prompt is treated as build-ready.
