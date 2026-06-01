# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Lima VM templates for spinning up Ubuntu development VMs. There is no application code, build, or test suite — the artifacts are YAML templates consumed by `limactl`.

## Files

- `ubuntu-tmpl.yaml` — the base template. Inherits from `github:lima-vm/lima/templates/_images/ubuntu-26.04.yaml`. Provisions Docker, dev tools (git, node, go, clang, ripgrep, fish, clojure, etc.), the Claude Code apt package, `mise`, `uv`, `codex`, and `pi-coding-agent`. Configures `host.docker.internal`, sets `CLAUDE_CONFIG_DIR`, and adds `~/.local/bin` to `PATH` across bash and fish startup files.
- `shelezyaka.yaml` — a personal overlay that `base`s on `ubuntu-tmpl.yaml` and adds host mounts (`~/.claude`, `~/.codex`, `~/.pi`, `~/proj/github.com/...`, `~/tmp`) plus `ssh.forwardAgent`. Use this as the pattern when adding new per-host overlays.

## Running a template

```sh
limactl start ./ubuntu-tmpl.yaml          # base VM
limactl start ./shelezyaka.yaml           # with mounts/agent forwarding
limactl shell <vm-name>
limactl delete -f <vm-name>               # tear down and recreate after template edits
```

To validate a template change end-to-end, start it fresh and watch provisioning:

```sh
limactl start --tty=false ./ubuntu-tmpl.yaml
limactl shell <vm-name> sudo tail -f /var/log/cloud-init-output.log
```

The `probes:` block in `ubuntu-tmpl.yaml` will fail VM start if `docker`, `claude`, `codex`, or `pi` aren't installed — those are the contract the template guarantees.

## Editing conventions

- **Provisioning scripts must be idempotent.** Re-running provisioning (or layering an overlay) should not double-install or duplicate shell-profile lines. The `add_shell_line` helper in the user-mode script is the pattern — grep for a marker, append only if missing. Follow it for any new shell-profile edits.
- **Apt repos pin to signed keyrings under `/etc/apt/keyrings/`.** When adding a new third-party package, fetch the signing key, verify the fingerprint (`gpg --show-keys --with-colons ... | grep -q "fpr:::::::::<FP>:"`), and reference it via `signed-by=` in the sources list. Don't use `apt-key` or unsigned repos.
- **The Claude Code apt channel is `latest` (rolling).** Don't pin it to a version unless explicitly asked.
- **Overlays compose via `base:`.** Keep host-specific concerns (mounts, agent forwarding, resource overrides) in overlay files; keep the generic toolchain in `ubuntu-tmpl.yaml`.
- **Rely on Lima defaults for VM and mount type.** The `github:` base requires Lima >= 2.0; current Lima selects VZ by default on compatible macOS hosts and uses virtiofs with VZ. Only add an explicit `vmType` or `mountType` when a real caller needs to differ.
