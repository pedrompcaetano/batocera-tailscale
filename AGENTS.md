# AGENTS.md

## Repository
Batocera Linux shell scripts for installing/updating Tailscale. The git repo is `batocera-tailscale/` (workspace root is its parent). Scripts run as root on a Batocera device, not on the development host. There is no build system, test suite, or CI.

## Files
- `install.sh` — installs Tailscale with subnet routes and accept-routes (no exit node).
- `install_exit_node.sh` — subnet routes + exit node + accept-routes.
- `install_exit_node_without_accept_routes.sh` — same as above but `--accept-routes=false`.
- `update.sh` — updates installed binaries/systemd files to the latest stable Tailscale, preserving state/config; requires an existing install. Warns if a saved `login_server` is not referenced by the existing service file and returns non-zero if the service fails to start.
- `custom.sh` — Batocera boot hook; starts the service and schedules a reboot on Tuesdays at 05:30.
- `get_cidr.sh`, `shutdown_at_8pm.sh` — standalone helpers. `shutdown_at_8pm.sh` backs up an existing `custom.sh`, starts the Tailscale service when present, and only reboots immediately when passed `--reboot`.

## Critical constraints
- Never execute install/update scripts on the host: they modify `/userdata/...`, `/etc/sysctl.d/99-tailscale.conf`, `/dev/net/tun`, and call `batocera-services` / `batocera-save-overlay`.
- Installed layout: `/userdata/tailscale/{tailscale,tailscaled}`, state `/userdata/tailscale/state`, log `/userdata/tailscale/tailscaled.log`, service `/userdata/system/services/tailscale`. An optional `/userdata/tailscale/login_server` stores a custom/Headscale control server URL and is passed to `tailscale up` as `--login-server`.
- All three installers duplicate the boot service script inside `cat << 'EOF' > /userdata/system/services/tailscale`. Any boot-behavior change (`tailscale up` flags, interface/CIDR setup, persistence) must be mirrored in all three heredocs. The quoted heredoc keeps `$VAR` references as runtime service variables. Services exit early for non-`start` actions, poll for the default interface/IPv4 address, wait for `tailscaled` readiness before `tailscale up`, apply forwarding via `/etc/sysctl.d/99-tailscale.conf`, and add NAT rules idempotently.
- Installers wipe `/userdata/tailscale` and use their own `/userdata/temp-tailscale-install` directory with a cleanup trap (not `/userdata/temp`). `update.sh` must preserve non-binary files in `/userdata/tailscale` (especially `state`) and use its own temp dir (`/userdata/temp-tailscale-update`). Installers start the daemon through `batocera-services start tailscale` rather than spawning duplicate `tailscaled` processes.
- Never hardcode a Tailscale version or versioned extraction directory. Download `https://pkgs.tailscale.com/stable/tailscale_latest_${arch}.tgz` and derive the extracted dir with `tar -tzf ... | head -n1 | cut -d/ -f1`. `install.sh` runs `gunzip` then `tar -xf *.tar`; exit-node installers extract `.tgz` directly.
- Architecture mapping is duplicated in all installers and `update.sh` and must stay in sync. `x86_64|amd64` maps to `amd64`, `x86|i386|i686` to `386`, `aarch64|arm64` to `arm64`, `armv7l|armv6l|aarch32|arm` to `arm`, and `riscv64` to `riscv64`; unsupported architectures fail fast.
- Scripts are documented for `curl ... | bash`; interactive prompts must read from `/dev/tty`, not stdin (stdin contains the script). Default safely when no TTY is available. The Headscale prompt normalizes a bare domain to `https://...` and saves the value to `/userdata/tailscale/login_server`.
- README curl commands for existing installers point to the `codecs02-marcher` raw URL while `update.sh` uses `the-diy-daddy`; do not rewrite these URLs without checking intent.

## Verification
- Syntax-check changed scripts: `bash -n *.sh`.
- When touching download/extraction logic, verify the live latest archive layout: `curl -sL https://pkgs.tailscale.com/stable/tailscale_latest_amd64.tgz | tar -tzf - | head -n1` (output is `tailscale_<version>_amd64/`).
