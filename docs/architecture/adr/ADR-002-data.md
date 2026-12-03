# ADR-002 — PostgreSQL for tokens, queue events and SMS

- **Status:** Accepted
- **Context:** Token numbers must not collide, counter actions must be ordered/auditable and one opt-in SMS must not duplicate on retry.
- **Decision:** Use PostgreSQL for `Queue`, `Token`, `QueueEvent`, `SmsNotification`, `ProviderEvent` and `AuditEntry`. Enforce unique center + business date + token number, queue version for optimistic concurrency, unique SMS idempotency keys and unique provider event IDs. Keep visitor contact separate from the public projection.
- **Consequences:** Queue and SMS evidence is reproducible. The client must approve retention and public fields. Exact constraints/indexes are set after QL-01 to QL-05 close.
