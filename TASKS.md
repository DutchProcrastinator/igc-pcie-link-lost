# TASKS.md — Project State & Continuity Tracker

## Current Focus
Find out whether `pcie_aspm.policy=performance` stops the drops (applied 2026-12-17).

## Immediate Next Steps
1. 2026-12-24: count drops and running time since the change; update the README status and drop log.
2. Confirm with `sudo lspci` that both sides of the link say `ASPM Disabled`.
3. If it dropped again: try the BIOS ASPM options, then network card firmware, then a separate card.

## Active Bugs / Blockers
- None.

## Recently Completed
- [2026-12-17] Initialized project scaffold and repository.
- [2026-12-17] Applied the fix and installed the daily monitor.
