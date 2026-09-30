---
name: project-wanvisor-source-of-truth
description: "Where the authoritative wanvisor (and other user-space app) sources live vs. this machine's stale copy"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-13T08:48:27.399Z
---

The `wanvisor` app (and presumably other user-space apps under `/nox/sbox/apps/` on this machine, "luna") found at `/nox/sbox/apps/wanvisor` on luna is a **much older version**. The current/authoritative sources live only on a separate VM that also holds the Yocto extensible SDK used to build these apps.

**Why:** Stated directly by the user (2026-09-11) after I analyzed `/nox/sbox/apps/wanvisor` on luna and proposed a QMI-integration design based on it — that analysis was against stale code and should not be trusted as a description of the current app.

**How to apply:** Do not treat `/nox/sbox/apps/*` (or `/nox/quec/nox/apps/*`) on luna as current when giving suggestions about application-level code (as opposed to the Yocto BSP/meta-layer work, which does live authoritatively in this working directory `/nox/yocto-routex-rz6`). There is no git repo yet for these apps — sync from the SDK VM to luna happens manually, with git control introduced only at official release time. See also [[feedback_read_only_suggestions]].

**Update 2026-09-11**: set up a maintained rsync mirror instead of relaying through the peer Claude Code session (`sbox-virtual-brooks`) for every file read. The VM is reachable from luna via `ssh -p 22222 noxium@<PC's VPN IP>` (VirtualBox NAT port-forward from the user's PC, which the user reaches over an office VPN from home; key auth set up, `~/.ssh/id_ed25519` on luna). Current sources are mirrored at `~/sbox-apps/` on luna (home dir, not `/nox` — `/nox` is root-owned, not writable by the `noxium` user) via:
```
rsync -av --delete --exclude='output' --exclude='build' -e "ssh -p 22222" noxium@<PC's VPN IP>:/home/noxium/sbox/apps/ ~/sbox-apps/
```
`~/sbox-apps/` is a snapshot, not live — re-run that rsync before trusting it if meaningful time has passed or the user mentions editing on the VM.

**Update 2026-09-13**: confirmed explicitly by the user — the only valid source for app code (wanvisor, netmng, etc.) is what's on the VM and synced to `~/sbox-apps/` on luna. This replaced an earlier, now-corrected assumption. Concretely: mid-session, after many rsyncs, a suggestion was given for `ifas.c`'s `busca_ipv4_ipv6()` based on a *remembered* version of the function from a much earlier read (which had actually been the very first, stale read of `/nox/sbox/apps` on luna, before the VM sync was even set up) — not from the current synced copy. The real current function had a different signature/structure entirely. User caught it: "Te estás confundiendo de fuentes." **Lesson: always re-read the file from `~/sbox-apps` fresh (after an rsync) before citing or patching its code, even if it was read earlier in the same session — do not rely on memory of a file's contents from earlier in a long session, since the VM copy changes frequently during active development and earlier reads may predate the sync setup entirely or simply be stale.**

**Update 2026-09-12**: the PC's VPN IP is NOT stable — it changed between sessions (was `10.133.1.73` on 2026-09-11, became `10.133.1.128` on 2026-09-12). Before assuming the connection is reachable, don't reuse a previously-recorded IP from memory as fact — ask the user for the current VPN IP if a connection attempt gets "No route to host", and re-run `ssh-keyscan -p 22222 -t ed25519 <ip> >> ~/.ssh/known_hosts` for any new IP (same host key, different known_hosts entry per IP, so a fresh IP needs its host key trusted again before rsync/ssh will work non-interactively). `/nox/sbox/apps` (the old stale local path on luna) is unrelated and still stale; don't confuse the two.
