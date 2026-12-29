# fleet-ops-shell

Blood port of ten fleet operations shell scripts, shipped as one standalone
package (`fleet_ops_shell`, entry `fleet_ops_shell.main`). Pure planning,
argument parsing, classification, and output/report formatting live in
side-effect-free `.blood` modules with VM tests; host execution lives in
`main.blood` and is compile-checked only.

## Commands

Each original script maps to a subcommand; `.sh`-suffixed names are also accepted.

| Subcommand | Source script |
|---|---|
| `warren-health` | `warren-health` |
| `warren-backup` | `warren-backup.sh` |
| `warren-deploy` | `warren-deploy.sh` |
| `warren-restart` | `warren-restart.sh` |
| `warren-watchdog` | `warren-watchdog.sh` |
| `warren-upgrade-upstream` | `warren-upgrade-upstream.sh` |
| `docktest` | `docktest.sh` |
| `evalh-docker` | `evalh-docker.sh` |
| `backup-to-proxmox` | `backup_to_proxmox.sh` |
| `audit-git-repos` | `audit_git_repos.sh` |

Top-level `--help`, `-h`, `help`, `--version`, `-V` are added. Unknown commands
exit 2; missing arguments where the original used `${1:?Usage...}` exit 1 after
printing the original usage line.

## Files

- `cli.blood` — top-level command dispatch, aliases, help text.
- `util.blood` — pure path/text/numeric/argv formatting helpers.
- `health.blood` — Warren run-health thresholds, trigger classification,
  condition transitions, SNS message and JSON snapshot formatting.
- `backup.blood` — Warren backup paths, docker/gzip/du plans, retention planning.
- `deploy.blood` — Warren deploy git/docker/compose/curl plans and loop output.
- `restart.blood` — Warren container flag reconstruction and dry-run rendering.
- `watchdog.blood` — health/container probe plans and alert lines.
- `upgrade.blood` — upstream clone/build/recreate plans and output.
- `docktest.blood`, `evalh.blood` — Docker wrappers, arg defaults, argv/echo lines.
- `proxmox.blood` — Proxmox rsync/ssh plan construction.
- `audit.blood` — repo discovery/classification and table/CSV/JSON rendering.
- `main.blood` — host wiring (`Env`, `Fs`, `Process`, `Clock`, `Stdio`).
- `cli_argv_tests.blood`, `health_tests.blood`, `audit_tests.blood` — pure VM tests.

## Environment and path adaptations

No personal home path is baked in. `$HOME` supplies home-derived paths; each
home-derived value accepts an env override and a neutral fallback when `HOME`
is unset (`/tmp` for state/log/build roots, `.`-relative only where the
original needed cwd semantics).

Original env variables and defaults are preserved unless noted:

- **warren-health**: preserves `WARREN_DB`, `WARREN_CONTAINER`,
  `WARREN_HEALTH_STATE`, `WARREN_HEALTH_LOG`, `WARREN_HEALTH_TOPIC`,
  `AWS_REGION`, `WINDOW_MIN`, `NS_THRESHOLD`, `FAIL_RATIO_THRESHOLD`,
  `FAIL_MIN_RUNS`, `STUCK_MIN`; same `--window-min`, `--dry-run`, `--quiet`,
  `--self-test`, `-h/--help` flags. State/log defaults are
  `$HOME/.local/state/warren-health.state` and `$HOME/logs/warren-health.log`
  (`/tmp/...` if `HOME` unset). `--window-min` is validated as an unsigned
  integer and errors exit 2. Inputs missing/invalid env numbers fall back to
  the original defaults. The `--self-test` message says the check came from
  `fleet-ops-shell warren-health` instead of the personal bin path.
- **warren-backup**: `WARREN_BACKUP_DEST` defaults to `$HOME/backups/warren`
  instead of a fixed home path. Added overrides:
  `WARREN_CONTAINER` (`warren`), `WARREN_IMAGE` (`warren:local`),
  `WARREN_DB_CONTAINER` (`/data/warren.db`), `WARREN_BACKUP_KEEP` (3).
- **warren-deploy**: added overrides `WARREN_DEPLOY_BUILD`
  (`/tmp/warren-deploy`), `WARREN_FORK_URL`
  (`https://github.com/ewardGPT/warren.git`), `WARREN_DIR` (`$HOME/warren`,
  replacing a fixed home path), `WARREN_IMAGE` (`warren:local`),
  `WARREN_HEALTH_URL` (`http://localhost:8084/healthz`),
  `WARREN_DEPLOY_ATTEMPTS` (30), `WARREN_DEPLOY_INTERVAL` (5s).
- **warren-restart**: preserves `WARREN_CONTAINER_ENV`
  (`$HOME/.warren/warren-container.env`), `WARREN_CONTAINER_NAME` (`warren`),
  `WARREN_IMAGE` (`warren:local`), `WARREN_STARTUP_TIMEOUT_SECONDS` (600).
  Added `WARREN_DB`, `WARREN_SAPLING_SRC` (`$HOME/.bun/.../sapling-cli/src`),
  `WARREN_BURROW_SRC` (`$HOME/projects/burrow/src`), `WARREN_RESTART_URL`
  (`http://127.0.0.1:8084`). The bind-mount flags remain identical apart from
  the `$HOME`-derived source paths.
- **warren-watchdog**: added `WARREN_HEALTH_URL` and `WARREN_CONTAINER`
  (defaults preserve `http://localhost:8084/healthz` and `warren`).
- **warren-upgrade-upstream**: preserves default tag `v0.19.3` and
  `WARREN_ENV_FILE` (`$HOME/warren/.env`), `WARREN_CONTAINER_NAME` (`warren`).
  Added `WARREN_UPSTREAM_REPO` (`https://github.com/jayminwest/warren.git`),
  `WARREN_UPGRADE_BUILD_PREFIX` (`/tmp/warren-upstream-`),
  `WARREN_SAPLING_SRC`, `WARREN_BURROW_SRC`, `WARREN_HEALTH_URL`,
  `WARREN_IMAGE`.
- **docktest / evalh-docker**: argument grammar, default Python `3.11`, default
  `pytest`, `--` handling, and eval-harness's default single argument
  `"run --all --profile fast"` (one argv token, matching the original
  `set -- "run --all --profile fast"` quirk) are preserved. Project paths are
  resolved with `std.path.resolve` (equivalent to `cd && pwd`). `CI` is read
  from the environment for evalh-docker.
- **backup-to-proxmox**: added `PROXMOX_TARGET`
  (`root@proxmox.invalid`), `PROXMOX_BACKUP_DEST` (`/mnt/vzsnap0/backups`), and
  `HOME`-relative sources (`$HOME/scrape/...`, `$HOME/hopper-research/`,
  `$HOME/.hermes/config.yaml`) replacing a fixed home path.
- **audit-git-repos**: added `AUDIT_WORKSPACE` (default `$HOME`). Preserves
  the 17-repo static list, all `find` exclusions, `--json`/`--csv` last-wins
  behavior, `--discover`, table column widths, CSV header, and JSON layout.
  Branch/remote/dirty/gitignore/size probing keeps the original "no git" /
  `N/A` / `none` sentinels.

## Behavior and interface differences / safety gaps

- **Process model**: commands are run with `std.sys.Process.run_status`, captured,
  and forwarded instead of shell `exec` (`docktest`/`evalh-docker`) or inherited
  stdio. Exit codes are preserved as `u8` (`Signal`/`Unknown` map to 1). Captured
  stdout/stderr lose live interleaving; commands that used `2>&1 | tail/head`
  append stderr after stdout before tail/head.
- **Warren health**: queries are executed directly with
  `sudo -n sqlite3 -readonly DB SQL`; the trigger-ID lookup retains the original
  `sudo -n docker exec CONTAINER sh -lc "grep ... | sed ..."` command string
  (the only shell fragment). SQLite failures are treated as empty metrics/zero
  rows, matching the original `2>/dev/null` fallback. `date -u -d` parsing is
  limited to RFC3339 and `YYYY-MM-DD HH:MM:SS` (other forms fall back to `0`,
  which still classifies as overdue like the original `|| echo 0`). Failure-ratio
  rounding and 2-decimal text are reimplemented without awk; SNS publish still
  returns 0 on publish failure (stderr note only), while `--self-test` exits 1
  on failure.
- **Warren backup**: the sidecar `docker run ... python3 -c` payload is kept
  verbatim as an argument string because `warren:local` relies on Python's
  `sqlite3` for `VACUUM INTO`. Retention is planned in Blood from directory
  mtimes (equivalent to `ls -1t | tail -n +4`) and removes files via `Fs.remove`;
  listing/removal errors are best-effort rather than aborting under `set -e`.
- **Deploy/restart/upgrade/watchdog**: subprocess errors fail fast where the
  originals used `set -e`. `docker stop/rm/start/logs` failures that were
  ignored remain ignored. `warren-restart` checks env-file existence (`Fs.exists`,
  not strictly `-f`). `warren-upgrade-upstream` keeps the 60×5s (300s) health
  loop and ignores extra positional args beyond the tag; inspect/doctor stderr is
  handled as in the original redirections.
- **Proxmox backup**: source existence/rsync failure behavior is fail-fast;
  rsync stderr suppression for config/hopper/hermes is preserved. Log timestamps
  use local civil time `YYYY-MM-DD HH:MM:SS` (falling back to UTC if zone lookup
  fails) instead of the shell's locale `date` default; the date folder remains
  local `%Y-%m-%d`. SSH host key/credential setup is whatever the host provides.
- **Audit git repos**: JSON emits `"dirty_files": N/A` for non-git entries exactly
  like the original interpolation, which is invalid JSON for those rows (faithful
  bug kept; CSV/table are unaffected). Missing repos yield empty size instead of
  aborting on `du` under `set -e`. `git branch --show-current` success with empty
  output remains empty rather than `(detached)`, matching the original quirk.
- **Credentials/secrets**: no credentials or secrets are embedded. Default SNS
  topic ARN and Proxmox target are kept as non-secret interface defaults and are
  env-overridable. Host tools (`docker`, `git`, `curl`, `ssh`, `rsync`, `aws`,
  `sudo`, `sqlite3`) and their environment credentials are required at runtime.
- **Validation boundary**: all tests are pure and run on the Blood VM; host
  wiring (`main.blood`) is compile/check/lint validated only. No live docker,
  SQLite, SNS, SSH, Proxmox, or git mutations were executed during validation.

## Validation

```sh
blood check
blood lint
blood test --engine vm
```
