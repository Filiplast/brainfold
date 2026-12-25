---
name: brain-init
description: Creates a product brain (a local brain/ folder with a product card, decisions, plans and log) for the current software project, from its code or, for a new project, from a short interview. Use when the user asks to set up a brain, create persistent project context for agents, or start a new product with a brain.
---

# brain-init

Run in the product's root folder. The template is in the `template/` folder next to this file (in Claude Code: `${CLAUDE_SKILL_DIR}/template/`), called `<template>` below. If you can't find it, stop and say so; don't recreate it from memory.

Write brain content and talk to the user in the user's language. Keep file names as in the template.

## Step 0: choose the mode
- `brain/BRAIN.md` exists: don't start over. Offer `brain-update` or `brain-lint`.
- `brain/` exists without `BRAIN.md`: it belongs to something else. Ask before touching it.
- No source code in the folder: **mode A, new project**.
- Otherwise: **mode B, existing project**. If it looks like a simple script, say so and ask whether a brain is worth it.

## Mode A: new project
The brain comes before the code and serves as the starting spec.

1. **Interview** in one round, at most 8 questions, skipping what the user already said: problem and audience; process and frequency of use; 2 to 4 main flows; where it will run; stack preferences and integrations; data sources and any personal data; personal or company project; what the first version must do. If the user has no stack preference, propose one or two options with reasons and let them choose.
2. Copy `<template>/brain/` to `./brain/` and fill in `BRAIN.md` with stage "in development". Mark sections that need code as "(to be filled in after the first implementation)".
3. Record the stack choice and its reasons in `decisions.md`.
4. As the planner, write `brain/plans/YYYY-MM-DD-version-1.md` with status `ready`.
5. Add a `log.md` entry, then do the shared steps.

## Mode B: existing project
1. **Read the code** without changing anything. Skip `node_modules`, `.venv`, `dist`, `build`. In order: README, CLAUDE.md, AGENTS.md, docs; manifests; deploy and CI configuration; `.env.example` or `.env.sample` (names only); folder structure two or three levels deep; entry points, routes, data models and API clients; `git log --oneline -30`. Never open real `.env` files.
2. **Interview** in one round, at most 6 questions, only about what code can't show: who uses it and how often; where production runs and how it is deployed; stage; what breaks easily; open topics; personal or company project. If there is no answer, mark the gap `{{TO FILL IN}}`.
3. Copy `<template>/brain/` to `./brain/` and fill it in:
   - `BRAIN.md`: at most about 150 lines of concrete commands, paths and names. Every fact comes from the code or the user; mark inferences "(to confirm)". Set the verification date to today. Remove sections that don't apply.
   - Topics longer than a few lines go to `context/`, linked from `BRAIN.md`.
   - Past decisions the user mentions go to `decisions.md`; topics they want to work on may become `draft` plans.
4. Add a `log.md` entry, then do the shared steps.

## Shared steps

### 1. Keep the brain out of the product repository
1. If the product isn't in a git repository, ask whether to run `git init`. If the user declines, skip to point 4.
2. Run `git ls-files brain`. If it returns anything, the folder is already tracked and excluding it won't hide it: stop and ask.
3. Add the brain's path to the file printed by `git rev-parse --git-path info/exclude`. Use `/brain/`, or the full path from the repository root if the product is in a subfolder. Don't use `.gitignore`, which is shared. Confirm with `git status` that `brain/` doesn't appear.
4. Inside `brain/`, run `git init`, `git add -A` and a first commit. Before committing, check that no secret ended up in the files.
5. The brain stays local by default. Add a remote only if the user asks and gives the address. For a company project, remind them to use a company-approved server.

### 2. Connect the agents
Show the user the exact text and wait for approval before creating or changing either file, because a team may share them.
- **AGENTS.md:** append `<template>/agents-section.md`, unless a "Product brain" section is already there.
- **CLAUDE.md:** append a "Product brain" heading and two import lines, `@AGENTS.md` and `@brain/BRAIN.md`, written in the file without backticks. Leave out any import already present.
- If a file is new and the project has a remote, ask whether to commit it or exclude it like `brain/`.
- If the files are tracked and the user doesn't want to change them, offer `CLAUDE.local.md` with the same imports, excluded from git.

### 3. Finish
- If the parent folder has a `PORTFOLIO.md`, update this product's row.
- Tell the user what was created, which gaps and "(to confirm)" items remain, and that `brain/` doesn't appear in the product's `git status`.
