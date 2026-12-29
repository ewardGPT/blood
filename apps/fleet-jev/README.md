# fleet_jev

Blood port of the read-only Jev usage report and the failure-pattern scanner:

- `~/.omp/agent/bin/jev-usage-cli.ts` + `~/.omp/agent/lib/jev-usage.ts` (with `~/.omp/agent/lib/jev-adoption.ts`)
- `~/.omp/agent/bin/failure-patterns-scan.ts` + `~/.omp/agent/lib/failure-patterns.ts` (with `~/.omp/agent/lib/jev-sessions.ts` and `~/.omp/agent/lib/jev-vocab.ts`)

One CLI (`fleet_jev.main`) exposes two subcommands: `usage` and `failure-scan`.
All CLI flags, help text, JSON/text output shapes, and the read-only behavior of `usage` are preserved.

## Files

- `main.blood` — host wiring: subcommand dispatch, filesystem reads/listing, clock/env access, stdout/stderr, pattern-store write path.
- `failure_scan.blood` — usage and failure-scan argument parsers, help text, observed-failure folding/sorting, JSON/text rendering.
- `usage.blood` — usage log scanning, source diagnostics, workflow counters, explicit tools, native usage groups, latency, ledger/label calibration, report JSON/text rendering.
- `adoption.blood` — adoption metadata observation/validation, decision-envelope status extraction, scoped call/result correlation, diagnostics, adoption report JSON.
- `failure.blood` — failure classification, recovery hints, normalization/signatures, failure markers, pattern-store parsing/folding, pattern notes.
- `sessions.blood` — JSONL session transcript parser and execution-tool failure event filtering.
- `json.blood` — internal JSON tree and compact/2-space pretty renderer matching JS `JSON.stringify` shapes for report values.
- `util.blood` — string/word helpers, category sanitization, timestamp parsing/ISO formatting, JSON value accessors.
- `fleet_jev_tests.blood` — 21 VM tests, including embedded synthetic logs checked against reference outputs from the original TypeScript libraries and focused edge/error tests.
- `package.blood` — package `fleet_jev`, entry `fleet_jev.main`, capabilities `.Fs`, `.Env`, `.Clock`, `.Stdio`.

## Usage

```sh
blood test --engine vm
blood run fleet_jev.main -- usage --help
blood run fleet_jev.main -- usage --hours 24 --json
blood run fleet_jev.main -- usage --hours=6 --agent-dir /path/to/agent
blood run fleet_jev.main -- failure-scan --dry-run --json
blood run fleet_jev.main -- failure-scan --since 2026-01-02T00:00:00Z --limit-sessions 50 --top 5
```

`usage` flags (original names/preserved behavior):

- `--hours N` / `--hours=N` / `--hours24` — positive decimal number of hours (default 24).
- `--json` — pretty 2-space report JSON.
- `--agent-dir PATH` / `--agent-dir=PATH` — agent installation/log root; read-only.
- `-h`, `--help` — exact original usage help text.

`failure-scan` flags:

- `--dry-run` — do not write the pattern store.
- `--since <ISO>` — skip failure events with a timestamp before this ISO time.
- `--limit-sessions N` — cap session files scanned (newest mtime first; default 200).
- `--top N` — number of repeated signatures shown (default 12).
- `--json` — pretty 2-space scan JSON.
- `--help`, `-h` — print the original usage line (help flag is an additive convenience).
- `--agent-dir PATH` / `--agent-dir=PATH` — additive override for sessions/patterns root.

`fleet_jev --help` prints wrapper subcommand help. No subcommand prints wrapper help and exits 2.

## Interface adaptations

- **No hardcoded personal absolute paths.** Agent root resolution is `$OMP_AGENT_DIR` (non-empty) → `$HOME/.omp/agent` (non-empty) → `.omp/agent`; overridden by `--agent-dir`. The original usage CLI defaulted to the executable's parent `agent/` directory; the original scanner hardcoded `$HOME/.omp/agent/sessions` and `$HOME/.omp/agent/jev-reflex/failure-patterns.jsonl`.
- **Failure-scan paths follow the agent root.** Sessions come from `<agent-dir>/sessions`. The pattern store is `$OMP_JEV_PATTERNS_FILE` when trimmed non-empty, otherwise `<agent-dir>/jev-reflex/failure-patterns.jsonl` (original used the env var or the hardcoded home path).
- **Subcommand wrapper.** `usage` and `failure-scan` are dispatched by `fleet_jev.main`. `usage --help` keeps the original `jev-usage-cli.ts` help verbatim; `failure-scan` keeps the original usage line and adds `--help`, `--agent-dir`, and `--flag=value` forms.
- **Read-only safety.** `usage` never writes files or creates directories. `failure-scan` writes only when `--dry-run` is absent, and only to the resolved pattern store.
- **Working directory for relative `--agent-dir`.** Uses `$PWD` when non-empty, else `.`, with `std.path.normalize`; replaces Node `path.resolve` symlink-resolved process cwd.
- **Pattern-store write.** Blood `std.sys.Fs` has whole-file writes, so the port writes existing content + new JSONL rows via atomic replacement (creating parent dirs), instead of Node `appendFileSync`. Writes are batched after scanning and all I/O errors stay best-effort/silent like the original `recordFailure`.
- **Synthetic test data.** All fixtures are embedded synthetic JSONL strings in `fleet_jev_tests.blood`; no real logs, tokens, or credentials are included.
- **Pure core.** Argument parsing, log/event parsing, aggregation, adoption correlation, classification, scoring, normalization, persistence formatting, and JSON/text rendering are pure functions tested on the VM; host wiring is compile-checked by `blood check` only in this environment.

## Parity notes and gaps

- **Reference parity verified on synthetic fixtures.** The full usage JSON sections and every text output line for a multi-source synthetic fixture (gate/reflex/turn/verification/decisionWork/observability/ledger/labels, adoption calls/results/diagnostics, native groups, latency, calibration) match the TypeScript `collectJevUsage`/`formatJevUsage` output exactly. Failure-scan JSON, text, and recorded rows for synthetic transcripts match the TypeScript libraries exactly, including the `sessions: {}` Set-serialization quirk, source ordering, sample whitespace collapse, wake note, and `patternNote` threshold.
- **Regex-free failure classifier/markers.** Blood has no in-std regex engine; rules are implemented as ordered ASCII case-insensitive token/word-boundary/phrase matchers approximating the TypeScript regexes. Common failure strings match, but exotic regex cases (complex `.*` spans, Unicode case folding, non-ASCII whitespace) may classify differently.
- **Whitespace and text length units.** `\s+` collapse handles ASCII whitespace bytes; TypeScript `\s` also includes Unicode spaces. Truncation limits (`8000`, `20000`, `4000`, `140`, adoption ID `512`) use UTF-8 byte boundaries vs JS UTF-16 code units, so non-ASCII inputs near cutoffs can differ.
- **ISO timestamps.** `parse_rfc3339` supports RFC3339 `YYYY-MM-DDT...` values (offset or `Z`); JS `Date.parse` also accepts looser forms such as `YYYY-MM-DD` or space-separated times, which the port treats as invalid/undated. Numeric ms timestamps use the same ±8.64e15 validation, but ISO formatting uses `std.time.Timestamp` (1677–2262 range); an accepted numeric timestamp far outside that range can overflow/trap during formatting rather than producing JS's expanded-year ISO string.
- **`--since` parsing.** Uses the same RFC3339 parser; an unparsable value behaves like JS `NaN` (no filtering). Date-only/looser `Date.parse`-only strings are a gap.
- **Failure-scan numeric flags.** Non-numeric or non-positive values become `0` (matches `NaN` resulting in empty `slice`, but negative JS `slice(0, -1)` semantics are not reproduced; `Infinity` becomes 0 rather than "all").
- **Pattern load tie ordering.** TypeScript sorts with a comparator returning `-1` for equal `lastSeen`; the port uses a stable descending insertion sort, so equal timestamps can order differently.
- **Session file listing.** Project entries must be directories (`DirEntry.kind == .Dir`); symlinked project directories are skipped whereas Node `statSync` follows symlinks. Equal-mtime ties depend on `Fs.list` name ordering. Session `cwd`, tool-call `command`, and `path` fields are not retained because failure scanning does not use them.
- **Invalid UTF-8.** Blood `read_text` fails `Malformed` for invalid UTF-8; usage marks such a log `unreadable` and failure-scan skips the transcript/pattern file, whereas Node UTF-8 streams replace invalid sequences.
- **JSON floating-point formatting.** Numbers use Blood `push_f64_shortest_compact`; ordinary values match JS, but extreme-exponent formatting may differ from `Number.toString`.
- **Host validation limit.** Clang 16+ is unavailable in this environment (Clang 14 present), so `blood build`/native host execution was not run; validation is `blood check`, `blood lint`, and `blood test --engine vm`. Host wiring compiles cleanly; pure modules are exercised by tests.
