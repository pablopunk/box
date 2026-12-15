---
name: box
description: Proxmox LXCs on demand for agents. Spin up disposable Debian LXC sandboxes on any Proxmox host with the `box` CLI — new/exec/ssh/cp/snap/stop/resume/kill, TTL, mise-managed runtimes, Docker, headless Chromium and an Xvfb GUI screenshot path. Use when the user wants a throwaway Linux box, an isolated place to run web workflows, take browser screenshots, build studies, or run untrusted/experimental code, or says "box", "sandbox", "spin up a box". Keeps browser windows and heavy processes off the user's machine.
---

# box

Proxmox LXCs on demand for your agents. Ephemeral unprivileged Debian containers, linked-cloned from one golden template over SSH to the PVE host. Use-and-destroy by design.

**Full CLI reference: `box -h`** — it documents every command, flag and semantic. This file is the short version, plus how agents should use it.

## One-time setup

```sh
curl -fsSL https://raw.githubusercontent.com/pablopunk/box/main/install.sh | sh
```

Installs `box` in `~/.local/bin`, copies this skill, and runs the guided `box init` TUI (Proxmox host, SSH key, read-only checks, template download, golden build). Run `box` from PATH; install it on each machine and add `~/.local/bin` to PATH. Prereq: SSH to the PVE host with key auth. Flags (`box init --host …`) skip the TUI for scripts. The PVE host is usually on a LAN: add its Tailscale address once (`box init --force --host root@<lan-ip> --alt root@<tailscale-ip>`; `box init` offers it when Tailscale runs on both ends) and box falls back to it by itself when the LAN is unreachable, returning to the LAN when it answers. Both addresses share one pinned host key; a mismatch is refused.

## Everyday flow

```sh
box new --name unmod-1234 --mem 2048 --tools "node@24 pnpm"   # -> "<id> <ip>", sets current
box exec current -- uname -a                  # run commands (stdin passes through)
box cp ./fixtures/ current:/root/fixtures/    # copy in; box cp current:/root/out.png ./ copies out
box snap https://app.example.com ./shot.png   # headless Chromium screenshot, run inside the box
box shot current ./display.png                # Xvfb :99 screenshot of the box's display
box fonts current                             # Inter/JetBrains Mono font stack in a box from an older golden
box ssh current                               # persistent tmux shell; reconnects + reattaches if the connection drops
box job run current --lease 3h -- ./long.sh   # detached job: id, log, exit status (box job ls|log|stop)
box kill current -f                           # destroy when done (use-and-destroy)
```

## When to use it

- **Use it for** web workflows in isolation: browser screenshots and before/after comparisons against a testing or PR-preview URL, driving a headless browser or Playwright, building or seeding studies, running untrusted or experimental code. Nothing opens on the user's machine.
- **Do not use it for** the code loop. Editing, git and CI-checked lint/tests stay in the local worktree; a box needs no repo clone for a browser run.
- **One box per task**, named for it (`--name unmod-1234`). Give a browser box `--mem 2048`. Always `box kill <id> -f` when the task ends. A forgotten box expires after its idle lease and is cleaned up only if the host timer is installed (`box cleanup install`; report-only until a human enables `stop`/`destroy`); otherwise `box gc --destroy -f`.

## Rules for agents

- **`current` is per session.** It is the last box *this* agent session created or resumed, keyed by `$BOX_SESSION`, else `$CLAUDE_CODE_SESSION_ID`, else `$CODEX_THREAD_ID`. Parallel agents never resolve `current` to each other's box. A runtime with none of these set shares one `current`: set `BOX_SESSION` or pass the id.
- **Secrets never go in arguments.** Fetch them on the user's machine and pipe them in: `printf %s "$TOKEN" | box exec current -- 'umask 077; cat > /root/.token'`, or `box cp` a file with mode 600. Boxes are disposable; kill them when done.
- **Runtimes come from mise.** `box new --tools "node@24 pnpm@12.4.2 go@latest"` or `box exec current -- 'mise use -g node@24'`. Do not `apt-get install` language runtimes.
- **Playwright** can use the system Chromium (`executablePath: $(which chromium)`); Chromium runs headless with `--no-sandbox` in the container.
- **Network:** boxes get static IPs (`192.168.1.40-99` by default, outside the router DHCP pool, ping+ARP verified) so a flaky router DHCP can never leave a box address-less. A box reaches the internet, the testing environment and PR previews (`pr-<N>-maze-webapp.testingmazeco.cloud`). No VPN or local dev environment is needed for those.
- **Capacity:** at most `MAX_RUNNING` boxes run at once (default 6, set in `~/.config/box/config`). The host RAM guard is the real limit. If `box new` refuses, stop or kill one (`box list`, `box kill <id> -f`). Low swap alone never blocks — it only warns.

## Key semantics

- Boxes: unprivileged LXC, `nesting=1,keyctl=1`, DHCP, with a **lease** (default 1h idle). `exec`/`ssh`/`cp`/`snap`/`shot` and an attached session renew it, never past `MAX_LIFETIME` (7d) since creation. `box extend <id> 3h` or `box resume --ttl` set it explicitly.
- **Never rerun a command after a dropped connection** unless it is idempotent: it may have finished. `box new` is safe: it reconciles by request id instead of creating a second box. Use `box job run` for work that must outlive the connection.
- **Unattended cleanup** (`box cleanup install`, host timer every 5 min, works with every client offline): expired + 10m grace -> stop; +24h -> destroy. Starts report-only (`box cleanup preview`). Acts only on boxes in the host registry whose metadata agrees, rechecks the lease under a per-box lock, skips boxes with snapshots. Boxes made before this feature need `box adopt <id|all>`.
- `box doctor` checks routes, host, leases, tmux and backups; `box doctor --e2e` also creates, uses and destroys a throwaway box.
- Destructive commands (`kill`, `gc --destroy`) confirm on a TTY and require `-f` in scripts/agents.
- `box` only touches ids in its configured range with PVE tag `box`; anything else is refused.
- Resource guards refuse new boxes when host RAM/swap is tight, `MAX_RUNNING` is reached, or storage is full.
- **Backups:** PVE always backs up a container's rootfs (`backup=0` only works on extra mount points), so box excludes every box id, and the golden, from all-guest backup jobs before the CT exists. `box doctor` verifies it (exit 1 on FAIL); `box doctor --fix` adds missing exclusions. Run it after changing backup jobs on the host.
- Opt-in `--gpu` shares the host GPU via a DRM device bind — verify with a real encode, not just device listing.
- Golden image ships tmux, mise (with node LTS), Docker, Chromium, xdg-utils, rsync and Xvfb/Openbox/xdotool/scrot. Text renders in a UI font stack: fontconfig resolves `sans-serif`, `system-ui` and the macOS system font names (`-apple-system`, `BlinkMacSystemFont`, `SF Pro`) to Inter, and `monospace`, `ui-monospace`, `SF Mono` and `Menlo` to JetBrains Mono (the NL cut, without ligatures), with Noto Color Emoji, `hintslight`, antialiasing and no subpixel rendering (`/etc/fonts/local.conf`). Chromium's own default for a bare CSS `sans-serif` is Arial, which still renders as Liberation Sans, so pages should name `system-ui` in their font stacks. `box fonts <id>` installs the same font stack in a box cloned from an older golden, without recreating it. GUI apps need the Xvfb display (start it with `box shot`, then use `DISPLAY=:99`). Heavy toolchains install per box with `--tools`, not in the golden. Rebuild it with `box golden build --force` after changing the provisioning script.
