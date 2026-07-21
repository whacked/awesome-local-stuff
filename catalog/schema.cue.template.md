```cue
name:            string & =~"^[a-z0-9][a-z0-9-]*$"
domain:          string & =~"^[a-z0-9][a-z0-9-]*$"
upstream:        string & =~"^https?://"
status:          "active" | "evaluating" | "retired"
offline:         bool
last_verified:   string & =~"^[0-9]{4}-[0-9]{2}(-[0-9]{2})?$"
tested_on:       [...string]
tags?:           [...string]
license?:        string
retired_reason?: string
```

# <Tool Name>

<One paragraph: what it is and why it earns a place here — what it does for you
on edge / offline hardware.>

## Links

- Upstream: <url>

## Status

<Short human note on where things stand. NO private host details — the
machine-readable truth is the frontmatter above. See `playbook.md` for how it is
deployed and the pitfalls encountered.>
