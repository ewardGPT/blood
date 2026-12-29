# fleet_jev_policy

Blood port of three OMP/Jev policy and review CLIs:

- `~/.omp/agent/bin/jev-policy-check.ts` + `lib/policy-check.ts` + `lib/decision-admission.ts` + `lib/required-runtime.ts`
- `~/.omp/agent/bin/jev-outcome-cli.ts` + `lib/jev-outcomes.ts` (plus ledger/label handling from `lib/jev-core.ts`)
- `~/.omp/agent/bin/jev-merge-cli.ts` + `lib/jev-merge-triage.ts`

One Blood binary entry (`fleet_jev_policy.main`) exposes three subcommands:
`policy` (`check`/`status`/`adopt`), `outcome` (`run`), and `merge`
(`plan`/`decide`). Original help text, flags, JSON/text shapes, exit codes,
and safety rules are preserved as closely as the Blood API allows.

## Files

- `main.blood` — host wiring: wrapper dispatch, environment/path resolution, required-file checks, `recentBindings` tail reader, outcome/merge file and stdin I/O, label writes.
- `policy.blood` — strict v1 policy validation, canonical JSON and SHA-256 hash, architecture guard parsing/checking, roles/env/credential helpers, recent-binding aggregation, admission/status JSON builders, policy CLI arg parser and help text.
- `ts_scan.blood` — lightweight TypeScript/JavaScript tokenizer used by the architecture guard to find imports, dynamic imports, re-exports, and value export declarations.
- `admission.blood` — SQLite admission store using the pure-Blood `bsqlite` package: schema/WAL setup, metadata policy binding, status snapshot, dead-owner recovery, operator-only compare-and-swap adopt, secure path checks, `/proc` owner identity with `Process.kill(pid, 0)` fallback.
- `outcomes.blood` — JSONL seed/event parsing, join-key extraction, ledger/label merge, outcome joining/skipping, limit slicing, report JSON/text formatting, basic label redaction, label append.
- `merge.blood` — diff path classification (credentials/CI/lockfiles/migrations/tests), test/source detection, merge issues/plan, typed answer parsing, verdict decisions, JSON formatting, CLI arg parsing and usage text.
- `json.blood` — ordered JSON tree with compact and 2-space renderers matching `JSON.stringify` shapes for report values.
- `util.blood` — environment/path/string helpers, JSON value accessors, safe integer handling, fixed-two-decimal formatting.
- `fleet_jev_policy_tests.blood` — 19 VM tests covering pure paths with synthetic fixtures only (no real logs, tokens, or credentials).
- `package.blood` / `package.lock` — package `fleet_jev_policy`, entry `fleet_jev_policy.main`, capabilities `.Fs`, `.Env`, `.Clock`, `.Stdio`, `.Process`, dependency `bsqlite` (`.Clock`, `.Fs`, `.Stdio`).

## Usage

```sh
blood check
blood lint
blood test --engine vm

blood run fleet_jev_policy.main -- policy check
blood run fleet_jev_policy.main -- policy status
blood run fleet_jev_policy.main -- policy adopt --expected-policy-hash <64-hex>
blood run fleet_jev_policy.main -- policy status --agent-dir /path/to/agent
blood run fleet_jev_policy.main -- outcome run --dry-run --json
blood run fleet_jev_policy.main -- outcome run --seeds issues.jsonl --events events.jsonl --limit 5
blood run fleet_jev_policy.main -- merge plan --input pr.json
blood run fleet_jev_policy.main -- merge decide --input pr.json --answers answers.json --reversible-bar 0.5 --behavior-bar 0.7
```

`policy` flags/semantics:

- `check` (default), `status`, and `adopt --expected-policy-hash HASH` keep the original argument validation and errors.
- `--help`/`-h` prints the original `jev-policy-check.ts` help text.
- Additive `--agent-dir PATH` / `--agent-dir=PATH` selects the agent root; stripped before original argument validation.

`outcome` flags: `run` required; `--dry-run`, `--seeds <jsonl>`,
`--events <jsonl>`, `--limit N`, `--json`; usage line matches the original.

`merge` flags: `plan` or `decide`; `--input <file|@file|->`;
`--answers <file|@file|->`; `--reversible-bar N`; `--behavior-bar N`.
Exit codes: `0` allow, `2` usage/input, `3` review, `4` block (same as original).

## Interface adaptations

- **No hardcoded personal absolute paths.** The agent root resolves from
  `--agent-dir` (policy) → `$OMP_AGENT_DIR` (trimmed non-empty) →
  `$HOME/.omp/agent` → `.omp/agent`. The home root for default seed/ledger/key
  paths resolves from `$HOME` (trimmed non-empty) → `.`. The original CLIs used
  the script's `agent/` parent or `$HOME/.omp/agent` literals.
- **State directory follows the resolved agent root.**
  `<agent-dir>/decision-admission` is the default state directory (original
  `decision-admission.ts` used `$HOME/.omp/agent/decision-admission`, which
  matches when the default agent root is used). `$OMP_DECISION_STATE_DIR` and
  `$OMP_DECISION_POLICY` overrides still resolve and are validated like the
  original redirect checks.
- **Ledger/labels paths** keep `$OMP_JEV_LEDGER` / `$OMP_JEV_LABELS` trimmed
  overrides, else `$HOME/.omp/agent/jev-reflex/ledger.jsonl` and sibling
  `labels.jsonl`, mirroring `jev-core.ts`.
- **Single entry wrapper.** Original per-script `process.argv` positions became
  subcommand argument lists: `fleet_jev_policy policy ...`,
  `fleet_jev_policy outcome run ...`, `fleet_jev_policy merge plan ...`.
  `policy --help`, `outcome` usage text, and `merge` usage text are verbatim
  apart from the wrapper path shown in `fleet_jev_policy --help`.
- **SQLite via `bsqlite`.** Blood has no built-in SQLite, so the package depends
  on the pure-Blood `bsqlite` package. The metadata/daily/leases/rejections
  schema, `STRICT` tables, `WAL` journal mode, `synchronous=FULL`,
  `wal_autocheckpoint=1000`, `journal_size_limit=1048576`, immediate
  transactions, and accounting arithmetic are preserved. The `-wal`/`-shm`
  sidecar mode checks remain.
- **Dead-owner identity.** `/proc/<pid>/stat` + `boot_id` parsing matches the
  original; fallback uses `std.sys.Process.kill(pid, 0)` and treats only
  `ESRCH` as dead, matching Node's `process.kill(pid, 0)` fallback. Pids <= 0
  are treated conservatively as live rather than signalled.
- **Source hash parity.** `policy status` hashes
  `<agent-dir>/lib/required-runtime.ts` bytes (the file the original hashed via
  `import.meta.url`) so hashes match on a real OMP installation, instead of
  hashing this port's own source.
- **Regex-free pure cores.** Blood stdlib has no regex engine. TS guard
  scanner, merge path classes, test-file detection, abandoned-seed reason
  detection, and token redaction are implemented with explicit token/boundary
  and suffix matchers.
- **Outcome label writes.** Blood `Fs` writes whole files; labels are written by
  reading existing content and atomically replacing with old + new JSONL rows
  (creating parent directories), instead of Node `appendFileSync`. Write errors
  remain best-effort/silent like the original `appendJsonl`.
- **Timestamp output.** `labeledAt` is built as UTC ISO-8601 with exactly three
  millisecond digits (`YYYY-MM-DDTHH:MM:SS.mmmZ`), matching
  `new Date().toISOString()`.
- **Synthetic fixtures.** Tests construct policies, events, logs, diffs, and
  token-shaped strings at runtime; no real secrets or personal data are
  checked in.

## Parity gaps

- **TypeScript scanner coverage.** The Blood tokenizer handles static imports,
  side-effect imports, dynamic `import("...")`, `export ... from`, `export * as`,
  exported functions/classes/enums/const/let/var (including destructuring),
  type-only import/export erasure, comments, strings, templates, and regex
  literals. Exotic TS syntax (decorators, complex generic ambiguity, nested
  template edge cases, `export =`, unusual namespace/module declarations) may
  be scanned differently from Bun's parser. Architecture guard arrays are
  validated slightly more strictly (elements must be strings) than the original
  `Array.isArray` checks; malformed guards still fail closed as `configuration`.
- **Policy/JSON number formatting.** Canonical policy hashing and JSON outputs
  use shortest round-trip float formatting; ordinary values match JS
  `JSON.stringify`, but extreme-exponent spellings may differ. `toFixed(2)`
  uses Blood's fixed formatter (half-away-from-zero) rather than JS's binary
  tie behavior, differing only on rare rounding ties.
- **Path resolution.** Redirect checks use POSIX lexical normalization and the
  `$PWD`/`.` working-directory guess rather than Node's platform `path.resolve`
  (Windows drive/UNC resolution and symlink-resolved cwd are not mirrored).
- **SQLite security/ownership details.** `std.sys.Stat` exposes mode bits but
  not file uid, so `securePath` enforces symlink/kind/mode checks but cannot
  compare owner uid to the current uid. State-dir parents created recursively
  may get default modes while the state dir itself is created `0700`.
  Sidecar checks happen before opening `bsqlite` rather than after schema setup.
  `bsqlite`'s admitted SQL subset, locking/WAL cleanup behavior, and busy-error
  timing may differ subtly from Bun SQLite; status retries `Busy` until
  `maxDeadlineMs` and adopt maps `Busy` to `storage` like the original.
- **Required policy environment/path errors.** All configuration errors keep
  the original fixed stderr line and exit 1 with reason code `configuration`
  (or `policy`/`storage`/`policy_conflict`/`operation` where the original
  exposed a `DecisionAdmissionError.code`).
- **Outcome JSONL I/O.** Missing or unreadable ledger/labels/seed files are
  treated as empty (the original threw on some non-ENOENT I/O errors while
  `appendJsonl` swallowed write errors). Concurrent label writers are not
  locked; whole-file replacement can lose a simultaneous writer's row.
- **Outcome redaction.** Label redaction covers common token prefixes
  (`sk-`, `apikey_`, `gsk_`, `gh*_`, `xox*-`, `AKIA`/`ASIA`) in question, note,
  and evidence, but not the full original regex set (`key=value`/CLI flag
  patterns, private-key blocks, JWTs) or the `ts` field. `readLedger` optimistic
  label matching compares `(ts, question)` pairs rather than NUL-joined keys
  (only differs if fields contain NUL).
- **Outcome abandonment reasons.** Regex `won'?t|not do|duplicate|superseded|stale|cancel|abandon|blocked|fail` is matched as ASCII-lowercased substrings; Unicode case folding and regex boundary semantics outside those literals are not reproduced.
- **Outcome `--limit`.** `Number()` parsing, NaN/no-limit, zero, positive last-N,
  negative skip-first, and fractional truncation match JS `slice(-limit)` for
  normal finite values; infinities and extreme fractions saturate instead of
  following JS `ToIntegerOrInfinity` exactly.
- **Merge path regexes.** Common credential/CI/lockfile/migration/test/source
  paths match the original classes (case-insensitive via ASCII lowercase only;
  non-ASCII case differs). Diff excerpts truncate at 12,000 UTF-8 bytes on a
  character boundary rather than 12,000 UTF-16 code units, so non-ASCII diffs
  near the cutoff can differ. Non-string `status`/malformed file objects fail as
  usage/input errors rather than throwing mid-JSON as in TS. Missing
  additions/deletions/status/maxChangedLines default like `??` for normal
  inputs; weird non-number JSON types are coerced/defaulted rather than
  carried through JavaScript's coercion.
- **Merge safety is unchanged:** it never merges, approves, or edits a branch;
  `plan`/`decide` are advisory and exit `0`/`3`/`4` only. Missing answers are
  always `review`, never an assumed pass.
- **Host validation limit.** Clang 16+ is unavailable in this environment, so
  `blood build`/native execution was not run. Validation is `blood check`,
  `blood lint`, and `blood test --engine vm`; host wiring (Fs/Env/Clock/Stdio/
  Process/bsqlite) is compile-checked only and pure modules are exercised by
  the VM tests.
