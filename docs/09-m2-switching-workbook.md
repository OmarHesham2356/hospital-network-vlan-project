# M2 Switching Workbook — VLANs, Access Ports, Trunks, and Layer 2 Verification

**Owner:** M2 Ahmed Abdelmaboud — VLAN & Switch Engineer

**Purpose:** This is the study and execution companion for the switching part of the hospital network. It explains the Layer 2 design in plain language, records the offline review of the committed `.pkt` and the three switch configuration files, gives the exact Packet Tracer verification steps for T02–T04, and prepares the handoff to M3 and M1.

> **Honest status:** The design review and offline static audit below were done **by decoding the committed `.pkt` and comparing it with `configs/` and `docs/02-network-design.md`**. That proves the *saved text/configuration* matches the design. It is **not** Packet Tracer CLI output. All `show` commands, link-status checks, and screenshots in Section 7 are **pending** until they are run and captured from the real `.pkt` in Packet Tracer. Nothing in this workbook is live test evidence, and no checklist item is marked PASS without real output.

## 1. What is complete and what is still pending

| Stage | Status | Where the proof lives |
| --- | --- | --- |
| Read M2 role, handoff gate, and branch/PR rules | Complete (offline) | `docs/05-team-tasks.md`, Section 2 |
| Cross-check the three switch `.cfg` files against the single source of truth | Complete (offline) | Section 6.2 |
| Offline decode and audit of M1's committed `.pkt` (topology, cables, VLAN database, running configs, PC DHCP setting) | Complete (offline) | Section 6.1, Section 6.2 |
| Create `member2-switching` branch and this M2 workbook | Complete | This file |
| Run T02 (`show vlan brief`), T03 (`show interfaces trunk`), T04 (`show interfaces status`) in Packet Tracer | **Pending** — requires real Packet Tracer CLI output | Section 7.4 |
| Capture nine screenshots in `screenshots/switches/` | **Pending** | Section 7.4 |
| Handoff statement to Omar (M3) and Yahia (M1) | **Pending actual evidence** | Section 7.5 |
| Push branch and open PR for M1 to review/merge | **Pending** | Section 7.6 |

The three switch configs already match the design, and M1's `.pkt` already contains those switch configs applied. M2's remaining work is **real Packet Tracer verification and evidence**, not redesign.

## 2. Your role in one minute

The switches build the four separate hospital department networks at Layer 2 and carry their traffic across trunks to the core switch and the router.

**Your one-line pitch:**

> "I own the three 2960 switches: six VLANs on every switch, eight PC access ports in the right department VLAN, five 802.1Q trunks with native VLAN 99 and explicit allowed VLAN lists, and all unused ports shut down in blackhole VLAN 999."

### What M2 owns

- `configs/SW1-CORE.cfg`, `configs/SW2-ACCESS.cfg`, `configs/SW3-ACCESS.cfg`.
- VLAN existence and naming on all three switches.
- Access-port VLAN membership for the eight PCs.
- All five trunk endpoints: mode, native VLAN, and allowed VLAN list.
- Shutdown and VLAN 999 isolation of every unused port.
- `show vlan brief`, `show interfaces trunk`, and `show interfaces status` evidence in `screenshots/switches/`.
- The Layer 2 handoff statement to M3 (Omar) and M1 (Yahia).

### What M2 does not own

| Area | Owner | How M2 coordinates |
| --- | --- | --- |
| Topology, cabling, and the main `.pkt` file | Yahia Hany (M1) | M2 verifies and sends evidence; only M1 saves/commits the main `.pkt` on `main` |
| `docs/02-network-design.md` (single source of truth) | Yahia Hany (M1) | If a design change is needed, discuss first; never change only one file |
| Router subinterfaces and `R1 G0/0` `no shutdown` | Omar Hesham (M3) | `SW1 G0/1` only appears in `show interfaces trunk` after `R1 G0/0` is up |
| DHCP pools and ACLs | Abdallah (M4) | VLAN IDs and gateway `.1` addresses must align with the subinterfaces |
| Official test record, final screenshots, report | Mohamed Mamdouh (M5) | M2 provides switch evidence; M5 records the official T02–T04 results |

### What "done" looks like for M2

1. All six VLANs (`10`, `20`, `30`, `40`, `99`, `999`) with exact names exist on all three switches.
2. Every PC port is an access port in its department VLAN; no PC port is in VLAN 1.
3. All five trunk endpoints are `trunking`, 802.1Q, native VLAN 99, with the exact allowed VLAN lists from the design.
4. Every unused switch port is administratively down (`disabled`/`down`) and in VLAN 999.
5. Nine screenshots from the final tested `.pkt` are committed under `screenshots/switches/` using the names in `docs/04-test-plan.md`.
6. M2 sends the Layer 2 handoff statement to M3 and M1 **only after** item 3 is verified.

## 3. Where the switches sit in the hospital network

```text
Admin-PC1/2    (VLAN 10) -- Fa0/1-2 --> SW2-ACCESS -- G0/1 <== L2 trunk 10,20,99 ==> G0/2 -- SW1-CORE
Reception-PC1/2(VLAN 20) -- Fa0/3-4 -->   (SW2)                                                |
                                                                                               | G0/1 <== L1 trunk 10,20,30,40,99 ==> R1-HOSPITAL G0/0
Lab-PC1/2      (VLAN 30) -- Fa0/1-2 --> SW3-ACCESS -- G0/1 <== L3 trunk 30,40,99 ==> Fa0/24 --+
Patient-PC1/2  (VLAN 40) -- Fa0/3-4 -->   (SW3)
```

| Link | Endpoint A | Endpoint B | Cable | Purpose |
| --- | --- | --- | --- | --- |
| L1 | `SW1-CORE G0/1` | `R1-HOSPITAL G0/0` | Copper Straight-Through | 802.1Q trunk to the router; all four user VLANs |
| L2 | `SW1-CORE G0/2` | `SW2-ACCESS G0/1` | Copper Cross-Over | 802.1Q trunk for Administration and Reception |
| L3 | `SW1-CORE Fa0/24` | `SW3-ACCESS G0/1` | Copper Cross-Over | 802.1Q trunk for Laboratory and Patient Services (100 Mbps) |
| L4–L5 | `SW2-ACCESS Fa0/1`–`Fa0/2` | `Admin-PC1`, `Admin-PC2` | Copper Straight-Through | Access VLAN 10 |
| L6–L7 | `SW2-ACCESS Fa0/3`–`Fa0/4` | `Reception-PC1`, `Reception-PC2` | Copper Straight-Through | Access VLAN 20 |
| L8–L9 | `SW3-ACCESS Fa0/1`–`Fa0/2` | `Lab-PC1`, `Lab-PC2` | Copper Straight-Through | Access VLAN 30 |
| L10–L11 | `SW3-ACCESS Fa0/3`–`Fa0/4` | `Patient-PC1`, `Patient-PC2` | Copper Straight-Through | Access VLAN 40 |

**Why `Fa0/24` instead of `G0/3`:** the Cisco 2960-24TT has 24 FastEthernet ports (`Fa0/1`–`Fa0/24`) and only two Gigabit ports (`G0/1`, `G0/2`). Both Gigabit ports are already used (router and `SW2`), so the third trunk to `SW3` uses `Fa0/24` at 100 Mbps. `G0/3` and `G0/4` do not exist on this model; they were removed from the design in commit `56c9e83`.

## 4. Concepts you must be able to explain

### 4.1 What a VLAN is (plain language)

A VLAN is a separate virtual switch inside a physical switch. It splits one physical switch into several independent Layer 2 networks. Two PCs in the same VLAN can talk directly through the switch; two PCs in different VLANs cannot, unless a router routes between them. Each VLAN also matches one IP subnet in the design:

| Department | VLAN | Subnet | Switch | PC ports |
| --- | --- | --- | --- | --- |
| Administration | `10` `ADMINISTRATION` | `192.168.10.0/24` | `SW2-ACCESS` | `Fa0/1`, `Fa0/2` |
| Reception | `20` `RECEPTION` | `192.168.20.0/24` | `SW2-ACCESS` | `Fa0/3`, `Fa0/4` |
| Laboratory | `30` `LABORATORY` | `192.168.30.0/24` | `SW3-ACCESS` | `Fa0/1`, `Fa0/2` |
| Patient Services | `40` `PATIENT_SERVICES` | `192.168.40.0/24` | `SW3-ACCESS` | `Fa0/3`, `Fa0/4` |

A VLAN is both a **broadcast domain** (broadcasts stay inside the VLAN) and, in this design, an **IP subnet**. Keeping departments in separate VLANs is how patient, lab, reception, and admin traffic stays separated.

### 4.2 Access port vs. trunk port

- **Access port:** belongs to exactly **one** VLAN and connects to an end device (a PC). Frames sent to the PC are untagged. On a Cisco switch: `switchport mode access` + `switchport access vlan <id>`.
- **Trunk port:** carries **multiple** VLANs between switches or between a switch and a router. Frames on the trunk are tagged with their VLAN ID using IEEE **802.1Q** so the receiver knows which VLAN each frame belongs to. On a Cisco switch: `switchport mode trunk` + `switchport trunk allowed vlan ...` + `switchport trunk native vlan 99`.

A simple way to remember it: access ports are *doors to one room*, trunks are *hallways connecting many rooms*.

### 4.3 802.1Q tagging and the native VLAN

Ethernet frames from a PC do not say "VLAN 10" inside them. When a frame enters a trunk, the switch inserts a 4-byte 802.1Q tag with the VLAN number. When it leaves the trunk toward an access port, the tag is removed. The **native VLAN** is the one VLAN sent **untagged** on a trunk. Here every trunk uses native VLAN `99` (`NATIVE_UNUSED`), a deliberately unused VLAN with no IP interface and no PCs. Because no real traffic uses VLAN 99, untagged frames cannot accidentally land in a user department.

### 4.4 Allowed VLAN list (trimming the trunk)

A trunk can technically carry all VLANs by default. We explicitly restrict each trunk with `switchport trunk allowed vlan`:

- `SW1 G0/1` (to router): `10,20,30,40,99` — the router needs to see all four departments.
- `SW1 G0/2` ↔ `SW2 G0/1`: `10,20,99` — `SW2` only has Administration and Reception PCs, so Lab and Patient traffic has no reason to cross this link.
- `SW1 Fa0/24` ↔ `SW3 G0/1`: `30,40,99` — `SW3` only has Laboratory and Patient Services PCs.

This reduces unnecessary traffic (including broadcasts) on each trunk and makes the design easy to verify.

### 4.5 Blackhole VLAN 999 and unused ports

Every physical port not used by a PC or trunk is configured as `switchport mode access`, `switchport access vlan 999`, and `shutdown`. Two protections:

1. **VLAN 999 (`BLACKHOLE`)** is unused, has no gateway, and is not allowed on any trunk. Even if a shutdown were removed, a device plugged into such a port cannot reach any department or the router.
2. **`shutdown`** disables the port administratively, so it stays `disabled`/`down` in `show interfaces status`.

Also note that VLAN 1 (the switch default) has no IP address and is shut down (`interface Vlan1 / no ip address / shutdown`). No PC port is left in VLAN 1.

### 4.6 The three `show` commands M2 must explain

| Command | What it proves | What to look for |
| --- | --- | --- |
| `show vlan brief` | VLANs that exist, their names, and which ports are in each VLAN | All six VLAN names; the eight PC ports in VLAN 10/20/30/40; no PC port in VLAN 1; unused ports in 999 |
| `show interfaces trunk` | Which ports are *actually* trunking, native VLAN, and allowed VLANs | Five trunk endpoints total across the three switches, each `trunking`, native `99`, correct allowed list |
| `show interfaces status` | Port state (connected/notconnect/disabled), VLAN, duplex, speed | PC and trunk ports up/connected; all unused ports `disabled` in VLAN 999; `SW1 Fa0/24` shows 100 Mbps (FastEthernet trunk) |

`show interfaces trunk` only lists ports that are **operational trunks**. A port configured with `switchport mode trunk` but with its far end down will not appear there. That is the key reason `SW1 G0/1` is missing until M3 enables `R1 G0/0`.

### 4.7 Why all six VLANs are created on all three switches

There is no VTP domain. Each switch has the same six VLANs defined locally (`10`, `20`, `30`, `40`, `99`, `999`). Even though `SW2` only uses VLANs 10 and 20 on access ports, having all six defined keeps the configuration consistent and lets `show vlan brief` be checked the same way on every switch. The *trunk allowed lists*, not the VLAN database, decide which VLANs actually cross each link.

## 5. M2 authoritative values (from `docs/02-network-design.md`)

### 5.1 VLAN database (identical on SW1, SW2, SW3)

| VLAN ID | Name | Role |
| --- | --- | --- |
| `1` | `default` | Unused; SVI shut down, no IP address |
| `10` | `ADMINISTRATION` | Administration PCs |
| `20` | `RECEPTION` | Reception PCs |
| `30` | `LABORATORY` | Laboratory PCs |
| `40` | `PATIENT_SERVICES` | Patient Services PCs |
| `99` | `NATIVE_UNUSED` | Native VLAN on all five trunk endpoints; unused elsewhere |
| `999` | `BLACKHOLE` | All unused/shutdown ports |
| `1002`–`1005` | Cisco defaults | Built-in token-ring/FDDI defaults; unused (Packet Tracer lists them automatically) |

### 5.2 Port map

| Switch | Port | Mode | VLAN / allowed list | Connected to |
| --- | --- | --- | --- | --- |
| `SW1-CORE` | `Fa0/1`–`Fa0/23` | Access, shutdown | `999` | Nothing (unused) |
| `SW1-CORE` | `Fa0/24` | Trunk, native `99` | `30,40,99` | `SW3-ACCESS G0/1` |
| `SW1-CORE` | `G0/1` | Trunk, native `99` | `10,20,30,40,99` | `R1-HOSPITAL G0/0` |
| `SW1-CORE` | `G0/2` | Trunk, native `99` | `10,20,99` | `SW2-ACCESS G0/1` |
| `SW2-ACCESS` | `Fa0/1`–`Fa0/2` | Access | `10` | `Admin-PC1`, `Admin-PC2` |
| `SW2-ACCESS` | `Fa0/3`–`Fa0/4` | Access | `20` | `Reception-PC1`, `Reception-PC2` |
| `SW2-ACCESS` | `Fa0/5`–`Fa0/24`, `G0/2` | Access, shutdown | `999` | Nothing (unused) |
| `SW2-ACCESS` | `G0/1` | Trunk, native `99` | `10,20,99` | `SW1-CORE G0/2` |
| `SW3-ACCESS` | `Fa0/1`–`Fa0/2` | Access | `30` | `Lab-PC1`, `Lab-PC2` |
| `SW3-ACCESS` | `Fa0/3`–`Fa0/4` | Access | `40` | `Patient-PC1`, `Patient-PC2` |
| `SW3-ACCESS` | `Fa0/5`–`Fa0/24`, `G0/2` | Access, shutdown | `999` | Nothing (unused) |
| `SW3-ACCESS` | `G0/1` | Trunk, native `99` | `30,40,99` | `SW1-CORE Fa0/24` |

### 5.3 Five trunk endpoints (the Layer 2 handoff gate)

| # | Switch | Port | Mode | Native VLAN | Allowed VLANs | Speed |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `SW1-CORE` | `G0/1` | `802.1q` trunk | `99` | `10,20,30,40,99` | 1 Gbps |
| 2 | `SW1-CORE` | `G0/2` | `802.1q` trunk | `99` | `10,20,99` | 1 Gbps |
| 3 | `SW1-CORE` | `Fa0/24` | `802.1q` trunk | `99` | `30,40,99` | 100 Mbps |
| 4 | `SW2-ACCESS` | `G0/1` | `802.1q` trunk | `99` | `10,20,99` | 1 Gbps |
| 5 | `SW3-ACCESS` | `G0/1` | `802.1q` trunk | `99` | `30,40,99` | 1 Gbps |

## 6. What was done offline — review and static audit

### 6.1 Review performed

`git pull` brought the repo to `2b8801f`, where M1 committed `packet-tracer/Hospital-Network-VLAN.pkt`. That binary file was decoded **offline** (read-only, without editing or committing any `.pkt`) so its contents could be checked against the design:

- Packet Tracer version in file: `9.0.1.0858`; container XML `1,124,700` bytes.
- Device inventory and port-by-port cabling from the decoded topology graph.
- Cable types (`eStraightThrough` / `eCrossOver`) from the XML links.
- VLAN database (`<VLANS>`) on each switch.
- IOS running configs for all four network devices.
- PC IPv4 DHCP setting (`DHCP_ENABLED 1` on all eight PCs).

All checks below are **static**: they verify what is saved inside the file and the `.cfg` files, not live link lights or live CLI output.

### 6.2 Static audit results

| Check | Expected (design) | Found offline in `.pkt` / `.cfg` | Static result |
| --- | --- | --- | --- |
| Network device models | 1 × 2911, 3 × 2960-24TT, 8 × PC-PT | Exact match | Matches |
| Link count and ports | 11 links, L1–L11 as in Section 3 | Exact match, including `SW1 Fa0/24` ↔ `SW3 G0/1` | Matches |
| Cable types | L1 + L4–L11 straight-through; L2–L3 cross-over | Exact match | Matches |
| VLAN database on SW1/SW2/SW3 | `10`, `20`, `30`, `40`, `99`, `999` with exact names | All six present on all three switches with exact names | Matches |
| PC access ports | 2 per VLAN per access switch | `SW2 Fa0/1-2` → 10, `Fa0/3-4` → 20; `SW3 Fa0/1-2` → 30, `Fa0/3-4` → 40 | Matches |
| Five trunk endpoint configs | Section 5.3 | All five configured with `switchport mode trunk`, native `99`, exact allowed lists | Matches |
| Unused ports | Shutdown, access VLAN 999 | `SW1 Fa0/1-23`; `SW2`/`SW3 Fa0/5-24` and `G0/2` all shutdown in `999` | Matches |
| Switch config files vs. `.pkt` | Same intent | Semantically identical; differences are only IOS formatting (expanded `interface range`, hashed secrets, omitted `write memory`) | Matches |
| PC IP mode | DHCP on all 8 PCs | `DHCP_ENABLED 1` on all eight PCs | Matches |

**No changes were required to `configs/SW1-CORE.cfg`, `configs/SW2-ACCESS.cfg`, or `configs/SW3-ACCESS.cfg`.**

### 6.3 Coordination notes from the offline check (for M1 and M3)

These are observations about the committed `.pkt`, not M2 defects:

1. **The commit message says "initial unconfigured topology", but the `.pkt` is already configured.** It contains all three switch configs plus `R1-HOSPITAL` subinterfaces, DHCP pools, and ACLs. This is convenient for M2 verification (the configs are already applied), but M1 should confirm this is intentional before the team treats the file as a clean Checkpoint 0 baseline.
2. **Display-label casing:** device labels in the `.pkt` are `R1-Hospital`, `SW1-Core`, `SW2-Access`, `SW3-Access`, while the design and IOS hostnames use uppercase (`R1-HOSPITAL`, `SW1-CORE`, ...). `packet-tracer/README.md` says to use exact display names. M1 should decide whether to relabel in Packet Tracer or accept mixed-case labels; the IOS hostnames already match the design.
3. **Extra non-network object:** the topology also contains `Power Distribution Device0` (a Packet Tracer physical/power object, not a router, switch, or PC). T01 expects "exactly 12 devices": counting only the 12 network devices, the inventory matches; M5 should note whether the power object is ignored in the T01 inventory or removed by M1.
4. **`R1` nuances for M3/M4** (outside M2 ownership): the decoded running config has `G0/0` without an explicit `no shutdown` line (IOS omits `shutdown` for an enabled port; the physical link must still be confirmed up in Packet Tracer), DHCP pools have no `lease 7` line, and ACL DHCP permits use `eq bootps` (the keyword equivalent of `eq 67`). None of these affect M2's Layer 2 configuration, but they matter for T05/T06/T11.

## 7. Packet Tracer runbook (T02–T04)

### 7.1 Before you touch the `.pkt`

- Only **Yahia (M1)** edits, saves, and commits the main `packet-tracer/Hospital-Network-VLAN.pkt`. Do not save a second copy of the binary file into the branch.
- Work from the latest `main` (`git pull`), switch to `member2-switching`, and use the `.pkt` that M1 provides (currently the one in `packet-tracer/`).
- Console credentials: `admin` / `HospitalLabAdmin`; enable `HospitalLabEnable`.
- Keep Packet Tracer in **Realtime** mode so link lights and trunk status reflect convergence. Use Fast Forward Time if switch-to-switch links stay amber.
- Screenshots must come from the **final tested `.pkt`**, not from a scratch file. Because `SW1 G0/1` only trunks after M3's `R1 G0/0` is up, capture `sw1-show-interfaces-trunk.png` after M3 confirms R1 is enabled.

### 7.2 Optional: apply or re-apply the three switch configs

M1's `.pkt` already has the three switch configs applied, so this step is **verification first**; only paste again if something is wrong. If pasting, use the procedure in `configs/README.md`:

1. Click `SW1-CORE` → **CLI** → `enable` → `configure terminal`, then paste [`configs/SW1-CORE.cfg`](../configs/SW1-CORE.cfg).
2. Repeat on `SW2-ACCESS` with [`configs/SW2-ACCESS.cfg`](../configs/SW2-ACCESS.cfg).
3. Repeat on `SW3-ACCESS` with [`configs/SW3-ACCESS.cfg`](../configs/SW3-ACCESS.cfg).
4. Wait for STP convergence (~30 seconds; links turn green), then verify with the commands below.

### 7.3 Command sequence

Run on each switch's privileged EXEC prompt (`Switch#`):

```text
show vlan brief
show interfaces trunk
show interfaces status
show running-config
```

Use `show running-config` for cross-checking descriptions, `shutdown`, and exact trunk lines if any table row below looks wrong.

### 7.4 Verification tables and required screenshots

#### T02 — `show vlan brief` (3 screenshots)

Expected checks on **each** switch:

- VLANs `10 ADMINISTRATION`, `20 RECEPTION`, `30 LABORATORY`, `40 PATIENT_SERVICES`, `99 NATIVE_UNUSED`, `999 BLACKHOLE` are listed.
- Ports shown in the user VLANs:

| Switch | VLAN 10 | VLAN 20 | VLAN 30 | VLAN 40 |
| --- | --- | --- | --- | --- |
| `SW1-CORE` | none | none | none | none |
| `SW2-ACCESS` | `Fa0/1`, `Fa0/2` | `Fa0/3`, `Fa0/4` | none | none |
| `SW3-ACCESS` | none | none | `Fa0/1`, `Fa0/2` | `Fa0/3`, `Fa0/4` |

- Trunk ports are **not** listed under a single access VLAN; unused shutdown ports appear under VLAN `999`.
- No PC-facing port is in VLAN `1`.

Screenshots (save in `screenshots/switches/`): `sw1-show-vlan-brief.png`, `sw2-show-vlan-brief.png`, `sw3-show-vlan-brief.png`.

#### T03 — `show interfaces trunk` (3 screenshots)

Compare the output with Section 5.3. All five rows below must be present, with `trunking` in the mode/status column and native VLAN `99`:

| Switch | Port | Native VLAN | Allowed VLANs |
| --- | --- | --- | --- |
| `SW1-CORE` | `G0/1` | `99` | `10,20,30,40,99` |
| `SW1-CORE` | `G0/2` | `99` | `10,20,99` |
| `SW1-CORE` | `Fa0/24` | `99` | `30,40,99` |
| `SW2-ACCESS` | `G0/1` | `99` | `10,20,99` |
| `SW3-ACCESS` | `G0/1` | `99` | `30,40,99` |

Packet Tracer may format the allowed VLAN column as a range/list (for example `1-4094` excluded forms or comma-separated values); confirm the **set** of VLANs equals the table, and that the encapsulation is `802.1q` (check `show interfaces <port> switchport` if needed).

Screenshots (save in `screenshots/switches/`): `sw1-show-interfaces-trunk.png`, `sw2-show-interfaces-trunk.png`, `sw3-show-interfaces-trunk.png`.

> **Timing note:** `SW1 G0/1` will not appear while `R1 G0/0` is down. If it is missing, ask M3 to enable `R1 G0/0` and re-run `show interfaces trunk` on `SW1-CORE` before capturing the final screenshot. Do not hand off with a missing trunk row.

#### T04 — `show interfaces status` (3 screenshots)

| Switch | Ports that should be `connected`/up | Ports that should be `disabled`/down |
| --- | --- | --- |
| `SW1-CORE` | `G0/1`, `G0/2`, `Fa0/24` (trunks) | `Fa0/1`–`Fa0/23` (VLAN `999`) |
| `SW2-ACCESS` | `Fa0/1`–`Fa0/4` (PCs), `G0/1` (trunk) | `Fa0/5`–`Fa0/24`, `G0/2` (VLAN `999`) |
| `SW3-ACCESS` | `Fa0/1`–`Fa0/4` (PCs), `G0/1` (trunk) | `Fa0/5`–`Fa0/24`, `G0/2` (VLAN `999`) |

Confirm `SW1 Fa0/24` and `SW3 G0/1` negotiate at **100 Mbps** (FastEthernet trunk). Confirm no unused port is in VLAN `1` or VLANs `10`–`40`.

Screenshots (save in `screenshots/switches/`): `sw1-show-interfaces-status.png`, `sw2-show-interfaces-status.png`, `sw3-show-interfaces-status.png`.

Screenshot rules from `screenshots/README.md`: clear, readable CLI text, exact filenames, and taken from the final tested `.pkt`. Record the real output in `tests/test-results-template.md` (M5 owns that file).

### 7.5 Handoff statement to Omar (M3) and Yahia (M1)

Send this **only after** all five trunk endpoints are up with the correct native and allowed VLANs in real Packet Tracer output:

> "Layer 2 gate is ready: all six VLANs exist on SW1/SW2/SW3, the eight PC access ports are in the design VLANs, all unused ports are shutdown in VLAN 999, and all five trunk endpoints (`SW1 G0/1`, `SW1 G0/2`, `SW1 Fa0/24`, `SW2 G0/1`, `SW3 G0/1`) are `trunking` with native VLAN 99 and the allowed VLANs from `docs/02-network-design.md`. Evidence: the nine `screenshots/switches/*.png` files."

If any trunk is down or has the wrong allowed list, **do not** hand off — fix it and re-verify first.

### 7.6 Branch, PR, and `.pkt` ownership

```text
git pull
git checkout member2-switching
# add/commit this workbook and any verified switch evidence you own
git push -u origin member2-switching
```

Open a pull request from `member2-switching` into `main` and ask Yahia (M1) to review and merge. Never force-push, and never commit a competing `Hospital-Network-VLAN.pkt` from this branch; M1 owns the binary `.pkt`.

## 8. Troubleshooting — M2 focus

| Symptom | Most likely cause | Fix |
| --- | --- | --- |
| A port is missing from `show interfaces trunk` | Link is down, far-end device is off, or port mode is `access` | Check `show interfaces status`, cable/port numbers, and `R1 G0/0` for `SW1 G0/1`; verify `switchport mode trunk` |
| `show vlan brief` shows PCs in VLAN 1 | `switchport access vlan <id>` was not applied or was applied to the wrong port range | Re-paste the access-port section of the matching `.cfg` |
| A trunk carries too many/few VLANs | Missing or wrong `switchport trunk allowed vlan` | Set the exact allowed list from Section 5.3 on **both** ends of the trunk |
| Native VLAN mismatch warning / VLAN 1 native | `switchport trunk native vlan 99` missing on one end | Set native VLAN 99 on both ends of the trunk |
| Link stays amber | STP converging or wrong cable type | Wait ~30 s / Fast Forward Time; check straight-through vs. cross-over from Section 3 |
| Unused port shows `notconnect` instead of `disabled` | `shutdown` missing | Apply `shutdown` to the port/range and set access VLAN 999 |
| `SW1 Fa0/24` cannot be selected as trunk | Wrong model chosen or trying `G0/3` / `G0/4` | The 2960-24TT has only `G0/1`–`G0/2`; use `Fa0/24` |

Order of isolation: **physical link/cable → port status → port mode (access/trunk) → VLAN membership → trunk native/allowed lists → Spanning Tree convergence**.

## 9. Quick Q&A for presentation and discussion

**Q: Why four user VLANs instead of one?**
A: Each hospital department is a separate broadcast domain and subnet. VLANs keep traffic isolated at Layer 2 so, for example, Reception and Laboratory cannot talk directly; the router and ACLs (M3/M4) control what crosses between departments.

**Q: Why is the native VLAN 99 and not 1?**
A: Native VLAN frames travel untagged over a trunk. Using an unused VLAN (99) instead of the default VLAN 1 avoids untagged traffic accidentally joining a user network or the management/default VLAN.

**Q: Why are trunk allowed lists different on each link?**
A: `SW1 G0/1` goes to the router, so it must carry all four user VLANs. `SW2` only has VLANs 10 and 20, so its uplink carries `10,20,99`; `SW3` only has VLANs 30 and 40, so its uplink carries `30,40,99`. Trimming VLANs reduces unnecessary traffic and makes policy easier to verify.

**Q: Why `Fa0/24` at 100 Mbps for the third trunk?**
A: The 2960-24TT has only two Gigabit ports, both already used (`G0/1` to the router, `G0/2` to `SW2`). `Fa0/24` supports 802.1Q trunking at 100 Mbps, which is fine for two departments of two PCs each in this lab. In a larger deployment, a switch with more Gigabit uplinks would be preferable.

**Q: What does `switchport access vlan 999` + `shutdown` accomplish?**
A: Defense in depth. `shutdown` keeps the port administratively down, and VLAN 999 is a blackhole with no gateway and no trunk allowing it, so even an accidentally enabled port cannot reach any department.

**Q: What is the difference between what M2 configures and what `show interfaces trunk` reports?**
A: Configuration is what is saved in the switch (`switchport mode trunk`). `show interfaces trunk` reports ports that are **operationally** trunking right now. That is why `SW1 G0/1` is configured but does not show up until M3 brings `R1 G0/0` up.

**Q: Do PCs know anything about VLAN tags?**
A: No. PCs send ordinary untagged Ethernet frames. The access switch assigns the frame to the configured VLAN on ingress and removes the 802.1Q tag before forwarding out an access port to the destination PC.
