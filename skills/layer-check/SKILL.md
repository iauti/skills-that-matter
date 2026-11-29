---
name: layer-check
description: Audit a diff against the project's own layering rules — logic living in the UI, imports that point up the dependency graph, deep imports past a barrel, decision logic with no colocated test, unnamed inline object types, hardcoded user-facing strings, and hand-edited generated output. Use this after writing or changing application code, before opening a PR or committing, when reviewing a branch or someone else's diff, and whenever someone asks "review my changes", "is this in the right layer", "where should this code live", or "does this follow our architecture". Also use it before adding a useEffect, an async flow, or an SDK call to a component — it says which layer that work belongs in. Applies to any layered codebase: React/TypeScript (`screens`, `hooks`, `services`, `store`) or Flutter/Dart (`widgets`, `cubits`, `providers`, shared packages).
---

# layer-check

Architecture rules are easy to enforce in code you are reading and easy to
forget in code you are writing. This skill runs the check on the diff, which is
where the drift actually shows up — nothing looks wrong line by line; the code
is just in the layer where it can't be tested or reused.

Run it on your own work before committing, not only on other people's.

## Calibrate to the repo first

Read the project's `CLAUDE.md` / `AGENTS.md` and any architecture doc they link,
then skim the folder structure and the tsconfig path aliases. Build the layer
map from *that* — the repo's names, its folders, its worked examples. The checks
below are what to look for; the repo decides what the layers are called and
where the boundaries sit. Where the repo's rule differs from anything here,
follow the repo.

If the project has no written rule, infer the map from the structure and say so
in the report — an inferred boundary is a suggestion, not a finding.

### The same rule in a Dart/Flutter repo

Every check below is stated in React vocabulary because that is where it was
learned. In a Flutter codebase the objects change and the rule does not, so
translate rather than skip:

| This skill says | In Flutter it is |
|---|---|
| a component / screen / board | a widget, page, or wizard step |
| a hook | a Cubit/Bloc method, or a `StatefulWidget`'s state |
| a service | a provider or repository behind the DI container |
| a store | Cubit state (usually a Freezed union or value state) |
| the barrel (`index.ts`) | the package's public library file |
| `tsconfig` path alias | a pub `workspace` / path dependency |
| `no-restricted-imports` | partial: `depend_on_referenced_packages` (importing an undeclared package). Nothing enforces barrel-only or per-layer import direction — see Scope |
| a `useEffect` doing real work | a `build()` / `initState` that notifies a Cubit, starts I/O, or resolves an SDK call |
| an unnamed inline object type | an inline callback signature or record shape re-declared per file |

Two Flutter specifics worth calling out, because a TS-shaped review misses them.
Emitting from `build()` is the build-phase side effect this skill has always
meant, but it presents as an infinite-animation test hang rather than a lint. And
"generated output" here means `*.freezed.dart` and `*.g.dart` — hand-editing those
is the most common version of that finding, and the fix is `build_runner`, not the
file.

## Check the repo's stated rules, not just the layers

Calibration is not the only thing to take from `AGENTS.md`. Those files usually
carry a handful of absolute rules — "never do X", "always guard Y", "state must
be Z" — and a diff can respect every layer boundary while breaking one of them.
Layering is this skill's own axis; the repo's stated rules are a second axis, and
the one a reviewer is most likely to assume someone else checked, because it is
already written down.

Pull those rules out as a list before the smell checks and test each against the
diff mechanically — a grep, a `find`, an analyzer or compiler flag where the rule
is that kind of rule. The check is usually one line: which files exist that the
rule forbids, which call sites still use the name it retired. A rule quietly
violated across a whole branch of refactoring outranks a styling nit, and if the
same rule broke twice on one branch, say in one sentence that it needs a machine
check, not just this review.

Report a broken stated rule above the layering findings and separately from
existing debt — the repo asked for it explicitly, so it is not a judgment call
about where code belongs. Where a rule cannot be checked by machine, say so rather
letting the sweep imply it passed.

## The one invariant

Whatever the layers are called, **imports go down only**:

```
screens / pages / boards      render + layout, delegate everything else
      ↓
hooks / containers            orchestration: wire the layers below for one screen
      ↓
services / domain modules     domain logic, side effects, every SDK & native call
      ↓
stores · policies · api · db  state, pure decisions, persistence, network
      ↓
utils · shared types          leaf helpers, constants, shapes
      ↓
shared libs / packages        cross-app code
```

An import pointing up is the finding: it makes the lower module untestable
without booting the upper one, and it creates cycles the bundler resolves in
whatever order it feels like.

**Type-only imports are a softer case.** `import type` erases at build time, so
it creates no cycle and no runtime coupling — don't report it as one. It still
means the lower layer's *contract* is defined by the layer above it, which is
worth a note when a service or a policy module takes its own return type from a
screen. Say which of the two you found.

**Where a shared pure function goes:** the lowest layer that needs it. If a util
and a store both need one decision, it belongs in the util layer and the store
imports down to it — not the reverse. Putting the policy in the store and
reaching up from the util is the single most common way this invariant breaks.

## Triage before you check

On anything larger than a handful of files, narrow first — the checks are for
application source, and running them over everything wastes the pass:

- Keep application source and entry points; drop lockfiles, CI config,
  generated output, and vendored code.
- **Skip test files for the import-direction checks.** Tests legitimately import
  across every layer and mock upward; flagging them produces noise only.
- A wholesale new package or module is usually out of scope for a layering
  audit — check how the app *imports* it, not its internals, unless asked.

## What to look for

**Logic in the UI.** A `useEffect` doing real work, an inline multi-step async
flow, retry or permission handling, a `try/catch` around an SDK call inside a
component. → A hook if it needs React state or lifecycle, a service if it
doesn't. A screen should read like a table of contents.

**SDK or native call outside its owning layer.** Platform SDKs, native modules,
analytics, network clients imported directly by a component or a store. → The
service owns the SDK and exports an app-shaped function, so the SDK's name
appears in exactly one place and can be swapped there. Hooks call the service,
never the SDK.

**Reaching past a barrel.** A deep import into a folder that publishes an
`index.ts`, from outside that folder. → Import from the barrel. If the symbol
isn't exported there, that's the real question: is it public API, or did the
caller reach for an internal because the public one was missing? Apply this to
every folder that *has* a barrel, not just the one the docs mention.

**Untested decision logic.** New branching, a loop, a state transition, a
threshold or retry calculation living inside a component, a hook body, or a
store mutation. → Extract to a plain module with a colocated test.

The heuristic that separates this from ordinary wiring: **if you can name the
decision, extract it; if it is just dispatch, leave it.** A store action that
grew fifty lines of `set(...)` calls forwarding to a named, tested state machine
is fine. The same fifty lines deciding *what* to set is the finding.

**Unnamed shapes.** An inline object-type literal in an annotation, a cast, or a
generic argument (`useState<{ open?: boolean }>(…)`, `as { … }`,
`): { a: string }`). → Name it and export it from whichever module owns the
shape. Unnamed shapes get re-declared slightly differently in the next file, and
the two drift silently. Grep your own diff: `grep -nE "\): \{|as \{ |<\{ "`.

**Hardcoded user-facing strings.** Not only literals adjacent to JSX —
**including constant tables, error maps, and anything whose `.message` ends up
rendered.** A literal two hops from the screen is the one that gets missed. →
The project's i18n mechanism, in every locale it ships.

**A rule expressed twice.** The same condition in two files: one of them is
already wrong, or will be. → The module that owns the domain, imported by both.
This is worth reporting even when both copies are correct today.

**Setup scattered in the entry point.** New side-effect code added to the app
root instead of a `setupX()` its module exports. → One call at the top, the
sequence inside the module.

**Hand-edited generated output.** Changes inside build output, prebuild
directories, or generated clients — especially when they're gitignored. → The
config or template that produces them.

## Report format

Lead with the verdict so a clean diff costs the reader one line.

```
## layer-check: <N> issues (or: clean)

| file:line | smell | belongs in |
|---|---|---|
| screens/Upload/index.tsx:44 | useEffect retries the upload inline | a hook calling the upload service |
| store/cameraStore.ts:81 | picks a preset by branching on quality + duration | a policy module + colocated test |

<one line per issue on why it matters, where that isn't obvious>

**Held up well:** <the patterns the diff got right — one or two lines>
```

That last line earns its place: a diff with findings usually also got several
things right, and the author can't repeat what nobody named. Keep it to the
specific patterns, not praise.

**Calibration.** On a substantial branch, zero to three findings is normal; more
than five means the work drifted and the report should say so in a sentence
rather than reading as a list of nitpicks. Say "clean" when it is clean —
inventing a finding to look thorough trains the next reader to ignore the whole
report.

Report pre-existing violations the diff *sits on* once, at the end, marked as
existing debt. New code that copies a nearby bad pattern is still a finding —
name the pattern it copied so the fix doesn't look arbitrary.

## Scope

Report; refactor only when asked. Judgment beats literalism: a three-line
`useEffect` that focuses an input is not a layering violation, and a service
importing another service is fine as long as the arrow points down. The question
behind every check is "can this be tested and reused without dragging the UI
along" — where the answer is yes, the layer is right whatever the folder says.

For the mechanical half — SDK imports outside their layer, deep imports past a
barrel — an eslint `no-restricted-imports` rule catches it on every lint run
without anyone remembering to ask. Suggest adding one when the same finding
keeps coming back; check whether the repo already has it before claiming it
does. This skill covers the half a linter can't judge.
