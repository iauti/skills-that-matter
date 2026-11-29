# Harness and regression validation

Make the harness a separate host that imports feature packages rather than the production application. Inject repository, command, clock and native-service ports at composition. Use the production widgets, route graphs and command/state logic. Substitute external boundaries rather than replacing the workflow with a demonstration copy.

Keep fake services stateful where the workflow requires it: creation, edits, detail queries and history observation should share one datasource. Support deliberate latency and one-shot failures without putting real credentials in fixtures. Show whether a scenario uses in-memory services or live adapters.

Choose tests around observable risks:

- Initial loading, cached data, empty results, recoverable error and retry.
- Duplicate taps, delayed success/failure, superseded queries and reset/disposal while pending.
- Datasource updates while visible and while a refresh is already pending.
- Full forward navigation, backtracking, abandonment and a clean subsequent flow.
- Inspect/manage roles and role-specific command rejection.
- Successful command followed by persistence and a typed return; rejected commands must not publish success.
- Reinitialization, listener replacement, close on fetch failure and native-effect callbacks.

Test at the lowest level that establishes the behavior: command/controller tests for state ownership, widget tests for actual UI actions, router journeys for navigation, and simulator tests for native composition. Do not claim every scenario is covered merely because each screen has a test.

Use meaningful invariants, not tests that mirror source text. A static dependency check can enforce forbidden package directions. A widget test should prove that the screen mounts without production startup and responds to injected state/actions.

In Flutter widget tests, configure visibility-detector timing deliberately and restore it afterward. Keep async teardown outside the fake-clock body when awaiting cleanup would otherwise stall. Avoid pumpAndSettle for an intentionally continuous animation; use bounded pumps and assert specific state. Investigate a hang before treating an interrupted process or “no tests ran” result as success.

Run the pinned SDK and required code generation. If moved cross-package sources invalidate a build_runner asset graph, clean the affected generated cache rather than deleting unrelated SDK, simulator or repository data. Report tests and native builds separately from actual simulator clicks and real authentication, camera/GPS or backend verification.
