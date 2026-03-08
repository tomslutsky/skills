# API Case Studies and Lessons

These are distilled lessons, not implementations to copy literally.

## TanStack-style ecosystems

Observed strengths:

- Clear separation between core primitives and framework bindings.
- Explicit cache identity and invalidation semantics.
- Small composable APIs that scale from simple to advanced use.

Portable lessons:

- Treat consistency/cache behavior as first-class API design, not internal detail.
- Keep framework adapters thin so core logic stays portable.
- Prefer naming that reflects lifecycle/state transitions.

## Better Auth-style systems

Observed strengths:

- Secure defaults with explicit extension points.
- Adapter architecture for providers and persistence backends.
- Practical onboarding path without exposing dangerous complexity early.

Portable lessons:

- Design security-critical APIs so the default path is safest.
- Constrain extension contracts to reduce blast radius.
- Separate trust boundaries in API surfaces and docs.

## Convex-style developer platforms

Observed strengths:

- End-to-end contract clarity between client and server.
- Realtime behavior integrated into core mental model.
- Strong emphasis on predictable data flow and operational simplicity.

Portable lessons:

- Make boundary contracts explicit and typed where possible.
- Represent realtime/consistency semantics in the public API.
- Align local developer ergonomics with production behavior.

## shadcn/ui-style primitives

Observed strengths:

- Composition-first approach with understandable source-level primitives.
- Encourages ownership and customization without abstraction lock-in.
- Predictable naming and structural consistency across components.

Portable lessons:

- Avoid black-box APIs for highly customized domains.
- Expose ergonomic primitives users can own and evolve.
- Keep API naming and structure consistent for discoverability.

## Cross-case synthesis

High-performing API ecosystems often share:

- Sharp boundaries between core logic and integrations.
- Progressive disclosure: easy path first, advanced control later.
- Contracts that make failure, consistency, and lifecycle explicit.
- Evolution strategy (extension points, deprecations, migrations) from day one.
