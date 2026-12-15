# homebrew-den

The Homebrew tap and the Scoop bucket of [den](https://github.com/lukaszgard/den), the
Developer Environment Navigator: tunnels, IAM tokens and runbooks for private AWS data
stores, in one TUI.

## Install

macOS and Linux, with [Homebrew](https://brew.sh) (on Linux, 4.5 or newer):

```sh
brew install lukaszgard/den/den
```

Windows, with [Scoop](https://scoop.sh):

```powershell
scoop bucket add den https://github.com/lukaszgard/homebrew-den
scoop install den/den
```

Upgrade with `brew upgrade lukaszgard/den/den` or `scoop update den`. Other ways to
install den, and how to uninstall it: [docs/install](https://github.com/lukaszgard/den/blob/main/docs/install/README.md).

## What is here

- `Casks/den.rb`: the Homebrew cask, the release's own binary for macOS and Linux, with
  the shell completions. den is not signed by Apple, so the cask clears the quarantine
  flag when it installs it.
- `bucket/den.json`: the Scoop manifest.

Both are written by [den's release workflow](https://github.com/lukaszgard/den/blob/main/.github/workflows/release.yaml)
(GoReleaser) for every release. Do not edit them by hand: the next release overwrites
them. Problems with den itself go to [its issues](https://github.com/lukaszgard/den/issues).
