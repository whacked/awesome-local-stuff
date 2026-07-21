# awesome-local-stuff

A curated catalog of **edge-deployable, offline-capable tools that are actually
in use** — small enough to run on hardware from microcontrollers to a laptop, and
fully offline once installed.

This is not a firehose of everything interesting. A tool appears here only while
it is genuinely running somewhere; when it stops being used, it is retired. Every
entry ships an agent-executable deployment **playbook** with the real pitfalls
and fixes encountered along the way.

## How it's organized

```
catalog/<domain>/<tool>/   # grouped by capability domain
  README.md                #   what it is, why it's here, live status
  playbook.md              #   how to deploy it, end to end
```

Status and provenance for each tool live in schema-validated frontmatter
(`status`, `last_verified`, `tested_on`). See `docs/conventions.md` to add a
tool and `CLAUDE.md` for the operating philosophy.

*(Where these tools run is intentionally not published.)*

## Catalog

### voice
- **[piper](catalog/voice/piper/)** — fast offline neural text-to-speech; runs on
  32-bit ARM via a self-contained prebuilt binary. `status: active`.
