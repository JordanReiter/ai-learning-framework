# /learn.wrapup

Close out a learning unit in `specs/guided-learning/<unit>/`. Run when the learner says the unit is done (or `/learn.step` reports all tasks complete) — not after every task.

1. Run the gates: `learning-ai-validate` and `learning-ai-check-sync`. Fix drift or validation errors first.
2. Review `tasks.json`: any task still not `done` with its verification not run is reported honestly as not completed — do not mark it done to make the summary look better. Regenerate `tasks.md` with `learning-ai-render-tasks` if statuses changed.
3. Produce the unit summary:
   - **Topic covered:** the technologies/skills this unit targeted
   - **Summary:** what was built (by implementation level if applicable), which tasks were completed with their declared checks passing
   - **Remember:** a few things the learner should carry into the next unit (concepts, conventions, gotchas encountered)
   - Keep it honest and brief. Completion means the declared checks passed; it does not claim mastery.
4. If something interesting or unusual happened during the unit, offer a concrete journal entry (accept-or-edit, appended at the end of `journal.md`, marked agent-generated, only on an explicit yes). Otherwise leave the journal alone.
5. Offer to archive the unit in `specs/guided-learning/index.json` so the next `learning-ai-init --project/--label` starts fresh; archive only with the learner's confirmation. Suggest `/learning-ai-begin` for a new unit when the learner wants to continue learning.
