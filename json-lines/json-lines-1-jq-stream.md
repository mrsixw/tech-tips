# JSON Lines: One record per line

JSON Lines keeps a stream of records easy to append, inspect, and process: each line is one valid JSON value. A typical file might look like this:

```text
{"level":"info","message":"started"}
{"level":"error","message":"timeout"}
```

Use jq to keep just the errors and write compact output, one result per line:

```sh
jq -c 'select(.level? == "error")' app.jsonl
```

Blank lines are not valid JSON Lines records. The format permits any JSON value, though log streams commonly use objects. The `.jsonl` extension is a common convention.

**Sources:** [JSON Lines format](https://jsonlines.org/), [jq 1.8 manual](https://jqlang.org/manual/v1.8/), [jq releases](https://github.com/jqlang/jq/releases). Availability checked 15 December 2026; jq 1.8.2; JSON Lines format is unversioned.
