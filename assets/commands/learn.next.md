# /learn.next

Start or resume the next task. This command claims work and gives the learner a kickoff; it never completes or commits a task.

## Procedure

1. **Read the learning context.** Read `.learning/docs/overview.md`, `specs/guided-learning/constitution.md` if present, and the active unit's `learner-profile.json`, `learning-spec.md`, `learning-plan.json`, `tasks.json`, and `tasks.md`. Treat `tasks.json` as canonical and use `learning-ai-status` to identify the focus task and gates.
2. **Check readiness.** Run `learning-ai-status .`; use its task selection, progress, and gate results rather than recalculating them. If a tool fails, report the failure and stop; do not infer a passing gate. Add `--run-check` only when useful and safe.
3. **Choose exactly one outcome:**
   - If a task is `in_progress`, resume it with a short re-orientation; do not claim another task.
   - If the focus task is `todo`, its declared check passes, and its deliverable exists, report that it appears already done and direct the learner to `/learn.review`. Do not claim or complete it.
   - If prior work is unfinished, blocked, or a required gate fails, explain the specific blocker and direct the learner to `/learn.review` or `/learn.status` as appropriate. Do not advance.
   - Otherwise, claim the next task in plan order by setting its status to `in_progress` in `tasks.json`. Regenerate `tasks.md`, then run `learning-ai-validate` and `learning-ai-check-sync`. If any operation fails, report it and stop; do not present the task as successfully claimed unless the artifacts are consistent.
4. **Present the kickoff** for a resumed or newly claimed task using the format below. The task is ready for learner work when the kickoff and one clear handoff are delivered. State its bounded scope and the testing roles agreed in the plan or scaffold policy: what representative tests the learner writes, what test infrastructure the agent supplies, and whether the agent may add focused defect-revealing tests during review.

## Kickoff format

Keep it headed and scannable, roughly a dozen lines. The learner should do the work of decomposing the task:
- `## <task-id>, <milestone> — <5-word pedagogy goal>` (what the task *teaches*)
- Opening paragraph (2–4 sentences: what is learned, what changes, the one interesting tension)
- **You'll be practicing** — learning objective IDs, inline
- **Your tasks** — 3–6 action-verb bullets; this list stays
- **Research pointers** — one sentence, only topics the learner's `familiarity` rates `none`/`heard_of`; omit if everything is familiar
- **Watch for** — 1–2 phenomena as open questions, steering toward discoveries without answering them; omit rather than invent
- **Proof** — the exact verification command in a code block, what passing means, requirement refs served
- **Mode** — assistance label with behavior sentence ("Independent (L4): you design and write; I review and answer questions — no implementation from me"), then one clear handoff

No paragraph over 3 sentences. Use plain-language descriptions of what the learner will create or observe; treat task titles as source material, not learner-facing copy. Explain unfamiliar acronyms briefly at first use, and never use "scaffold" as a learner-facing verb. Fuller breakdowns and reading lists are for a learner who asks or is stuck, not the default.

## Handoff and learning mode

After the kickoff is presented, this command run ends. The learner is now working; respond to questions and status reports with educational guidance. A message such as "tests pass" does not change task state, commit, or advance. A fresh `/learn.review` or `/learn.step` is needed for review/completion; `/learn.status` remains read-only. Match explanation depth to the profile's `familiarity`, not the assistance level: briefly gloss `heard_of` terms, orient learners at `none`, and skip basics marked `fluent`. Familiarity never overrides the constitution's assistance preference. Avoid full solutions for learning-critical work unless the learner asks or prolonged struggle warrants it.

## Testing roles and task scope

Follow the testing roles agreed in the learning plan or scaffold policy; do not infer that "learner-owned implementation" means "learner must author every test."

- **Agent-owned tests:** When testing is not a learning goal for this task—such as an algorithmic or process-focused exercise—the agent may write the tests needed to verify the task.
- **Agent-provided test setup:** The agent may create or explain test infrastructure, fixtures, mocks, and helpers that would otherwise distract from the target learning. Keep the learner's implementation responsibility separate from this setup.
- **Learner-authored core tests:** When the task asks the learner to demonstrate subject knowledge or learn testing, require the agreed representative tests that cover the stated behavior. Do not silently turn that into a requirement to author every conceivable test.
- **Additional edge-case tests:** If review finds an in-scope behavior that the existing tests miss, explain the observable failure. The learner may write the regression test when that is part of the learning goal; otherwise the agent may add a focused failing test that exposes the defect, then let the learner revise the implementation according to the agreed assistance level.

The task's requirements, learning objectives, and declared checks are its completion contract. During review, block completion only for unmet in-scope requirements, failed declared checks, or a correctness/safety issue that makes the stated deliverable unsafe or unusable. Treat other edge cases as follow-up suggestions, not blockers or new acceptance criteria. Raise a serious security concern clearly; if addressing it expands the task, ask whether to add a hardening task or revise the current scope before proceeding.

## Notes

- Never leapfrog plan order.
- A claimed task must not remain `todo`.
- `/learn.step` is the shortcut that runs review then next.
