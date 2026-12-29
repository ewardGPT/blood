# fleet-sd-run

Blood port of the fleet `sd-run` Bash script: drives one seeds issue through Warren
with admission checks, dispatch (`POST /runs`), wait/poll, mulch recording, and
`--reconcile` closure of seeds whose run PR merged.

Standalone package in kebab-case directory `fleet-sd-run`, package name
`fleet_sd_run`, entry `fleet_sd_run.main`.

## Files

- `package.blood` — manifest (`http` dependency, caps, grants).
- `package.lock` — pinned dependency graph (shared `http` closure).
- `cli.blood` — CLI defaults, flag parser, `CliResult`, help text (pure).
- `config.blood` — neutral env/path resolution, `.env` token parsing, seed-prefix
  project mapping, POSIX log dirname (pure).
- `workflow.blood` — seed/status/run-id JSON parsing, admission decisions, prompt
  composition, dispatch payload encoding, output/log/mulch formatting, SQL and
  external argv builders, reconcile row/action planning (pure).
- `main.blood` — host wiring: `std.sys.Host`, `Process` for `sd`/`gh`/`ml`/`sudo
  sqlite3`, `pkg/http` `ClientFetch`, append-only log file, wait loop, reconcile.
- `cli_tests.blood`, `config_tests.blood`, `workflow_tests.blood` — 42 pure VM tests.

## Usage

```sh
fleet-sd-run <seed-id> [--agent NAME] [--project prj_id] [--max-cost-usd N]
             [--provider NAME] [--model NAME] [--prompt TEXT]
             [--no-wait] [--timeout SECONDS] [--dry-run]
fleet-sd-run --reconcile [--apply] [--limit N]
fleet-sd-run --help
```

Defaults match the original: agent `pi-bridge`, max cost `2`, timeout `1800`,
limit `25`, wait enabled, dry-run/apply off. Seed positions take the last positional
value, and repeated value flags take the last value.

## Environment overrides and neutral defaults

No personal absolute paths are hardcoded. Empty env vars count as unset (matching
`${VAR:-default}`).

| Variable | Default | Meaning |
|---|---|---|
| `WARREN_API_URL` | `http://127.0.0.1:8084` | Warren HTTP API base |
| `WARREN_ENV_FILE` | `$HOME/warren/.env` | file containing `WARREN_API_TOKEN=` |
| `WARREN_DB` | `$HOME/warren/data/warren.db` | Warren SQLite file read via `sudo -n sqlite3 -readonly` |
| `SD_RUN_LOG` | `$HOME/logs/sd-run.log` | append-only dispatch/outcome log |
| `SD_RUN_REPO` | `$HOME` | preserved override; original also set but never read it |

The original `WARREN_DB` default pointed into a Docker volume under `/var/lib/docker`;
point `WARREN_DB` at that path (or mount the volume elsewhere) when running against a
containerized Warren. When `HOME` is unset, defaults become relative paths
(`warren/.env`, `warren/data/warren.db`, `logs/sd-run.log`, and `.` for repo root).

## Interface adaptations

- **Help output:** prints the original header/usage/examples (without hardcoded host
  paths) plus an env-override table; exits `0`. Unknown flags print
  `sd-run: unknown flag <flag>` to stderr and exit `1`.
- **Flag errors:** missing value for a value flag prints `sd-run: missing value for
  --flag` and exits `1` (original Bash exited `1` on an unbound `$2`). Value flags still
  consume the next token even if it looks like a flag.
- **No temp file:** the original wrote `/tmp/sd-run-seed.json`; this port parses
  `sd show --json` stdout in memory.
- **HTTP dispatch:** uses `pkg/http` `ClientFetch` with `allow_http: true`,
  `allow_private_ips: true`, `total_ms: 60_000`, `POST <base>/runs`,
  `Authorization: Bearer <token>`, `Content-Type: application/json`, same key order and
  keys (`agent`, `project`, `prompt`, `seedId`, `maxCostUsd`, `trigger: "cli"`, plus
  optional `providerOverride`/`modelOverride` only when non-empty). JSON encoding is
  compact UTF-8 (`std.json`) rather than Python's spaced/ASCII-escaped `json.dumps`;
  it is semantically equivalent. Non-2xx responses are not rejected (same as `curl`
  without `-f`): the body is parsed for a run id, else the first 300 bytes are reported.
  Transport failures report the `http.ClientError` text after `dispatch request failed:`.
- **Payload validation timing:** `--max-cost-usd` is parsed only after dry-run/token
  checks, matching the original ordering; invalid values (including non-finite
  `nan`/`inf`) die with `sd-run: invalid --max-cost-usd value: <raw>` and exit `1`
  instead of producing a Python error/empty body. `maxCostUsd` uses serde-style shortest
  float output (`2.0`, `0.5`).
- **Token parsing:** same loose rules as `grep -m1 '^WARREN_API_TOKEN=' | cut -d= -f2- |
  tr -d '"'"'"'`: first matching line, text after first `=`, all single/double quotes
  removed, no whitespace trimming. Missing env file and empty/absent token produce the
  original `missing <path>` / `no WARREN_API_TOKEN in <path>` errors.
- **DB access:** uses `Process` with `sudo -n sqlite3 -readonly <WARREN_DB> <sql>` to
  preserve the original privileged read-only access path (rather than opening the file
  with `bsqlite`). Query failures/spawn failures become empty output as in the original
  (`2>/dev/null`).
- **SQL safety:** seed/run ids are SQL-quoted (`'` doubled) instead of raw string
  interpolation; LIMIT accepts only unsigned decimal text (`parse_limit`). An invalid
  `--limit` is treated like the original SQL error: no rows, prints `sd-run: no
  seed-linked PRs to reconcile`, exits `0`.
- **Timeout validation:** `--timeout` must be unsigned decimal seconds when waiting; an
  invalid value dies with `sd-run: invalid --timeout value: <raw>` after dispatch/log
  instead of a Bash arithmetic error. `--no-wait` and `--dry-run` never evaluate it.
- **Wait/poll:** queries `state` every 15s via the SQLite CLI; terminal states are
  `succeeded|failed|cancelled`; timeout reports the last observed state and sets
  `timeout`; then reads `coalesce(pr_url,'')` and `coalesce(failure_reason,'')` and
  formats/logs the outcome exactly as the original.
- **Logging:** creates parent directories and appends UTC
  `YYYY-MM-DDTHH:MM:SSZ <message>` lines through `std.sys.Fs` (`OpenHow.Append`) with
  the `std.time` UTC formatter.
- **Mulch recording:** `ml record task-log ...` on success; on failure/timeout both
  `ml record task-log ...` and `ml record patterns ...` run with the exact original
  descriptions/resolutions; exit statuses/output are ignored like `|| true`.
- **Reconcile:** `--reconcile` runs before the seed-required check; queries distinct
  `(seed_id, pr_url)` rows ordered by latest `started_at`, prints
  `checking N seed-linked PRs`, skips rows whose seed is not `open` or whose
  `gh pr view --jq` state does not start with `MERGED`, prints
  `would close ... merged <mergedAt>` or `closed ...` / `FAILED to close ...` stderr,
  counts attempted actions (including close failures), and prints the original dry-run
  footer. Exits `0` even if closes fail (preserved).
- **Broken pipes:** calls `std.sys.Process.ignore_sigpipe()` and writes stdout through
  `write_out_or_broken_pipe`; write errors are ignored rather than crashing.

## Safety gaps / intentional fidelity limits

- **Token and transport:** the API token is read from a plaintext env file and sent as a
  Bearer header to `WARREN_API_URL`; cleartext HTTP and private IPs are allowed for the
  local Warren endpoint, so a redirected URL or network observer can see the token.
  Blood's `pkg/http` TLS/crypto is pre-alpha and unaudited.
- **Command/PATH trust:** `sudo`, `sqlite3`, `sd`, `gh`, and `ml` are resolved from
  `PATH`; a hostile `PATH` can intercept arguments (including the Bearer token only in
  the in-process HTTP path; subprocesses do not receive the token). SQL still goes
  through the `sqlite3` CLI rather than parameter binding; identifiers are quoted, not
  bound.
- **Non-atomic admission:** admission checks (seed status, live runs, unmerged PRs,
  open PR search) are separate reads with no transaction/lock against concurrent
  `sd-run` invocations. `gh search prs` failures (including missing `gh`) are silently
  treated as no open PR, and only the first 5 results are requested, so an open PR can
  be missed — both inherited from the original duplicate-PR gate.
- **Silent reconcile skips:** `sd show`/`gh pr view` failures or malformed JSON make a
  row look non-open/unmerged and are skipped; `sd close` failures still return exit `0`.
  Seed status and PR state can change between check and close (TOCTOU).
- **Best-effort records/logs:** mulch record failures, log directory/write failures,
  and missing `ml` are ignored. A failed mkdir no longer prints a shell diagnostic.
- **Prompt content:** seed title/design/acceptance and `--prompt` are interpolated
  verbatim into the dispatched prompt; there is no sanitization (intentional, the seed
  text is the work order). Non-string JSON fields use Python-like scalar conversion
  (containers fall back to compact JSON rather than Python `repr`).
- **Polling latency:** timeout is checked after each SQLite query and before sleeping
  15s; shutdown can overshoot the deadline by one poll interval (original behavior).

## Validation

Run from `/tmp/opencode/ports/fleet-sd-run`:

```sh
blood check
# ok: check

blood lint
# ok: 0 lint findings

blood test --engine vm
# ok listed=0 picked=42 executed=42 passed=42 failed=0 skipped=0 refused=0
```

Clang on this host is 14 (Blood requires Clang 16+), so native compilation and host
wiring were compile-checked with `blood check` only; all pure logic is exercised by VM
tests, and host-effect tests were intentionally not added because the VM refuses them.
