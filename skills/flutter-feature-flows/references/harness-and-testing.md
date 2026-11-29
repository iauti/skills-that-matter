# Harness and regression validation

Make the harness a separate host that imports feature packages rather than the production application. Inject repository, command, clock and native-service ports at composition. Use the production widgets, route graphs and command/state logic. Substitute external boundaries rather than replacing the workflow with a demonstration copy.

Keep fake services stateful where the workflow requires it: creation, edits, detail queries and history observation should share one datasource. Support deliberate latency and one-shot failures without putting real credentials in fixtures. Show whether a scenario uses in-memory services or live adapters.

Choose tests around observable risks:

- Initial loading, cached data, empty results, recoverable error and retry.
- Duplicate taps, delayed success/failure, superseded queries and reset/disposal while pending.
- Dispose while a request is in flight, with a guarded and an unguarded controller side by side — assert the unguarded one surfaces the error only when awaited, so the regression stays honest.
- Re-target without disposal (ID A to B, new query) where a lifetime check alone passes and identity must catch it.
- Datasource updates while visible and while a refresh is already pending.
- Full forward navigation, backtracking, abandonment and a clean subsequent flow.
- Inspect/manage roles and role-specific command rejection.
- Successful command followed by persistence and a typed return; rejected commands must not publish success.
- Reinitialization, listener replacement, close on fetch failure and native-effect callbacks.

Test at the lowest level that establishes the behavior: command/controller tests for state ownership, widget tests for actual UI actions, router journeys for navigation, and simulator tests for native composition. Do not claim every scenario is covered merely because each screen has a test.

Use meaningful invariants, not tests that mirror source text. A static dependency check can enforce forbidden package directions. A widget test should prove that the screen mounts without production startup and responds to injected state/actions.

In Flutter widget tests, configure visibility-detector timing deliberately and restore it afterward. Keep async teardown outside the fake-clock body when awaiting cleanup would otherwise stall. Avoid pumpAndSettle for an intentionally continuous animation; use bounded pumps and assert specific state. Investigate a hang before treating an interrupted process or “no tests ran” result as success.

Run the pinned SDK and required code generation. If moved cross-package sources invalidate a build_runner asset graph, clean the affected generated cache rather than deleting unrelated SDK, simulator or repository data. Report tests and native builds separately from actual simulator clicks and real authentication, camera/GPS or backend verification.

## Concrete review checks

Before approving a flow change, trace these cases against code and tests:

| Check | Observable result |
|---|---|
| Search A is pending, search B finishes, then A finishes | B remains visible; A cannot clear B's loading/error state. |
| Submit is tapped twice during a delayed response | One mutation occurs, or an explicit domain queue executes the intended operations. |
| Detail reinitializes from ID A to B | A's listener is cancelled; A's pending fetch cannot populate B. |
| The view closes after fetch failure | Closing succeeds even if no subscription was created. |
| A datasource changes during refresh | The latest accepted data appears; any needed follow-up refresh is not starved. |
| An inspect-role screen receives an edit action | The command rejects it, independently of button visibility. |
| Back abandons a start/end draft | Authoritative active state is unchanged; reopening starts a new draft. |
| The server accepts a command after its page closes | Required persistence completes; no stale navigation or newer-session replacement occurs. |
| The route is restored or tabs are swiped/tapped | Selection stays in sync without setState-during-build errors. |
| The view is disposed while a request is in flight | No notify-after-dispose error surfaces; the required server work and persistence still complete. |
| A detail is re-targeted from ID A to B without being disposed | A's listener is cancelled and A's result cannot populate B, even though the controller never closed. |

Two sweeps catch the lifetime class mechanically before any test runs, because it
is invisible when everything works on screen. In a `bloc` codebase, first list
controllers that write state after an await but never check lifetime anywhere in
the file, then list `late` subscription fields whose assignment can be skipped by
a failing initialisation. Both crash only on the dispose-mid-flight path:

```sh
# controllers that notify state but never mention a lifetime check
grep -rl "await" --include='*_cubit.dart' . | xargs grep -l "emit(" | xargs grep -L "isClosed"
# a subscription declared late, assigned inside a fallible init
grep -rn "late .*Subscription" --include='*_cubit.dart' .
```

Adapt the file glob to the repo (`*_bloc.dart`, `*Controller.dart`). Treat the
output as a reading list, not a count: a method that awaits only before its first
write is fine, and a file that awaits without ever writing state is a false
positive. The file-level sweep also misses a mixed file, where one guarded method
hides six unguarded ones — the real question is per method, so read each hit.

Don't test only a fake coordinator returning `completed`. Do exercise the actual
route graph with the real widgets and injected repositories for representative
journeys. Keep focused controller tests for races that are difficult to schedule
through the UI. The following is a test plan, not a runnable test without the
project's fixtures:

```text
Given: a fresh flow with a delayed, fail-once submission port
When: navigate entry -> details -> review; submit twice
Then: one request; visible loading state
When: that request fails
Then: remain on review; inputs retained; retry enabled
When: retry succeeds and persistence completes
Then: one typed completion; caller receives the accepted ID
When: launch the flow again
Then: a fresh draft; no old success/listener drives the new flow
```

Run checks with the project's pinned SDK and existing scripts. Typical Flutter
commands, adapted to the package layout, are:

```sh
# When Freezed models, DI or other generated inputs changed:
dart run build_runner build
flutter analyze
flutter test test/feature_controller_test.dart
flutter test test/feature_navigation_test.dart
# Before handoff, inspect whitespace/conflict markers in the actual diff:
git diff --check
```

A workspace may require generation/test commands from its package manager rather
than running these at the root. Do not copy package paths from an unrelated app.
Report a failed check as failed, even if a wrapper reports success. Record skipped
integration checks and the reason; do not equate a passing analyzer with tested
navigation, nor a simulator build with exercised native permissions.
