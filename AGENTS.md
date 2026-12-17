# igc-pcie-link-lost

Findings, fix and monitor for the Intel I225-V `igc` "PCIe link lost" fault. Markdown plus systemd user units.

## Cold start
Read `HANDOFF.md`, `TASKS.md` and `DECISIONS.md` before exploring or editing.

## Rules
- Keep observed facts, suspicions and ruled-out causes separate in `README.md`. Never call the fix proven without running time to back it.
- On a new drop or verdict, update the README status line and drop log.
- This repo is public: no MAC addresses, IPs, disk UUIDs, hostnames or raw logs.
- `systemd/` must match the installed copies in `~/.config/systemd/user/`.
- Keep `TASKS.md`, `DECISIONS.md`, `README.md` and `HANDOFF.md` current. Keep this file under 60 lines.
- Make small commits after verified changes and push to `origin`.

## Verify
- `systemd-analyze --user verify systemd/lan-drop-check.service systemd/lan-drop-check.timer`
- `journalctl -q _TRANSPORT=kernel -g 'PCIe link lost' -o short-iso` (not `-k`, which covers only the current boot)
