# mgit: Git CLI and terminal UI for log search and Git Flow

`mgit` wraps your installed Git command. Use it to find commits by author,
date, message, path, or branch, manage Git Flow branches, and inspect
conflicts during a merge or rebase. An optional Textual terminal UI lets
you browse history, status, branches, and conflicts from the same tool.

## Install from source

You need Git and Python 3.11 or later. In Termux, install those prerequisites
with `pkg install git python` and check your Python version.

```bash
git clone https://github.com/mmgghh/mgit.git
cd mgit
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
mgit --help
```

Install from this checkout. The `mgit` name on PyPI belongs to a different
project.

## Quick start

Run these commands inside a Git repository:

```bash
mgit branch list
mgit log --author alice --since '30 days ago' --no-merges
mgit log --grep 'login' --path src/
mgit diff --staged
```

In a repository that uses Git Flow, run `mgit flow init` to configure the
workflow and `mgit flow feature start login` to start a feature branch.
Use `mgit <group> --help` for the available subcommands and flags.

## Configuration

Global config: `~/.config/mgit/config.toml`. Per-repo override: `.mgit.toml`
at the repo root. Read a value with `mgit config get <key>`, write one with
`mgit config set <key> <value>` (add `--global` to write to the global file).

## Diffs and conflicts

If [delta](https://github.com/dandavison/delta) is installed, `mgit diff`
(on a terminal) and every diff in the TUI are shown through it in
side-by-side layout; otherwise you get plain `git diff` output. Set
`mgit config set diff.side_by_side false` for delta's unified layout (with
delta's default styling, since this bypasses your gitconfig `[delta]`
settings).

During a merge, rebase, cherry-pick, revert or `git am`, `mgit conflicts show <path>`
says which side is which — during a rebase git's "ours" is the upstream you
are rebasing onto and "theirs" is your own commit — then diffs the two sides
(`--mode base-ours` / `--mode base-theirs` show what each side changed).

## TUI

To add the interactive Textual terminal UI, run this from the source checkout:

    python -m pip install '.[tui]'
    mgit tui

It has five tabs: Run (browse, fill in, and execute any mgit command,
including stash, git-flow, merge/rebase, and other mutating operations),
Status (`r` to refresh), Conflicts (each conflicted file's two sides, named
by what they are, plus their diff; `1`/`2` take a side, `e` edits, `a` marks
resolved, `m` cycles the diff, `C`/`A` continue/abort — the TUI opens here
when a conflict is in progress), Branches (list/switch, `Enter` to switch),
and Log (a commit browser with author/since/until/grep filters, `d` on a
commit to view its diff). Press `F1` for all keys.

## License

[MIT](LICENSE).
