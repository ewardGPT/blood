# fleet-warren-ops

Blood port of three fleet Warren operations scripts:
`warren-auto-merge.py`, `warren-factory-report.py`, and `warren-maintenance.py`.

Standalone package in kebab-case directory `fleet-warren-ops`, package name
`fleet_warren_ops`, entry `fleet_warren_ops.main`.

## Files

- `package.blood` — package manifest (`http` dependency, caps, grants).
- `package.lock` — pinned dependency graph for the standalone package.
- `cli.blood` — combined CLI parser, command enum, and help text (pure).
- `config.blood` — `.env` token parsing, token validation, neutral env/default config resolution (pure).
- `text_utils.blood` — Python-compatible char prefix/suffix, padding, and Python string repr helpers (pure).
- `auto_merge.blood` — mechanical PR predicate, GitHub/Warren request builders, API response parsers, output lines, HTTP error phrasing (pure).
- `factory_report.blood` — SQL builders, docker/python query code and argv builders, report row parsing, text and JSON formatters (pure).
- `maintenance.blood` — retention Python script builder, container command argv/builders, shell quoting, maintenance output formatter (pure).
- `main.blood` — host wiring (`std.sys.Host`, `http.Client`, `Process`, env, stdio). Compile-checked only on this host.
- `*_tests.blood` — pure VM tests (58 tests) for arg parsing, env/config parsing, safety rules, request/SQL/command construction, JSON parsing, report formatters, and maintenance output assembly.

## Usage

```sh
fleet-warren-ops auto-merge
fleet-warren-ops factory-report [--days N] [--json]
fleet-warren-ops maintenance
fleet-warren-ops --help
```

### Environment overrides

No personal absolute paths are hardcoded. Defaults preserve the original behavior
when run against the standard Warren layout:

| Variable | Default | Meaning |
|---|---|---|
| `WARREN_ENV_FILE` | `$HOME/warren/.env` | path to the file containing `GITHUB_TOKEN` and `WARREN_API_TOKEN` |
| `WARREN_REPO` | `ewardGPT/warren` | GitHub `owner/name` repository |
| `WARREN_GITHUB_API` | `https://api.github.com` | GitHub API base URL |
| `WARREN_API_URL` | `http://localhost:8084` | local Warren HTTP API base |
| `WARREN_PROJECT_ID` | `prj_j0skmpa5caac` | Warren project refreshed after a mechanical merge |
| `WARREN_CONTAINER` | `warren` | docker container name |
| `WARREN_DB_PATH` | `/data/warren.db` | SQLite path **inside** the Warren container |
| `WARREN_BURROW_ARCHIVE` | `/data/burrow/archive` | burrow archive directory inside the container |
| `WARREN_DATA_DIR` | `/data` | data directory inside the container for the disk check |

`/data/...` defaults refer to paths inside the Warren container, not host paths.

## Interface adaptations

- **Combined CLI:** the three standalone Python scripts are exposed as subcommands of
  one binary. No arguments or `--help`/`-h`/`help` print usage and exit `0`.
  Usage/unknown-flag errors print to stderr and exit `2`. Extra arguments to
  `auto-merge` or `maintenance` are rejected (the originals ignored argv).
- **`factory-report` flags:** `--days N`, `--days=N`, and `--json` in any order are
  accepted; repeated `--days` takes the last value. Unknown arguments are rejected
  with exit `2` (the original ignored unknown argv), and invalid/missing `--days`
  exits `2` with a concise diagnostic (the original raised and exited `1`).
  `--days` accepts optional surrounding whitespace and a leading `+`/`-`; Python
  underscore digit separators are not accepted.
- **Env file path:** hardcoded `/home/.../warren/.env` is replaced by
  `WARREN_ENV_FILE`, defaulting to `$HOME/warren/.env` (or relative `warren/.env`
  when `HOME` is unset). Token parsing intentionally preserves the original loose
  semantics: any line containing `GITHUB_TOKEN`/`WARREN_API_TOKEN` and `=`, value
  after the first `=`, trimmed, last match wins, quotes not stripped.
- **HTTP client:** `auto-merge` uses the Blood `http` package (`Dep { name: "http",
  source: .Blood }`) with `ClientFetch` configured `allow_http: true` and
  `allow_private_ips: true` so the local Warren refresh URL works (the original
  `urllib` had no such restriction). GitHub requests use the same method/path/body
  and 60s timeout; refresh uses POST with a 120s timeout. Non-2xx GitHub API errors
  are reported as `HTTP Error <status>: <reason>` (common Python reason phrases);
  transport/client errors are rendered via `http.ClientError` `Show`. Failure
  diagnostics are concise stderr messages instead of Python tracebacks.
- **Auto-merge output/exit parity:** still silent when no mechanical PRs exist,
  prints `merged PR #<n> (<title>) sha <8>` for each merge, `PR #<n> merge failed: ...`
  on per-PR merge failure (continues), and `project refreshed` or `refresh failed: ...`
  after at least one merged PR. Missing env file/tokens, list/files API failures,
  and malformed list/files payloads exit `1`; merge failures/refresh failures do not
  change a successful exit `0`. Merge bodies are valid JSON with the same keys and
  squash method; non-ASCII titles may be emitted as UTF-8 rather than
  `\uXXXX`-escaped (server-equivalent).
- **Factory report / maintenance container commands:** still run through
  `docker exec <container> ...` with `Process.run_status` and the original
  timeouts (60s per factory query, 600s retention, 300s archive purge, 60s disk
  check). Factory SQL is embedded into a `python3 -c` invocation; maintenance
  retention now passes its Python script via `python3 -c <code>` instead of
  feeding stdin (`docker exec -i ... python3`).
- **Factory report formatting:** text output matches the Python f-strings exactly
  (including padding, `:.1f`/`:.3f`/`:.0f` ties-to-even formatting, blank lines, and
  the dead-but-executed station cycle query in JSON mode being omitted from JSON as
  in the original). JSON output uses `std.json` pretty printing with `indent: 1`
  and `escape_non_ascii: true`, matching `json.dumps(..., indent=1)` for numbers,
  key order, empty collections, and Unicode escaping. On docker nonzero exit the
  original `[{"error": stderr.strip()[:200]}]` row is preserved; JSON mode prints it
  and exits `0`. In text mode missing required fields return a concise error and
  exit `1` instead of a Python traceback after partial output.
- **Maintenance output:** output is still `" | "`-joined trimmed retention (only
  when `events_pruned=` is present and not `events_pruned=0`), optional
  `retention_error: <last 120 chars>` when the trimmed 200-char stderr excerpt
  contains `Traceback`, trimmed archive stdout, and trimmed disk stdout. Command
  timeouts/spawn errors exit `1` with a concise message instead of a traceback;
  nonzero container exit codes are tolerated just like `subprocess.run` without
  `check=True`. Configurable container paths are shell-quoted when they contain
  unsafe characters; defaults produce byte-identical shell commands to the original.

## Safety gaps / intentional fidelity limits

- **PR file pagination (preserved):** `GET /pulls/<n>/files` keeps the original
  default page size (no `per_page`/pagination). A PR with more than 30 changed files
  could have a non-`.seeds/` file beyond the first page and still look mechanical.
  An empty file list also passes the original predicate (`all([]) == True`).
- **Merge gating (preserved):** the only checks are the `chore(warren): ` title
  prefix and changed filenames under `.seeds/`. No author allowlist, base branch,
  required status checks, review state, draft check, or mergeability check is added.
- **Token and network handling:** tokens are read from a plain `.env`-style file and
  sent as Bearer headers; they are never printed, but the file path and API base
  URLs are env-overridable, so a redirected API/URL receives the tokens. Cleartext
  HTTP and private IPs are allowed for the local Warren refresh call (matching
  unrestricted `urllib`). Blood's `http`/TLS stack is pre-alpha/unaudited.
- **Error rows vs text mode:** when docker fails, JSON mode preserves the original
  error-row arrays and exit `0`; text mode exits `1` with a concise missing-field
  error (no partial summary) rather than Python's partial output plus traceback.
- **Destructive maintenance (preserved):** retention deletes event rows in up to
  200 batches of 5000 with WAL checkpoints and purges archive directories older than
  3 days with `find ... -exec rm -rf {} +`. Env overrides can redirect those paths
  inside the container. There is no dry-run or confirmation; the disk check only
  reports usage/free space and never alerts or fails the command.
- **Factory report days interpolation:** `--days` is parsed as a signed integer and
  interpolated the same way as the original f-string, including negative values
  producing `--N days` SQL text (SQLite then sees the original-style invalid error
  path rather than injection).
- **Host execution not runtime-tested here:** this environment has Clang 14, below
  Blood's Clang 16+ native requirement, so VM tests cover pure logic only; HTTP,
  docker, filesystem/env, and stdio host wiring is compile-checked via
  `blood check` but not executed.

## Workspace integration note

This directory is standalone: `package.blood` uses `source: .Blood` for `http` and
carries its own `grants`. To add it as a member of a Blood workspace:

1. Change the `http` dependency in `package.blood` to a workspace member form
   (`Dep { name: "http", caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }`,
   dropping `source: .Blood`).
2. Move/copy the three `Grant` entries (or keep them in the member manifest if
   accepted by your workspace version; workspace manifests normally own grants).
3. Keep `caps` including `.Tty` because `main` uses `needs { std.sys.Host }`.
4. If the workspace uses its own pinned `package.lock`, run `blood pkg lock` there
   instead of keeping this standalone lock.

## Validation

Run from `/tmp/opencode/ports/fleet-warren-ops` with `~/.blood/bin` on `PATH`:

```sh
blood check
blood lint
blood test --engine vm
```

Observed results:

```text
ok: check
ok: 0 lint findings
ok listed=0 picked=58 executed=58 passed=58 failed=0 skipped=0 refused=0
```
