---
name: pi-project-scaffold
description: "Scaffold a fresh `.pi-project/` template (v0.2) in the current directory by interviewing the user about vision, scope, constraints, and milestones — then writing charter, plan, decisions, watch, polish, gotchas-link, VERSION, AGENTS.md, and the first session-log file. Triggers on phrases that contain the literal `pi-project` token: 'scaffold pi-project', 'init pi-project', 'set up .pi-project', 'create .pi-project', 'scaffold .pi-project', 'retroactively scaffold pi-project', 'backfill pi-project'. Use for new projects with no existing `.pi-project/` folder, or to backfill `.pi-project/` for projects whose initial milestone has already shipped (retroactive mode). Never overwrites existing `.pi-project/`."
---

# Pi-Project Scaffold

Interview the user about a new project, then write the complete `.pi-project/` v0.2 template in one batch. The user supplies thought; you handle file mechanics.

Templates live in `templates/` next to this file. Each `.tmpl` file uses HTML comments `<!-- PLACEHOLDER: description -->` to mark substitution points. Pure-literal files (VERSION, gotchas-link.md, watch.md, polish.md) are copied verbatim.

## When to use

- User says one of the trigger phrases in the description above.
- Current directory has **no** `.pi-project/` folder.

## When NOT to use

- Project already has `.pi-project/` — refuse and explain. Never overwrite.
- One-shot scripts (<1 session of work) — recommend skipping the template entirely.
- User just wants to discuss the methodology, not scaffold. Point to `Dev/Projects/pi-project/template.md` in their Obsidian vault.

## Retroactive mode

When the user asks to scaffold `.pi-project/` for a project whose initial milestone has already shipped (git history shows real work, no `.pi-project/` exists yet), apply these deviations to the standard flow:

1. **Skip the forward-looking interview.** Vision, scope, constraints, and shipped milestones are derivable from code, README, and `git log`. Ask the user only for what is genuinely future-facing: which milestone to pursue next, what is *out* of scope going forward, any constraints not visible in code.

2. **`plan.md`:** the shipped milestone goes under `## Done`, not `## Currently working on`. "Currently working on" gets the *next* milestone the user wants to pursue. See `templates/plan.md.tmpl` for the retroactive hint.

3. **`session-log/`:** the milestone line and Summary section both deviate from the literal template — see `templates/session-log.md.tmpl` for the retroactive variants. Structure Summary as TWO bullet groups: one for the shipped milestone's work (anchor to commits where useful), one for the scaffold session itself.

4. **`decisions.md`:** retroactively inferred decisions are honestly labeled, not faked. If "alternatives considered" was never an explicit comparison at the time of writing the code, write `**Inferred from code; alternatives not actively compared at decision time.**` instead of fabricating rejected options. Honest gaps beat fabricated rigor.

5. **Skip Step 7's "M0 must ship user-visible value" grill rule.** M0 has already shipped — its nature is settled in git history, not negotiable. Do not challenge the user about whether M0 counts as "real work."

**Fidelity caveat to surface to the user:** retroactive scaffolds work best *within the same session as the shipped work*, when alternatives and trade-offs are still in conversation memory. Weeks-old work means decisions are reconstructed, not recorded — surface this and let the user choose between "high-fidelity decisions they remember" and "best-effort reconstruction with caveats."

**Never overwrite:** the "When NOT to use" rule still binds. If `.pi-project/` already exists, refuse and explain. Retroactive mode is for projects that never had `.pi-project/`, not for re-scaffolding.
## Pre-flight: environmental scan

Before asking anything, run a single batched scan of the cwd:

1. List top-level files. Look especially for:
   - **JS/TS:** `package.json`, `tsconfig.json`, `deno.json`, `bun.lock`
   - **Rust:** `Cargo.toml`
   - **Python:** `pyproject.toml`, `requirements.txt`, `setup.py`
   - **Go:** `go.mod`
   - **Dart/Flutter:** `pubspec.yaml`
   - **Godot:** `project.godot`
   - **Ruby:** `Gemfile`
   - **PHP:** `composer.json`
   - **Swift:** `Package.swift`, `*.xcodeproj`
   - **.NET:** `*.csproj`, `*.sln`, `*.fsproj`
   - **JVM:** `pom.xml`, `build.gradle`, `build.gradle.kts`
   - **Elixir:** `mix.exs`
   - **Zig:** `build.zig`
   - **Nix:** `flake.nix`
2. Check for `.git/` (if absent, note that — user may want git init at end).
3. Check for existing `AGENTS.md` at root **and** `.pi-project/`. If either exists, **stop** and report to the user.
4. Run `date +%Y-%m-%d` and remember the result — used for the session-log filename and the date field in `decisions.md`.

Use the scan to **prefill** answers in the interview. Examples:
- `package.json` with `"type": "module"` → "Looks like a Node ESM project. Confirm?"
- `project.godot` → "Godot project — what version, and what's the target platform?"
- `pyproject.toml` with `[tool.poetry]` → "Python with Poetry. Confirm target Python version?"
- `Package.swift` → "Swift Package Manager. Library or executable target?"

Surface what you found in your first message so the user can correct misreads.

## Interview protocol

Run these steps **in order**. One question at a time (or one tight cluster of related questions per turn). Don't batch — the user needs space to think.

### Step 1 — One-liner

Ask: *"In one sentence, what is this project?"*

**Grill:** If the answer is under 8 words or vague ("a tool", "an app", "a thing for X") — push back. Demand specificity: *what kind of tool? for whom? doing what?*

### Step 2 — Tech stack + primary platform

Confirm prefilled tech stack from env scan. Ask:
- *Primary platform?* (Linux / macOS / Windows / Android / iOS / Web / cross-platform)
- If multiple platforms named: *which is primary — which one ships first?*

**Grill:** "Cross-platform" alone is not an answer. Force a primary target.

### Step 3 — Vision paragraph

Build the vision from the one-liner via 2–3 follow-ups:
- *Why does this need to exist?* (the **why**, not the **what**)
- *Who's the user, and what changes for them when this works?*
- *What's the single most important thing it must get right?*

**Grill:** If user answers with features, redirect: *"That's the what; I'm asking why."* The vision is invariant; features change.

### Step 4 — Scope (in)

Ask: *"For the first milestone (M0), name the features that must ship. Cap: 3."*

**Grill:** If user lists more than 3, force prioritization: *"Pick the 3 most important. The rest go in M1+."* If user lists abstract goals ("be performant"), demand concrete features.

### Step 5 — Scope (out)

Ask: *"What's tempting to build but you're explicitly NOT building? Name at least 2."*

**Grill:** If user says "nothing comes to mind", probe: *"Multiplayer? Auth? Cloud sync? Plugin system? Mobile? Localization? Themes? Configurability?"* — they always have one.

### Step 6 — Constraints

Ask: *"What are the non-negotiables beyond tech stack?"* Surface examples if needed:
- Performance budgets (FPS, memory, bundle size, latency)
- Offline-first / online-only
- Data sovereignty (local-only, no telemetry)
- Accessibility level
- Forbidden dependencies (no npm packages above X size, no GPL, etc.)

**Grill:** "I want it fast" is vague — push for a number or a comparable benchmark.

### Step 7 — Milestone breakdown

Ask: *"Sketch the milestones M0..MN. One line each. Target 4–8."*

**Grill:**
- **M0 must ship user-visible value.** If user says M0 is "set up project" or "scaffolding", reject — scaffolding is *this* session. M0 is the first thing the user can actually use.
- Each milestone should be one-line specific. "Polish" is not a milestone. "Animate piece-drop with 200ms ease-out" is.
- If only 1–2 milestones named, probe for more. If 10+ named, probe for what's really M1 vs. parking lot.

### Step 8 — M0 sub-tasks

Ask: *"Break M0 into 3–7 concrete sub-tasks."*

**Grill:** Each task should be one anchored edit, one file creation, one test run, or one verification. Reject "implement game logic" — too big. Demand: which file, which function, which test.

### Step 9 — Initial decisions

Ask: *"During this interview, you made choices: framework, language, platform target, maybe specific libraries. Walk me through them — I want to record the rationale and what you considered."*

For each choice mentioned, capture:
- The decision
- The alternative(s) considered
- Why this won

These become the first entries in `decisions.md` (M0-a, M0-b, …).

## Pre-write checkpoint (soft warnings)

Before writing files, audit the interview against these markers. Each is a **signal of likely under-specification, not a hard block**. The verbosity of the warning is the point: it makes the user pause both at the section *and* at the rule itself.

For each marker that fires:

1. **Quote** the relevant interview answer back to the user.
2. **Explain** what's typically under-specified at this point and why it matters six months from now.
3. **Offer** 1–2 concrete probing questions to flesh it out.
4. **Ask:** *"Reconsider this section, or proceed anyway?"*

If the user proceeds, note their decision to proceed in the session-log's `Open questions for next session` section so the rough edge isn't forgotten.

### Markers

| Section | Warning fires when | Typical underlying gap |
|---|---|---|
| Vision | <2 sentences, OR features-not-purpose | User conflated *what* with *why* |
| Scope (in) | >3 features, OR abstract goals | Hidden M1+ work smuggled into M0 |
| Scope (out) | empty | Implicit unlimited scope |
| Constraints | only tech stack named | Missing non-functional requirements |
| Milestones | M0 is "setup", OR <3 milestones, OR >10 milestones | Wrong granularity for the project |
| M0 sub-tasks | <3 tasks, OR vague ("implement X") | Tasks too big to track |
| Initial decisions | none recorded | Choices made implicitly; provenance lost |

**Note on rigidity:** if you find yourself hitting the same warning across multiple projects and overriding it every time, that's a signal the rule itself is wrong, not the project. Capture that observation in the session log so the skill can evolve.

## File generation

Once warnings have been resolved or explicitly overridden, write all artifacts in **one batch**. State what you're about to write, then write it.

### Files to create (relative to cwd)

| Target path | Source template | Substitution |
|---|---|---|
| `.pi-project/VERSION` | `templates/VERSION` | none (literal copy) |
| `.pi-project/gotchas-link.md` | `templates/gotchas-link.md` | none |
| `.pi-project/watch.md` | `templates/watch.md` | none |
| `.pi-project/polish.md` | `templates/polish.md` | none |
| `.pi-project/charter.md` | `templates/charter.md.tmpl` | steps 1, 3, 4, 5, 6, 7 |
| `.pi-project/plan.md` | `templates/plan.md.tmpl` | steps 7 (M0+M1) and 8 |
| `.pi-project/decisions.md` | `templates/decisions.md.tmpl` | step 9 (one block per decision) |
| `AGENTS.md` (at repo root) | `templates/project-AGENTS.md.tmpl` | project name + identity paragraph |
| `.pi-project/session-log/<TODAY>-001.md` | `templates/session-log.md.tmpl` | today's date + N decisions count + arch notes |

### How substitution works

The `.tmpl` files contain HTML comments like `<!-- VISION: ... -->`. For each one:

1. Replace the **entire HTML comment** with the substituted content.
2. Some comments are on the same line as a markdown bullet (`- **Tech stack:** <!-- ... -->`) — replace the comment, keep the bullet.
3. If a section needs multiple entries (milestones, decisions, sub-tasks), expand the template's example rows to N rows.
4. Leave nothing un-substituted. Don't ship a file with a placeholder comment still in it.

For the session-log: use the **shell-anchored date** from pre-flight step 4 for both the filename (`YYYY-MM-DD-001.md`) and the `# Session YYYY-MM-DD — 001` header.

## Closing actions

After all files written:

1. **Print a tree** of what was created (use `find .pi-project -type f` plus `ls AGENTS.md`).
2. **Remind the boot ritual:** *"Next session, read in order: `charter.md` → `plan.md` → latest session-log → last 5 entries of `decisions.md` → `watch.md` triggers."*
3. **Suggest the first commit message:** `chore: scaffold .pi-project (v0.2)`. Don't run the commit — let the user decide.
4. **Offer `git init`** if no `.git/` was found in pre-flight. Don't run it without explicit confirmation.

## Anti-patterns

- **Don't write files mid-interview.** The checkpoint exists for a reason — partial answers produce partial charters that rot.
- **Don't accept "I don't know" without probing.** If the user genuinely doesn't know the answer to a charter question, that's a *real* finding — record it as a known-unknown decision entry, with a re-check trigger in `watch.md`. Don't bury it with a placeholder.
- **Don't suggest extending the template** during scaffolding (risks.md, glossary.md, etc.). Wait until the user feels the pain — that's the v0.2 template policy.
- **Don't auto-migrate** if the user mentions an older `.pi-project/` elsewhere. Migration is explicit, not automatic.
- **Don't run shell commands beyond pre-flight checks and file writes.** No `git init`, no `npm init`, no `cargo init` unless explicitly asked.
- **Don't leave HTML comments un-substituted** in shipped files. The templates use them as substitution markers, not as documentation.
