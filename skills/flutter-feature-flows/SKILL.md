---
name: flutter-feature-flows
description: Design, refactor or audit Flutter feature flows with typed navigation, lifecycle-safe state and injectable harnesses. Use for multi-screen workflows, reusable screen roles, async state bugs or feature-package extraction; ordinary cosmetic widget edits do not require this workflow.
---

# Flutter feature flows

Read the project's `AGENTS.md` / `CLAUDE.md` and architecture docs first; follow their conventions when they differ from the examples here. Inspect its current routing, state framework, callers and tests before choosing a migration. Preserve its chosen libraries unless replacing them is part of the request. These are architectural practices, not a requirement to introduce Cubit, GoRouter, Freezed or a particular directory tree everywhere.

For architecture and async ownership, read [state-and-boundaries.md](references/state-and-boundaries.md). For flow transitions, reusable screen roles and results, read [navigation.md](references/navigation.md). For standalone scenarios and validation, read [harness-and-testing.md](references/harness-and-testing.md). Read the references relevant to the task.

Trace one representative path from entry through commands, persistence and return to its caller. Identify who owns the draft, authoritative state, controller, subscriptions and native effects. Make ownership explicit before moving files. Keep repository implementations and command services in separate files from Cubits/controllers. For each await on that path, ask separately whether the controller can be gone by then and whether the entity can have been replaced — one guard is not the other.

Complete a vertical slice with production callers and regression coverage before broadening extraction. Production and harness must reuse the actual screens and coordination; moving names or introducing compatibility exports alone does not establish independence.

Report what changed, which behaviors were verified and which integrations were substituted. Distinguish widget tests, native builds, simulator interaction and live backend validation. Publication, deployment and external repository changes require the user's requested scope and destination; this skill grants none of those by itself.

For a concrete implementation shape that separates route mechanics from flow
policy, read [the decoupled navigation example](references/decoupled-navigation-example.md).

For implementation examples and counterexamples, read
[do/don't examples](references/do-dont-examples.md): Freezed unions versus value
states, typed outcomes and roles, async generations, draft publication and
subscription replacement. For observable acceptance checks and command examples,
use the final section of [harness and testing](references/harness-and-testing.md).
