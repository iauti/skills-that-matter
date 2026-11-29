# State and package boundaries

A useful structure is `packages/<feature>/core`, `flows`, `ui` and `testing`, with an application shell composing concrete adapters. Adapt this split to actual reuse rather than creating empty layers. Core contains domain values and ports; flows contains commands, state and coordination; UI renders state and emits actions. Testing contains deterministic adapters. Feature libraries must not import the production application. Avoid reverse dependencies from core into flows/UI.

Use one authoritative datasource for accepted state. Screens and scoped drafts are projections or edits of it, not competing mutable authorities. Keep edits isolated until the command is accepted. After a late accepted server response, persistence may still be necessary even if its originating screen has gone away. Guard UI navigation and replacement of a newer session separately from persistence. UI abandonment does not undo a server mutation.

Own subscriptions explicitly. Cancel a previous subscription before replacing it; allow initialization failure and close-before-initialization without late-field crashes. Dispose controller/notifier resources at their actual scope. A dialog should generally own its text controllers. Invalidate requests when resetting or changing identity, not just on disposal.

Choose concurrency per operation after inspecting callers:

- Search generally uses latest-result-wins with a generation or identity guard.
- Identical refreshes can share an in-flight future; a change received during refresh may require one queued follow-up.
- Mutations usually reject or coalesce duplicate submission. Queue distinct mutations only when their order and eventual execution are part of the contract.
- Polling needs per-job ownership of running state and queue draining on immediate success, failure and cancellation. Do not let unrelated jobs clear each other's flags.

Clear loading flags on success, failure and retry, but only for the operation that still owns that state. After an await, check controller lifetime and relevant entity/session identity. Avoid notifying equal snapshots twice through both a property setter and an explicit emit.

Observe accepted datasource changes and define refresh triggers: initial entry, return from a mutating child flow, visibility or app resume where server data can have changed. Coalesce these triggers. Preserve newer local edits and stable record identity when applying remote results. An omitted optional field should not automatically erase a previously accepted value; decide the backend contract explicitly.
