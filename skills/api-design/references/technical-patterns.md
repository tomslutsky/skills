# Technical API Patterns

Use this file to choose structural patterns deliberately. Prefer combining 2-3 patterns with clear boundaries over forcing one pattern everywhere.

## 1) Composition-First APIs

When to use:

- Multiple independent behaviors must be combined.
- You want minimal primitives that scale with user complexity.

Shape:

- Small focused functions/modules.
- Shared contracts for interop.
- Optional orchestration layer for convenience.

Watchouts:

- Too many tiny pieces with unclear discovery.

## 2) Builder Pattern (Staged Configuration)

When to use:

- Complex setup has ordering constraints or required steps.
- Invalid states should be prevented before execution.

Shape:

- `createX().withA(...).withB(...).build()`
- Stage-gated methods where possible.

Watchouts:

- Overly verbose chains for simple scenarios.

## 3) Fluent/Chainable APIs

When to use:

- You want expressive pipelines and readable call-sites.
- Operation order matters and should be visible.

Shape:

- Immutable chain steps when practical.
- Terminal operations clearly marked (`run`, `execute`, `resolve`).

Watchouts:

- Hidden side effects in intermediate chain links.

## 4) Plugin Architecture

When to use:

- Third parties or internal teams extend behavior.
- Product roadmap includes custom integrations.

Shape:

- Narrow plugin contract.
- Lifecycle hooks (`init`, `beforeX`, `afterX`, `dispose`).
- Capability/version negotiation.

Watchouts:

- Leaking internals or unstable hooks.

## 5) Strategy Pattern

When to use:

- Behavior changes by policy (retry, caching, conflict handling).
- You need runtime substitution without branching sprawl.

Shape:

- Explicit strategy interface.
- Safe defaults + user-provided strategy implementations.

Watchouts:

- Strategy explosion with weak defaults.

## 6) Middleware/Pipeline Pattern

When to use:

- Cross-cutting concerns: auth, logging, retries, tracing, validation.

Shape:

- Ordered chain with clear context object.
- Sync + async middleware compatibility if needed.

Watchouts:

- Non-deterministic ordering and hard-to-debug side effects.

## 7) Command Pattern

When to use:

- Operations need queuing, retries, auditing, undo/redo, or remote transport.

Shape:

- Commands as serializable intent objects.
- Separate command construction from execution engine.

Watchouts:

- Excess ceremony for simple direct calls.

## 8) Factory + Registry

When to use:

- Multiple implementations selected by config/env/capabilities.

Shape:

- Stable interface + provider registry.
- Late binding with explicit fallback behavior.

Watchouts:

- Opaque selection rules that confuse users.

## Pattern Combination Heuristics

Common high-value stacks:

- Composition + Strategy: flexible policies over clean primitives.
- Builder + Plugin: safe setup plus controlled extensibility.
- Fluent + Middleware: readable call-sites with cross-cutting controls.
- Factory + Command: transport/runtime-independent operation dispatch.

## Selection Questions

Ask before locking pattern choices:

- Where should invalid states be prevented: compile time, build stage, runtime?
- Which concerns are cross-cutting vs domain-specific?
- Who extends the system and what trust level do they have?
- Which behavior must remain swappable in year 2?

## Output Requirement

For each candidate design, explicitly state:

- Primary pattern(s)
- Supporting pattern(s)
- Why this pattern stack beats alternatives for this context
