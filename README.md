# homebrew-tap

Private Homebrew tap for RossGartlandDA-built tools.

## Usage

```sh
brew tap RossGartlandDA/tap
brew install bean
brew upgrade bean
```

Brew strips the `homebrew-` prefix, so the tap is referenced as `RossGartlandDA/tap` even though the repo is `homebrew-tap`.

## Formulae

| Tool | Formula                  | Source repo                                |
|------|--------------------------|--------------------------------------------|
| bean | [`Formula/bean.rb`](Formula/bean.rb) | https://github.com/RossGartlandDA/bean-cli |

## How releases land here

`bean-cli` runs [GoReleaser](https://goreleaser.com) on every `v*` tag push. GoReleaser:

1. Builds the binaries for macOS (arm64 + amd64) and Linux (amd64).
2. Attaches them to a GitHub Release on `bean-cli`.
3. Computes their SHA256s.
4. Commits an updated `Formula/bean.rb` to this repo via a personal-access token (`HOMEBREW_TAP_TOKEN`).

Engineers' `brew upgrade bean` then sees the new formula on their next refresh.

## Adding a new tool

1. Configure GoReleaser in the tool's repo with a `brews:` block targeting this repo.
2. Give that repo's release workflow a token with `contents:write` on this tap.
3. Tag a release in the tool's repo; the formula appears here automatically.

## Manual formula updates

Avoid hand-editing `Formula/*.rb`. If a hotfix is unavoidable, bump the version and SHA256s in place, then make sure the next GoReleaser-driven release picks up cleanly.
