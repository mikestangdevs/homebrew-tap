# mikestangdevs/homebrew-tap

Homebrew tap for [fang](https://github.com/mikestangdevs/fang), a fast ripgrep competitor written in Rattle.

## Install

```bash
brew install mikestangdevs/tap/fang
```

Or tap first:

```bash
brew tap mikestangdevs/tap
brew install fang
```

## Supported platforms

fang `v0.1.0` ships a prebuilt static binary for **Linux x86-64 with AVX2** only, so this formula works with Linuxbrew on x86-64. macOS and ARM64 builds are not available yet.

## Updating

`Formula/fang.rb` is updated automatically by the `update-homebrew-tap` workflow in the fang repository whenever a release is published.

## License

MIT. See [LICENSE](LICENSE).
