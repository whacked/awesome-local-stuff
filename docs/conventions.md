# Conventions

How this catalog is structured and how to add a tool. Read `CLAUDE.md` first for
the philosophy and the two privacy invariants.

## Directory layout

```
catalog/<domain>/<tool>/
  README.md    — schema-validated frontmatter + human description + status
  playbook.md  — the steps an agent follows to deploy it, plus a
                 "Pitfalls & lessons" section written from the real run
```

Domains are capability buckets (`voice`, `vision`, `llm`, `automation`,
`storage`, `networking`, `sensors`, …). Add a new domain folder only when a tool
genuinely doesn't fit an existing one — keep the set small and let it grow
sideways.

## Frontmatter contract

Each tool `README.md` starts with YAML frontmatter validated against
`catalog/schema.cue.template.md`:

| field           | req | meaning                                                          |
|-----------------|-----|------------------------------------------------------------------|
| name            | yes | tool slug; matches the directory name                            |
| domain          | yes | capability domain; matches the parent directory                  |
| upstream        | yes | canonical source URL                                             |
| status          | yes | `active` \| `evaluating` \| `retired` (is it in use *right now*?) |
| offline         | yes | `true` if it runs with no network once installed                 |
| last_verified   | yes | `YYYY-MM` or `YYYY-MM-DD`; last time a live deployment was confirmed |
| tested_on       | yes | generic hardware classes, e.g. `["Raspberry Pi 3"]` — never a host |
| tags            | no  | freeform keywords                                               |
| license         | no  | upstream license                                               |
| retired_reason  | no  | why it was retired (set when `status: retired`)                 |

`tested_on` describes *hardware classes*, never a specific machine or location.

Validate:

```bash
tfq --validate catalog/<domain>/<tool>/README.md \
    --schema catalog/schema.cue.template.md
```

## Playbook format

`playbook.md` is written so an agent (or a person) can execute it end-to-end:

1. **Target & prerequisites** — arch/OS/RAM assumptions, required packages.
2. **Install** — exact commands and install location.
3. **Verify / milestones** — how to prove it works (the acceptance test).
4. **Operate** — day-to-day usage (helper scripts, service management).
5. **Pitfalls & lessons** — real roadblocks hit during deployment and how they
   were solved. This section is the most valuable part; keep it honest.

## Adding a tool

See `CLAUDE.md` → "Adding a tool (checklist)" and always run the **re-inventory
ritual** so the catalog keeps reflecting what is actually in use.
