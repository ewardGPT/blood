# fleet-templates (Blood port)

Standalone Blood package `fleet_templates` (kebab-case directory `fleet-templates`) porting the five Warren template scripts:

| Original script | Blood subcommand |
|---|---|
| `scripts/validate-templates.py` | `fleet-templates validate` |
| `scripts/template-drift.py` | `fleet-templates drift` |
| `scripts/select-template.py` | `fleet-templates select` |
| `scripts/template-stats.py` | `fleet-templates stats` |
| `scripts/template-score.py` | `fleet-templates score` |

All production code is Blood (`.blood` only); there is no Python or Bash implementation. Pure parsing, validation, drift, token scoring, stats, median and tier logic live in library files and are tested on the VM; `main.blood` is a thin host wiring layer for `Fs`, `Env`, `Clock` and `Stdio`.

## Build / validate

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood lint
blood test --engine vm
```

`main()` and the host filesystem/clock/stdio paths are compile-checked with `blood check`; the test suite exercises pure functions only because host effects are unavailable on the VM engine.

## Usage

```sh
fleet-templates validate [--root DIR]
fleet-templates drift [--root DIR] [--max-age-days N]
fleet-templates select [--root DIR] "<task description>"   # or pipe stdin
fleet-templates stats [--root DIR]
fleet-templates score [--root DIR] [--apply]
fleet-templates --help | --version
```

`--root DIR` defaults to `.` and is joined with `templates/`, `.mulch/expertise/task-log.jsonl`, and `.seeds/issues.jsonl` exactly like the scripts joined their repository root. `--root=DIR` is also accepted.

## Interface adaptations

- **Repository root:** the Python scripts derived the repo root from their own script path (`PATH/../..`), and `validate-templates.py` took an optional positional root. The port uses `--root DIR` (default `.`) uniformly for all five subcommands; this avoids depending on where the binary lives.
- **One CLI binary:** the five scripts are subcommands of `fleet-templates`. The `select` empty-input usage line names `fleet-templates select` instead of `select-template.py`.
- **Errors:** a missing registry in `drift`/`select`/`stats`/`score` prints an error to stderr and exits `2` (the Python scripts raised an uncaught exception / exited non-zero). `validate` still warns on a missing registry and continues.
- **Path spelling:** with `--root .`, `join_path` follows `os.path.join`, so paths such as `./templates/skills/...` carry the `./` prefix in validation failure messages.
- **Host wrappers:** `validate` checks directory entries via `std.sys.Fs`; `drift` reads `stat.modified` and `std.sys.Clock.wall()` instead of `os.path.getmtime` / `timezone.utc`; `stats`/`score` skip malformed JSONL lines as the Python loaders did. File age checks skip the age when the directory exists but `SKILL.md` cannot be stat'ed (the Python script would raise).
- **Timestamps:** seed durations parse RFC 3339 timestamps (including `Z`, numeric offsets, and fractional seconds) and additionally tolerate a space date/time separator or missing offset by treating them as UTC; invalid timestamps skip the row as in the Python `ValueError` path.
- **JSON `str()` for telemetry fields:** scalar JSON values match Python `str()` (`True`/`False`/`None`, number spelling). Nested arrays/objects in task-log/seed text fields use compact JSON text rather than Python's repr; these fields are strings in the fleet data.
- **Score parity quirk:** `template-score.py` computes `hours = [r[3] for r in []]` (always empty), so its main report always feeds an empty duration list to `quality_score` and uses the `0.5` speed default. The port preserves that behavior; `quality_score` itself still supports non-empty hour lists and is tested for them.
- **`--apply`:** writes updated registry pretty JSON with two-space indentation, trailing newline, updated `tier` and `updated_at` (UTC ISO-8601 with microseconds, matching `datetime.now(timezone.utc).isoformat()`), using an atomic-ish whole-file write.

## Output formats preserved

- `validate`: `WARN: ...`, `FAIL: ...`, then `<failures> failures, <warnings> warnings`; exit `1` on failures.
- `drift`: `DRIFT: ...` lines then `<n> template(s) flagged` (exit `1`) or `no template drift detected`.
- `select`: right-aligned 3-wide score, two spaces, id, `(<kind>)`, path; sorted by score descending then id descending; exit `0`.
- `stats`: fixed-width table (`template` 14, `runs` 5, `pass` 5, `fail` 5, `pass%` 6, `median hrs` 11) and unlinked task-log note.
- `score`: fixed-width table, recommended changes list, dry-run note or applied line; no-change note when tiers are stable.

## Files

- `package.blood` — package manifest
- `main.blood` — CLI entrypoint and thin host wiring
- `cli.blood` — argument parsing
- `util.blood`, `frontmatter.blood`, `registry.blood` — shared pure helpers and JSON/frontmatter parsing
- `validate.blood`, `drift.blood`, `select.blood`, `stats.blood`, `score.blood` — subcommand logic
- `*_tests.blood` — VM tests for pure logic (49 tests)
