# Architecture — QueueLess

Status: proposed minimal design for the ₹26,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded SMS worker.** Modules: counter identity/queue configuration → token issue → counter operations/version guard → anonymous display projection → consent/SMS trigger/provider status → audit. Every mutation passes server-side validation and center-scope authorization. No government/site integration, payment or appointment module exists.

Data flow: counter token/queue action → PostgreSQL transaction/queue event → display projection → approved SMS trigger → provider status. Display updates use the simplest maintained polling/SSE mechanism approved in QL-03. Provider failure leaves retryable SMS state and never false success.

## Conceptual data model and access

- `Queue(id,businessId,name,status,tokenPrefix,sequenceRule,openHours)` — Counter read/write; Worker read; Public read approved status only.
- `Token(id,queueId,businessDate,tokenNumber,status,contactRef,consent,issuedAt,version)` — Counter read/create/operate; Worker read eligible; Public read token number/status only through projection.
- `QueueEvent(id,tokenId,actor,action,fromState,toState,reason,createdAt)` — Counter read; service append.
- `SmsNotification(id,tokenId,trigger,templateVersion,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)` — Counter read/retry; Worker create/update; Visitor receives own message only.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Counter read; service append. Redact contacts/provider secrets.

All entities carry stable IDs, business scope and created/updated timestamps. Unique center + business date + token number and SMS idempotency key. Contact data is not part of the public projection. Exact constraints/retention are implemented after QL-01 to QL-06 close.

## State flow and invariants

`waiting → called → serving → completed`; `waiting/called → skipped → waiting` only through approved recall.

- Token issue creates `waiting`; daily sequence/reset follows QL-01.
- Counter call: `waiting → called`; start: `called → serving`; complete: `serving → completed`.
- Skip: `waiting/called → skipped`; approved recall returns `skipped → waiting` with the same token and audit, not a duplicate.
- SMS state is separate from token state. The approved trigger creates one queued SMS; provider status updates SMS only.
- Reconnect reads the current queue version. Duplicate issue/SMS requests use idempotency keys and cannot create duplicate tokens/messages.
- Completed/skipped tokens are not callable without the approved recall path. Invalid transitions and stale versions are rejected.

## Security and privacy model

- Single-center scope. Every queue/token/SMS query checks business ownership; public routes expose only the server-built anonymous projection.
- Use one maintained counter auth mechanism with secure sessions. Worker may send approved SMS but cannot operate the queue. Public cannot access contacts or controls.
- Verify SMS delivery webhooks where available, validate consent/recipient/template and parameterize database access. Store provider credentials server-side and rotate at handover.
- Record audit entries for issue, call, skip, recall, complete, SMS and denied attempts. Redact visitor contacts and message payloads from logs.
- Use synthetic visitors/provider test mode until production approval. Agree retention/backup, consent and site authorization before live SMS.

## Product-specific safety / design decisions

- Public display never exposes visitor name, phone or service details.
- SMS requires opt-in, registered sender/template and one trigger; opt-out is honored.
- Provider failure never shows false success; no guaranteed service time is claimed.
- Queue mutations use version guards and audit; duplicate requests cannot duplicate tokens/SMS.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
