# Testing and acceptance — QueueLess

Status: **cases defined; execution not yet recorded**. Use a test center queue, synthetic visitors and SMS test mode. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| QL-F1-P / QL-F1-F | Token issue | **Pass:** the counter issues a unique token for the open queue/date with approved sequence and consent state. | **Fail:** closed queue, invalid contact or duplicate issue is rejected without an unintended token; visitor/public/worker cannot issue or read contacts. |
| QL-F2-P / QL-F2-F | Counter operations | **Pass:** the counter calls, starts, skips/recalls and completes tokens with valid transitions and audit. | **Fail:** invalid transition or stale queue version leaves the prior state unchanged; visitor/public/worker cannot operate; concurrent counters cannot overwrite silently. |
| QL-F3-P / QL-F3-F | Anonymous display | **Pass:** the display shows only approved token/status fields and reconnects to authoritative state. | **Fail:** no visitor identity/contact reaches the browser; connection loss shows reconnecting/stale state; public cannot access controls or another center. |
| QL-F4-P / QL-F4-F | Opt-in SMS | **Pass:** an eligible consented token triggers one approved SMS and provider status is recorded. | **Fail:** no consent/opt-out, unregistered sender/template, invalid recipient or provider failure leaves failed/retryable state and no false success; public cannot send; duplicate requests do not duplicate SMS. |

## State, concurrency and provider checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including skip/recall, reconnect and completed-token handling.
- Test token reset/sequence, concurrent counter actions, display reconnect and stale-data labelling.
- Replay token issue/SMS requests and provider callbacks; confirm no duplicate token or SMS.
- Verify public responses contain no visitor contact and SMS wording makes no guaranteed service-time claim.

## Security and operational checks

- Public display/browser payloads contain no visitor identity/contact; counter and worker permissions are enforced server-side.
- Provider credentials and visitor contacts are absent from logs/public pages; consent, retention and site authorization are verified.
- Staging smoke, backup restore and one representative token/counter/display/SMS verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, privacy, queue-integrity or duplicate-SMS defect is accepted. The center manager approves F1–F4, token/SMS/public-field/counter rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Queue evidence | Token/sequence, action/transition, queue version and sanitized audit |
| SMS evidence | Consent, sender/template, idempotency key, provider reference/status and retry |
| Handover | Accepted limitations, retention owner and client signatory |
