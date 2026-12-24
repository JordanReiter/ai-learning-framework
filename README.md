# AI Learning Framework

Experimental tooling for a publishable, SDD-like learning environment: an agent guides a learner through a project while deterministic scripts track artifacts, gates, and assistance levels.

This repository lives outside the vault. Source material:

- `~/Documents/Everything/Development Ideas/AI Learning Framework/Learning Framework Overview.md` — read-only idea document.
- `~/Documents/Everything/Development Ideas/AI Learning Framework/Learning Environment Build Specification.md` — planning note.

## Current phase

Exploratory spike. Build a crude working loop directly, then move to a Spec Kit development flow once the v0 artifact contracts are frozen.

## Principles

- Deterministic scripts own state, ordering, and gates.
- Agents own pedagogy, hints, and explanations.
- Scripts never grade understanding; they validate presence, shape, links, and declared status.
- One source of truth per fact. JSON for machine state, Markdown for human narrative.
- Agent-authored specs are fine by default when learning goals are languages/frameworks; require explicit **implementation levels** and a narrow first slice.

## Naming

Executables use the `learning-ai-` prefix and live in `bin/`, so that directory can be added to `PATH` and the tools run as ordinary commands.

```bash
bin/learning-ai-init <target-project> --project NAME --label LABEL [--agent NAME]
bin/learning-ai-init <target-project> --refresh-only [--agent NAME]
```

At the end of a run (unless `--no-link`), init offers to symlink its `learning-ai-*` executables into `~/.local/bin` so bare command names work for agents and scripts — of any agent ecosystem; the step only touches the shell and knows nothing about which agent runs it. It detects its own real path via `Path(__file__).resolve()` and links its siblings. It then probes a fresh, non-interactive call of the user's login shell (`$SHELL`) to check whether the commands resolve there. If not, it appends a shell-appropriate PATH entry marked with a comment for idempotence: `~/.zshenv` for zsh (sourced by every invocation, including agent `zsh -c` calls), `~/.config/fish/conf.d/learning-ai-path.fish` for fish, `~/.bashrc` for bash and `~/.profile` for POSIX shells (with a caveat: those shells do not source these files for non-interactive calls, so agent `bash -c` may still miss them). Unknown shells and Windows are skipped with a manual-setup note. Use `--link` to run without asking (non-interactive safe) or `--no-link` to skip. Symlinks pointing somewhere else are left untouched with a warning; existing correct links are idempotent.

Learning work is organized into **units**: `specs/guided-learning/<project>-<NNN>-<label>/`, for example `catalog-001-node-setup`. `--project` is the learning project name and `--label` describes the unit; the three-digit number is allocated by scanning existing unit directories. Re-running with the same project/label refreshes that unit instead of creating a new one. Past units are kept; creating a new unit archives the previously active one (see `specs/guided-learning/index.json`). The `--run-id` concept from earlier versions is retired.

`--dev-mode on|off` sets `dev_mode` in `.learning/manifest.json` (default off). When on, framework friction observed during learning runs may be routed into timestamped notes under `.learning/feedback/` and committed — use it while developing the framework itself. When off, framework observations stay in conversation; only subject-matter journal suggestions are offered.

The script prompts for the target AI system when run in a terminal; GitHub Copilot is the default. Use `--agent` for non-interactive runs. Valid values: `github-copilot`, `opencode`, `claude`, `cursor`, `none`.

Rerunning the command refreshes files the installer manages. Files it did not generate are never overwritten. Unit artifacts (including `baseline.md`, `learner-profile.json`, `tasks.json`, `tasks.md`, specs, plan, journal, misconceptions, and evidence) are initialized only if missing and are never refreshed by `learning-ai-init`. Use `--refresh-only` to refresh managed files without seeding unit artifacts. `learning-ai-init` installs `learner-profile.schema.json` and other schemas under `.learning/schemas/`.

Installed learning commands (agent-adapted as `learning-ai-begin`, `learning-ai-plan`, `learning-ai-status`, `learning-ai-review`, `learning-ai-next`, `learning-ai-step`, `learning-ai-wrapup`); source files in `.learning/commands/learn.*.md`. `review` is the PR-style approval gate (the only place, besides the `step` shortcut, that marks a task done and commits); `next` claims/resumes and kicks off; `step` is the review-then-next shortcut; **a step run ends at handoff** — after the kickoff, the agent is in learning/educational mode and status reports no longer trigger state changes. Implemented scripts: `learning-ai-validate` (profile + tasks), `learning-ai-render-tasks`, `learning-ai-check-sync`, `learning-ai-status` (deterministic status report: focus task, unit progress, git state, gates, optional `--run-check` with side-effect accounting; the agent adds only the code review and verdict), `learning-ai-set-verification` (set one task's verification — type, command, coverage threshold — with schema validation and tasks.md regeneration on write; one change per invocation).

## Layout

```text
ai-learning-framework/
  README.md
  AGENTS.md
  bin/
    learning-ai-init
    learning-ai-validate
  assets/                 # files copied into a target project
    commands/
    docs/
    schemas/
    scripts/
    skills/guided-learning/
    templates/
  docs/                   # design notes also copied into a target project
    tasks-artifact-design.md
    learner-reflection-artifacts.md
```

## Installed target layout

The init script creates `.learning/` plus agent-discoverable files for the selected system, without deleting anything:

| Agent | Files installed |
| --- | --- |
| `github-copilot` (default) | `.github/skills/guided-learning/SKILL.md`, `.github/prompts/learning-ai-*.prompt.md` |
| `opencode` | `.opencode/skills/guided-learning/SKILL.md`, `.opencode/commands/learning-ai-*.md` |
| `claude` | `.claude/skills/guided-learning/SKILL.md`, `.claude/commands/learning-ai-*.md` |
| `cursor` | `.cursor/skills/guided-learning/SKILL.md`, `.cursor/commands/learning-ai-*.md` |
| `none` | No agent adapters; only canonical `.learning/` files |

```text
.learning/                  # framework-managed internal files
  manifest.json
  commands/
  skills/guided-learning/
  docs/
  schemas/
  scripts/
  templates/

specs/guided-learning/
  constitution.md           # project rules (from /learning-ai-begin preferences)
  index.json                # unit index: id, project, label, status (active/archived), created
  <project>-<NNN>-<label>/  # one learning unit; user-facing artifacts, git-trackable
    project-spec.md
    learning-spec.md
    baseline.md
    learner-profile.json
    learning-plan.json
    tasks.json
    tasks.md                # generated; do not hand-edit
    misconceptions.json
    journal.md              # learner-owned
    evidence/                # optional evidence records referenced by tasks/misconceptions
```

## Next step

Implement `learning-ai-render-tasks` and `learning-ai-check-sync`. See `docs/tasks-artifact-design.md`.
