# Do / don't examples

These are focused sketches, not a complete application. Names such as `Order`,
`OrdersRepository` and `pages` stand for the project's own types/ports. Keep
repositories, commands, states and controllers in separate files in real code.
Adapt syntax to the installed Freezed/router version and project conventions.

## Navigation: report an outcome, don't choose a shell destination

Don't put persistence and global routing in a reusable screen:

```dart
onPressed: () async {
  await GetIt.I<OrdersApi>().create(form.value);
  context.go('/home');
}
```

This hardcodes production dependencies, bypasses a test host and cannot distinguish
an accepted command from the success of leaving the page.

Do inject a controller and report its accepted result:

```dart
Future<void> submit() async {
  final result = await controller.submit();
  if (!mounted || result == null) return;
  widget.onCompleted(result);
}
```

The controller owns command validation, loading/error state and persistence.
`submit()` returns a typed success only after acceptance; a recoverable failure
stays on the form. The host binds the callback to a typed pop; the coordinator
interprets that result. The caller of the coordinator chooses the shell handoff.
A mounted check alone is insufficient if a newer entity/session can replace the
old one while the widget stays mounted: also check that operation's identity.
See [the full navigation sketch](decoupled-navigation-example.md) for backtracking.

## Freezed: explicit, immutable load states

Don't represent mutually exclusive states with unrelated flags:

```dart
bool loading = true;
bool failed = true;
Order? order; // Can be set while loading and failed are both true.
```

Do use a union when the states really are mutually exclusive. For Freezed 3,
a state-only file can look like this (replace `Order` with your domain type):

```dart
import 'package:freezed_annotation/freezed_annotation.dart';
part 'order_state.freezed.dart';

@freezed
sealed class OrderState with _$OrderState {
  const factory OrderState.initial() = OrderInitial;
  const factory OrderState.loading() = OrderLoading;
  const factory OrderState.ready(Order order) = OrderReady;
  const factory OrderState.failure(String message) = OrderFailure;
}
```

Render with an exhaustive switch rather than type casts or a generic fallback:

```dart
return switch (state) {
  OrderInitial() => const SizedBox.shrink(),
  OrderLoading() => const CircularProgressIndicator(),
  OrderReady(:final order) => OrderView(order: order),
  OrderFailure(:final message) => ErrorView(message: message, onRetry: reload),
};
```

If refresh must retain visible content, model that deliberately rather than
forcing the screen through an empty loading variant. A value state is useful
for orthogonal attributes. This belongs in a different state file:

```dart
@freezed
abstract class OrderDetailState with _$OrderDetailState {
  const factory OrderDetailState({
    Order? order,
    @Default(false) bool refreshing,
    String? refreshError,
  }) = _OrderDetailState;
}

// Keep the accepted order visible while reloading.
emit(state.copyWith(refreshing: true, refreshError: null));
// In the owning request's success/failure paths, clear refreshing.
```

Freezed provides value semantics, not command ordering, datasource ownership or
lifecycle safety. Keep domain values immutable as well; do not put a mutable
entity into an otherwise immutable state and mutate it behind observers.
Generate the matching `.freezed.dart` files instead of editing generated output.

## Typed flow results and explicit roles

Don't return `true`, `'done'` or a nullable ID whose meaning changes by caller.
Do define outcomes that the caller must handle:

```dart
@freezed
sealed class EditOrderResult with _$EditOrderResult {
  const factory EditOrderResult.saved(String orderId) = OrderSaved;
  const factory EditOrderResult.cancelled() = OrderEditCancelled;
}

enum OrderDetailsRole { inspect, manage }
```

Don't infer inspect mode from `router.canPop()` or hide the edit button while
leaving the mutation callable. Do pass the role explicitly and enforce it in
the command/controller as well:

```dart
if (role != OrderDetailsRole.manage || !order.canEdit) {
  throw StateError('This order cannot be edited');
}
```

## Async search: only the current request owns its state

Don't let a slow earlier query replace the results of a later query:

```dart
Future<void> search(String query) async {
  emit(state.copyWith(loading: true));
  final items = await repository.search(query);
  emit(state.copyWith(items: items, loading: false));
}
```

Do use a generation guard for latest-result-wins work:

```dart
int _generation = 0;

Future<void> search(String query) async {
  if (isClosed) return;
  final generation = ++_generation;
  emit(state.copyWith(loading: true, error: null));
  try {
    final items = await repository.search(query);
    if (isClosed || generation != _generation) return;
    emit(state.copyWith(items: items, loading: false));
  } catch (error) {
    if (isClosed || generation != _generation) return;
    emit(state.copyWith(error: error.toString(), loading: false));
  }
}

void reset() {
  if (isClosed) return;
  ++_generation;
  emit(const SearchState());
}
```

These methods belong in the search controller; `SearchState` is its separate
Freezed value state. An older request must not clear a newer request's loading
flag in an unconditional `finally`. Use cancellation as well when the repository
supports it, but still guard state writes if cancellation can race completion.
Do not apply latest-result-wins to accepted mutations: discarding their UI result
does not cancel the server operation or its persistence obligations.

## Lifetime: a view disposed while its request is in flight

Don't notify state after an await with only an identity guard, and don't let the
`catch` below it become a second unguarded write:

```dart
Future<void> load(String id) async {
  final generation = ++_generation;
  emit(state.copyWith(loading: true));
  try {
    final order = await repository.byId(id);
    if (generation != _generation) return; // stale? caught. disposed? unchecked
    emit(state.copyWith(order: order, loading: false));
  } catch (error) {
    emit(state.copyWith(error: error.toString(), loading: false)); // runs after close too
  }
}
```

Notify-on-disposed is an error, not a no-op, in the common state libraries: in
`bloc`, `emit()` after `close()` throws `StateError('Cannot emit new states
after calling close')` and rethrows. So when the first throw lands inside a
`catch` that also emits, the `catch` throws again — and a button handler that
never awaits the future sees a completed-with-error task nobody inspects. Nothing
crashes in development, because nothing navigates away mid-request on purpose.

Do guard both dimensions after every await, including the failure path:

```dart
Future<void> load(String id) async {
  final generation = ++_generation;
  emit(state.copyWith(loading: true));
  try {
    final order = await repository.byId(id);
    if (isClosed || generation != _generation) return;
    emit(state.copyWith(order: order, loading: false));
  } catch (error) {
    if (isClosed || generation != _generation) return;
    emit(state.copyWith(error: error.toString(), loading: false));
  }
}
```

`isClosed` and the generation answer different questions: the first asks whether
the controller still exists, the second whether this result is still the one the
user is looking at. A screen re-targeted without disposal (detail ID A to B, a
new search term, a replaced session) passes one check and fails the other. Keep
loading-flag cleanup inside the same guarded paths — a bare `finally` that
clears `loading` needs its own check, because it runs after the guards rather
than inheriting them.

## Drafts: avoid publishing edits before acceptance

Don't write editable text fields into a global active record as the user types:

```dart
activeOrder.destination = destinationController.text;
```

Do keep a flow-scoped draft and submit an immutable snapshot:

```dart
final submittedDraft = draft.snapshot();
final accepted = await commands.save(submittedDraft);
await store.persist(accepted);
// The accepted data is durable even if the originating UI disappeared.
if (isClosed || session.revision != originalRevision) return;
emit(EditState.saved(accepted.id));
```

The revision is captured when the operation starts. Invalidate it on reset or
identity change. Before replacing authoritative active-session state, verify that
it is still the intended session, independently of whether the result was stored.

## Subscriptions: own replacement and failure paths

Don't overwrite a subscription on each initialization or declare it `late` when
fetch failure can prevent assignment. Do cancel the previous owner and invalidate
in-progress initialization:

```dart
StreamSubscription<Order?>? _subscription;
int _initialization = 0;
bool _closing = false;

Future<void> initialize(String id) async {
  if (_closing || isClosed) return;
  final initialization = ++_initialization;
  final previous = _subscription;
  _subscription = null;
  await previous?.cancel();
  if (_closing || isClosed || initialization != _initialization) return;
  _subscription = repository.watch(id).listen(
    (order) {
      if (!_closing && !isClosed && initialization == _initialization) accept(order);
    },
    onError: (Object error) {
      if (!_closing && !isClosed && initialization == _initialization) showError(error);
    },
  );
}

@override
Future<void> close() async {
  _closing = true;
  ++_initialization;
  await _subscription?.cancel();
  await super.close();
}
```

Fetching a snapshot after subscribing also needs ordering protection so an old
fetch cannot overwrite a newer stream event. A repository may instead provide a
single stream including its initial snapshot; follow its actual contract.
