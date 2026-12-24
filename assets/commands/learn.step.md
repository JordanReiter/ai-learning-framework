# /learn.step

Shortcut for the per-task cycle: run `/learn.review` behavior for the current task, then (only if approved/closed) run `/learn.next` behavior to kick off the next task. One invocation may cover check → complete → commit → next kickoff.

## Boundary

- **Learner asks for an action** → do that action.
- **Learner invokes `/learn.step`** → run review then next as applicable. Keep moving without confirmation unless something blocks. Block only for: failed declared check or code review (changes requested), failed gate, destructive/scaffolding-heavy command needing confirmation, a real plan-order/ownership decision, or learner asks to stop. A passing check + passing review + passing gates is not a block — the invocation itself is the confirmation.
- **Learner reports status in ordinary conversation** ("tests pass", "it works") → educational review only; no state mutation/commit/advance. Invite `/learn.status` (read-only), `/learn.review` (close task), or `/learn.step` (shortcut).

## Flow

1. **Preflight.** Run `learning-ai-status . --run-check` (skip `--run-check` only if the declared command looks destructive or scaffolds from nothing; ask first). All tasks done → suggest `/learn.wrapup` and stop.
2. **Review/complete current task when ready.** If the focus task is `in_progress` (or `todo` but its declared check already passes and the artifact exists), run the `/learn.review` flow: verify (including `additional_checks` and coverage when set), code-review, then if approved mark done + render/validate/sync + commit. If changes are requested, stop — learning mode, no state change.
3. **Next.** If the task was approved/closed (or already done) and the learner hasn't asked to stop, run the `/learn.next` flow to claim/resume and present the kickoff. Then hand off.
4. **Handoff.** After the kickoff, a block, or a stop, the active run ends. Return to learning/educational mode: later "tests pass" reports are not completion triggers — wait for a new `/learn.step`, `/learn.review`, or `/learn.status`.

## Notes

- `/learn.status` = read-only. `/learn.review` = PR-style approve-or-request-changes (only place that marks done + commits, besides this shortcut). `/learn.next` = kickoff/resume only.
- Never leapfrog plan order. Never mark done on a failed check/review.
- Journal and feedback routing (by audience: journal offer vs `.learning/feedback/` note per dev mode) applies during review closes — see `/learn.review`.
- Scripts validate structure/gates; they never grade understanding.
