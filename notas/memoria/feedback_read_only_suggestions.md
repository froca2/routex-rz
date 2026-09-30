---
name: feedback-read-only-suggestions
description: "User wants consult-and-suggest workflow, not direct file edits, across all machines/VMs for this project"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 0ce83114-12e6-486d-90a1-53155707a173
  modified: 2026-09-14T15:12:49.044Z
---

Do not edit files directly in this project (yocto-routex-rz6 BSP repo, and any connected VM with the Yocto SDK + user-space application sources). Instead, read/consult the relevant files and present the suggested change (diff or exact snippet) for the user to apply themselves.

**Why:** Explicitly stated after I had already made direct edits earlier in the same session (routex_defconfig kernel config changes, packagegroup-nox-apps.bb RDEPENDS) while investigating the Fibocom FG132-GL PPP→QMI migration. The user said this preference applies "también para luna" (also for this machine, luna) — i.e. not limited to the separate VM holding the SDK/app sources, it's a general workflow preference for the project going forward.

**How to apply:** When asked to make a change to any recipe, defconfig, kernel patch, or application source in this project (this machine or a connected VM), do not call Edit/Write on the target files. Instead, show the proposed change as a diff/snippet in the response and let the user apply it. This holds even in Auto Mode's "make the reasonable call and keep going" bias — this instruction overrides that default for file edits specifically. Read-only investigation (Read, Bash for grep/find/lsusb/dmesg/qmicli diagnostics, WebSearch/WebFetch for docs) is still fine and expected.

**Update 2026-09-14**: within an active debugging/implementation session on the SDK VM's app sources, the user has repeatedly asked me to apply a proposed diff directly ("Aplícalo por esta vez", then plain "Sí" to later apply-offers, several times over) rather than pasting it for manual application. The default (present a diff, don't touch files) still stands as the opening move for any new proposal — but once the user has approved applying it (explicitly, per change), the established working mechanic is: edit the local rsync mirror (`~/sbox-apps/...`) with Edit, `scp -P 22222` the changed file(s) up to the VM, then `rsync` back down and confirm the file list matches exactly what was pushed (round-trip verification) before reporting done. Keep defaulting to diffs-only for a *new* proposal; only skip straight to applying when the user has already said yes to that specific change in this conversation.
