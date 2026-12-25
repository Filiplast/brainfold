---
name: brain-triage
description: Reviews a parent folder of many software projects and decides which are real products that deserve a product brain and which are simple scripts, then writes PORTFOLIO.md. Use when the user wants an inventory of their code projects or asks which ones need a brain.
---

# brain-triage

Run in a folder that contains many projects. Read the projects without changing them; the only output is `PORTFOLIO.md`, in the user's language.

## Criteria
A project qualifies if it meets at least one condition:
1. It is released as a web application or API that runs somewhere other than the local machine.
2. It supports an important process and is used regularly, roughly weekly or more.

One-off scripts, experiments, unchanged forks and abandoned prototypes don't qualify.

## Signals, for each first-level subfolder
- **Deploy:** Dockerfile, compose files, hosting configuration, deploy workflows, Procfile.
- **Web app:** a web framework in the manifest, or folders such as `pages/`, `app/`, `routes/`.
- **Regular use:** schedules, cron, systemd, recent logs, date of the last commit.
- **Scale:** source files and commits, ignoring dependencies and build output.
- **Existing brain:** `brain/BRAIN.md`.

Never open real `.env` files. A single file with no deploy and no schedule is almost always a script. Code can't prove regular use, so put doubtful cases under "To decide".

## Output
If `PORTFOLIO.md` exists, update it and keep the user's notes.

```markdown
# Product portfolio
Last review: YYYY-MM-DD

## Products
| Product | Folder | Why | Brain | Priority |

## To decide
| Folder | What was found | Question |

## Scripts and other
| Folder | Short description |
```

**Priority:** high for production use without a brain; medium for partial signals without a brain; low when a brain exists, noting if its verification is over 90 days old.

Ask the user about the "To decide" list. Suggest running `brain-init` for high-priority products, one per session, in each product's folder.
