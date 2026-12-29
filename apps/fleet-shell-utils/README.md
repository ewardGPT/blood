# fleet-shell-utils (Blood port)

Standalone Blood package `fleet_shell_utils` (directory `fleet-shell-utils`) porting six fleet shell utilities into one CLI:

| Original script | Blood subcommand |
|---|---|
| `scripts/install-templates.sh` | `install-templates` |
| `scripts/seed-with-template.sh` (and `select-template.py` ranking) | `seed-with-template` |
| `scripts/promote-templates.sh` | `promote-templates` |
| `scripts/tmux-sessionizer` | `tmux-sessionizer` |
| `scripts/tmux-sessionizer-nav` | `tmux-sessionizer-nav` |
| `scripts/fzf-find` | `fzf-find` |

All production code is Blood (`.blood` files). No Python or Bash scripts are used or emitted. Pure argument parsing, directory/install plans, template token scoring, tmux/fzf command plans, editor selection and the validation/score/drift helpers are tested on the VM; `main.blood` is the `Fs`/`Env`/`Process`/`Clock`/`Stdio` host wiring layer.

## Validate

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood lint
blood test --engine vm
```

Host effects are unavailable on the VM test engine, so `main()` and host filesystem/process paths are compile-checked by `blood check` only; the test suite covers the pure planning and parsing logic.

## Usage

```sh
fleet-shell-utils install-templates [SRC] [DEST]
fleet-shell-utils seed-with-template --title TITLE [--body BODY] [--root DIR]
fleet-shell-utils promote-templates [--apply] [--commit] [--root DIR]
fleet-shell-utils tmux-sessionizer [DIR]
fleet-shell-utils tmux-sessionizer-nav [PATH]
fleet-shell-utils fzf-find [SEARCH_ARGS...]
fleet-shell-utils help | --help | -h
fleet-shell-utils version | --version | -V
```

## Interface adaptations

- **One CLI:** all six scripts are subcommands of `fleet-shell-utils`. Usage/error text keeps original script names where the scripts printed them (e.g. `usage: seed-with-template.sh --title TITLE [--body BODY]` and `unknown arg: ... (usage: promote-templates.sh [--apply] [--commit])`).
- **No personal absolute paths:** defaults come from `$HOME`, arguments, or neutral relative fallbacks:
  - `install-templates` `SRC` defaults to `templates/skills` relative to the current directory (the original derived `dirname $0/../templates/skills`), `DEST` defaults to `$HOME/.agents/skills`, falling back to `.agents/skills` when `HOME` is unset/empty. Explicit empty positional arguments use the defaults, matching Bash `${1:-...}` / `${2:-...}`.
  - `tmux-sessionizer` interactive search roots default to `$HOME/repos`, `$HOME/projects`, `$HOME/dotfiles`, `$HOME/.config`, `$HOME/scripts`, `$HOME` (fallback `.`).
  - `tmux-sessionizer-nav` root defaults to `PATH` arg, then `$HOME`, then `.`.
  - `seed-with-template` and `promote-templates` locate `templates/registry.json` and related files under `--root DIR` (default `.`). `--root` is a port extension; the originals derived the repo root from the script location. `promote-templates` also accepts `--root=DIR`.
- **`seed-with-template` selection in process:** the port implements the same token-overlap scoring as `select-template.py` (`select_template_id`), so it no longer invokes Python. It reads `templates/registry.json` under `--root`; if the registry is missing/malformed, selection is skipped and the body is left unchanged, matching the original suppressed `python3 ... || true` path.
- **`promote-templates` in process:** the port implements the validator, scorer, drift check and install steps in Blood instead of shelling out to `python3 scripts/validate-templates.py`, `template-score.py`, `template-drift.py` and `install-templates.sh`. The validator/scorer/drift implementations are adapted from the fleet `fleet-templates` Blood port, with the same output lines, tier thresholds (5 runs/80% promote, 3 runs/50% demote), registry rewriting and drift formatting. `--apply` and `--commit` behavior matches the original gate (`--commit` only after installation, committing only if `templates/registry.json` has changes).
- **`install-templates` default source for `promote-templates`:** `promote-templates` passes `DIR/templates/skills` as source and `$HOME/.agents/skills` (or `.agents/skills`) as destination.

## Parity gaps and host limitations

- **Interactive TUI/tmux/fzf:** the port runs `fd`, `fzf`, `tmux`, `pgrep`, search tools and editors through Blood's `Process` layer with captured stdio and forwards captured output. `fzf` and `tmux` are interactive terminal tools; full-screen UI/controlling-terminal behavior depends on the host terminal (`/dev/tty`), and the host wiring cannot `exec`-replace the process for `tmux new-session` like Bash did. Commands are run sequentially and the last nonzero exit status is returned. `fzf` receives search candidates on stdin via `spawn_stdin`.
- **`fzf-find` editor invocation:** `nvim`, `vim`, `$EDITOR` (word-split on space/tab/newline) and `less` are chosen with the same precedence. If `less` is not installed, the port reports the spawn failure and exits nonzero; Bash would also fail with `command not found`. Multi-selection preserves embedded newlines as one argument, matching quoted `"$selected"`.
- **`install-templates` output timing:** filesystem actions run through Blood `Fs` (`remove_tree`, recursive `copy_tree` with `copy_file`/`symlink`). File mode bits are preserved by `copy_file` defaults; directory mode bits are created with `make_dir_all` defaults rather than copying source directory modes. The `WARN:`/`installed:` lines and final `PASS:` line are rendered by `render_install_plan` and emitted after the copy phase, so on a mid-copy failure earlier successful lines are not printed (Bash printed them incrementally). The `PASS` count still counts every `SRC/*/` directory, including skipped ones, like the original `ls -d ... | wc -l`.
- **`seed-with-template` stdin/`sd`:** if `--body` is absent/empty after argument parsing, stdin is read until EOF (Bash `read -r -d ''`); `sd create` is invoked via `Process.run_status` with captured stdout/stderr forwarded, and its exit code propagates (signals map to `1`).
- **`promote-templates` errors:** missing registry/read errors print an error to stderr and exit `1` instead of a Python traceback. `git` commit failures return nonzero after forwarding captured output; if `git diff` cannot spawn the port exits `1` (matching `set -e` abort rather than continuing). Missing `templates/registry.json` in the drift phase emits no drift report (original `|| true` kept going). `updated_at` uses UTC ISO-8601 formatting from wall clock.
- **No host-effect VM tests:** no tests call `Fs`/`Process`/`Stdio`/`Env`; those paths are validated by `blood check` compilation and by pure-plan tests. `pgrep`/`tmux`/`fd`/`fzf` presence checks use `Process`/`which`.

## Files

- `package.blood` — package manifest (`fleet_shell_utils`, entry `fleet_shell_utils.main`, caps `Fs`, `Env`, `Process`, `Clock`, `Stdio`)
- `main.blood` — CLI entrypoint and host wiring
- `cli.blood` — subcommand dispatch and usage text
- `planning.blood` — pure argument parsers, install plan, seed tagging/template selection, tmux/fzf-find command plans, editor selection, promote args/commit message
- `util.blood`, `frontmatter.blood`, `registry.blood`, `validate.blood`, `select.blood`, `stats.blood`, `score.blood`, `drift.blood` — shared pure helpers, template registry/frontmatter parsing, token scoring, validation/scoring/drift logic
- `*_tests.blood` — VM tests (64 tests): planning/cli plus ported pure validation, selection, scoring, stats and drift tests
