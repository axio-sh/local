# Axio Local

`axio-local` is the Rust CLI for running coding agents against a local model
server with an isolated configuration home and a restore guard. It is the
optional Axio workstation component `axio/local`. This checkout owns its
install and source actions and has no deployment or routed preview.

## Commands

Run from this checkout with Rust 1.98.1 from `rust-toolchain.toml`.

```bash
cargo fetch --locked
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo build --release --locked
./target/release/axio-local --help
cargo install --path . --locked
axio-local --dry-run <harness>
axio-local status
```

CI runs fmt, Clippy, tests, the release build and help on Ubuntu and macOS.
Unit tests need neither network nor real agents. Dry run prints the launch
environment and generated config without launching an agent. Put global flags
before the harness name because trailing arguments pass through.

## Safety and gotchas

- Harness builders write generated config under
  `~/.config/lmrun/homes/<harness>`. Keep the real configuration directories
  outside builder writes. Keep the per-file and per-home locks for the entire
  launch, including the home lock in `reset`.
- Keep pre-launch copies and hashes and post-launch restore for altered or
  deleted protected files. Report partial restore failures. Keep the parent
  alive on Ctrl+C so it can restore, and forward SIGTERM and SIGHUP once.
- Send all values emitted as shell text by `env` and `--dry-run` through
  `export_lines` and its POSIX `shell_quote` because callers can evaluate it.
- Preserve the local-or-host model server boundary. Normalize the URL before
  appending API paths. Selection precedence is explicit `--url`, profile,
  then the normal server lookup starting with `LMRUN_URL`. All harnesses use
  the shared `orchestrator` and `worker` roles.
- Keep UTC snapshot stamps in `time`. Claude's `unrecognized_model` log is
  cosmetic. In scripts, use `-p < /dev/null` to avoid a stdin wait. oMLX
  hot-cache size needs a size such as `16GB` instead of a percentage.
- Keep source-only checks on fixtures. Real agent launches, mutation of real
  configuration homes and native acceptance require separate authorization.
  Keep foreground GUI off the owner's Mac. Commit, push, tag or release only
  when explicitly asked. Keep secrets outside source and output.

## Definition of done

Pass the CI commands and keep the README and clap help in sync with the
implemented options and harnesses. For authorized native acceptance, use the
README's Status matrix and confirm each affected harness uses a tool and
closes with `real configs untouched`. Prove restore on an isolated fixture
with a `RESTORED` line and byte-identical recovery. Record native results
separately from source checks.

## Docs

This repository's notes are in the Umbral vault (`~/umbral/vault`), not in
this repository. Start at its component note, then the brand's home note:

1. `~/umbral/vault/axio/components/axio-local/Axio Local.md`: what this
   repository is, where it runs and how it's released.
2. `~/umbral/vault/axio/Axio.md`: the brand and its other components.

Without the vault on this machine, the same paths are in
[axio-sh/docs](https://github.com/axio-sh/docs). Find any note with
`python3 ~/umbral/vault/handbook/tools/find-note.py <component-id or name>`.

Axio vault folder `~/umbral/vault/axio/components/axio-local/` (GitHub
`axio-sh/docs`).

- Check and build with `umbra products --root . check axio/local` (and `build`); installs stay in this repository's own install root.
- Read the [agent guide](https://github.com/axio-sh/docs/blob/main/components/axio-local/axio-local-agent-guide.md) when adding a harness, changing server detection or planning native launch and restore checks.
