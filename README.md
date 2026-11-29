# skills-that-matter

Project-agnostic agent skills for the way I build apps: small typed pieces,
logic out of the UI, and a check that runs on the diff before it becomes a PR.

Nothing here names a specific repo. Each skill starts by reading the project's
own `CLAUDE.md` / `AGENTS.md` and architecture docs, and defers to them where
they disagree — so the same skill works in a React Native app with
`screens/hooks/services/store`, an Nx monorepo with `apps/libs/features`, or
anything else with layers.

## Skills

| Skill | What it does |
|---|---|
| [`bricks`](skills/bricks/SKILL.md) | The lego method: a screen is a **board** composing **bricks**; logic gets extracted by kind (hook / util / service / type); a redesign adds a variant behind a flag instead of rewriting a working region. Also covers where a piece lives and when it earns promotion to a shared lib or package. |
| [`layer-check`](skills/layer-check/SKILL.md) | Audits a diff against the project's layering rules — logic in the UI, imports pointing up the graph, deep imports past a barrel, untested decision logic, unnamed inline object types, hardcoded user-facing strings, hand-edited generated output. Reports; refactors only when asked. |
| [`flutter-feature-flows`](skills/flutter-feature-flows/SKILL.md) | Decoupled Flutter navigation with typed flow results and host-provided routing; explicit screen roles, safe async state ownership, feature package boundaries and injectable harnesses. Includes a concrete coordinator example. |

`bricks` and `layer-check` pair: `bricks` is what to do while writing, `layer-check` is what to run
before committing.

`flutter-feature-flows` complements them for Flutter multi-screen workflows,
state ownership and independently runnable production flows.

## Install

Symlink into the personal skills directory so every project picks them up:

```bash
git clone git@github.com:iauti/skills-that-matter.git ~/Projects/iauti/skills-that-matter
cd ~/Projects/iauti/skills-that-matter
for s in bricks layer-check flutter-feature-flows; do ln -sfn "$PWD/skills/$s" ~/.claude/skills/$s; done
```

Other agents read a different directory. OpenCode uses `~/.config/opencode/skills`
and does not scan `~/.claude/skills`, so a skill installed for one is invisible to
the other. Link it the same way, or point the entries at the `~/.claude` ones:

```bash
mkdir -p ~/.config/opencode/skills
for s in bricks layer-check flutter-feature-flows; do ln -sfn "$HOME/.claude/skills/$s" ~/.config/opencode/skills/$s; done
```

A symlinked skill is a pointer, not a copy: clone the repo once to a stable path
and link from there, and `git pull` updates every agent at once. Never link into a
throwaway or worktree directory — the link survives, the target does not, and the
skill then silently stops loading.

Or copy a single skill into one repo's `.claude/skills/` to scope it there.

To confirm an install actually loaded, ask the agent to name the skills it can see.
A missing skill usually reads as the agent being unhelpful about that subject, not
as a broken install.

## Adding a skill

One folder per skill, containing a `SKILL.md` with `name` and `description`
frontmatter. The description is the trigger — it decides whether Claude reaches
for the skill at all, so it lists the situations and the phrasings, not just
what the skill contains.

Keep the body short enough to read in one pass, explain *why* a rule exists
rather than shouting the rule, and cite patterns rather than counts or specific
file paths — those rot, and a wrong citation costs the whole skill its
credibility.
