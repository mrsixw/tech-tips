# YAML: Quote strings that look like other types

YAML can infer types from plain scalars. If an identifier should stay text, quote it so a parser does not mistake it for a number:

```yaml
release_code: "0012"
switch_name: "on"
enabled: true
```

The unquoted value `0012` is the integer `12` under YAML 1.2's core schema; YAML 1.1 parsers can treat it as octal `10`. The plain word `on` is a string in YAML 1.2, but YAML 1.1 parsers can treat it as a boolean. Parsers and schemas differ, so quoting an identifier is a tiny bit of clarity that travels well—especially when leading zeroes matter.

**Sources:** [YAML 1.2.2 specification](https://yaml.org/spec/1.2.2/), [YAML 1.1 boolean type](https://yaml.org/type/bool.html), [YAML 1.1 integer type](https://yaml.org/type/int.html). Availability checked 15 December 2026; YAML 1.2.2 and YAML 1.1.
