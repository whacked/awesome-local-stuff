# Deployment inventory (EXAMPLE / template)

This is the committed **template**. The real file lives beside it as
`INVENTORY.local.md`, which is git-ignored and is **never committed** — it maps
tools to the actual machines they run on. Copy this file to `INVENTORY.local.md`
and fill it in.

**Why private:** host addresses and "which machine runs what" are useless to
other people and sensitive to us. The public repo carries only generic status —
see each tool's `README.md` frontmatter (`status`, `last_verified`, `tested_on`).

## How an agent uses this

Tell the agent the target — `user@host` and the architecture — and it fills in
the rest during deployment, then appends a row here. Plain markdown; no config
language or extra tooling required.

## Deployments

| tool    | host alias | address          | arch    | os               | deployed   | last_verified | status | notes                   |
|---------|------------|------------------|---------|------------------|------------|---------------|--------|-------------------------|
| example | kitchen-pi | user@192.168.x.y | aarch64 | RPi OS bookworm  | 2026-01-01 | 2026-01-01    | active | 3.5mm speaker on card 1 |

## Re-inventory ritual

Every time a new tool is added anywhere in the catalog, walk every row above and
confirm the deployment is still live: bump `last_verified`, or set
`status: retired` and note why. Keep this file in sync with reality — it is the
source of truth for "what am I actually running?"
