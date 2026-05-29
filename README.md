# pi-project-scaffold

A [Pi](https://github.com/anthropics/pi) skill that scaffolds a `.pi/project/` template (v0.4.1) in the current directory by classifying project risk (A temporary/learning, B architecture risk, C too much scope, D not sure), then interviewing the user about vision, scope, constraints, and milestones — and writing the risk-appropriate subset of charter, plan, decisions, watch, polish, gotchas-link, VERSION, AGENTS.md, and the first session-log file. Skinny (C/D) scaffolds skip `decisions.md`/`watch.md`/`polish.md`/`gotchas-link.md` and can be upgraded to full (B) coverage in-place if architecture risk emerges.

## What this is

The `.pi/project/` template is a lightweight, opinionated structure for tracking long-running coding projects across many Pi sessions. It captures:

- **`charter.md`** — vision, scope (in/out), constraints, success criteria
- **`plan.md`** — milestones (M0..MN) and currently-working tasks
- **`decisions.md`** — ADR-lite log of design choices and rationale
- **`watch.md`** — invariants and re-check triggers
- **`polish.md`** — deferred quality work
- **`gotchas-link.md`** — pointer to cross-project gotchas
- **`session-log/`** — per-session activity log
- **`VERSION`** — template version
- **`AGENTS.md`** (at repo root) — orientation for future Pi sessions

Version v0.4.1 adds the Cartographer-derived process gates: decision recording before implementation, plan-currency close-out, risk-triggered oracle framing, reviewer fix root-cause/workaround labels, freshness/write-target audit, and optional retrospective oracle.

## How to use

1. Install this skill into your Pi agent skills directory:
   ```bash
   git clone https://github.com/DarkoKuzmanovic/pi-project-scaffold ~/.pi/agent/skills/pi-project-scaffold
   ```
2. In a fresh project directory (no existing `.pi/project/`), ask Pi:
   > scaffold pi-project

Pi will trigger this skill, interview you, and write the artifacts.

## Trigger phrases

The skill triggers on phrases containing the literal `pi-project` token:

- `scaffold pi-project`
- `init pi-project`
- `set up .pi/project`
- `create .pi/project`
- `scaffold .pi/project`
- `set up .pi-project` _(legacy back-compat)_
- `create .pi-project` _(legacy back-compat)_
- `scaffold .pi-project` _(legacy back-compat)_
- `retroactively scaffold pi-project` *(for projects whose M0 has already shipped)*
- `backfill pi-project`

## Retroactive mode

If a project's initial milestone has already shipped (git history shows real work, no `.pi/project/` exists yet), the skill switches to retroactive mode: skips forward-looking interview questions, derives vision/scope from code, puts the shipped milestone under `## Done`, and honestly labels inferred decisions instead of fabricating rejected alternatives.

## Anti-patterns

The skill refuses to:

- Overwrite an existing `.pi/project/`
- Scaffold for one-shot scripts (<1 session of work)
- Auto-migrate from older template versions

## Layout

```
SKILL.md                              # the skill instructions Pi follows
templates/
  VERSION                             # template version (literal copy)
  gotchas-link.md                     # literal copy
  watch.md                            # literal copy
  polish.md                           # literal copy
  charter.md.tmpl                     # interview substitution
  plan.md.tmpl                        # interview substitution
  decisions.md.tmpl                   # interview substitution
  session-log.md.tmpl                 # interview substitution
  project-AGENTS.md.tmpl              # interview substitution
```

## License

[MIT](./LICENSE)
