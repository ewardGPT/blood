# fleet_memq

Blood port of the fleet `memq` unified memory search CLI.

Searches three sources:

- claude-mem SQLite (`~/.claude-mem/claude-mem.db`) observations
- mulch JSONL (`~/.mulch/expertise/*.jsonl`)
- wiki markdown (`~/wiki/entities/*.md`, `~/wiki/concepts/*.md`)

Modes: flat default, `--mode global` (communities), `--mode local --entity NAME`
(entity fanout), `--link` (wiki entity cross-links), `--json`, `--selftest`.

## Layout

- `model.blood` — result row types and constants (`TOP=5`, link limit `30`, ...)
- `cli.blood` — pure argument parser and help/error rendering
- `search.blood` — pure matching, grouping, tokenizing, linking, formatting
- `output.blood` — pure text renderer and `std.json` output encoding
- `store.blood` — host filesystem and bsqlite query wiring
- `main.blood` — CLI entry (`fleet_memq.main`)

## Validation

```sh
blood check
blood lint
blood test --engine vm
```
