# ForgeFS

**Isolated, auditable workspaces for concurrent coding agents. Built in Rust.**

Each agent works from a pinned snapshot. Publishing is compare-and-swap: one agent advances a ref,
a loser's work is kept in an explicit fork, and stale reads refuse checkin instead of silently
merging against moved dependencies. Releases are ed25519-sealed snapshots verified from disk.

Pre-1.0 · single node · Unix only · not a kernel/FUSE mount · not a Git backend.
For one agent and one checkout, Git is simpler.

## Install

Release v0.4.0 (Linux/macOS, x86-64/ARM64) — see
[releases](https://github.com/zozo123/forgefs/releases) for tarballs + SHA256SUMS, or build main:

```bash
cargo install --locked --git https://github.com/zozo123/forgefs forge-cli
forge --version
```

## Try it

```bash
forge init ./demo
export FORGE_DIR="$PWD/demo" FORGE_CAP="$PWD/demo/.forge/keys/root.cap"
forge import --ref work ./app
A=$(forge session open --from=work); forge mount --ns "$A" / ref:work --rw
forge write --ns "$A" /a.txt --text hello
forge checkin --ns "$A" -m hello
forge fsck --full
```

Full two-agent walkthrough, costs, and limits: [docs/REFERENCE.md](docs/REFERENCE.md).

## For agents

```text
Load ForgeFS from https://github.com/zozo123/forgefs — clone it, then read README.md,
AGENTS.md, INVARIANTS.md, CLI_ABI.md, and docs/REFERENCE.md in full before acting.
You are one session pinned to a snapshot: read through your mount, write to your overlay,
check in with compare-and-swap. A lost CAS forks your work; a stale read refuses checkin.
Never overwrite another agent's ref, never widen your capability, never hide a conflict.
Name the invariant (I1–I25) your change touches. Evidence over claims.
```

## Docs

[Invariants](INVARIANTS.md) · [CLI ABI](CLI_ABI.md) · [Format](FORMAT.md) ·
[Reference](docs/REFERENCE.md) · [Security](SECURITY.md) · [Contributing](AGENTS.md) ·
Apache-2.0 · by [Yossi Eliaz](https://github.com/zozo123)
