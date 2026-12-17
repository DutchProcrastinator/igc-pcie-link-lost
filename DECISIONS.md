# DECISIONS.md — Architecture Decision Log

- [2026-12-17] Use `pcie_aspm.policy=performance` instead of `pcie_aspm=off` — `off` leaves the BIOS ASPM settings in place.
- [2026-12-17] Keep `pcie_port_pm=off` during the test — changes one thing at a time.
- [2026-12-17] Monitor with a systemd user timer — silent unless something is wrong.
