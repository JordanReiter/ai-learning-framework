# /learn.review

PR-style review for the current `in_progress` task: evaluate the work, and only "merge" (mark done + commit) when it is approved. Never start the next task.

## Behavior

1. **Preflight.** Run `learning-ai-status . --run-check` (skip `--run-check` only if the declared command looks destructive or scaffolds from nothing; ask first). Use the script's numbers/verdict inputs; do not re-derive them.
2. **Review (the approval gate).** Read the task's relevant code/diff. Confirm the declared verification passed (or run it if not already run); if `verification.coverage_min` is set, measure and require the threshold. Run every **agent-owned `additional_checks`** command; require learner confirmation for **learner-owned `additional_checks`** (never assume). Passing tests are necessary but not sufficient: the code must do what the task says and not pass accidentally (for example `squared(n) -> 2**n` passing `squared(2) == 4`). Also judge deliverable coverage: does the check actually exercise what this task added? If the suite would pass identically without the task's new tests, say so.
3. **Decision.**
   - **Approved (no blocking findings, gates pass):** set task `status` to `done` in `tasks.json` (evidence refs optional), regenerate `tasks.md` with `learning-ai-render-tasks`, run `learning-ai-validate` and `learning-ai-check-sync`, then commit the task's source changes plus run artifacts with `T<nn>: <task title>`. Stop. Do not kick off the next task.
   - **Changes requested (any failed check, review reservation, failed gate, or missing deliverable):** report findings plainly, leave task state unchanged, do not commit, do not advance. Stop in learning/educational mode.
4. **Boundaries.** No next-task kickoff. No state mutation on unapproved work. If there is no `in_progress` task, report status and stop.

## Journal and feedback routing

Two destinations, by audience:

- **Subject-matter friction, surprise, or breakthrough** (concepts, tools, the stack, "why is it done this way"; also: the learner asked a question that resolved a misunderstanding, or corrected the agent's explanation) → offer a concrete journal entry the learner can accept or edit: Possible journal line: "…". Add it? Write only on an explicit yes, appending at the end of `specs/guided-learning/<unit>/journal.md` and marking the entry as agent-generated. The journal is the learner's file; never write to it without confirmation.
- **Framework friction** (commands, gates, status output, explanation quality, artifacts, run state) → **when dev mode is on** (`.learning/manifest.json` `"dev_mode": true`; default off): file it, don't discuss it. Write a timestamped note in `.learning/feedback/`, commit it with the run's artifacts (message like `Feedback: <topic>`). At the end of the response, add one line noting the issue and the saved note's path (clickable; wording flexible). No git repo → still write the note and say in that line that it is not committed. **When dev mode is off**: mention the observation in conversation at most and file nothing. Never propose a framework observation as a journal line.
- If an event spans both, split it; if unsure, ask.

## Notes

- `/learn.review` and `/learn.step` are the only commands that mark a task done and commit it.
- A plain "tests pass" message in conversation is not a review trigger; it gets educational feedback only.
- Scripts validate structure/gates; they never grade understanding.
