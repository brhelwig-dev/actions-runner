# actions-runner

The [GitHub Actions runner](https://github.com/actions/runner/pkgs/container/actions-runner)
on Debian Trixie with extra build tools, for self-hosted runners on arm64 Linux.

```
ghcr.io/brhelwig-dev/actions-runner:latest
```

## What it adds

| Tool | Source |
|---|---|
| `build-essential`, `gh`, `libarchive-tools` (`bsdtar`), `libgl1`, `libglib2.0-0t64`, `nodejs`, `perl`, `sqlite3`, `xz-utils` | Debian packages |
| `uv`, `uvx` | [`ghcr.io/astral-sh/uv`](https://github.com/astral-sh/uv) |
| `bun`, `bunx` | [`oven/bun`](https://hub.docker.com/r/oven/bun) |
| `go` | [`golang`](https://hub.docker.com/_/golang) |
| `zig` | [ziglang.org](https://ziglang.org/download/), in `/usr/local/zig` |
| `helm` | [get.helm.sh](https://helm.sh/docs/intro/install/) |
| `sccache` | [mozilla/sccache releases](https://github.com/mozilla/sccache/releases) |
| `typst` | [typst/typst releases](https://github.com/typst/typst/releases) |
| Rust stable with `clippy` and `rustfmt` | [rustup](https://rustup.rs), in `/usr/local/cargo` and `/usr/local/rustup` |

The runner, the Docker CLI and buildx are copied from the upstream image. `git`, `curl`, `jq`
and the other tools it has come from Debian.
Mount a Docker socket into the container to build images.

To add a Debian package, add it to the sorted list in the [`Dockerfile`](Dockerfile).

## Builds

The [workflow](.github/workflows/build.yml) builds the image on every push and pull request,
and pushes `latest` from `main` and once a day. The daily build picks up new Debian packages
and Rust stable. The runner, `uv`, `bun` and `go` images are pinned in the `Dockerfile`, and
[Dependabot](.github/dependabot.yml) opens a monthly pull request when one has a new release.
The `zig`, `helm`, `sccache` and `typst` downloads are pinned by version and checksum in the
`Dockerfile`; Dependabot does not track them, so update them by hand.
