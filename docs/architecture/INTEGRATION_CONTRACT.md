# Integration contract — SMS provider (QueueLess)

Status: **proposed; provider, sender/template registration and sandbox/live access not yet confirmed**. Owner: Client center manager + Studio lead. Close QL-02 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved SMS provider; outbound turn SMS and inbound delivery status where supported. No queue writes by the provider. |
| Sandbox vs live | Provider test mode and synthetic visitors first; live only after sender/template registration and client approval. |
| Credentials / scopes | Server-side secret reference with minimum send/status scopes; rotate at handover. |
| Webhook/callback | Verify delivery webhook signature where supported, validate provider reference and persist before acknowledging. |
| Idempotency | Unique token + trigger + template version key; replay/retry cannot send a second SMS. |
| Failure / timeout | Invalid recipient, unregistered sender/template, timeout or rate limit leaves `failed` with sanitized retry state and no false sent/delivered. |
| Retry | Bounded backoff for transient failures; permanent failures stop for counter review. Manual retry reuses the same key. |
| Consent | Send only to eligible opted-in visitors; opt-out suppresses future sends and is recorded. |
| Data limits | Message contains only approved token/center fields; logs and exports exclude visitor contact and provider secrets. |
