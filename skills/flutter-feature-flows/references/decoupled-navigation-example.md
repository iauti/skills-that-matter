# Decoupled navigation example

The coordinator owns workflow policy. A host adapter owns Flutter route mechanics.
The domain owns the draft and accepted command result. A screen does not need to
know which route opened it or where the application goes after completion.

This Dart sketch omits widget builders and application-specific value types. It
shows navigation ownership, not a complete checkout implementation:

```dart
final class Address {
  const Address(this.text);
  final String text;
}

sealed class ReviewOutcome {}
final class EditAddress extends ReviewOutcome {}
final class OrderPlaced extends ReviewOutcome {
  OrderPlaced(this.orderId);
  final String orderId;
}

sealed class CheckoutResult {}
final class CheckoutCancelled extends CheckoutResult {}
final class CheckoutCompleted extends CheckoutResult {
  CheckoutCompleted(this.orderId);
  final String orderId;
}

abstract interface class CheckoutPages {
  // Null means the route was abandoned, including system back.
  Future<Address?> address(Address? initial);
  // The review controller submits through an injected command port and only
  // returns OrderPlaced after acceptance/persistence. Failures stay retryable.
  Future<ReviewOutcome?> review(Address address);
}

final class CheckoutCoordinator {
  CheckoutCoordinator(this.pages);
  final CheckoutPages pages;

  Future<CheckoutResult> run() async {
    Address? draft;
    while (true) {
      draft = await pages.address(draft);
      if (draft == null) return CheckoutCancelled();
      final outcome = await pages.review(draft);
      switch (outcome) {
        case EditAddress(): continue;
        case OrderPlaced(:final orderId):
          return CheckoutCompleted(orderId);
        case null: return CheckoutCancelled();
      }
    }
  }
}
```

Implement `CheckoutPages` using the repository's router in a presentation/host
adapter. For example, `address(initial)` pushes the configured address location,
provides `initial` to its builder and returns the typed pop result. The address
widget receives `onAccepted(Address)`; the host binds it to that route's typed
pop. The review widget reports `EditAddress` or the accepted `OrderPlaced` result.
It does not call a global `go('/home')` or look up a production repository.

The caller awaits `run()` and decides how to display the result or which shell
destination to open. Another host can inject different locations, presentation
and native adapters without changing the workflow. Freezed unions can replace
the sealed classes where that is the project's convention.

A harness can implement the pages port with real router-backed production screen
builders and fake external service ports. Unit tests may instead supply scripted
page results to verify backtracking and completion policy. These are different
checks: a scripted test does not prove actual router/back-gesture behavior.

Keep the coordinator instance per launch, prevent duplicate launches where the
caller requires it, and guard route effects against disposal. Do not hold a
short-lived BuildContext across async work. Larger workflows can use scoped
session objects instead of keeping the draft in the coordinator; ownership and
lifetime should remain explicit. Avoid imposing this class structure on a
single-screen interaction that only needs a typed router result.
