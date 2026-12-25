
## Product brain
If `brain/BRAIN.md` exists, read it before starting work. It is the product card: purpose, users, stack, commands, pitfalls.
Details are in `brain/context/`, decisions in `brain/decisions.md`, history in `brain/log.md`, active work in `brain/plans/`.
If the code contradicts the brain, trust the code and report the mismatch.

Work passes between three roles through files in `brain/plans/`, not through chat history:
- **Planner:** designs the solution and writes a plan from `brain/plans/_template.md`. Writes no production code. Ends with status `ready`.
- **Implementer:** builds a `ready` plan, ticks off steps and notes deviations. If the plan is unclear, records the question and stops instead of guessing. Ends with status `in review`.
- **Reviewer:** checks every acceptance criterion by running it. Sets `done`, or returns the plan to `ready` with a list of fixes.

For a small task with no role given, skip the plan and add an entry to `brain/log.md`.
After a session with meaningful changes, use the `brain-update` skill if it is available.
