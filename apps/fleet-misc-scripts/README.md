# fleet_misc_scripts (Blood port)

Standalone Blood package (`fleet-misc-scripts/`, package `fleet_misc_scripts`, entry `fleet_misc_scripts.main`) porting three fleet utility scripts into one CLI:

| Original script | Blood subcommand |
|---|---|
| `bench-agents-md.py` | `bench-agents-md` |
| `migrate_to_pg.py` | `migrate-to-pg` |
| `consolidate-secrets.py` | `consolidate-secrets` |

All production code is Blood (`.blood` files). No Python or Bash source is embedded or generated. The PostgreSQL/SQLite work uses the first-party `pg` and `bsqlite` Blood packages (see `package.lock`), and `Process`/`sql`/HTTP-free host wiring lives in `main.blood`; pure parsing, SQL builders, JSON/env classification/merging, and report formatting are in separate modules and covered by VM tests.

## Files

- `package.blood`, `package.lock` — package manifest and pinned Blood dependencies (`bsqlite`, `pg` + `tls`/`tls.io` grants); caps `.Clock .Env .Fs .Net .Process .Random .Stdio`.
- `main.blood` — CLI dispatch and host wiring (`Fs`, `Env`, `Process`, `Clock`, `Stdio`, `Net`, `Dns`, `Poll`, `Random`, `TlsRoots`, `bsqlite`, `pg`).
- `shell.blood` — pure Python-compatible helpers: `shlex_split`/`shlex_quote`, line/split/strip, CSV field quoting, Python-style fixed/decimal formatting, ordered `EnvStore` (insertion order + update semantics).
- `bench.blood` — pure bench CLI parsing, task parsing, alternating condition order, CSV rendering, summary/delta formatting, verify predicate.
- `migrate.blood` — pure 58-column list, `NULL_WHEN_EMPTY` classification/cell normalization, SQL builders (`TRUNCATE`, `SELECT COUNT(*)`, batched `SELECT`, chunked parameterized `INSERT ... ON CONFLICT DO NOTHING`), PG env resolution, output lines.
- `json_util.blood` — ordered JSON tree preserving Python `json.loads` duplicate-key/order semantics plus a pure encoder matching `json.dumps(..., indent=2, ensure_ascii=True)`.
- `secrets.blood` — pure secret-name classification, dotenv/shell-export/systemd `Environment=` parsing, simple `${VAR}`/`$VAR` ref resolution, `shlex.quote` rendering, JSON config/profile rewrites, backup path/stamp helpers, CLI parsing.
- `*_tests.blood` — 37 pure VM tests (`shell_tests`, `bench_tests`, `migrate_tests`, `secrets_tests`).
- `README.md` — this file.

## Validate

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood lint
blood test --engine vm
```

Recorded results at handoff:

```text
$ blood check
ok: check

$ blood lint
ok: 0 lint findings

$ blood test --engine vm
ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0
```

Clang here is 14.0.0 while Blood native builds require Clang 16+, so validation is VM/check/lint only as directed. Host-effect functions (`main` and host helpers) are compile-checked by `blood check`; no test calls host effects.

## Usage

```sh
blood run fleet_misc_scripts.main -- --help
blood run fleet_misc_scripts.main -- bench-agents-md --agent "claude -p" --tasks tasks.txt --out bench-results.csv [--repo DIR] [--runs N] [--verify]
blood run fleet_misc_scripts.main -- migrate-to-pg [--sqlite PATH]
blood run fleet_misc_scripts.main -- consolidate-secrets [--home DIR]
```

Top-level `help`, `-h`, `--help` prints the subcommand list and exits 0. Malformed CLI input prints an error and exits 2; runtime/read/write failures exit 1. Successful commands exit 0.

### `bench-agents-md`

- Flags preserved: required `--agent` (shell-split like Python `shlex.split`), `--tasks`, `--out`; optional `--repo` (default scratch directory under `$TMPDIR` or `/tmp` named `bench-agents-md-<pid>-<ns>`, created with mkdir-all), `--runs` (default 1, non-negative integer), `--verify` (flag; runs the `pytest` CLI with `-q --no-header -o addopts=` in the scratch repo with a 120s timeout; the port invokes `pytest` directly rather than spawning a Python interpreter).
- Tasks file: one task per line, `strip()`ed, blank lines skipped.
- Pair order: for task index `i`, even tasks run `with-agents-md` then `without-agents-md`; odd tasks reverse order. All runs of a task use that task's order (same as source).
- Before each run, everything in the repo except `AGENTS.md` is removed; `with-agents-md` writes the fixture `AGENTS.md` (exact sample text), `without-agents-md` removes it. After the loop the repo contents are cleaned again except `AGENTS.md`.
- Agent invocation: fixed 300s timeout; captured stdout/stderr; elapsed wall seconds recorded with `round(..., 2)` (ties-to-even); output bytes = `stdout.len() + stderr.len()` (UTF-8 byte length of captured text). If the agent times out or fails to spawn, the port prints an error and exits 1 (the Python source raised `TimeoutExpired`/`OSError` uncaught).
- CSV: header `task,condition,run,wall_clock_s,output_bytes,verify`, CRLF line endings, Python `csv.writer` excel quoting, shortest float text for the rounded wall time.
- Summary printed to stdout with the same columns/padding/delta/verify lines:
  - `wrote N rows to OUT`
  - per-condition `n=`, `avg wall_clock=...s`, `avg output=...B`, optional `verify pass=p/n`
  - `delta time`/`delta output` signed one-decimal percent when both conditions exist and denominator > 0
  - `verify       : wp/wlen with vs np/nlen without` when `--verify` and both conditions exist.

### `migrate-to-pg`

**Security adaptation:** the source hardcoded an absolute SQLite path, a Tailscale host/IP, database, username, and plaintext password. The port carries none of those values. Connection parameters come from environment variables with neutral defaults; secret values are never printed or included in error messages.

PostgreSQL environment (first match wins, non-empty values only):

| Setting | Primary variable | Fallback(s) | Default / requirement |
|---|---|---|---|
| host | `MIGRATE_PG_HOST` | `PGHOST` | **required** |
| port | `MIGRATE_PG_PORT` | `PGPORT` | `5432`; must be `1..65535` |
| database | `MIGRATE_PG_DATABASE` | `MIGRATE_PG_DB`, `PGDATABASE` | **required** |
| user | `MIGRATE_PG_USER` | `PGUSER` | **required** |
| password | `MIGRATE_PG_PASSWORD` | `PGPASSWORD` | optional (empty string) |

SQLite source path precedence: `--sqlite PATH` / `--sqlite=PATH`, then `MIGRATE_SQLITE_PATH`, then `$HOME/scrape/leads.db`, then `./scrape/leads.db` when `$HOME` is unset/empty.

Behavior preserved:

- Reads 58 columns in the original order (the source comment says 55, but its list literally has 58 columns; the port mirrors the actual 58).
- Opens SQLite read-only with `bsqlite.Database.open`, prints `Connecting to SQLite: ...`, counts `SELECT COUNT(*) FROM leads`, prints `Total leads in SQLite: N`.
- Connects with `pg.Config` (default `sslmode: .Prefer`), prints `Connecting to PG: host/db`, executes `TRUNCATE TABLE leads`.
- Reads `SELECT * FROM leads LIMIT 5000 OFFSET <offset>`, applies the source `NULL_WHEN_EMPTY` rule (`score`, `is_hot_lead`, `is_hot_lead_v2`, `aws_conv_score`, `cluster_label`, `cluster_label_new`, `ml_score`, `ensemble_score`, `ensemble_score_v2`, `conversion_probability`: empty string/None → SQL NULL; empty text in other columns stays `""`), and inserts with `INSERT INTO leads (<58 columns>) VALUES (...) ON CONFLICT (hash) DO NOTHING`.
- Prints `  Migrated <offset>/<total> (<pct>%)` after each committed 5000-row batch (integer floor percentage), then verifies count with `SELECT COUNT(*) FROM leads` and prints `\n✅ Migration complete. PG has N leads.`.

Practical adaptations / gaps:

- **Parameterized chunks instead of psycopg2 `execute_values` text composition:** `execute_values(template=None)` pastes literal tuples; the port uses bound `$1..$N` parameters for safety. PostgreSQL's extended protocol caps bound parameters at 32767 (`PG_MAX_PARAMS`), so the port inserts each source batch in chunks of `32767 / 58 = 564` rows (SQL builder `insert_chunk_sql`). Semantics (`ON CONFLICT (hash) DO NOTHING`) are unchanged.
- **Transaction boundary:** the port wraps each 5000-row read batch's chunk inserts in explicit `BEGIN`/`COMMIT` (matching source per-batch commits). `TRUNCATE TABLE leads` is executed before that in autocommit mode; the Python source effectively committed `TRUNCATE` with the first batch commit and rolled it back on close if there were zero rows. Both truncate the table before migration in the normal non-empty case.
- **Type adaptation:** SQLite `INTEGER` → decimal text parameter, `REAL` → shortest text parameter, `TEXT` → UTF-8 text parameter, `NULL` → `pg.Param.null()`, `BLOB` → `pg.Bytea` parameter (`BYTEA`). Source relied on psycopg2 adapters; PostgreSQL column types must accept the text casts (same as psycopg2's literal adaptation for numbers/text). Non-finite floats are not specially handled.
- **No SSL mode override flag:** default `pg.SslMode.Prefer`. Add env-driven sslmode if your deployment requires `disable`/`require`/`verify-full`.
- Direct `bsqlite`/`pg` use (rather than the `sql` facade) is deliberate: the migration needs dynamic access to all 58 columns and raw per-row typed values while preserving the source's column-driven `NULL_WHEN_EMPTY` rule.
- PG connection/TLS uses Blood's pre-alpha/unaudited crypto (`pkg/pg`, `pkg/tls`); do not treat this as production-hardened crypto.

### `consolidate-secrets`

**Security adaptation:** the source hardcoded a personal home directory and printed nothing. The port resolves home from `--home DIR` / `--home=DIR`, else non-empty `$HOME`, else `.`; all paths are derived from that root. It never prints secret values, and all error messages contain only paths/labels. Master `.env` keeps the source header and 0600 permissions; backups are `<path>.pre-secret-migration-<UTC-stamp>` with 0600 mode.

Behavior preserved:

- Parses `~/.env`, `~/.bashrc` secret `export` lines, `~/.openclaw/.env`, `~/.openclaw/gateway.systemd.env`, and `~/.config/systemd/user/openclaw-gateway.service` secret `Environment=` fields. Secret name regex matches case-insensitive `KEY|TOKEN|SECRET|PASSWORD|PRIVATE|CREDENTIAL|API_CX`; value parsing uses the Python `shlex.split` single-token rule with stripped-quote fallback.
- Sanitizes `.bashrc` by removing secret export lines; sanitizes the systemd unit by removing `Environment=` lines containing secrets and inserting `EnvironmentFile=-<home>/.env` after `[Service]` (or appending when absent; existing exact marker not duplicated). Writes `.bashrc` and unit with mode 0644.
- Parses `~/.openclaw/openclaw.json`: extracts secret-named string values in `env.vars` and `env`, replaces them with `${NAME}` refs, moves `gateway.auth.token` to `OPENCLAW_GATEWAY_TOKEN` + `${OPENCLAW_GATEWAY_TOKEN}`, removes `mcp.servers.composio` and `mcp.servers.n8n`, and ensures `secrets.providers.default = {"source":"env"}` (setdefault semantics; also inserts `env`, `env.vars`, `gateway`, `gateway.auth`, `mcp`, `mcp.servers`, `secrets`, `secrets.providers` when absent, like the Python `setdefault` chain).
- Processes `~/.openclaw/agents/*/agent/auth-profiles.json`: maps provider (field or profile-id prefix before `:`) through `deepseek → DEEPSEEK_API_KEY`, `github-copilot → GITHUB_COPILOT_TOKEN`, `groq → GROQ_API_KEY`, `openrouter → OPENROUTER_API_KEY`, `sambanova → SAMBANOVA_API_KEY`; non-empty string `key`/`token` become env values via setdefault (existing values kept), fields are popped, and `keyRef`/`tokenRef` (`{source:"env", provider:"default", id: envName}`) are added.
- Resolves simple `$NAME`/`${NAME}`/`${NAME`/`$NAME}` refs in values for up to 3 passes exactly like the source regex loop.
- Backs up existing non-symlink inputs before writing, writes `~/.env` sorted by key with `shlex.quote` values and 0600 mode, rewrites sanitized bashrc/unit/config/profiles, writes both openclaw env files as `# Secrets moved to <home>/.env\n` (0600), and prints exactly `Migrated N environment variables and P agent auth stores; values were not printed.`

Adaptations / gaps:

- **JSON formatting:** implemented a pure encoder matching Python `json.dumps(..., indent=2, ensure_ascii=True)`: ordered keys, exact number text, escaped control/non-ASCII (`\uXXXX` lowercase, surrogate pairs), empty `{}`/`[]` inline, trailing newline added by callers.
- **Required inputs:** like the source, `.bashrc`, the gateway unit, and `openclaw.json` are required to read (missing/invalid UTF-8 fails cleanly instead of Python traceback); `.env`, `.openclaw/.env`, `.openclaw/gateway.systemd.env` are optional. Symlinked inputs are skipped for backup (source behavior).
- **Backup fidelity:** backups copy bytes atomically with mode 0600; `shutil.copy2` metadata (mtime/ownership) is not preserved. Directories for rewritten files are created as needed (`mkdir -p`).
- **Mode precision:** atomic staging uses `std.sys.AtomicFile` with create mode 0600/0644 (subject to process umask), rather than `chmod` after `mkstemp`; typical umask 022 yields the exact intended modes.
- **Profile discovery order:** agent directories are sorted by name for deterministic processing instead of filesystem `glob` order; output count is unchanged.
- **Message paths:** `EnvironmentFile=-...` marker and `# Secrets moved to ...` header use the resolved home path instead of the original literal personal path, satisfying the no-personal-absolute-paths requirement.
- **`provider` truthiness edge:** a non-string truthy JSON `provider` value falls back to the profile-id prefix in the port, whereas Python would treat the non-string as a provider name and skip the known-provider map. Normal configs use strings.

## Security notes

- Source scripts contained plaintext production credentials/hosts; none were copied into this package, tests, README, or outputs. All PG values in tests are fake literals and asserted not to leak into errors/rewritten JSON.
- Checked with grep: no source host/IP/DB/user/password strings, no personal absolute home-path literals, no `python3 -c`/shebang invocation patterns in `.blood` files.
- `migrate-to-pg` requires explicit PG host/database/user env vars and never prints `PGPASSWORD`/`MIGRATE_PG_PASSWORD`; `pg.Config`'s own `Show` redacts passwords. Connection errors are reported with target host/db only.
- `consolidate-secrets` never logs values; only counts and generic errors. Master env and backups are created 0600; `.bashrc`/systemd unit 0644.
- Host service tests are intentionally absent because VM tests refuse host effects; main host wiring is compile-gated by `blood check`.
