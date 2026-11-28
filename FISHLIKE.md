# Nushell with fish-style completion

This is [Nushell](https://github.com/nushell/nushell) with one addition: fish-style
completion insertion. Moving through the completion menu writes the highlighted
suggestion straight into the command line, so you never need Enter to take a completion.

It is built from the matching upstream release tag plus a small patch to Nushell's line
editor ([FantomTchi7/reedline, branch `fishlike-insert`](https://github.com/FantomTchi7/reedline/tree/fishlike-insert)).
Everything else is stock Nushell.

## Turning it on

The behaviour is off by default. Add this to your `config.nu`:

```nu
if 'insert' in ($env.config.completions | columns) {
    $env.config.completions.insert = true
}
```

With it on:

- **Tab** first completes as usual (a lone match is taken, a shared prefix is filled in).
- **Tab / Shift+Tab / arrow keys** then write the highlighted suggestion into the line.
- **Typing anything** closes the menu and keeps what was inserted. A space typed right
  after a suggestion that already ends in one is not doubled.
- **Enter** closes the menu and keeps the suggestion, without running the line.
- **Esc** closes the menu and restores what you had typed.
- The **Ctrl+R** history menu is unchanged.

## Installing with Scoop

```powershell
scoop bucket add fantom https://github.com/FantomTchi7/scoop-bucket
scoop uninstall nu   # the official build provides the same `nu` command
scoop install fantom/nu-fishlike
```

## Versions

Release tags are `<nushell version>-fishlike.<n>`, for example `0.117.0-fishlike.1`.
Windows x64 zips are built by `.github/workflows/fishlike-release.yml` when such a tag
is pushed. They have the same layout as the official release: `nu.exe`, the bundled
plugins and `less.exe`.

## Upstream status

Fish-style insertion is tracked upstream as "insert on focus" in
[nushell/reedline#1283](https://github.com/nushell/reedline/issues/1283). Once it ships
in an official release, this fork is no longer needed.
