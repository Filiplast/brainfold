# Brainfold

Brainfold gives a software project a `brain/` folder: plain Markdown files that tell a coding agent what the product is, how to run it, what was decided and what is in progress. A new session starts from that knowledge instead of rediscovering it from the code.

It is made for web apps and internal tools you return to often. One-off scripts don't need it.

## Skills

| Skill | When to use it | What it does |
|---|---|---|
| `/brainfold:brain-init` | Once per project | Reads the code (or interviews you about a new project) and creates `brain/` |
| `/brainfold:brain-update` | At the end of a session | Records changes, decisions and plan status |
| `/brainfold:brain-lint` | Monthly or quarterly | Finds outdated, contradictory and duplicated information, then fixes what you approve |
| `/brainfold:brain-triage` | In a folder with many projects | Lists which projects are worth a brain |

## Getting started

Add Brainfold from the Claude plugin directory, or install it in Claude Code from this repository:

```
/plugin install brainfold --marketplace Filiplast/brainfold
```

In VS Code, type `/plugins` in the Claude Code panel, add the marketplace `Filiplast/brainfold`, then install Brainfold from the list.

Then open a project in Claude Code and run `/brainfold:brain-init`. Answer a few questions, review the result, and start your next session as usual.

## What it creates

```
your-project/
├── AGENTS.md         points agents to the brain
├── CLAUDE.md         imports AGENTS.md and the product card
└── brain/
    ├── BRAIN.md      product card, loaded every session
    ├── decisions.md  decisions and the reasons behind them
    ├── plans/        specs handed from planning to implementation
    ├── context/      details read only when needed
    ├── log.md        short entry per session
    └── inbox/        raw notes to sort later
```

The files are ordinary Markdown, so other agents that read `AGENTS.md` can use them too. Content is written in the language you work in.

## What it does on your machine

Brainfold consists of instructions and Markdown templates. It has no scripts, hooks, servers, telemetry or external services.

- **Reads** your project's source, manifests and git history. It is told never to open real `.env` files, only examples such as `.env.example`.
- **Writes** inside `brain/`. It also adds a short section to `AGENTS.md` and `CLAUDE.md`, after showing you the text and getting your approval.
- **Runs local git commands.** `brain/` gets its own git repository, so you can undo any change. It is added to your project's `info/exclude` file, which keeps it out of your project's commits.
- **Never pushes** unless you ask. It creates no remote repositories.

`brain/` stays on your computer and isn't shared with teammates. As with any Claude Code session, the files Claude reads are processed by Claude.

## Limits

- The skills need project files and git, so use them in Claude Code rather than in a regular chat.
- Don't store passwords, tokens or personal data in `brain/`. The skills are told not to, but review what is written.
- Code is the source of truth. If the brain disagrees with the code, fix the brain.

## License

MIT
