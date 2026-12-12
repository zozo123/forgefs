# ForgeFS

**Isolated, auditable workspaces for concurrent AI coding agents. Built in Rust; pre-1.0.**

By [Yossi Eliaz](https://github.com/zozo123) · [Site](https://zozo123.github.io/forgefs/) · [Collected works](https://zozo123.github.io/)

Agents work in isolated sessions whose mounts are pinned to a snapshot, and publish by compare-and-swap:
one agent advances the ref, a loser's work is kept in an explicit fork, and a checkin is refused if
anything the agent *read* has since moved. Content-addressed (BLAKE3), with ed25519-sealed releases.
A CLI (or local daemon), not a FUSE mount or a Git backend. For one agent and one checkout, Git is simpler.

Related: [sandboxed-shell](https://github.com/zozo123/sandboxed-shell) runs an agent's shell commands in an
OpenShell sandbox · [DeltaOS Gym](https://github.com/zozo123/deltaos-gym) grades agent-written Linux and eBPF
changes and writes a receipt for each reward.

## Install

v0.4.0 for Linux and macOS, x86-64 and ARM64 (no Windows):
```bash
V=0.4.0; T=x86_64-unknown-linux-gnu; U=https://github.com/zozo123/forgefs/releases/download/v$V
curl -fsSLO "$U/forge-$V-$T.tar.gz" -O "$U/SHA256SUMS" && sha256sum --ignore-missing -c SHA256SUMS
tar -xzf forge-$V-$T.tar.gz && sudo install forge-$V-$T/forge /usr/local/bin/ && forge --version
```
Other `T`: `aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, `aarch64-apple-darwin` (macOS: `shasum -a 256`).
Or build `main` (Rust 1.89+, a C compiler): `cargo install --locked --git https://github.com/zozo123/forgefs forge-cli`.

## Try it

Two agents race to publish `work`, then one reads a dependency that moves. In an empty directory:
```bash
mkdir -p app dep && echo v1 > app/main.txt && echo 'API = 1' > dep/api.txt
forge init ./demo && export FORGE_DIR="$PWD/demo" FORGE_CAP="$PWD/demo/.forge/keys/root.cap"
forge import --ref work ./app && forge import --ref deps ./dep
A=$(forge session open --from=work); forge mount --ns "$A" / ref:work --rw
B=$(forge session open --from=work); forge mount --ns "$B" / ref:work --rw
forge write --ns "$A" /a.txt --text alice; forge checkin --ns "$A" -m alice
forge write --ns "$B" /b.txt --text bob; forge checkin --ns "$B" -m bob; echo "exit $?"
forge mount --ns "$A" /vendor ref:deps; forge read --ns "$A" /vendor/api.txt
echo 'API = 2' > dep/api.txt && forge import --ref deps ./dep
forge write --ns "$A" /a.txt --text v2; forge checkin --ns "$A" -m v2; echo "exit $?"
```
Alice: `updated work`. Bob: `forked work -> heads/agents/anon/forks/work/…`, exit 0 (lost the race, work
kept). Alice again: `stale observation of /vendor:/api.txt`, exit 4, though she wrote only `/a.txt`.

## For agents

```text
Use ForgeFS (https://github.com/zozo123/forgefs) as your workspace. Read README.md and CLI_ABI.md
first; also AGENTS.md and INVARIANTS.md before changing ForgeFS itself.
- Use only the capability you were granted (forge grant ... --agent <you>), never root.cap.
- Own session: forge session open --from=<ref>; forge mount --ns <s> / ref:<ref> --rw; read/write;
  forge checkin --ns <s> -m <msg>.
- Trust exit codes, not prose. 0 plus "forked <ref> -> <fork>": you lost the race, work is in the fork;
  report it. 4: something you read moved; re-read, re-check, check in again. 3: busy, retry.
  1: denied or bad input; do not escalate. 2 or 5: stop and tell the operator.
- Never delete or overwrite another agent's ref, widen a capability, or hide a conflict.
```

## Limits

- Pre-1.0. Single node, Unix only, no replication. Not POSIX: symlinks refused, only the exec bit kept.
- Whole blobs must fit in memory; one object is one file (size disks by inodes). Power loss is modelled, not proven.
- Slower than Git: 131.4 ops/s via the CLI vs 344.9 for Git worktrees, 32 agents on one VM ([costs](https://github.com/zozo123/forgefs/blob/main/docs/REFERENCE.md#what-it-costs)).
- Docs on `main` may name verbs v0.4.0 lacks (`resolve`, `handoff`, `receipt`): [v0.4.0 docs](https://github.com/zozo123/forgefs/tree/v0.4.0).
  Opening an older repository: read the [upgrade notes](https://github.com/zozo123/forgefs/blob/main/docs/REFERENCE.md#upgrading-a-v021-repository) first.

## Docs

[Reference](https://github.com/zozo123/forgefs/blob/main/docs/REFERENCE.md) (worked example, [limits](https://github.com/zozo123/forgefs/blob/main/docs/REFERENCE.md#limits), [crate map](https://github.com/zozo123/forgefs/blob/main/docs/REFERENCE.md#layout)) · [CLI ABI](CLI_ABI.md) · [Invariants](INVARIANTS.md) · [Format](https://github.com/zozo123/forgefs/blob/main/FORMAT.md) · [Security](https://github.com/zozo123/forgefs/blob/main/SECURITY.md) · [Contributor rules](https://github.com/zozo123/forgefs/blob/main/AGENTS.md).
Crates: `forge-types` `forge-core` `forge-store` (objects) · `forge-cap` `forge-ns` (authority) · `forge-merge` `forge-protocol` `forge-api` `forge-cli` (integration).

Sibling: [CrystalFab](https://github.com/zozo123/crystalfab) — the evidence-gated agent factory (liquid inside, crystal out, human promotes).

Apache-2.0, see [LICENSE](LICENSE).
