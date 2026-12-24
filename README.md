# igc-pcie-link-lost

Findings, a fix that looks effective, and a quiet monitor for an onboard **Intel I225-V** network card that randomly drops off the PCIe bus under Linux:

```
igc 0000:08:00.0 eno1: PCIe link lost, device now detached
igc: Failed to read reg 0xc030!
```

The network stays dead until the card is re-detected or the PC is rebooted.

> **Status (2026-12-24): looks fixed.** No drops in 68 hours of running time with the fix, against 8 drops in 108 hours before it. That is strong evidence on one PC, not proof. See the [drop log](#drop-log).

## The short version

`pcie_aspm=off` does **not** turn ASPM (PCIe link power saving) off. It tells Linux to leave ASPM alone, so whatever the BIOS enabled stays enabled. To have Linux disable it, use `pcie_aspm.policy=performance`.

## Affected system

| | |
|---|---|
| Board | ASUS ROG STRIX B650E-E GAMING WIFI, BIOS 4005 (2026-09-18) |
| CPU | AMD Ryzen 7 7800X3D |
| Network card | Intel I225-V `8086:15f3` rev 03, firmware `1082:8770`, behind the chipset's PCIe switch |
| Driver | in-kernel `igc` |
| OS | Fedora 45, kernels 7.3.6 to 7.3.10 |
| Link | 1 Gb/s, EEE (Ethernet power saving) already disabled |

## Drop log

Logs start on 2026-12-06; earlier drops are not recorded.

| # | Date | Kernel | PCIe options | Uptime at drop |
|---|---|---|---|---|
| 1 | 2026-12-06 | 7.3.6 | none | 1.1 h |
| 2 | 2026-12-08 | 7.3.8 | none | 0.2 h |
| 3 | 2026-12-11 | 7.3.8 | `pcie_aspm=off` | 3.4 h |
| 4 | 2026-12-12 | 7.3.8 | `pcie_aspm=off pcie_port_pm=off` | 5.7 h |
| 5 | 2026-12-14 | 7.3.8 | `pcie_aspm=off pcie_port_pm=off` | 8.9 h |
| 6 | 2026-12-14 | 7.3.8 | `pcie_aspm=off pcie_port_pm=off` | 8.8 h |
| 7 | 2026-12-15 | 7.3.8 | `pcie_aspm=off pcie_port_pm=off` | 1.7 h |
| 8 | 2026-12-17 | 7.3.9 | `pcie_aspm=off pcie_port_pm=off` | 7.2 h |

Running time and drops per setting, as of 2026-12-24:

| PCIe options | Boots | Running time | Drops |
|---|---|---|---|
| none | 14 | 16.7 h | 2 |
| `pcie_aspm=off` | 8 | 22.1 h | 1 |
| `pcie_aspm=off pcie_port_pm=off` | 18 | 69.3 h | 5 |
| **`pcie_aspm.policy=performance pcie_port_pm=off`** | 12 | 68.1 h | **0** |

At the earlier rate, about 5 drops would be expected in 68 hours. If the fix did nothing, a gap this long would have roughly a 2% chance.

## Findings

**Observed**

- With `pcie_aspm=off`, the kernel logs `PCIe ASPM is disabled`, which is misleading. It also stops requesting PCIe control from the firmware, so native PCIe error reporting (AER) is lost too.
- After drop 8, still with `pcie_aspm=off`, ASPM L1 was enabled on the switch port above the card:
  ```
  08:00.0 (card)  LnkCtl: ASPM Disabled; ...
  06:04.0 (port)  LnkCtl: ASPM L1 Enabled; ...
  ```
- With `pcie_aspm.policy=performance`, sysfs reports L1 as off for the card (`l1_aspm` is `0`).
- All 8 drops were the first in their boot. None followed a re-detection in the same boot.

**Suspected, not proven**

- ASPM L1 causes the drops. The test result supports this, but the card's own `Disabled` reading before the fix was taken after it had been removed and re-detected, which probably reset it. Its state before the drop is unknown.
- Re-detecting the card may prevent further drops until reboot for the same reason. This is weak evidence, because the PC was usually shut down within hours.
- Whether `pcie_port_pm=off` is also needed is unknown. It stayed set during the test.

**Ruled out**

- A single bad kernel: it happens on several versions.
- `pcie_port_pm=off` as a sufficient fix: five drops happened with it set.

## The fix

Check the current state first. Replace the addresses with your card and the port above it (`lspci -tv` shows the tree):

```bash
for d in 08:00.0 06:04.0; do sudo lspci -vv -s $d | grep LnkCtl:; done
```

If either line says `L1 Enabled`, on Fedora and other distributions with `grubby`:

```bash
sudo grubby --update-kernel=ALL --remove-args="pcie_aspm=off" --args="pcie_aspm.policy=performance"
```

Elsewhere, edit the kernel command line in your bootloader. Reboot, then confirm that `[performance]` is in brackets and repeat the `LnkCtl` check:

```bash
cat /sys/module/pcie_aspm/parameters/policy
```

This turns ASPM off for all PCIe devices, so expect somewhat higher idle power use, which matters most on laptops.

To undo it:

```bash
sudo grubby --update-kernel=ALL --remove-args="pcie_aspm.policy=performance"
```

## Getting the network back without a reboot

This removes the card and re-detects it. Use your own card's address: the wrong one detaches a different device.

```bash
echo 1 | sudo tee /sys/bus/pci/devices/0000:08:00.0/remove && sleep 2 && echo 1 | sudo tee /sys/bus/pci/rescan
```

## Quiet daily monitor

A systemd user timer that checks the kernel log at 20:00, or at the next login if the PC was off. It sends a desktop notification only if there is a new drop or the `performance` policy is no longer active. It needs `notify-send`, a desktop session that uses `graphical-session.target`, and a user allowed to read the system journal.

```bash
mkdir -p ~/.config/systemd/user ~/.local/state/lan-drop-check && cp systemd/lan-drop-check.* ~/.config/systemd/user/
```

Mark existing drops as already seen. This also lists them:

```bash
journalctl -q --cursor-file="$HOME/.local/state/lan-drop-check/cursor" _TRANSPORT=kernel -g 'PCIe link lost' -o short-iso
```

```bash
systemctl --user daemon-reload && systemctl --user enable --now lan-drop-check.timer
```

## If it still drops

1. Disable the ASPM options in the BIOS.
2. Look for newer network card firmware from the board maker.
3. Use a separate PCIe network card with a chip other than I225/I226, and disable the onboard one.

## Have the same problem?

Open an issue with your board and BIOS version, `ethtool -i <interface>`, kernel version, PCIe options, both `LnkCtl` lines, and how long it ran with and without the fix. Reports that the fix did **not** work are just as useful. Remove MAC addresses, IPs and disk UUIDs from logs first.

## References

- [Kernel patch: `pcie_aspm=off` means leave ASPM untouched](https://lkml.iu.edu/hypermail/linux/kernel/2405.0/00847.html)
- [Red Hat: ASPM policies](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/power_management_guide/aspm)
- [Ubuntu bug 2043307: the same igc failure](https://bugs.launchpad.net/bugs/2043307)
- [Kernel mailing list: intel i225 NIC loses PCIe link](https://lore.kernel.org/all/9cf005c3-913f-47e2-a354-cba2ce968c48@its-lehmann.de/T/)

## Project files

`AGENTS.md`, `TASKS.md`, `DECISIONS.md` and `HANDOFF.md` hold working notes. The investigation and write-up were done with Claude Code.

Licensed under [GPL-3.0](LICENSE).
