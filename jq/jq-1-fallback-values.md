# jq: Use `//` for a sensible fallback

When a JSON field may be missing or null, jq's `//` operator can supply a fallback:

```sh
jq '.owner // "unassigned"' task.json
```

For this simple field lookup, the fallback is used when `.owner` is missing, `null`, or `false`. An empty string and `0` are values, so they stay as they are. That makes `//` handy when “not provided” has a friendly default, while preserving a real zero or blank string.

**Sources:** [jq 1.8 manual](https://jqlang.org/manual/v1.8/), [jq releases](https://github.com/jqlang/jq/releases). Availability checked 15 December 2026; jq 1.8.2.
