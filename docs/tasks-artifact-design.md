# Tasks artifact design

Open questions from the first spike, with recommendations.

> Note (2026-12-07): units replaced run ids. A unit directory is named `<project>-<NNN>-<label>` (for example `catalog-001-node-setup`); `tasks.json` carries a `unit` field, and `specs/guided-learning/index.json` tracks units and the active one. Examples below use the old `run_id` naming where only the field name differs.

## 1. Is setup a learning goal?

**Ask which of two flows applies — not "set up or learn."**

For a technology that must be set up before anything works, the first decision is whether setup is itself a learning objective:

1. **Setup out of scope.** The learner handles it without agent assistance. The system assumes the project structure exists. Setup is not a task and is never checked off. If it is wrong, the agent may describe what is breaking and suggest a fix.
2. **Setup in scope.** Setup becomes learning objectives plus project tasks. The agent guides the learner through the steps, then checks the resulting project against the expected structure. When it matches, the task is marked complete.

Suggested question:

> Before we start: a Django project needs a certain structure to work. Do you want to learn that setup as part of this flow, or will you set it up yourself without help?

Downsides and mitigations:

- **In flow 1, environment breakage can masquerade as a learning failure.** Use a non-teaching precondition probe that reports “environment not ready” separately from task failure. Diagnostics must not silently become a lesson.
- **In flow 2, do not turn setup into a course.** Teach the minimum needed to understand and rerun it, then check the structure and move on.
- **Setup has hidden decisions.** Package manager, versions, and layout still need sensible defaults shown visibly, with an invitation to correct them.

Flow 2 fits the assistance ladder at L2–L3 for a beginner; flow 1 is effectively L0 for setup itself.

## 2. Should the tasks spec borrow Spec Kit's `tasks.md`?

**Borrow the idea, not the file as the source of truth.**

Spec Kit uses a Markdown `tasks.md` with ordered, checkable tasks and prerequisite gates. That is useful as a *human view*. It does not define a machine-readable tasks schema, so a deterministic script would have to interpret prose — exactly what we want to avoid.

Recommendation: two artifacts, one source of truth.

| Artifact | Role | Written by |
| --- | --- | --- |
| `tasks.json` | Canonical state: IDs, ordering, ownership, assistance level, status, dependencies, evidence refs | scripts + agent |
| `tasks.md` | Generated human view, grouped by milestone and outcome type | `learning-ai-render-tasks` script |

Never hand-edit `tasks.md`. Generate it from `tasks.json` so the two cannot drift.

## 3. Proposed `tasks.json` shape

Top level:

```json
{
  "schema_version": "0.1.0",
  "unit": "learn-go-001",
  "milestones": [
    {
      "id": "M1",
      "title": "Get a runnable program",
      "task_ids": ["T1", "T2", "L1"]
    }
  ],
  "tasks": []
}
```

Each task:

```json
{
  "id": "T1",
  "kind": "project",
  "title": "Create the module and a hello-world main",
  "milestone": "M1",
  "status": "todo",
  "owner": "learner",
  "assistance_level": "L2",
  "depends_on": [],
  "requirement_refs": ["P1"],
  "learning_objective_refs": ["LO1"],
  "verification": {
    "type": "command",
    "value": "go test ./..."
  },
  "evidence_refs": []
}
```

Field notes:

- `kind`: `project` or `pedagogy`. A pedagogy task can still verify a project requirement — the distinction is why the task exists.
- `status`: `todo`, `in_progress`, `blocked`, `done`, `revisit`.
- `owner`: `learner`, `agent`, or `both`.
- `assistance_level`: `L0`–`L4`, matching the framework's ladder.
- `requirement_refs` and `learning_objective_refs`: explicit cross-artifact links that `learning-ai-validate` can check.
- `evidence_refs`: optional paths to evidence records worth pointing at later (command output, notes). Nothing requires evidence for `done`; the declared verification passing is the gate.
- `verification`: structured, not prose. Types to support initially: `command`, `explanation`, `modification`, `debug`. Optional `coverage_min` sets a minimum test-coverage percent measured alongside the command when tooling supports it.

Pedagogy tasks use the same shape. For example:

```json
{
  "id": "L1",
  "kind": "pedagogy",
  "title": "Predict what happens when append exceeds capacity",
  "milestone": "M1",
  "status": "todo",
  "owner": "learner",
  "assistance_level": "L1",
  "depends_on": ["T1"],
  "requirement_refs": [],
  "learning_objective_refs": ["LO2"],
  "verification": {
    "type": "explanation",
    "value": "Learner predicts the result before running the test"
  },
  "evidence_refs": []
}
```

## 4. Generated `tasks.md` view

The authoritative render format lives in the `render_tasks` docstring in `bin/learning-ai-init`; summary:

- Header: `# Tasks`, blank line, `_Generated from tasks.json. Do not edit by hand._`, blank line.
- One `## <milestone-id> — <title>` section per milestone, in `milestones[]` order.
- Within a milestone, tasks render in `task_ids` order, grouped as `### Project outcomes` (kind `project`) then `### Pedagogical outcomes` (kind `pedagogy`); empty sections are omitted.
- Project line: `- [x] T1 — Create the module and a hello-world main (owner: learner, support: learner-led (L3))`. Pedagogy lines have no owner part.
- Assistance levels render as `<label> (<code>)`, never the bare code: L0 agent-led, L1 walkthrough, L2 guided, L3 learner-led, L4 independent.
- Checkbox is `[x]` only when `status == "done"`; any other non-`todo` status is appended inside the parentheses as `, status: <value>` so in-progress/blocked work is visible in the human view.

```markdown
# Tasks

## M1 — Get a runnable program

### Project outcomes

- [ ] T1 — Create the module and a hello-world main (owner: learner, support: guided (L2))
- [ ] T2 — Add a passing test (owner: learner, support: independent (L4), status: blocked)

### Pedagogical outcomes

- [ ] L1 — Predict what happens when append exceeds capacity (support: walkthrough (L1))
```

Generated views are the only place this format appears; no state is edited there.

## 5. Detecting hand-edits to `tasks.md`

At checkpoints — milestone start, verification, and completion — run `learning-ai-check-sync` rather than asking an agent to eyeball the two files:

1. `learning-ai-render-tasks` produces the expected Markdown in memory.
2. Compare it with the on-disk `tasks.md`.
3. On mismatch, fail with a diff and stop progression.

Do **not** auto-overwrite. Present the diff and ask whether to regenerate from `tasks.json` or port the edit into JSON. An unexpected edit may be the learner's own note; preserve it until they choose.

Like `learning-ai-validate`, `learning-ai-check-sync` checks structure, not understanding.

## 6. First slice

1. Draft `schemas/tasks.schema.json` from the shape above.
2. Implement `learning-ai-validate` and exercise it on a scratch run with a broken reference.
3. Implement `learning-ai-render-tasks` and confirm its output matches the generated `tasks.md`.
4. Implement `learning-ai-check-sync` and confirm it fails on an intentionally edited `tasks.md`.
5. Wire all three into the checkpoint gate.

Definition of done: a run directory can be validated, rendered, and drift-checked without an agent interpreting prose.
