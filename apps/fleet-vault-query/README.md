# fleet-vault-query

Blood port of the fleet `vault-query`, a CLI for the fleet Obsidian vault,
its Graphify graph, and Gortex.

## Layout

- `package.blood` — package `fleet_vault_query`, entry `fleet_vault_query.main`, dependency `regex`
- `cli.blood` — pure argparse-style parsing, help text, and error rendering
- `text_util.blood` — pure Python-compatible text helpers (`truncate_chars`,
  `drop_last_chars`, `python_stem`, `python_repr`)
- `query.blood` — pure search, link extraction, note resolution, output rendering,
  and command argv builders
- `index.blood` — pure `_meta/vault-index.json` project parsing/matching and `stats` JSON
- `main.blood` — host wiring only (`std.sys.Fs`, `std.sys.Env`, `std.sys.Process`,
  `std.sys.Stdio`)
- `cli_tests.blood`, `query_tests.blood`, `index_tests.blood` — pure VM tests

## Commands

```
vault-query search <pattern> [--graphify] [-i|--ignore-case] [--max N]
vault-query project <name>
vault-query open <note> [--cat]
vault-query links <note>
vault-query graph <question...> [extra...]
vault-query gortex <task...> [extra...]
vault-query stats
```

## Environment

The Python source hardcoded some fleet paths. This port keeps env overrides for
all three locations with neutral fallbacks:

| Variable | Fallback | Meaning |
|---|---|---|
| `OBSIDIAN_VAULT` | `.` | Obsidian vault root |
| `GLOBAL_GRAPH` | `""` | Graphify global graph JSON path |
| `GORTEX_REPO` | `.` | Tracked repo for `gortex explore` (`cwd` + `--index`) |

`Path("")` in Python behaves as `.`, so the empty/default behavior aligns.

## Interface adaptations and parity gaps

- **Regex engine:** search uses `pkg/regex` with runtime budget and `(?i)` for
  `--ignore-case`. Patterns supported by Python `re` but refused by `pkg/regex`
  (backreferences, lookbehind, positive lookahead) print a stderr diagnostic and
  exit `1` instead of raising a Python traceback. Invalid patterns exit `1`.
- **Filesystem walk:** uses `std.fs_ops.walk_dir`, which is deterministic
  (name-sorted depth-first) and does not follow directory symlinks; Python
  `os.walk(..., followlinks=True)` had filesystem order and followed symlink
  directories. Skipped directories (`.obsidian`, `.git`, `.Trash`, and `Graphify`
  unless `--graphify`) are filtered by relative path component.
- **Path normalization:** target/hub/walk paths are normalized with
  `std.path.normalize`, which also folds `..`; Python `pathlib` did not fold `..`.
  `links` rejects a target outside the vault with a stderr message and exit `1`
  where Python raised `ValueError`.
- **Text decoding:** all reads use lossy UTF-8 decoding (`from_utf8_lossy`), like
  Python's `errors="replace"` in search/links. Python's strict `read_text()` in
  `project`/`open` would traceback on invalid UTF-8; this port decodes lossily.
- **Child processes:** `graph`/`gortex` inherit stdout/stderr and return the child
  exit status (`Code` exact; `Signal` maps to `128 + number`, capped at 1 when
  `number >= 128`; Python `subprocess.call` returned `-number`). Spawn failures
  print `vault-query: cannot run <program>` and exit `1`.
- **JSON index:** parsed with `std.json.Value`. Invalid JSON prints
  `vault-query: invalid vault index JSON` and exits `1` (Python traceback, exit
  `1`). Missing index is treated as `{}`. Project `aliases` supports JSON lists,
  strings, and booleans; scalar display uses Python `str()` spelling
  (`None`/`True`/`False`/number text). `stats` preserves object key order and
  number spellings, pretty-prints with 2 spaces, and escapes non-ASCII (matching
  `json.dumps(..., indent=2, ensure_ascii=True)` for typical index data; float
  formatting is the original JSON token rather than Python's re-serialization).
- **CLI parsing:** argparse-like subcommands, interspersed flags, `--`,
  long-option abbreviations, `-i`, `--max`/`--max=`, negative numeric values,
  help text, exit `2` on usage errors, and `vault-query` as the fixed program
  name in usage. Combined short flags (e.g. `-ii`) are not supported; Python
  `int()` underscore digit separators are not accepted in `--max`.
- **Errors:** Python used uncaught exceptions for some failures; this port
  returns exit `1` with a concise stderr message instead.
- **Validation:** Clang on the build host is 14, below Blood's Clang 16+
  native requirement, so `blood build` cannot link here. `blood check`,
  `blood lint`, and `blood test --engine vm` validate parsing, rendering,
  search, links, and index logic; `main.blood` host wiring is compile-checked
  only, not runtime-exercised.
