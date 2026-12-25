---
name: brain-lint
description: Audits an existing product brain (brain/BRAIN.md) for information that is outdated compared with the code, contradictory, duplicated or orphaned, writes a report with evidence, and applies only the fixes the user approves. Use when the user asks to lint, audit, clean up or check the consistency of a project's brain.
---

# brain-lint

Run in the root of a product that has `brain/BRAIN.md`. Without it, offer `brain-init`. Diagnose first, then fix only what the user approves.

Write in the language the brain already uses. If it uses other folder or status names (such as `plany/` or `_audyt/`), keep them.

Modes: **full** (default), or **quick** (structure checks, plus `BRAIN.md` against the manifests).

## 1. Prepare
1. If `brain/.git` exists and there are uncommitted changes, make a checkpoint commit in `brain/`. Without `brain/.git`, never commit: the commit would land in the product repository. Offer to run `git init` in `brain/`.
2. List the brain's files with line counts and dates of last change.
3. From the verification date in `BRAIN.md`, list product code changed since then. Check those areas first.

In large projects, don't read all the code. Check each claim with a targeted search or by opening one file. Go through the brain file by file and note findings as you go.

## 2. Diagnose (change nothing except the report)

**A. Outdated compared with the code** (full mode)
- A1 Commands exist in `package.json`, `Makefile`, `pyproject.toml` or similar.
- A2 Paths in the code map exist, and no important folder is missing.
- A3 Stack and major versions match manifests and lockfiles.
- A4 Environment variable names match `.env.example`. Never open real `.env` files.
- A5 Listed integrations and databases still appear in the code, and new ones are listed.
- A6 The deploy description matches CI and hosting configuration.
- A7 Open topics and pitfalls aren't already resolved.
- A8 Files in `context/` aren't older than major changes in the code they describe.

**B. Contradictions**
- B1 The same fact is stated differently in two places. Quote both, with locations.
- B2 `BRAIN.md` or `context/` describes the state before a newer decision.
- B3 Two active decisions exclude each other.
- B4 A plan's status doesn't match its content, or two active plans conflict.
- B5 The log mentions a change that the card should reflect but doesn't.

**S. Structure**
- S1 `BRAIN.md` is over about 150 lines.
- S2 Duplicated descriptions.
- S3 Dead links.
- S4 Files in `context/` that nothing links to.
- S5 Unfilled placeholders, or "(to confirm)" items older than 30 days.
- S6 Finished plans outside `_done/`; plans in progress untouched for 30 days; drafts older than 90 days.
- S7 Unprocessed inbox files.
- S8 Anything that looks like a secret. Always critical.
- S9 `log.md` over about 300 lines: suggest moving old entries to `log-archive.md`.
- S10 Last verification over 90 days ago.

**Resolving contradictions:** trust, in order, the code, the newest active decision, the newest log entry or finished plan, then older text. If that doesn't settle it, don't guess; mark the finding "needs a decision".

## 3. Report
Save `brain/_audits/YYYY-MM-DD.md` with a summary count and this table:

| ID | Check | Priority | Where | Problem | Evidence | Proposed fix | Type |
|---|---|---|---|---|---|---|---|

- **Priority:** critical (secrets, or information that could cause harm, such as a wrong deploy command), fix, needs a decision, or cosmetic.
- **Evidence:** a path and line, or a search result. No evidence, no finding. For a secret, give only file, line and type, never the value.
- **Type:** *safe* means unambiguous and reversible, such as a corrected path or a repaired link. *Needs approval* covers deleting, rewriting, merging, moving content and settling contradictions.

Show the summary and findings, then ask whether to apply all safe fixes, which other fixes to apply (by ID), and how to settle open decisions. With no answer, stop at the report.

## 4. Fix
1. Apply only approved fixes, editing just the affected parts.
2. Don't delete decisions; mark them "superseded by". Move text with historical value to `context/` or `log-archive.md`.
3. For a secret, remove it from the file and tell the user that it remains in the brain's git history, so they should revoke and replace it. Don't rewrite git history unless asked.
4. After checking category A in full, set a new verification date in `BRAIN.md`.
5. Add "Applied" and "Skipped" lists to the report, and an entry to `log.md`.
6. If `brain/.git` exists, commit in `brain/`. Never push unless asked.

Finish with the number of fixes, the open decisions and the undo command: `git -C brain revert HEAD`.

Never change product code. If the code is what should change, note it in the report.
