# jq: Filter a JSON array with `map(select(...))`

Given an array of task objects, keep only the ones marked active:

```sh
jq 'map(select(.active == true))' tasks.json
```

`select` keeps an input when its condition is true; `map` applies that filter to each array item and returns the surviving items as an array. Missing `active` fields are not treated as true. For a stream of separate JSON records rather than one array, use `select(...)` directly without `map`.

**Sources:** [jq 1.8 manual](https://jqlang.org/manual/v1.8/), [jq releases](https://github.com/jqlang/jq/releases). Availability checked 15 December 2026; jq 1.8.2.
