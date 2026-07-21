# awesome-local-stuff — operating guide (agents & maintainers)

## What this repository is

A **curated catalog of edge-deployable, offline-capable tools that are actually
in use right now** — small enough to run on hardware from microcontrollers up to
a laptop, and fully offline once installed. This is deliberately **not** a
general "awesome list" that aggregates anything interesting. A tool is listed
here only while it is genuinely running somewhere in the maintainer's fleet; when
it stops being used, it is retired.

## Two invariants (never break these)

1. **Everything committed must be immediately useful to a stranger and to
   future-you.** If a piece of information is only meaningful to one specific
   deployment, it does not belong in git.
2. **No private or deployment-specific data in the public repo — ever.** Host
   addresses, network layout, physical locations, and "which of my machines runs
   what" live *only* in the git-ignored inventory (see below).

## Layout

```
catalog/<domain>/<tool>/        # one dir per tool, grouped by capability domain
  README.md                     #   schema-validated frontmatter + what/why + status
  playbook.md                   #   agent-executable deploy steps, verify, pitfalls
catalog/schema.cue.template.md  # the frontmatter contract (plain text, self-evident)
inventory/INVENTORY.example.md  # committed template for the private inventory
inventory/INVENTORY.local.md    # GIT-IGNORED — real hosts & deployment status
docs/conventions.md             # how to add a tool; field-by-field schema notes
```

Domains group by *capability* (`voice`, later `vision`, `llm`, `automation`, …),
the way large awesome-lists stay navigable at scale. Hardware and "where it runs"
are **not** encoded in the tree — that is inventory.

## Public status vs. private inventory

- **Public (committed):** each tool's `README.md` frontmatter carries the
  status/provenance that *is* useful to everyone — `status`, `last_verified`,
  `tested_on` (generic hardware classes like "Raspberry Pi 3"), `offline`. This
  says "this is actively used and vetted, on hardware like X" without revealing
  where.
- **Private (git-ignored `inventory/INVENTORY.local.md`):** the map of tool →
  actual host(s) → address → status → last-verified. Plain markdown; the agent
  reads it directly. Give the agent `user@host` + architecture and it fills in
  the rest.

## Frontmatter is schema-enforced with `tfq`

The contract lives in `catalog/schema.cue.template.md` (a `cue` block). Validate
a tool's frontmatter locally with the `tfq` binary — it bundles cuelang, so no
`cue` install is needed and nothing extra is committed to this repo:

```bash
tfq --validate catalog/<domain>/<tool>/README.md \
    --schema catalog/schema.cue.template.md      # exit 0 = ok
```

`tfq` on this machine: `/Users/alexh/cloudsync/main/devsync/text-file-query-tool/tfq` (on PATH).

## The re-inventory ritual (run every time you add a tool)

Adding a tool is also a checkpoint on the ones already listed:

1. Open `inventory/INVENTORY.local.md`.
2. For each existing row, confirm the tool is *still running* on that host.
3. Bump `last_verified`; if a deployment is gone, set its `status: retired` (and
   flip the tool's public frontmatter `status` to `retired` if no host still
   runs it).
4. Only then add the new tool + its deployment row.

This is what keeps the list honest: it reflects what is *in use now*, not what
was once cool.

## Adding a tool (checklist)

1. `catalog/<domain>/<tool>/README.md` with valid frontmatter (start
   `status: evaluating`).
2. `catalog/<domain>/<tool>/playbook.md` — the steps an agent follows to deploy,
   plus a "Pitfalls & lessons" section filled in from the *real* run.
3. Deploy; when the acceptance milestone passes, flip `status: active` and set
   `last_verified` + `tested_on`.
4. Add the private deployment row to `inventory/INVENTORY.local.md`.
5. Run the re-inventory ritual over existing rows.
6. `tfq --validate` the new frontmatter.

## Repo hygiene

No language runtimes or heavy build tooling are added to this repo itself (no
Python requirement, etc.). Playbooks may of course install whatever a *tool*
needs on the *target machine* — that is separate from keeping this catalog light.
Widely-available shell tooling is fine.
