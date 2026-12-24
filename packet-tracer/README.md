# Cisco Packet Tracer Build Guide

This folder is where the team's working Packet Tracer file belongs.

**Target file name:** `Hospital-Network-VLAN.pkt`

> A valid `.pkt` is a binary file created and saved by Cisco Packet Tracer itself. It is not included yet. Yahia Hany (M1, Project Leader) should create it from the steps below, configure it using [`configs/`](../configs/README.md), test it, and commit it to this folder with the team.

## Device inventory

Place these devices in the logical workspace. Use the **exact display names** so that documentation, screenshots, and configurations match.

| Device | Packet Tracer model | Count | Notes |
| --- | --- | --- | --- |
| `R1-HOSPITAL` | Cisco 2911 | 1 | No extra modules needed; uses onboard `GigabitEthernet0/0` |
| `SW1-CORE` | Cisco 2960-24TT | 1 | Core/distribution switch; uses both Gigabit ports plus `Fa0/24` for its three trunks |
| `SW2-ACCESS` | Cisco 2960-24TT | 1 | Access switch for Administration and Reception |
| `SW3-ACCESS` | Cisco 2960-24TT | 1 | Access switch for Laboratory and Patient Services |
| `Admin-PC1`, `Admin-PC2` | PC-PT | 2 | Administration, VLAN 10 |
| `Reception-PC1`, `Reception-PC2` | PC-PT | 2 | Reception, VLAN 20 |
| `Lab-PC1`, `Lab-PC2` | PC-PT | 2 | Laboratory, VLAN 30 |
| `Patient-PC1`, `Patient-PC2` | PC-PT | 2 | Patient Services, VLAN 40 |

Total: **4 network devices and 8 PCs**.

## Link and cabling table

Connect the devices **port by port**. After selecting the first device, choose the exact port from the port list instead of letting Packet Tracer pick the first available port.

| Link | From device | From port | To device | To port | Cable | Purpose |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | `R1-HOSPITAL` | `GigabitEthernet0/0` | `SW1-CORE` | `GigabitEthernet0/1` | Copper Straight-Through | Router-on-a-Stick 802.1Q trunk |
| L2 | `SW1-CORE` | `GigabitEthernet0/2` | `SW2-ACCESS` | `GigabitEthernet0/1` | Copper Cross-Over | Trunk for VLANs 10, 20, 99 |
| L3 | `SW1-CORE` | `FastEthernet0/24` | `SW3-ACCESS` | `GigabitEthernet0/1` | Copper Cross-Over | Trunk for VLANs 30, 40, 99 (100 Mbps) |
| L4 | `SW2-ACCESS` | `FastEthernet0/1` | `Admin-PC1` | `FastEthernet0` | Copper Straight-Through | Access VLAN 10 |
| L5 | `SW2-ACCESS` | `FastEthernet0/2` | `Admin-PC2` | `FastEthernet0` | Copper Straight-Through | Access VLAN 10 |
| L6 | `SW2-ACCESS` | `FastEthernet0/3` | `Reception-PC1` | `FastEthernet0` | Copper Straight-Through | Access VLAN 20 |
| L7 | `SW2-ACCESS` | `FastEthernet0/4` | `Reception-PC2` | `FastEthernet0` | Copper Straight-Through | Access VLAN 20 |
| L8 | `SW3-ACCESS` | `FastEthernet0/1` | `Lab-PC1` | `FastEthernet0` | Copper Straight-Through | Access VLAN 30 |
| L9 | `SW3-ACCESS` | `FastEthernet0/2` | `Lab-PC2` | `FastEthernet0` | Copper Straight-Through | Access VLAN 30 |
| L10 | `SW3-ACCESS` | `FastEthernet0/3` | `Patient-PC1` | `FastEthernet0` | Copper Straight-Through | Access VLAN 40 |
| L11 | `SW3-ACCESS` | `FastEthernet0/4` | `Patient-PC2` | `FastEthernet0` | Copper Straight-Through | Access VLAN 40 |

`SW1` ports `FastEthernet0/1`–`23` stay empty. Its `GigabitEthernet0/1`, `GigabitEthernet0/2`, and `FastEthernet0/24` ports are all used as trunks. On `SW2` and `SW3`, ports `FastEthernet0/5`–`24` and `GigabitEthernet0/2` stay empty. The configurations shut those unused ports down.

> **Why L3 uses `Fa0/24`:** the Cisco 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`). They carry the trunks to `R1` and `SW2`; the third trunk to `SW3` uses `Fa0/24` at 100 Mbps, which still supports 802.1Q trunking. Do not try to select `G0/3` or `G0/4` in Packet Tracer.

## Build steps

1. Open Cisco Packet Tracer and start a new blank file.
2. Place the router, three switches, and eight PCs using the inventory above. Keep the layout close to the topology diagram in [`README.md`](../README.md): router at the top, core switch below it, the two access switches beneath the core, and each department's PCs grouped beside its access switch.
3. Rename every device's **display label** to the exact names in the inventory. If the labels are hidden, enable port labels from Packet Tracer's preferences so you can verify the cabling.
4. Connect all 11 links using the cabling table. Double-check the switch port numbers before moving on.
5. Wait until spanning-tree convergence completes (the amber link lights on switch-to-switch links turn green). You can use **Fast Forward Time** if the links stay amber.
6. Save the file as `packet-tracer/Hospital-Network-VLAN.pkt`.
7. Apply the configurations in this order:
   1. [`SW1-CORE.cfg`](../configs/SW1-CORE.cfg)
   2. [`SW2-ACCESS.cfg`](../configs/SW2-ACCESS.cfg)
   3. [`SW3-ACCESS.cfg`](../configs/SW3-ACCESS.cfg)
   4. [`R1-HOSPITAL.cfg`](../configs/R1-HOSPITAL.cfg)

   Follow the paste procedure in [`configs/README.md`](../configs/README.md) and the checkpoint steps in [`docs/03-implementation-guide.md`](../docs/03-implementation-guide.md).
8. On each PC, open **Desktop → IP Configuration** and select **DHCP**. Confirm each PC receives an address, mask, and default gateway.
9. Run the tests in [`docs/04-test-plan.md`](../docs/04-test-plan.md). Save screenshots under a new `screenshots/` folder at the repository root.
10. Save the Packet Tracer file again with **File → Save** after all tests pass.
11. Commit and push `Hospital-Network-VLAN.pkt`, the screenshots, and the completed test results.

## Recommended workspace layout

A clean workspace makes the demonstration easier to follow:

- Put `R1-HOSPITAL` at the top center.
- Put `SW1-CORE` directly below `R1-HOSPITAL`.
- Put `SW2-ACCESS` on the left below `SW1-CORE`, with Reception PCs to the left/right according to your preference.
- Put `SW3-ACCESS` on the right below `SW1-CORE`.
- Add Packet Tracer text notes for each department if desired (for example, "Administration – VLAN 10 – 192.168.10.0/24"). Notes are optional and do not replace the display labels.
- Avoid moving devices after capturing screenshots; if you do, take fresh screenshots.

## Before you commit the `.pkt`

- [ ] File is saved as `packet-tracer/Hospital-Network-VLAN.pkt`.
- [ ] All device display labels match the inventory.
- [ ] All 11 links use the exact ports in the cabling table.
- [ ] All eight PCs are set to DHCP and received addresses.
- [ ] Authorized pings succeed and Reception ↔ Laboratory pings fail.
- [ ] The file was reopened in Packet Tracer and the tests still passed.
- [ ] The `.pkt` opens without errors on a teammate's machine (same or newer Packet Tracer version).

## Version note

Write down the Packet Tracer version used to save the file in the final report. If a teammate uses an older version, Packet Tracer may refuse to open the file. Saving a copy in the shared version (or using the newest available version on all team machines) avoids last-minute surprises.
