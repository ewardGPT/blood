# fleet_secret_scan

Blood port of the fleet `scripts/secret_scan_workspace.sh` (a Bash workspace secret scanner). It scans a configurable set of git repositories and plain directories with `gitleaks` (or a `ripgrep` fallback), reports tracked sensitive files with `git ls-files`, checks `.gitignore` coverage, and writes a dated Markdown report header.

## Files

- `main.blood` — CLI parsing, workspace/target configuration, pure pattern/path classification, pure report/terminal rendering, and host wiring (`Process`, `Fs`, `Clock`, `Env`, `Stdio`).
- `secret_scan_tests.blood` — pure VM tests for argument parsing, workspace resolution, target lists, path/pattern classification, command argument construction, and exact output formatting.
- `package.blood` — package `fleet_secret_scan`, entry `fleet_secret_scan.main`, capabilities `.Fs`, `.Env`, `.Process`, `.Clock`, `.Stdio`.

## Usage

```sh
blood run fleet_secret_scan.main -- --help
blood run fleet_secret_scan.main -- --report
blood run fleet_secret_scan.main -- --workspace /path/to/workspace
```

Options:

- `--fix` — accepted for compatibility; like the Bash original, currently a no-op.
- `--report` — write the report header and check `.gitignore` coverage only (still requires gitleaks or rg, matching the original `check_deps` ordering).
- `--workspace DIR` / `--workspace=DIR` — workspace root override; defaults to `$HOME`.
- `--help` — print usage and exit 0 without creating a report.

Targets preserve the original names as defaults under the workspace root:

- Git targets: `scrape`, `nexusgate.tech`, `nexusgate-daaS`, `nexusgate-skills`, `.openclaw/workspace`, `projects/palentir`, `agentic-inbox`, `.hermes/hermes-agent`, `firecrawl`, `openclaw-dashboard`, `camofox-browser`, `turnstile-solver`, `ai-captcha-bypass`, `coldoutboundskills`.
- Plain targets: `eval-harness`, `ai-shorts-pipeline`, `autoresearch-glm`.

## Interface adaptations

- **No hardcoded personal absolute paths:** the original `$WORKSPACE/<name>` target list is derived from `--workspace DIR` or `$HOME` via `std.path.join`.
- **Report location/format:** `$WORKSPACE/secret_scan_report_YYYYMMDD.md`, containing `# Secret Scan Report — <local date>\n\n` exactly like the original header-only report file. All scan output still goes to stdout (the original also never appended findings to the report). The date uses `std.time` local time; the header omits the timezone abbreviation because `std.time.push_civil` has no `%Z` directive.
- **Tool lookup:** availability uses `std.sys.which` for `gitleaks` and `rg`. Commands run through `std.sys.Process.run_status`; git runs as `git -C <repo> ls-files`, gitleaks as `detect --source <target> [--no-git] --verbose`, and rg with the original `-n --hidden --glob ... <pattern> <target>` arguments.
- **Output streams:** gitleaks stdout and stderr are captured separately by `Process` and printed stdout-then-stderr instead of `2>&1` interleaving. A spawn failure prints `  ⚠ gitleaks failed: ...` instead of a shell diagnostic. rg stderr stays suppressed as in the original.
- **Exit behavior:** `--help` exits 0 before writing the report; missing `--workspace` value or unset/empty workspace exits 2; failure to write the report or no scanning tools exits 1 (after the report header write, as in the original); a completed scan exits 0 regardless of findings.
- **`.gitignore` check:** uses literal substring checks in canonical source order (the Bash associative array iteration order was unspecified), including comment matches, matching `grep -qF`.
- **Tracked sensitive files:** case-sensitive substring markers `.env`, `.aws`, `credentials.json`, `secret`, `token.json`, `.pem`, `.key` match the original grep regex over `git ls-files` output. Only git targets are checked, and only when `<repo>/.git` is a directory.
- **Colors:** the original ANSI red/yellow escapes are preserved; the unused green constant from the shell source is omitted.

## Safety gaps / intentional fidelity limits

- `--fix` remains unimplemented, exactly as in the source script: `.gitignore` gaps are reported but never edited.
- `GITLEAKS_CONFIG` from the source script was declared but never passed to `gitleaks`; the port does not carry it, so gitleaks uses its default configuration.
- The report file contains only the header; findings are not persisted to it (source behavior).
- Scan output may include secret values verbatim in stdout; no redaction is added.
- No process timeout is imposed on gitleaks/rg/git (source behavior); gitleaks may scan a full repository history.
- The pure `secret_pattern_matches` classifier exists for testable pattern classification; production scanning delegates matching to `rg` or `gitleaks` rather than using the pure matcher.
- `Fs` writes are atomic replacement (`write`), not shell `>` truncation, so file mode/permissions can differ slightly from the shell original.
- Broken-pipe writes use `?? ()` like the adjacent fleet apps, so stdout write failures are swallowed.
- Native build requires Clang 16+; this environment only has Clang 14, so validation is VM/check/lint only.

## Validation

```sh
blood check
blood lint
blood test --engine vm
```
