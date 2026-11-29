# Typed flow navigation

A flow coordinator owns transitions within a workflow. The caller owns what happens after that workflow returns. A reusable screen reports an action or result instead of choosing an application-wide destination or resolving global services.

Represent outcomes as typed values: completed, cancelled and domain-specific success variants carrying stable IDs or immutable snapshots. Freezed unions are useful in repositories that already use them; sealed Dart classes are also appropriate. Define cancellation for back gestures and system back as well as explicit buttons. Resolve the flow once and prevent a disposed route from navigating on late completion.

Pass an explicit role when a screen is reused. For example, details can be inspect/manage and mileage can be start/correct/end. Derive allowed controls and commands from that role plus domain state. Hiding a button alone is insufficient: the command must also reject an invalid operation. Do not infer role solely from incidental route history or nullable payloads.

Scope a draft/session to the flow, preserve it across backtracking, and dispose it when the flow ends. Separate start and end drafts from authoritative active state. Do not reset a user's active session merely because they leave an unfinished flow.

Inject route locations, screen builders and native callbacks when hosts differ. Keep transport/storage work out of routing code. Hosts can implement scanner, permissions, GPS, document launching and shell handoffs through ports; the shared screen and coordinator remain the same.

Verify nested routers and back behavior against actual callers. Keep controllers stable across route rebuilds. Avoid synchronous page jumps that notify sibling tab widgets while dependencies are rebuilding. Tab taps, swipes, chevrons and route restoration should agree on one selection state, with owned/disposed animation and page controllers.

A migration should update callers and remove retired implementations once behavior is covered. Do not retain duplicate route payload formats or compatibility shims without a concrete supported caller.
