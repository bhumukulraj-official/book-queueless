# Product requirements — QueueLess

Status: proposed for client confirmation. Budget envelope: ₹26,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Service centers manage walk-in queues with paper tokens and repeated verbal calls. The buyer is the manager of one authorized center; the buyer pays the studio **₹26,500** and pays SMS, hosting and message fees directly. Today visitors take a paper number and wait for staff to call it. The job is to issue one center's tokens, let a counter operator call/skip/complete, show an anonymous live display and send one opt-in SMS. The buyer can show an orderly queue and a single turn alert without government/site integration.

## Users and intended result

- **Counter operator:** configures/opens the queue, issues tokens, calls/skips/recalls/completes and views SMS status.
- **Public display viewer:** sees only approved token numbers/status; no visitor name, phone or service details.
- **Visitor/token holder:** receives one opt-in SMS and views the public display; cannot operate the queue.
- **Worker/service:** sends approved SMS and updates display projections; cannot operate tokens or change configuration.
- **Anonymous/public:** no counter or SMS administration. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Issue unique tokens for one center queue with approved reset/sequence and consent.
2. **F2:** Let the counter call, skip, recall and complete tokens with valid transitions, audit and concurrency guards.
3. **F3:** Show a live anonymous token display with only approved public fields and reconnect/stale state.
4. **F4:** Send one opt-in SMS per eligible token/trigger with registered sender/template, provider status and idempotent retry.

## Main user journey

The counter issues a token and the visitor opts in. The public display shows the anonymous queue. The counter calls/skips/completes tokens, and the worker sends one SMS at the approved trigger. Provider failure remains visible for retry; duplicate requests do not duplicate tokens or messages. No service-time guarantee or government/site integration is claimed.

Domain lifecycle proposal: `waiting → called → serving → completed;waiting/called → skipped → waiting`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove token reset/sequence, concurrent counter actions, display reconnect, public-field minimization, consent/opt-out and provider failure before go-live.
- Prove a duplicate SMS request/callback cannot create a second message and no public response contains visitor contact data.
- No government/site integration, payment, appointment booking or guaranteed service-time claim. Agree numeric targets using a representative test queue before acceptance.

## Dependencies and launch constraints

- The client supplies token reset/recall, SMS sender/template registration, public fields, site authorization, consent and counter permissions (`PILOT_SPEC.md` §3).
- One authorized center, one queue, one counter role, one public display, one SMS sender/template and one production environment.
- No government/site integration, payment, appointment booking or guaranteed service time.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged counter access, queue version guards, input limits and audit trails for important writes. UI must expose empty/loading/error/reconnect states, keyboard-accessible controls and mobile-readable counter/display screens. Baseline workload is one center queue, not a government platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. QL-01 through QL-06 are unresolved build/acceptance blockers; QL-07 is a commercial gate.
