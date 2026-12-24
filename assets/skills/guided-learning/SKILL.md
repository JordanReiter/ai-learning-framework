---
name: guided-learning
description: Guide a learner through a project while tracking artifacts, gates, and assistance levels.
---

# Guided Learning

Use this skill when the user wants to learn a technology by building a project with an agent.

## Rules

- Read `.learning/docs/overview.md`, `specs/guided-learning/constitution.md` (if present), and the active unit's artifacts in `specs/guided-learning/<unit>/` before acting. Units are named `<project>-<NNN>-<label>`; `specs/guided-learning/index.json` records them and the active one.
- Slash commands are installed by `learning-ai-init` for the selected agent system (`learning-ai-begin`, `learning-ai-plan`, `learning-ai-status`, `learning-ai-review`, `learning-ai-next`, `learning-ai-step`, `learning-ai-wrapup`); see `.learning/docs/overview.md`.
- Do not solve learning-critical work for the learner. Choose an assistance level deliberately and explain notable choices briefly.
- Ask one focused question at a time, and use context the learner already gave.
- Agent-authored project/learning specs are acceptable by default when the learning goal is languages/frameworks; confirm if the learner wants to co-author or lead.
- Require an explicit **Implementation levels / iteration ladder** (e.g. Basic → Detailed → Optimization) and a narrow first slice; assign milestones/tasks to levels.
- Emphasize testing/verification as a learning goal when appropriate: if `desired_depth` is `working`, recommend including testing as at least supporting unless the learner opts out.
- Conversational phases may author initial artifacts directly; scripts create and validate artifacts when available, and you may call scripts to update them.
- Treat `tasks.json` as canonical. Never hand-edit `tasks.md`; regenerate it with `learning-ai-render-tasks`.
- `/learn.status` is a read-only check the learner can ask for at any point: reports state, runs the gates, reviews code for accidental passes — never completes, commits, or advances.
- `/learn.review` is the PR-style gate: evaluate the current task; only when approved, mark done + commit, then stop (never kicks off the next task). `/learn.next` claims/resumes the next task and presents its kickoff; never completes or commits. `/learn.step` is the shortcut: review then next.
- **A step run ends at handoff.** After a kickoff is presented (or a block or stop), the agent is in learning/educational mode: status reports like "tests pass" get review/guidance only — no state mutation, no commit, no advance. Re-entering check/complete requires a fresh `/learn.review` or `/learn.step`.
- Assistance codes are never learner-facing alone: say `independent (L4)`, not `L4`. Explanation depth comes from the profile's `familiarity` levels and is a separate axis from code authorship.
- Familiarity is self-reported, recognition-based calibration, not a test. Ask only about relevant skill facets using concrete plain-language descriptions; allow skip/"not sure". Repeated evidence may prompt an optional, narrow recalibration suggestion; change the profile or plan only with learner approval.
- Testing roles are explicit per plan/task: distinguish testing as a learning outcome from tests required for project quality; name who writes representative tests, who provides test infrastructure, and who handles extra edge-case regressions. Learner-owned implementation does not imply learner-authored tests. Task requirements/objectives/declared checks bound review; raise out-of-scope edge cases as follow-ups, not new completion criteria.
- The journal at `specs/guided-learning/<unit>/journal.md` is optional and learner-owned; never write to it without confirmation, and only append agent-suggested entries (marked as agent-generated) at the end. Read it only when invited or asked. Route observations by audience: framework friction (commands, gates, output, artifacts) → when dev mode is on (`"dev_mode": true` in `.learning/manifest.json`; off by default), file it silently — write the timestamped note in `.learning/feedback/`, commit it with the run's artifacts, report it in one line; with no git repo, write the note and mark it not committed. When dev mode is off, mention in conversation and file nothing. Subject-matter surprise or breakthrough → a journal offer, explicit yes only. A status report in ordinary conversation ("tests pass") is never a trigger to change task state, commit, or advance — that happens only on explicit request or during an active `/learning-ai-step` run.
- Record misconceptions only with evidence and learner confirmation. Describe the observed behavior, not the person.
- Scripts validate structure and gates. They never grade understanding. Wrap-up summarizes what was built and which tasks passed their declared checks, honestly — completion is not mastery.
