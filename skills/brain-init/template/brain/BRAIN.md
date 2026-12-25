# {{PRODUCT NAME}}

> Product card, loaded at the start of every session. Keep it under about 150 lines.
> Details go in `context/`, history in `log.md`, decisions in `decisions.md`, tasks in `plans/`.
> Last verified against code: {{YYYY-MM-DD}}

## In one sentence
{{What it is and which problem it solves.}}

## Status
- **Stage:** {{in development / beta / production / maintenance / being retired}}
- **Type:** {{personal / company}}
- **Where it runs:** {{production URL, environments}}
- **Who uses it, how often:** {{e.g. 3 people in operations, daily}}
- **Process it supports:** {{e.g. B2B order intake}}
- **Owner:** {{role or team}}

## Users and key flows
1. {{Role}}: {{what they do in the product, in brief}}

## Stack and architecture
- **Frontend:** {{...}}
- **Backend / runtime:** {{...}}
- **Data:** {{database, where it runs, main tables or collections}}
- **Integrations:** {{external APIs, webhooks, queues}}
- **Hosting / deploy:** {{where and how}}

## Run, test, deploy
```bash
# local
{{command}}
# tests
{{command}}
# deploy
{{command}}
```
- **Environment variables:** {{names only, never values}}

## Code map
| Path | What is there |
|---|---|
| `{{src/...}}` | {{...}} |

## Pitfalls
- {{Things that break easily, hidden dependencies, "don't touch X because Y".}}

## Open topics
- {{Known bugs, technical debt, work in progress.}}

## Glossary
- **{{Term}}**: {{meaning in this product}}
