# homebrew-claudemon

The Homebrew tap for [claudeMon](https://github.com/todddube/claudeMon), a task manager for Claude Code
in your terminal.

```sh
brew install todddube/claudemon/claudemon
claudemon install
```

- `claudemon install` adds claudeMon's status-line tap to Claude Code (unrelated to this Homebrew tap).
- Upgrade with `brew upgrade claudemon`.
- The newest commit instead of the latest release: `brew install --HEAD todddube/claudemon/claudemon`.
- Remove: `claudemon uninstall`, then `brew uninstall claudemon` and `brew untap todddube/claudemon`.

## Maintainers

`Formula/claudemon.rb` is a copy. Its source is
[Formula/claudemon.rb in claudeMon](https://github.com/todddube/claudeMon/blob/main/Formula/claudemon.rb),
and the `sync` workflow copies it here every six hours (or on demand: Actions → sync → Run workflow).
Change the formula in claudeMon, not here. Releases are described in claudeMon's
[docs/RELEASING.md](https://github.com/todddube/claudeMon/blob/main/docs/RELEASING.md).
