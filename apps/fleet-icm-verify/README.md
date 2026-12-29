# fleet-icm-verify

Standalone Blood port of the fleet's `icm-verify` Python script. Validates
markdown links, absolute paths,
`~/` paths, and code-span paths inside an ICM workspace.

## Layout

- `package.blood` — package `fleet_icm_verify`, entry `fleet_icm_verify.main`, caps `Fs`, `Env`, `Stdio`.
- `main.blood` — pure markdown/path extraction, resolution classification, report rendering, argument parsing, plus host wiring (`std.sys.Fs`, `std.sys.Env`, `std.sys.Stdio`).
- `main_tests.blood` — 33 pure VM tests.
- `README.md` — this file.

## Usage

```sh
blood run . -- [root] [--include-artifacts] [--quiet] [--strict-links] [--json]
```

(Once built, the binary takes the same arguments.)

- `root` positional default: `$ICM_ROOT` if set, otherwise `$HOME/ICM`.
- `--include-artifacts`: also scan `05_Working_Artifacts/` (normally skipped).
- `--quiet`: prints nothing unless `--json` is also set (matches source behavior).
- `--strict-links`: accepted; same effective behavior as the Python source
  (URL/mailto/fragment link targets are still ignored by `resolve`).
- `--json`: Python `json.dumps(..., indent=2, ensure_ascii=True)`-shaped payload
  (`root`, `files`, `missing` with `file`, `line`, `kind`, `token`).
- `-h`/`--help`: argparse-compatible usage text, exit 0.
- Exit codes: `0` clean, `1` unresolved references, `2` usage error or root is
  not a directory (message on stderr: `icm-verify: not a directory: <root>`).

## Preserved behavior

- Skip dirs: `.git`, `graphify-out`, `node_modules`, `cache`, `.cache`, `__pycache__`.
- `05_Working_Artifacts` skipped unless `--include-artifacts`.
- Ignore marker: any line containing `icm-verify:ignore` is skipped.
- Extraction order per line: markdown links, absolute paths, tilde paths, code-span paths.
- Candidate cleaning: trim whitespace/trailing `.,;:!?)]}'"\`` punctuation, then strip
  `:line[-line]` or `:raw:line[-line]` selector suffixes (leftmost matching colon).
- Code-span rule: first whitespace-delimited word; emits `code` when it starts
  with `/` or `~`, or `rel` when it matches the relative-path shape.
- Relative tokens: first segment must be a real directory under the markdown
  file's parent, workspace root, root's parent, or `$HOME`; resolution tries
  those bases in that order.
- Report format: `MISSING  <file>:<line>  [<kind>] <token>` lines, blank line,
  then `icm-verify: N markdown files checked [<scope>], M unresolved reference(s) in <root>`.
  Finding `file` is relative to `root.parent`, matching Python's
  `path.relative_to(root.parent)`.

## Interface adaptations (differences from the Python source)

1. **No hardcoded personal path.** The original absolute-path regex hardcoded the
   original user's home directory. This port derives the prefix from `$HOME` (`home + "/"`), so
   absolute-path references under the current user's HOME are checked. When
   `HOME` is unset the neutral fallback is `.`.
2. **Default root.** Original default `<original-home>/ICM` becomes `$HOME/ICM`
   (`$ICM_ROOT` still wins when set, and an explicitly empty `ICM_ROOT`/root
   argument resolves the current directory like `Path("")`).
3. **`expanduser`.** Handles `~` and `~/...`; `~user/...` is left untouched
   instead of looking up the password database.
4. **HOME normalization.** Trailing slashes on `$HOME` are stripped (except `/`).
5. **Line splitting.** Handles LF, CRLF, and lone CR like Python `splitlines()`;
   other Unicode line separators (`\x0b`, `\x0c`, `\u2028`, `\u2029`, `\x85`,
   etc.) are not treated as line breaks.
6. **ASCII regex emulation.** `\w` in the absolute/tilde negative lookbehind is
   approximated as ASCII word bytes plus any byte >= 128; whitespace checks
   are ASCII whitespace.
7. **Path existence / directory probes** use `stat_follow_os` (follows
   symlinks, matching `Path.exists()`/`Path.is_dir()` on dangling links).
   Directory walks use `std.sys.Fs.list`, skip symlinked directories (like
   `os.walk(followlinks=False)`), and read files as bytes then decode lossily
   (`from_utf8_lossy`), mirroring `errors="replace"`.
8. **Root resolution failure** (`std.path.resolve` error) is reported as
   `icm-verify: not a directory: <expanded>` with exit 2.
9. **Host wiring is compile-checked only.** Without Clang/native engine, VM
   tests cannot call `std.sys.Fs`; all extraction/classification/rendering is
   pure and VM-tested, while walking and I/O are in the host-only functions.

## Validation

```sh
blood check
blood lint
blood test --engine vm
```
