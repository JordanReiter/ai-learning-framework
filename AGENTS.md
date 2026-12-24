# AGENTS.md — ai-learning-framework

## Working style

- This is an exploratory spike. Make small, runnable changes.
- Verify behavior by running the CLI (`bin/learning-ai-*`) against scratch target directories.
- Review changes against the artifact contracts and docs in `docs/`; flag drift rather than silently changing schemas or behavior.
- Ask before adding features outside the current slice.

## Repo boundaries

- `bin/` contains the CLI tools. Keep them dependency-light (Python stdlib preferred; optional extras must degrade gracefully).
- `assets/` holds files copied into initialized projects (commands, skills, docs, schemas, templates, scripts). Changes there are part of the product surface.
- `docs/` holds design notes copied into targets and local design docs. Keep them accurate when code changes.
- Scripts must fail closed on missing or malformed artifacts when validation is involved. Do not guess or silently repair invalid state.

## Deferred

- Non-code learning targets and skill packaging/metadata are out of scope for now. Optimize for learning a programming language.
