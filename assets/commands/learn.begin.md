# /learning-ai-begin

Set up a learning unit: establish a baseline and draft project + learning specifications.

The unit directory is `specs/guided-learning/<unit>/`, created by `learning-ai-init` with `--project` and `--label` (for example `catalog-001-node-setup`). Past units stay in place; the unit index at `specs/guided-learning/index.json` records which unit is active.

## Baseline and calibration
1. Read `.learning/docs/overview.md`, `specs/guided-learning/constitution.md` if present, the active unit's profile and baseline if present, project context, and existing specs. Treat technologies named in project context as targets, not evidence of familiarity.
2. Gather only information that needs human judgment: target outcome, desired depth, setup preference, testing goal and roles, assessment style, and implementation-assistance preference. Ask one focused question at a time, reuse information already supplied, and let the learner defer or answer "not sure".
3. Use the setup question: "Do you want to learn the setup as part of this project, or handle setup yourself?" If `desired_depth` is `working` and testing is not opted out, recommend testing as a supporting learning outcome and briefly explain why.
4. Establish familiarity with recognition-based self-ratings, not a quiz or free-response interview. After the target stack and project needs are known, identify only the skill areas the first implementation levels rely on. For each area, offer concise, concrete descriptions from no experience through fluent; let the learner choose, skip, or say "not sure". Keep different facets separate (for example Python basics, writing functions, and advanced language features). Use the same scale consistently: `none`, `heard_of`, `some`, `fluent`. Treat every answer as self-reported, never scored or verified.
5. Record testing roles distinctly: who authors representative tests, who provides test infrastructure/helpers, and who adds edge-case regression tests. Use `undecided` when the learner wants to decide per task. Do not equate learner-owned implementation with learner-authored tests.
6. Summarize the choices and assumptions before writing. Write the profile as canonical and the baseline as narrative; unknown areas remain unassessed. Keep legacy summary buckets factual: `known` only for specifically stated or demonstrated skills; never infer `needs_practice` from a low self-rating.
7. Write/update `constitution.md`, `learner-profile.json`, and `baseline.md`; validate with `learning-ai-validate` when available. Do not silently fill undecided choices. Before stopping, ensure required constitution preferences are either agreed or explicitly marked undecided, with a follow-up noted.

## Specify (project + learning specs)
11. Draft `project-spec.md` and `learning-spec.md` in `specs/guided-learning/<unit>/`. Agent-authored specs are acceptable by default when the learning goal is languages/frameworks; confirm with the learner if they want to co-author or lead.
12. In `project-spec.md`, include an **Implementation levels / iteration ladder** section (e.g. Level 1 Basic/MVP, Level 2 Detailed, Level 3 Optimization/Polish). Pick a first slice to start with.
13. In `learning-spec.md`, classify outcomes as core/supporting/optional. Ensure testing/verification outcomes are present if chosen as a learning goal (or explicitly documented as out of scope by learner choice).
14. Keep requirements separate from learning outcomes. Do not duplicate content across artifacts; link by reference.
15. Stop after writing; suggest `/learning-ai-plan` to turn the agreed goals and calibration into milestones and tasks. Calibration is provisional: after repeated concrete evidence, suggest a narrow profile or plan recalibration and change it only with learner approval.
