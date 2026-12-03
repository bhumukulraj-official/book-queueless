# Handover — QueueLess

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹26,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for tokens, counter operations, anonymous display and opt-in SMS |
| Live/staging application and worker | Not deployed | HTTPS URL, counter/display access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| SMS provider and credentials | Not configured | Client-owned sender/template registration, test/live evidence and rotated secrets |
| Counter/display devices | Not configured | Device/browser owner, network access and reconnect check |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named center manager signatory and approval date |

## Product-specific artifacts to verify

- Token prefix/daily reset/sequence, duplicate issue and recall behavior with audit.
- Counter permissions, concurrent counters and serving/skip/complete rules with version guard.
- Anonymous live display with approved fields, center branding, reconnect and stale-data label; no visitor identity.
- One opt-in SMS with sender/template registration, consent/notice, provider delivery/failure status and idempotent retry.
- Government/site authorization and visitor retention evidence; public/counter/worker cannot exceed approved access.

## Open integration/compliance gates

- QL-01: token prefix, daily reset/sequence, duplicate issue and recall rules — Client center manager — **Open — blocker**.
- QL-02: SMS sender ID, template registration, provider, trigger, retry and delivery webhook — Client center manager + provider — **Open — blocker**.
- QL-03: public display fields, reconnect/stale behavior and center branding — Client center manager — **Open — blocker**.
- QL-04: government/site authorization, visitor consent/notice and data retention — Client center manager — **Open — blocker**.
- QL-05: counter permissions, concurrent counters and serving/skip/complete rules — Client center manager — **Open — blocker**.
- QL-06: representative queue/contacts, acceptance signatory and provider test mode — Client owner — **Open — blocker**.
- QL-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, token/SMS/display rule versions, synthetic fixtures, display/SMS samples and known limitations. Invite the client to its own hosting and SMS provider rather than emailing passwords. Rotate temporary SMS/session secrets and remove developer access only after the client verifies tokens, counters, display, SMS and restore. Confirm token/visitor/consent/SMS export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live mode, token/message IDs, display/device evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed QueueLess one-center token/SMS pilot**. Do not call it built, government-integrated or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed visitor data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm token/counter/display/SMS/authorization/consent rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
