# API Archetypes

Pick an API archetype based on domain constraints, then adapt.

## 1) Data Fetching and Caching APIs

Use when: server-state, background refetch, stale-while-revalidate, invalidation.

Design traits:

- Query key identity is explicit and deterministic.
- Cache semantics are first-class (`staleTime`, `gcTime`, invalidation scope).
- Side effects are isolated (mutation pipeline, retries, optimistic updates).

Pitfalls:

- Hidden invalidation rules.
- Ambiguous cache ownership.

## 2) Auth and Session APIs

Use when: identity, authz, session lifecycle, provider integration.

Design traits:

- Safe defaults for token/session security.
- Provider adapters with minimal but stable contracts.
- Clear boundary between authentication and authorization policies.

Pitfalls:

- Conflating auth and user profile management.
- Weak error taxonomy for security-sensitive flows.

## 3) Realtime and Sync APIs

Use when: subscriptions, presence, collaborative editing, live state.

Design traits:

- Event consistency model is explicit (ordering, delivery guarantees, conflict strategy).
- Offline/reconnect semantics are visible to callers.
- API supports idempotent writes and replay-safe handlers.

Pitfalls:

- Implicit eventual consistency with no caller controls.
- No backpressure or cancellation mechanisms.

## 4) UI Component/Headless APIs

Use when: component libraries, hooks, composable UI state machines.

Design traits:

- Headless primitives with composable state and accessibility defaults.
- Controlled/uncontrolled patterns are explicit.
- Styling and rendering concerns are decoupled from behavior.

Pitfalls:

- Opaque abstractions that block customization.
- API shape tightly coupled to one rendering approach.

## 5) Plugin/Extension Platform APIs

Use when: third-party integrations, custom pipelines, extensible products.

Design traits:

- Narrow stable plugin contract with versioned capabilities.
- Explicit lifecycle hooks and sandboxing boundaries.
- Deterministic ordering and conflict resolution for extensions.

Pitfalls:

- Over-permissive plugin surface that leaks internals.
- No compatibility story across versions.

## Selection Shortcut

If multiple archetypes apply, choose a primary archetype for the happy path and expose bridges for secondary concerns (for example, Data Fetching primary + Realtime bridge).
