# Learning module

This project has been initialized with the AI learning framework.

- Agent-specific commands and skill: installed for the system chosen during `learning-ai-init`; see `.learning/manifest.json` for the selected `agent`
- Canonical command docs: `.learning/commands/` (e.g. `learn.begin.md`, `learn.plan.md`, `learn.status.md`, `learn.review.md`, `learn.next.md`, `learn.step.md`, `learn.wrapup.md`)
- Canonical skill source: `.learning/skills/guided-learning/SKILL.md`
- Artifact documentation: `.learning/docs/`
- Schemas: `.learning/schemas/` (includes `learner-profile.schema.json`, `tasks.schema.json`, `misconceptions.schema.json`)
- Learning units: `specs/guided-learning/<project>-<NNN>-<label>/` (for example `catalog-001-node-setup`). Each unit is one self-contained learning experience; past units are kept, and `specs/guided-learning/index.json` records each unit and which one is active.
- Project constitution: `specs/guided-learning/constitution.md` (created on init if missing; updated during `/learning-ai-begin` with your preferences). Treat it as project rules to follow.

Unit artifacts under `specs/guided-learning/<unit>/` (for example `project-spec.md`, `learning-spec.md`, `baseline.md`, `learner-profile.json`, `learning-plan.json`, `tasks.json`, `misconceptions.json`, `journal.md`) and the project constitution are initialized only if missing and are not refreshed by `learning-ai-init`. Managed files (commands, skills, schemas, docs, templates, scripts, and agent adapters) are refreshed automatically. `tasks.json` is the canonical task state; `tasks.md` is generated from it and must not be hand-edited.

Scripts may create and validate artifacts. Common commands: `learning-ai-validate`, `learning-ai-render-tasks`, `learning-ai-check-sync`. Scripts may live in `ai-learning-framework/bin` during development or on your PATH later; if needed, run them with an explicit path (e.g. `python3 /path/to/ai-learning-framework/bin/learning-ai-validate <target> [--unit <unit>]`). The agent may edit artifact files directly or call scripts to update them when available.

At checkpoints, run `learning-ai-validate` and `learning-ai-check-sync`; stop on validation errors or drift. The journal is optional and learner-owned: agents never write to it without confirmation, and it is not consulted for normative information. Misconception records require evidence and learner confirmation; scripts never infer understanding.
