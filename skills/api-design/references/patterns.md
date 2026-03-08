# API Pattern Reference

Use this reference to ground design choices in proven API patterns.

## Pattern Catalog

### 1) Progressive Disclosure

- Easy path works in 3-5 lines.
- Advanced control appears only when needed.
- Keep defaults excellent; power users can opt into complexity.

### 2) Composable Primitives

- Provide small units that combine predictably.
- Avoid monolithic entrypoints that own too many concerns.
- Prefer orthogonal building blocks over deeply coupled options.

### 3) Explicit State and Lifecycles

- Model loading/success/error/refresh explicitly.
- Expose lifecycle hooks for observability and tooling.
- Keep ownership of resources clear (creation, disposal, cancelation).

### 4) Type-Directed UX

- Infer common types automatically.
- Validate at runtime where boundaries exist (I/O, user input, network).
- Use errors that teach, not just fail.

### 5) Escape Hatch Architecture

- Keep core API strict and friendly.
- Offer explicit escape hatches (`raw`, `unsafe`, `experimental`) with warnings.
- Ensure escape hatches do not degrade the default UX.

### 6) Layered Responsibility

- Separate pure domain API from transport/storage/auth integrations.
- Keep adapters thin and replaceable.
- Make integration points documented and stable.

## Inspiration Mapping

### TanStack-style strengths

- Headless, framework-agnostic cores.
- Strong composability and plugin surfaces.
- Explicit cache/query semantics and predictable invalidation.

When to borrow:

- State/data orchestration APIs.
- Cross-framework libraries needing stable cores.

### Better Auth-style strengths

- Security-critical defaults with clear extension points.
- Adapter-based architecture for providers/databases.
- Developer-friendly setup with safe-by-default flows.

When to borrow:

- Authentication/authorization/session APIs.
- Multi-provider integration with security constraints.

### Convex-style strengths

- End-to-end typed contracts across client/server boundaries.
- Real-time primitives with clear reactivity model.
- Strong consistency story tied to backend execution model.

When to borrow:

- Full-stack APIs with shared contracts.
- Realtime/state sync products.

### shadcn/ui-style strengths

- Copyable, understandable primitives instead of opaque black boxes.
- Composition over configuration.
- Clear naming and ergonomics at call sites.

When to borrow:

- UI/component APIs.
- Design systems prioritizing ownership and customization.

## Decision Heuristics

Choose API style by problem shape:

- High governance and compliance -> declarative/schema-driven APIs.
- High experimentation and product speed -> composable functional APIs.
- Complex setup with many invariants -> staged builder APIs.
- Realtime collaboration -> reactive/evented APIs.

## Validation Checklist

Before finalizing a design, verify:

- Is the happy path obvious from one code example?
- Are invalid states prevented or immediately rejected?
- Can advanced cases be solved without hacks?
- Are failure/cancelation/retry semantics explicit?
- Is migration feasible under semver constraints?
- Would a new team member use this correctly in one day?
