# API Design Checklists

Use these checklists before finalizing recommendations.

## A) Call-Site Ergonomics

- Happy path solved in <= 10 lines.
- Names are domain-specific and unambiguous.
- Defaults are useful in production, not just demos.
- Return shapes are predictable across related operations.

## B) Correctness and Safety

- Invalid states are prevented by API shape or rejected early.
- Errors are typed/categorized with actionable guidance.
- Timeouts/retries/cancelation are explicit where relevant.
- Sensitive operations have least-privilege defaults.

## C) Composability and Extensibility

- Core primitives are orthogonal and recombinable.
- Extension points are explicit and documented.
- Plugins/adapters have stable minimal contracts.
- Escape hatches exist but are clearly signposted.

## D) Performance and Operations

- Performance-sensitive paths avoid hidden work.
- Observability hooks (logging/tracing/metrics) exist.
- Backpressure/resource ownership is explicit for long-lived flows.
- Caching/consistency semantics are documented at API level.

## E) Evolution and Migration

- Semver change policy is clear.
- Deprecations include migration recipes and timeline.
- New API can coexist with old API during migration window.
- Feature flags or compatibility adapters are identified if needed.

## F) Docs and Adoption

- One quickstart for the 80% use case.
- 3-5 recipe examples for common advanced scenarios.
- Anti-patterns documented with alternatives.
- Troubleshooting section maps common errors to fixes.
