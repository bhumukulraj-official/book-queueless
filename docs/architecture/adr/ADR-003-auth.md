# ADR-003 — Counter, public display and visitor authorization

- **Status:** Accepted
- **Context:** Counter operators control the queue, while the display must be anonymous and visitors must not see contact or counter functions.
- **Decision:** Use one maintained counter authentication mechanism with secure sessions and center-scoped authorization. Public routes expose only a server-built token/status projection. Worker may send approved SMS but cannot operate tokens or change configuration. Visitor contact and SMS actions are never public.
- **Consequences:** No visitor account or public queue control is built. The client must own counter offboarding. Multi-center or visitor-login features need a new ADR and price.
