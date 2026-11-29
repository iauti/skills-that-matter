---
name: bricks
description: The lego-brick method for building UI features — a screen is a board that composes small, typed, independently testable bricks, logic is extracted by kind (hook / util / service / types), and a redesign adds a new variant behind a flag rather than rewriting a region in place. Use this whenever building or redesigning a screen, page, or multi-section component; when a component body is growing derivations, branching, inline object types, or an IIFE in JSX; when deciding where a helper, hook, type, or shared component should live, or whether something should be promoted to a shared lib or package; and whenever someone asks "where should this live", "how do I make this reusable", "should this be shared", or mentions bricks, boards, or a lego approach. Also use before duplicating a helper that may already exist elsewhere in the repo. Applies to React/TypeScript and to Flutter/Dart (`widgets`, `cubits`, shared UI packages) alike.
---

# bricks

Build screens the way you build with lego: small pieces with flat faces that
snap together, not custom parts glued into one shape.

A **board** is the screen — a route, page, or top-level component. A **brick** is
one region of it. The board owns data and handlers; each brick takes props and
renders its region. A board should read like a table of contents, never a
900-line wall.

Why this and not "just componentize": the payoff is *swappability*. When a board
is bricks behind props, a redesign is a new brick and a flag flip, and a
regression is a one-line revert of one region. When it is inline JSX, every
change is surgery on a working screen.

## Calibrate to the repo first

This method is the same everywhere; the names are not. Before applying it, read
the project's `CLAUDE.md` / `AGENTS.md` and any architecture doc they link
(`docs/*.md`), and skim the folder structure and tsconfig path aliases.

The repo's own vocabulary wins over the words in this skill — "board/brick",
"screen/section", "container/presentational", "policy module", "surface" are all
the same idea. Use the project's word, its folders, and its existing examples.
Where the repo documents a rule that conflicts with this skill, follow the repo.

## What makes a brick

- **Flat faces.** A typed props object at the boundary, one clear
  responsibility. No `any`, no inline object-type literal — name the type and
  export it from wherever the shape is owned (`*.types.ts` next to the brick, or
  the lib/package that owns the domain shape). This includes annotations and
  generic args: `useState<{ open?: boolean }>(…)` is an unnamed shape that the
  next file will re-declare slightly differently.
- **Props in, JSX out.** Bricks don't fetch. Data loading stays in the board.
  The one exception is a self-contained widget owning trivial local state — a
  dialog's open flag, a copy-to-clipboard result.
- **No upward imports.** A brick imports types, other bricks and leaf helpers —
  never a screen above it. A shared lib component can't import an app-level
  config or flag file; expose a prop and let the app pass it down.
- **Independently testable.** If it branches, loops, parses, or does arithmetic
  that matters, that part isn't a brick — it's a util, and it gets one runnable
  check next to it.

## Extract by kind

A component body is JSX plus trivial wiring. When something else appears in it,
move it out — and *which* place depends on what kind of thing it is:

| What it is | Where it goes |
|---|---|
| Derived or stateful data, effects, query/subscription glue | a **hook** |
| A pure transform or decision — no React, unit-testable | a **util / policy module** with a colocated test |
| A rule two or more surfaces need | a **service / SDK / domain package** |
| A shape | a named type in `*.types.ts`, the owning lib, or the shared models package |
| A side effect at startup | one `setupX()` its module exports, called once by the entry point |

Smell test — these all mean "extract me": an IIFE in JSX, a `.map` with a
multi-line body computing values, a `useEffect` doing real work, an SDK or
native call inside a component, an `as { … }` cast in markup, a chained optional
walk into a domain object (`a?.b?.[0]?.c`).

That last one is worth naming explicitly: **a chained index walk is a rule, not
an expression.** `event?.schedule?.[0]?.starts_at` reads as "some date";
`scheduledStartDate(event.schedule)` says which date, and which one it is *not*.
Put the accessor with the schema that owns the shape, not with the first caller,
so every consumer reaches it without depending on each other. Have it return
`null` for missing data rather than a default — a helper that quietly answers
`new Date()` hides the absence and ships as a bug much later.

## Where the brick goes

Climb only as high as it needs. Too high, and it's a shared dependency nobody
can change; too low, and the second consumer copies it.

1. **Colocated with the board** — one screen uses it.
2. **The surface / feature folder** — a few screens in one area use it.
3. **A shared UI lib** — it is app-agnostic and genuinely reusable (dialogs,
   inputs, primitives).
4. **A domain package / service** — it is a rule, not a view, and more than one
   surface needs the same answer.

**Rule of two: promote on the second real consumer, not the first imagined
one.** Moving a brick up later is a rename; moving it back down is an argument.

When you do promote a shape, **re-export it from the old location** so existing
importers keep working, and extract as you touch — never a big-bang migration of
a barrel everything depends on.

Two import rules that decide whether promotion actually helps:

- **Import the narrow path, not the heavy barrel.** Pulling a type out of an
  index that also constructs a client, or imports React, drags all of that into
  a consumer that wanted a shape. Prefer a subpath or a dedicated contract
  module.
- **A path alias covers types; a runtime import also needs a declared
  dependency.** Type-only imports erase, so a tsconfig path is enough for them.
  A bundler resolving a real runtime import looks in `node_modules` from the
  importer's location — so the package has to be a declared workspace dependency
  of whoever imports it, or it builds locally and breaks on deploy.

## Redesigning a region

Never rewrite a working region in place. The sequence that keeps a redesign
revertible:

1. **Extract first, change nothing.** Move the region's JSX verbatim into a
   brick taking a typed props object. Commit that as a no-behaviour-change step.
2. **Add a flag** in a colocated variants/flags module, defaulting to the
   existing look.
3. **Build the new brick in its own file, named for the layout or role it
   implements** — `ShareRowIcons` / `ShareRowNative`, `HeroSplit` — never a `V2`
   suffix. A name that says what it *is* survives the next redesign; `V2` tells
   you only that someone was here before. Reuse the same props type so the two
   are drop-in interchangeable.
4. **Gate it on the flag**, then flip the default.
5. **Keep the old brick** in the tree as the backup.

For a small leaf tweak, a `variant` prop beats duplicating a large file to
change three lines. Separate files are for structurally different layouts.

## Before you write a brick

Look for it first — in a monorepo the helper usually exists one folder over, and
a duplicate is worse than a missing one: both get maintained, only one gets
fixed. Grep for the concept, not just the name you'd have chosen.

Then keep it boring. A brick with a config object, a factory, and one caller is
not a brick — it's a feature wearing a brick costume. Add the seam when the
second consumer arrives and tells you where it belongs.
