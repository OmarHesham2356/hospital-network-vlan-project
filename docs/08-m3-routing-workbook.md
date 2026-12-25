# M3 Routing Workbook — Router-on-a-Stick and Inter-VLAN Routing

**Owner:** M3 Omar Hesham — Routing Engineer

**Purpose:** This is your study and execution companion for the routing part of the hospital network. It explains the design in plain language, records the offline review and static audit that have already been done, gives the exact Packet Tracer steps to run once the team `.pkt` is available, and prepares you for the presentation and discussion questions.

> **Honest status:** The offline static audit **and** live Packet Tracer T05 routing verification (`R1-HOSPITAL` subinterfaces, connected routes, `show running-config` `G0/0` stanzas, and `SW1-CORE Gig0/1` trunk activation) are **complete** and committed in `02ca20a` with screenshots in `screenshots/routing/` and `screenshots/switches/`. Only **T08** (own-gateway pings) and **T09** (authorized inter-VLAN pings) remain **pending**, because they depend on M4's DHCP client leases on the PCs.

## 1. What is complete and what is still pending

| Stage | Status | Where the proof lives |
| --- | --- | --- |
| Read the M3 role and deliverables in the project plan and team tasks | Complete (offline) | This workbook, Section 2 |
| Cross-check `configs/R1-HOSPITAL.cfg` against `docs/02-network-design.md` | Complete (offline) | Section 6 |
| Static audit of `G0/0`, the four subinterfaces, DHCP/gateway alignment, and the `SW1 G0/1` trunk | Complete (offline) | Section 6 |
| Apply and verify `R1-HOSPITAL` inside `packet-tracer/Hospital-Network-VLAN.pkt` | **Complete (verified in Packet Tracer, commit `02ca20a`)** | Section 7.6, `packet-tracer/Hospital-Network-VLAN.pkt` |
| T05 router verification and screenshots (`show ip interface brief`, `show ip route connected`, `show running-config`, `SW1-CORE` trunk) | **Complete (verified in Packet Tracer, commit `02ca20a`)** | `screenshots/routing/r1-show-ip-int-brief.png`, `r1-show-ip-route-connected.png`, `r1-show-running-g0-0.png`, `screenshots/switches/sw1-show-interfaces-trunk.png` |
| T08 default-gateway pings | **Pending** — needs DHCP leases on PCs (M4/M5) | Section 7.4, `screenshots/testing/` |
| T09 authorized inter-VLAN pings | **Pending** — needs DHCP leases and M4/M5 testing | Section 7.4, `screenshots/testing/` |
| Handoff statement to Abdallah (M4) and Mohamed (M5) | **Ready for Routing Gate (T05 complete); T08/T09 follow after DHCP** | Section 7.5 |

The routing configuration in `configs/R1-HOSPITAL.cfg` was applied directly to `R1-HOSPITAL` without needing changes, and all T05 routing checks passed in Packet Tracer.

## 2. Your role in one minute

The switches carry VLANs inside each Layer 2 domain. The router is what lets the four department subnets talk to each other.

**Your one-line pitch:**

> "I own `R1-HOSPITAL`: one physical link on `G0/0` with four 802.1Q subinterfaces. Each subinterface is the default gateway for one department subnet, so the router automatically knows all four connected networks and can route between them."

### What M3 owns

- The `R1-HOSPITAL` physical interface `G0/0`: no IP address, `no shutdown`.
- The four subinterfaces `G0/0.10`, `G0/0.20`, `G0/0.30`, `G0/0.40`: `encapsulation dot1Q` ID, gateway IP address, `/24` mask.
- Confirming that `SW1-CORE G0/1` becomes an active trunk once `R1 G0/0` is up.
- Proving the gateways and inter-VLAN paths with T05, T08, and T09.
- Capturing router verification evidence in `screenshots/routing/`.
- Explaining how a frame is tagged, routed, and retagged.

### What M3 does not own

| Area | Owner | How M3 coordinates |
| --- | --- | --- |
| `.pkt` file edits and integration | Yahia Hany (M1) | M3 verifies on the team file and sends evidence; only M1 saves/commits the main `.pkt` |
| Switch VLANs, access ports, trunks | Ahmed Abdelmaboud (M2) | M3 needs the Layer 2 gate: all trunks correct, and `SW1 G0/1` configured as a trunk toward `R1` |
| DHCP pools/exclusions | Abdallah (M4) | Pools must use the same `.1` addresses as the subinterfaces |
| ACL rules, placement, counters | Abdallah (M4) | ACL content is M4's part; the `ip access-group ... in` lines attach to M3's subinterfaces |
| Official test record, screenshots, report | Mohamed Mamdouh (M5) | M3 runs/demonstrates routing checks; M5 records the official results |

### What "done" looks like for M3

1. `G0/0` is `up/up` with **no IP address**.
2. `G0/0.10`–`G0/0.40` are `up/up` with `192.168.10.1`, `192.168.20.1`, `192.168.30.1`, and `192.168.40.1`, each with mask `255.255.255.0`.
3. `show ip route connected` lists four directly connected `/24` routes.
4. `SW1-CORE G0/1` shows as `trunking` with native VLAN `99` and allowed VLANs `10,20,30,40,99`.
5. Every PC can ping its own default gateway (T08), and every permitted inter-VLAN pair can ping in both directions (T09). Blocked Reception ↔ Laboratory pings fail because of M4's ACLs, not because routing is broken.

## 3. Where the router sits in the hospital network

```text
Admin-PC1/2   (VLAN 10) --+
Reception-PC1/2 (VLAN 20) --+--> SW2-ACCESS --trunk 10,20,99 (G0/1 <-> SW1 G0/2)--> SW1-CORE
                                                                                    |
                                                                                    +--trunk 10,20,30,40,99 (SW1 G0/1 <-> R1 G0/0)--> R1-HOSPITAL
                                                                                    |
Lab-PC1/2     (VLAN 30) --+                                                         |
Patient-PC1/2 (VLAN 40) --+--> SW3-ACCESS --trunk 30,40,99 (G0/1 <-> SW1 Fa0/24)---+
```

| Link | Endpoint A | Endpoint B | VLANs carried | Note |
| --- | --- | --- | --- | --- |
| L1 (router trunk) | `R1-HOSPITAL G0/0` | `SW1-CORE G0/1` | `10,20,30,40,99` | Native VLAN 99; router has no native subinterface |
| L2 (SW2 uplink) | `SW1-CORE G0/2` | `SW2-ACCESS G0/1` | `10,20,99` | Administration and Reception only |
| L3 (SW3 uplink) | `SW1-CORE Fa0/24` | `SW3-ACCESS G0/1` | `30,40,99` | Laboratory and Patient Services; 100 Mbps because the 2960-24TT has only two Gigabit ports |

Key facts:

- `R1-HOSPITAL` is a Cisco **2911** router. It has three onboard Gigabit ports: `G0/0`, `G0/1`, and `G0/2`. Only `G0/0` is used; `G0/1` and `G0/2` stay unassigned and administratively down.
- `R1 G0/0` connects to `SW1 G0/1` with a **Copper Straight-Through** cable (link L1).
- All four user VLANs (`10`, `20`, `30`, `40`) must cross the L1 trunk to reach their gateway. Same-VLAN traffic stays on the switches and never reaches the router.
- The `SW1 G0/1` trunk is configured by M2, but it only becomes active after M3 brings `R1 G0/0` up with `no shutdown`. This is why the router-facing trunk is absent from `show interfaces trunk` before R1 is configured; that is expected, not a fault.

## 4. Concepts you must be able to explain

### 4.1 VLAN, broadcast domain, and subnet

A VLAN is a logical Layer 2 network. Each department has its own VLAN and its own IP subnet:

| Department | VLAN | Subnet | Default gateway |
| --- | --- | --- | --- |
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Reception | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Laboratory | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Patient Services | 40 | 192.168.40.0/24 | 192.168.40.1 |

A PC in VLAN 10 can reach another VLAN 10 PC through the switches alone. To reach a PC in VLAN 20, 30, or 40, the packet must be **routed** by `R1`. Each VLAN is a separate broadcast domain and a separate IP subnet; the router is the boundary between them.

### 4.2 Trunk and 802.1Q

A **trunk** is a link that carries multiple VLANs between network devices. Because Ethernet frames do not normally contain a VLAN ID, 802.1Q inserts a **tag** into the frame on the trunk so the receiving device knows which VLAN the frame belongs to.

- On an access port, frames are untagged; the switch internally associates the port with one access VLAN.
- When a frame leaves a switch on a trunk, the switch adds an 802.1Q tag containing the VLAN ID (for example, VLAN 10).
- When a frame arrives on a trunk, the switch reads the tag and places the frame in that VLAN.
- When a frame leaves a trunk toward an access port, the tag is removed before the PC receives it.
- The **native VLAN** (here VLAN `99`) is the one VLAN whose frames are sent untagged on the trunk. VLAN 99 is unused and has no IP interface anywhere.

There is no VTP. Every switch has all six VLANs created manually, and each trunk has an explicit allowed list.

### 4.3 Router-on-a-Stick

**Router-on-a-Stick** means one router uses a single physical link (the "stick") to route between multiple VLANs. Instead of one physical router port per VLAN, the single physical interface `G0/0` is connected to a trunk, and the router creates multiple **logical subinterfaces** on it.

```text
          one physical link (L1): R1 G0/0 <---- 802.1Q trunk ----> SW1 G0/1
          VLANs tagged on the wire: 10, 20, 30, 40   (native 99 untagged)

          R1 G0/0.10  192.168.10.1/24  <-- tag 10 -->  Administration
          R1 G0/0.20  192.168.20.1/24  <-- tag 20 -->  Reception
          R1 G0/0.30  192.168.30.1/24  <-- tag 30 -->  Laboratory
          R1 G0/0.40  192.168.40.1/24  <-- tag 40 -->  Patient Services
```

When a frame arrives on `R1 G0/0` tagged with VLAN 10, the router hands it to subinterface `G0/0.10`. When the router sends a packet to Patient Services, it sends it out `G0/0.40` tagged with VLAN 40. The frame goes down the same physical link and back through `SW1-CORE` toward the destination VLAN.

Without subinterfaces, one physical router interface could only be configured with one IP address and would only route for one subnet. Subinterfaces let one physical interface act like four separate Layer 3 gateways.

### 4.4 Subinterfaces

| Detail | Explanation |
| --- | --- |
| What it is | A logical interface written as `GigabitEthernet0/0.10`; it does not correspond to an extra physical port. |
| Subinterface number | The `.10`, `.20`, `.30`, `.40` suffix is just the subinterface number. By convention it matches the VLAN ID, which makes the config readable. |
| VLAN mapping | The actual VLAN mapping comes from `encapsulation dot1Q <vlan-id>`. For example, `interface G0/0.20` with `encapsulation dot1Q 20` handles VLAN 20 frames. |
| IP address | Each subinterface gets its own IP address and mask. That address is the department's default gateway. |
| State | A subinterface follows the physical interface's state. Once `G0/0` is `no shutdown` and the subinterface has its encapsulation and IP configuration, it comes up `up/up`. The config file has no separate `no shutdown` on the subinterfaces. |
| MAC address | By default on IOS, subinterfaces share the physical interface's MAC address. The VLAN tag is what identifies the subinterface on incoming traffic, not a separate MAC address. |

### 4.5 Default gateway

A PC uses its **default gateway** whenever the destination IP address is outside its own subnet. For example, `Admin-PC1` at `192.168.10.10/24` sends to `Patient-PC1` at `192.168.40.10` by addressing the frame to its default gateway `192.168.10.1` instead of trying to find the Patient PC directly.

Three places must agree on the gateway address:

1. The router subinterface IP: `G0/0.10` = `192.168.10.1`.
2. The DHCP pool's `default-router`: `default-router 192.168.10.1`.
3. The value shown by `ipconfig` on the PC: gateway `192.168.10.1`.

If any of these is wrong, the PC either sends traffic to the wrong device or cannot reach its gateway.

### 4.6 Connected routes

When an interface has an IP address and mask and its status and protocol are both `up`, IOS automatically adds a route for that directly attached subnet. That is a **connected route**, shown with the code `C` in the routing table.

- `G0/0.10` → `C 192.168.10.0/24 is directly connected, GigabitEthernet0/0.10`
- `G0/0.20` → `C 192.168.20.0/24 is directly connected, GigabitEthernet0/0.20`
- `G0/0.30` → `C 192.168.30.0/24 is directly connected, GigabitEthernet0/0.30`
- `G0/0.40` → `C 192.168.40.0/24 is directly connected, GigabitEthernet0/0.40`

No OSPF, EIGRP, RIP, or static route is needed: there is only one router, and all four subnets are directly connected to it. If all four subinterfaces are up/up, the router automatically knows where every department subnet lives. If a subinterface goes down, its connected route disappears and that subnet loses its gateway.

### 4.7 Why `G0/0` has no IP address

The physical interface `G0/0` carries only tagged traffic for VLANs 10, 20, 30, and 40 plus untagged native VLAN 99 traffic. All Layer 3 gateways live on the subinterfaces.

If you put an IP address on `G0/0` itself, you would create an untagged Layer 3 interface. That could route untagged traffic from the native VLAN or create an ambiguous/duplicate subnet if you used something like `192.168.10.1`. Keeping `G0/0` with `no ip address` means any untagged frame that reaches the physical interface has no Layer 3 gateway and is not routed. This is intentional design, not a missing configuration.

### 4.8 Native VLAN 99

- VLAN 99 is the native VLAN on `SW1 G0/1`, `SW1 G0/2`, `SW1 Fa0/24`, `SW2 G0/1`, and `SW3 G0/1`.
- Native VLAN frames are sent untagged on trunks.
- There is no subinterface for VLAN 99 and no IP address for VLAN 99 anywhere. Untagged frames that arrive on `R1 G0/0` hit the physical interface, which has no IP, so they are not routed.
- The router trunk `SW1 G0/1` still allows `99` in its allowed list so trunk consistency is maintained; the four user VLANs are tagged.

This design keeps untagged traffic out of the user VLANs and prevents unexpected untagged routing.

### 4.9 Where routing meets ACLs (M4's rules, M3's attachment points)

Each ACL is applied **inbound** on the router subinterface for its source VLAN:

| Subinterface | ACL applied inbound | Filters traffic entering from |
| --- | --- | --- |
| `G0/0.10` | `ACL_VLAN10_IN` | Administration PCs |
| `G0/0.20` | `ACL_VLAN20_IN` | Reception PCs |
| `G0/0.30` | `ACL_VLAN30_IN` | Laboratory PCs |
| `G0/0.40` | `ACL_VLAN40_IN` | Patient Services PCs |

What M3 needs to understand:

- The ACL is evaluated **as the packet enters the router from that VLAN, before it is routed** to another subnet. If the ACL drops the packet, the router never forwards it out the destination subinterface.
- ACLs are **stateless**. The router does not remember that it permitted an outgoing ping request. The reply is checked separately against the destination department's ACL. That is why allowed pairs must be permitted in both departments' ACLs.
- Because the ACL sits on the subinterface, it also sees packets addressed to the router itself, including DHCP requests and pings to the gateway. The narrow DHCP permits and gateway ICMP permits in each ACL exist so DHCP and own-gateway pings keep working.
- M3's `show running-config` check includes confirming that the correct ACL is attached to each subinterface with `ip access-group ACL_VLANxx_IN in`. M4 owns the rule contents, rule order, DHCP logic, and counter evidence.

### 4.10 What changes and what stays the same while routing

When `R1` routes a packet from VLAN 10 to VLAN 40:

- **Stays the same:** source IP `192.168.10.x`, destination IP `192.168.40.x`. There is no NAT. The VLAN ID also is not part of the IP packet; it exists in the Ethernet tag, which is removed/added per link.
- **Changes at the router:** the Ethernet source MAC becomes the router's `G0/0` MAC, and the destination MAC becomes the next-hop host's MAC (learned by ARP). The TTL decreases by 1, and the IP header checksum is recalculated.
- **Changes on the wire:** frames on trunks carry an 802.1Q tag for the VLAN they belong to; frames on access ports are untagged.

### 4.11 ARP and why the first ping can time out

Before a PC or the router can send an Ethernet frame to an IP address on its own subnet, it must know the destination MAC address. It uses **ARP** to ask "who has this IP?" and caches the answer.

When you test a path for the first time, the first ping packet may be lost while ARP resolves for the PC, the router, or the destination host. A first timeout followed by successful replies is normal; repeat once and record the steady-state result. Do not change the router configuration because of a single first timeout.

## 5. Router-on-a-Stick plan — the authoritative values

### 5.1 Interfaces

| Interface | Type | Encapsulation | IP address | Mask | Network | ACL inbound |
| --- | --- | --- | --- | --- | --- | --- |
| `G0/0` | Physical | None (802.1Q trunk to `SW1 G0/1`) | none (`no ip address`) | — | — | — |
| `G0/0.10` | Subinterface | `encapsulation dot1Q 10` | 192.168.10.1 | 255.255.255.0 | 192.168.10.0/24 | `ACL_VLAN10_IN` |
| `G0/0.20` | Subinterface | `encapsulation dot1Q 20` | 192.168.20.1 | 255.255.255.0 | 192.168.20.0/24 | `ACL_VLAN20_IN` |
| `G0/0.30` | Subinterface | `encapsulation dot1Q 30` | 192.168.30.1 | 255.255.255.0 | 192.168.30.0/24 | `ACL_VLAN30_IN` |
| `G0/0.40` | Subinterface | `encapsulation dot1Q 40` | 192.168.40.1 | 255.255.255.0 | 192.168.40.0/24 | `ACL_VLAN40_IN` |
| `G0/1`, `G0/2` | Physical | None | none | — | — | — |

`G0/1` and `G0/2` are unused router ports. They stay unassigned and administratively down; that is expected in `show ip interface brief`.

### 5.2 Address math for each department

Every subnet uses mask `255.255.255.0`, which is `/24`:

- 256 total addresses, 254 usable host addresses.
- First address (`.0`) is the network address; last address (`.255`) is the broadcast address.
- `.1` is the router subinterface address and default gateway.
- `.2`–`.9` are reserved and excluded from DHCP for future static devices.
- `.10`–`.254` form the DHCP range (245 addresses per subnet).
- Two PCs per department receive the first leases, expected to be `.10` and `.11`; the actual addresses must be read from each PC's `ipconfig`.

### 5.3 Alignment with M4's DHCP configuration

The DHCP configuration is in the same router file but belongs to M4's work package. The M3 values and M4 values line up as follows:

| Pool | Network | Default router | Matches subinterface |
| --- | --- | --- | --- |
| `ADMIN_POOL` | 192.168.10.0 255.255.255.0 | 192.168.10.1 | `G0/0.10` |
| `RECEPTION_POOL` | 192.168.20.0 255.255.255.0 | 192.168.20.1 | `G0/0.20` |
| `LAB_POOL` | 192.168.30.0 255.255.255.0 | 192.168.30.1 | `G0/0.30` |
| `PATIENT_POOL` | 192.168.40.0 255.255.255.0 | 192.168.40.1 | `G0/0.40` |

No `ip helper-address` is used or needed. The router is directly connected to each subnet through its subinterfaces and runs the DHCP server itself; it selects the pool for the subnet on which the request arrived. M4 owns the pools, exclusions, and 7-day lease settings. M3 needs the pools to exist and align with the gateways so the PCs can get leases before T08/T09.

## 6. What was done offline — M3 review and static audit

This section records the actual work done for M3 before the Packet Tracer file exists.

### 6.1 Review performed

1. Read the M3 responsibilities and deliverables in `docs/01-project-plan.md` and `docs/05-team-tasks.md`, and the M3 tasks and handoff conditions.
2. Read the complete `configs/R1-HOSPITAL.cfg` and cross-checked it against:
   - Section 8 (Router-on-a-Stick plan) and Section 7 (link, trunk, and port plan) of `docs/02-network-design.md`.
   - Trunk verification expectations in `docs/04-test-plan.md` (T05, T08, T09) and Checkpoint 2 in `docs/03-implementation-guide.md`.
3. Cross-checked the router-facing switch port in `configs/SW1-CORE.cfg`:
   - `GigabitEthernet0/1` is a trunk to `R1-HOSPITAL GigabitEthernet0/0`.
   - Native VLAN `99`.
   - Allowed VLANs `10,20,30,40,99`.
4. Cross-checked the DHCP pool `network` and `default-router` values against the four subinterface subnets and gateways.
5. Parsed the interface blocks in `configs/R1-HOSPITAL.cfg` with a short Python text audit that asserted the expected encapsulation, IP/mask, ACL attachment, physical-interface settings, and absence of unexpected subinterfaces.

### 6.2 Static audit results

| Check | Result | Detail |
| --- | --- | --- |
| Physical `G0/0` has `no ip address`, no `ip address` line, and `no shutdown` | PASS | All three conditions present |
| Four subinterfaces exist and no unexpected subinterface exists | PASS | Exactly `G0/0.10`, `.20`, `.30`, `.40` |
| Each subinterface has the matching `encapsulation dot1Q <vlan>` | PASS | IDs 10, 20, 30, 40 match the subinterface names |
| Each subinterface has the designed gateway IP and `/24` mask | PASS | `.10.1`, `.20.1`, `.30.1`, `.40.1`, each `255.255.255.0` |
| Each gateway is the `.1` address of its own `/24` network and is unique | PASS | Derived from the IP/mask; no duplicates |
| Each subinterface has the designed ACL applied inbound | PASS | `ACL_VLAN10_IN` through `ACL_VLAN40_IN` all defined and attached `in` |
| Four DHCP pools use the matching subnet and default router | PASS | 4/4 pools align with the subinterfaces |
| `SW1-CORE G0/1` is a trunk with native 99 and allowed `10,20,30,40,99` | PASS | Consistent between `SW1-CORE.cfg` and the design |

**Scope and limits of this audit:** it is an offline check of the configuration text and documents. It does **not** prove that Packet Tracer comes up with the expected states, that link lights are green, that spanning tree has converged, that ARP resolves, or that any ping passes. Those require the real `.pkt` and must be captured as evidence before claiming M3 complete.

### 6.3 Findings and coordination notes

- **No routing configuration changes were needed.** The `R1-HOSPITAL.cfg` interface block already matches the design.
- **One shared-router-file note:** `configs/R1-HOSPITAL.cfg` is a single paste script that contains M3's interfaces, M4's DHCP pools/exclusions, and M4's ACL definitions. The `ip access-group ... in` lines also appear inside the subinterface stanzas. The team procedure in `docs/03-implementation-guide.md` is to paste the complete router file at once. That is the recommended approach: M3 verifies the interface and route sections; M4 verifies pools, bindings, and ACL counters. Do not delete M4's sections from the router file. If a temporary partial paste is ever used with team agreement, note that ACLs must exist before their `ip access-group` lines can filter as designed.
- **Evidence folder split:** per the naming table in `docs/04-test-plan.md`, router command screenshots (T05) go in `screenshots/routing/`, while PC gateway and inter-VLAN ping evidence (T08/T09) goes in `screenshots/testing/`. Older notes sometimes mention ping evidence under `screenshots/routing/`; follow the test plan and `screenshots/README.md` so every test has one clear location, and coordinate with Mohamed (M5) for the official evidence index.
- **No `.pkt`, no screenshots, no test results yet.** This workbook does not change the repository's completion checklist.

## 7. Packet Tracer runbook (execute when the `.pkt` and Layer 2 gate are ready)

### 7.1 Before you touch the `.pkt`

```text
git switch main
git pull
git switch -c member3-routing
```

- Get the current team `.pkt` from Yahia (M1). As M3, do **not** push a modified main `.pkt`; if you test on a copy, send your evidence and notes to Yahia so he can integrate and save the main file.
- Confirm Ahmed (M2) has delivered the Layer 2 gate: all VLANs, access ports, and switch-to-switch trunks correct, and `SW1 G0/1` configured as the router trunk.
- Confirm the 12 devices and 11 links exist (T01) and packets are in **Realtime** mode for ping/DHCP tests.
- Remember the console login after any config paste: username `admin`, password `HospitalLabAdmin`; enable secret `HospitalLabEnable`. These are lab-only credentials.

### 7.2 Pre-flight: what you expect before configuring R1

On `SW1-CORE`:

```text
show interfaces trunk
show running-config
```

- Before `R1` is configured, `R1 G0/0` is administratively down, so link L1 is down and `SW1 G0/1` does not appear in `show interfaces trunk` yet. That is expected.
- `SW1 G0/2` and `SW1 Fa0/24` should already be trunking with native 99 and allowed lists `10,20,99` and `30,40,99`.
- In `show running-config`, the `GigabitEthernet0/1` stanza must show:

```text
interface GigabitEthernet0/1
 description TRUNK to R1-HOSPITAL GigabitEthernet0/0
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,99
```

- Check physical cabling: link L1 must be `R1-HOSPITAL G0/0` ↔ `SW1-CORE G0/1`, Copper Straight-Through. In Packet Tracer, the link will be red until `G0/0` is brought up.

### 7.3 Apply the router configuration

1. Open `R1-HOSPITAL` → **CLI** tab. Press Enter until you see `Router>`.
2. Type `enable`, then `configure terminal`.
3. Open `configs/R1-HOSPITAL.cfg`, copy the **entire** file, and paste it into the CLI. This applies M3's interfaces together with M4's DHCP and ACL sections in the order defined by the file.
4. Wait for the script to finish; the prompt should return to `R1-HOSPITAL#` after `end` / `write memory`, and `write memory` should report `[OK]`.
5. Watch for error lines such as `% Invalid input detected` or `% overlaps with`. If any appear, compare `show running-config` with the `.cfg` file and re-paste missing sections. If Packet Tracer drops lines during a long paste, paste in smaller sections (for example, DHCP/ACL section, then interface section) and re-check.
6. Wait for spanning tree and link convergence. Use **Fast Forward Time** if needed. The `R1 G0/0` and `SW1 G0/1` link lights should become green.

> If you need to show commands after entering configuration mode, type `end` first to return to privileged EXEC (`R1-HOSPITAL#`). The commands below are privileged EXEC commands.

### 7.4 Verification sequence, expected results, and screenshots

The results below are **target outputs to verify**, not captured evidence. Record what Packet Tracer actually shows.

#### Step 1 — `show ip interface brief` on `R1-HOSPITAL`

Expected target:

| Interface | Expected IP address | Expected Status / Protocol | Notes |
| --- | --- | --- | --- |
| `GigabitEthernet0/0` | unassigned | up / up | Physical link is up, no IP by design |
| `GigabitEthernet0/0.10` | 192.168.10.1 | up / up | Administration gateway |
| `GigabitEthernet0/0.20` | 192.168.20.1 | up / up | Reception gateway |
| `GigabitEthernet0/0.30` | 192.168.30.1 | up / up | Laboratory gateway |
| `GigabitEthernet0/0.40` | 192.168.40.1 | up / up | Patient Services gateway |
| `GigabitEthernet0/1` | unassigned | administratively down / down | Unused router port |
| `GigabitEthernet0/2` | unassigned | administratively down / down | Unused router port |

Representative CLI format (column spacing and some fields vary in Packet Tracer; verify the IP and status values):

```text
R1-HOSPITAL# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up
GigabitEthernet0/0.30  192.168.30.1    YES manual up                    up
GigabitEthernet0/0.40  192.168.40.1    YES manual up                    up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
GigabitEthernet0/2     unassigned      YES unset  administratively down down
```

What to point out: `G0/0` is **up/up but unassigned**, and all four subinterfaces are **up/up with their gateway IPs**. If a subinterface is down, do not continue; see Section 8.

#### Step 2 — `show ip route connected` on `R1-HOSPITAL`

Expected target (representative formatting; always copy the real Packet Tracer output into your evidence):

```text
R1-HOSPITAL# show ip route connected
C    192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
C    192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
C    192.168.30.0/24 is directly connected, GigabitEthernet0/0.30
C    192.168.40.0/24 is directly connected, GigabitEthernet0/0.40
```

- Each `C` route must be a `/24` matching the department subnet and the matching subinterface.
- No static, OSPF, RIP, or EIGRP routes are expected or required.
- If your Packet Tracer version does not accept `show ip route connected`, run `show ip route` and read the `C` entries; record which command you used in the evidence notes.

#### Step 3 — `show running-config` on `R1-HOSPITAL`

Inspect the `G0/0` and `G0/0.10`–`G0/0.40` stanzas. Expected target content (order may vary; check values, not exact spacing):

```text
interface GigabitEthernet0/0
 description 802.1Q trunk to SW1-CORE GigabitEthernet0/1
 no ip address
 no shutdown
!
interface GigabitEthernet0/0.10
 description Administration VLAN 10 gateway
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip access-group ACL_VLAN10_IN in
!
interface GigabitEthernet0/0.20
 description Reception VLAN 20 gateway
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip access-group ACL_VLAN20_IN in
!
interface GigabitEthernet0/0.30
 description Laboratory VLAN 30 gateway
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip access-group ACL_VLAN30_IN in
!
interface GigabitEthernet0/0.40
 description Patient Services VLAN 40 gateway
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
 ip access-group ACL_VLAN40_IN in
```

What to check:

- `G0/0` has `no ip address` and `no shutdown`, and no `ip address` line.
- Each subinterface has the correct `encapsulation dot1Q` VLAN ID, the correct IP/mask, and the correct ACL attached `in`.
- No IP address or ACL is accidentally placed on the physical interface or the wrong subinterface.

#### Step 4 — `show interfaces trunk` on `SW1-CORE`

After `R1 G0/0` is up, `SW1 G0/1` must appear as an active trunk:

| Switch port | Status | Native VLAN | Allowed VLANs | Encapsulation |
| --- | --- | --- | --- | --- |
| `SW1-CORE G0/1` | trunking | 99 | `10,20,30,40,99` | `802.1q` |
| `SW1-CORE G0/2` | trunking | 99 | `10,20,99` | `802.1q` |
| `SW1-CORE Fa0/24` | trunking | 99 | `30,40,99` | `802.1q` |

`G0/2` and `Fa0/24` should already have been up since the Layer 2 gate. The key M3 check is that `G0/1` is now listed as trunking with native 99 and all four department VLANs allowed. Packet Tracer may format allowed VLANs as a list or range; verify the set matches.

#### Step 5 — Capture T05 evidence

Save full-window screenshots (device name and command output visible) in `screenshots/routing/`:

| Evidence file | Content |
| --- | --- |
| `r1-show-ip-int-brief.png` | `show ip interface brief` on `R1-HOSPITAL` |
| `r1-show-ip-route-connected.png` | `show ip route connected` (or fallback `show ip route` C entries) |
| `r1-show-running-g0-0.png` | `show running-config` showing the `G0/0` and subinterface stanzas |

Also capture or ask Ahmed (M2) for the updated `SW1-CORE` `show interfaces trunk` screenshot showing `G0/1` trunking after R1 is up. Coordinate with M5 so the evidence index is updated.

#### Step 6 — After DHCP works: T08 own-gateway pings

T08 cannot be completed until M4's DHCP pools are active and every PC has a lease. On each PC, open **Desktop → Command Prompt** and run:

```text
ipconfig
ping 192.168.10.1
```

Use the gateway that matches the PC's own subnet:

| Test | Source PCs | Destination | Expected |
| --- | --- | --- | --- |
| T08a | `Admin-PC1`, `Admin-PC2` | 192.168.10.1 | Success (0% loss after ARP) |
| T08b | `Reception-PC1`, `Reception-PC2` | 192.168.20.1 | Success |
| T08c | `Lab-PC1`, `Lab-PC2` | 192.168.30.1 | Success |
| T08d | `Patient-PC1`, `Patient-PC2` | 192.168.40.1 | Success |

- Send at least four pings; if the first one times out during ARP, repeat once and record the steady-state result.
- All eight PCs must succeed. A PC must ping **its own** gateway. Pinging another department's gateway is an ACL policy test, not T08.
- Save at least one full screenshot per department in `screenshots/testing/` using clear test IDs (for example, `t08-admin-gateway-pass.png`). M5 records the official results in `tests/test-results-template.md`.
- If own-gateway pings fail, check in this order: PC `ipconfig` shows correct IP/mask/gateway and is in the right subnet; `SW1 G0/1`, `SW1 G0/2`/`Fa0/24`, and the access-switch uplinks are trunking the needed VLANs; R1 subinterfaces are up/up; the subinterface has the gateway ICMP permit in its ACL. See Section 8.

#### Step 7 — T09 authorized inter-VLAN pings (with M4 and M5)

Once every PC has a valid lease and T08 passes, run T09 from the source PC Command Prompt:

```text
ping <destination PC IP>
```

| Test | Source | Destination | Policy | Expected |
| --- | --- | --- | --- | --- |
| T09a | `Admin-PC1` | `Reception-PC1` | Admin ↔ Reception allowed | Success |
| T09b | `Reception-PC1` | `Admin-PC1` | Admin ↔ Reception allowed | Success |
| T09c | `Admin-PC1` | `Lab-PC1` | Admin ↔ Laboratory allowed | Success |
| T09d | `Lab-PC1` | `Admin-PC1` | Admin ↔ Laboratory allowed | Success |
| T09e | `Admin-PC1` | `Patient-PC1` | Admin ↔ Patient allowed | Success |
| T09f | `Patient-PC1` | `Admin-PC1` | Admin ↔ Patient allowed | Success |
| T09g | `Reception-PC1` | `Patient-PC1` | Reception ↔ Patient allowed | Success |
| T09h | `Patient-PC1` | `Reception-PC1` | Reception ↔ Patient allowed | Success |
| T09i | `Lab-PC1` | `Patient-PC1` | Laboratory ↔ Patient allowed | Success |
| T09j | `Patient-PC1` | `Lab-PC1` | Laboratory ↔ Patient allowed | Success |

- Use the **actual DHCP-assigned IPs** shown by `ipconfig` on the PCs when you run and record tests; do not assume PC1 always has `.10`.
- All ten rows must succeed in both directions. A one-way failure usually means the destination department's ACL lacks the return permit (stateless ACLs) or the destination PC's gateway is wrong.
- Save at least one screenshot per allowed department pair in `screenshots/testing/`; M5 records official results.
- T10 (blocked Reception ↔ Laboratory) is M4's counter test, but M3 should be ready to explain that these pings reach `R1` and are dropped by `ACL_VLAN20_IN`/`ACL_VLAN30_IN` before routing, not because the routes are missing.
- Optional T13 reinforcement: from `Admin-PC1`, `tracert <Patient-PC1 IP>` should show the first hop as `192.168.10.1` and then the destination, because there is only one router hop.

### 7.5 Handoff statement to Abdallah (M4) and Mohamed (M5)

Do **not** send this until the actual checks above pass. Fill in the real values and link the real screenshots:

> **Routing handoff (M3 → M4/M5):** Layer 2 gate received from Ahmed. `R1-HOSPITAL` is configured from `configs/R1-HOSPITAL.cfg`. `show ip interface brief` shows `G0/0` up/up with no IP and `G0/0.10`–`G0/0.40` up/up with `192.168.10.1`, `192.168.20.1`, `192.168.30.1`, `192.168.40.1` / `255.255.255.0`. `show ip route connected` shows all four `/24` connected routes. `SW1-CORE G0/1` is trunking with native VLAN 99 and allowed VLANs `10,20,30,40,99`. Evidence: `screenshots/routing/r1-show-ip-int-brief.png`, `screenshots/routing/r1-show-ip-route-connected.png`, `screenshots/routing/r1-show-running-g0-0.png`, and `screenshots/switches/sw1-show-interfaces-trunk.png`. Routing gate (T05) complete for M4/M5; T08/T09 gateway and inter-VLAN pings follow once PCs obtain DHCP leases.

### 7.6 Recorded T05 Verification Results (Commit `02ca20a`)

The following checks were executed and verified live in Cisco Packet Tracer on `packet-tracer/Hospital-Network-VLAN.pkt`:

| Check | Command | Observed result | Evidence file |
| --- | --- | --- | --- |
| Physical & subinterface status | `show ip interface brief` (`R1-HOSPITAL`) | `G0/0` `unassigned` `up/up`; `G0/0.10`–`.40` `up/up` with `192.168.10.1`, `.20.1`, `.30.1`, `.40.1`; `G0/1`, `G0/2`, `Vlan1` `administratively down/down` | `screenshots/routing/r1-show-ip-int-brief.png` |
| Directly connected routes | `show ip route connected` (`R1-HOSPITAL`) | Four `C` `/24` routes (`192.168.10.0/24`–`40.0/24`) on `GigabitEthernet0/0.10`–`.40` | `screenshots/routing/r1-show-ip-route-connected.png` |
| Interface & ACL attachment config | `show running-config \| begin interface GigabitEthernet0/0` (`R1-HOSPITAL`) | `G0/0` `no ip address` (active); `.10`–`.40` have matching `encapsulation dot1Q 10/20/30/40`, `/24` gateway IPs, and `ip access-group ACL_VLAN10_IN`–`ACL_VLAN40_IN in` | `screenshots/routing/r1-show-running-g0-0.png` |
| Router-facing trunk activation | `show interfaces trunk` (`SW1-CORE`) | `Gig0/1` `on` / `802.1q` / `trunking`, native `99`, allowed & STP forwarding `10,20,30,40,99` (alongside `Gig0/2` `10,20,99` and `Fa0/24` `30,40,99`) | `screenshots/switches/sw1-show-interfaces-trunk.png` |

**Packet Tracer CLI notes to know for discussion:**

- In `show running-config`, IOS displays `eq 67` in the ACL DHCP permit lines as `eq bootps` — that is normal (`bootps` is the standard IOS service name for UDP port 67).
- `no shutdown` on `G0/0` is the active default in `show running-config`, so IOS omits `no shutdown` and shows `shutdown` only on the unused ports (`G0/1`, `G0/2`, `Vlan1`).
- Using `show running-config | begin interface GigabitEthernet0/0` filters directly to the M3 interface block so all five stanzas fit cleanly in one screenshot.

## 8. Troubleshooting — M3 focus

Run commands from privileged EXEC (`R1-HOSPITAL#` or `SW1-CORE#`). If you are in `(config)#`, type `end` first.

| Symptom | Likely cause | What to check and fix |
| --- | --- | --- |
| `G0/0` and all subinterfaces are down/down | `G0/0` still administratively down, wrong cable/port, or R1 has not been configured | Check `show ip interface brief` and `show running-config` for `no shutdown` on `G0/0`; verify L1 is `R1 G0/0` ↔ `SW1 G0/1` with Copper Straight-Through; check link lights |
| `G0/0` is up/up, but a subinterface is missing or down | Missing/mistyped subinterface command, missing `encapsulation dot1Q`, or wrong IP/mask | `show running-config`; each subinterface needs `encapsulation dot1Q <vlan>`, `ip address <gw> 255.255.255.0`, and must not be `shutdown` |
| `SW1 G0/1` is not in `show interfaces trunk` | `R1 G0/0` is still down (normal before R1 config); or `SW1 G0/1` is not configured as trunk; or cabling is on the wrong port | Apply/verify R1 `G0/0` `no shutdown`; then check `show running-config` and `show interfaces trunk` on SW1; confirm `G0/1` trunk/native 99/allowed list |
| A connected route is missing from `show ip route connected` | Subinterface is down, or its IP/mask is missing or wrong | `show ip interface brief` and `show running-config`; fix the subinterface IP/mask; check the `C` route again |
| PC cannot ping its own gateway | PC has no lease or wrong gateway; trunk not carrying the VLAN; subinterface down; ACL missing the gateway ICMP permit; first-ping ARP timeout | Check `ipconfig` on PC; check trunks on both switches; check R1 `show ip interface brief`; check `show access-lists` and the subinterface ACL (M4); retry the ping once |
| All inter-VLAN pings fail, but own-gateway pings pass | Wrong VLAN ID in `encapsulation dot1Q`, ACL missing a permit, destination PC wrong gateway/subnet, or VLAN missing from a trunk | Compare each `encapsulation dot1Q` ID with its subinterface and VLAN; check PC `ipconfig` and gateways; check `show interfaces trunk`; check ACLs with M4 |
| An allowed pair works one way but not the other | Return traffic is blocked because ACLs are stateless; destination department's ACL lacks the return permit (or one PC has the wrong gateway) | Check both PCs' `ipconfig`; inspect the destination ACL for a permit covering the return direction; coordinate with M4 |
| Reception ↔ Laboratory ping succeeds when it should fail | ACL missing or wrong subinterface; wrong source/destination PC (same VLAN?); wrong ACL order; test run from the wrong PC | Verify both PCs' IPs/VLANs with `ipconfig`; check `show access-lists` and `show running-config` subinterface attachment with M4 |
| Ping to another department's gateway fails although own gateway works | That is expected ACL policy for Reception ↔ Laboratory, not a routing fault | T08 tests only each PC's own gateway; other-department gateway tests are policy tests; explain the drop is at the source subinterface ACL |
| First ping times out, later pings succeed | Normal ARP resolution delay | Retry once and record the steady-state result; do not change config |
| `% Invalid input detected` when pasting | Wrong CLI mode, command not supported in Packet Tracer, or pasted at the wrong prompt | Return to `configure terminal`; paste the complete matching `.cfg` from the repository; do not add unsupported commands |
| `% overlaps with GigabitEthernet0/0...` when assigning a subinterface IP | The same subnet/IP was accidentally configured on another interface, commonly an IP placed on `G0/0` | On `G0/0`: remove any `ip address` (`no ip address`) and keep `no shutdown`; keep the gateway IP only on the matching subinterface; verify with `show running-config` |
| `show ip route connected` is rejected by Packet Tracer | Version/keyword difference | Run `show ip route` and read the `C` entries; record the actual command you used in your evidence note |
| Cannot log in to console after paste | `login local` is active | Use username `admin` and password `HospitalLabAdmin`; enable secret `HospitalLabEnable` (lab-only credentials) |
| Pasted configuration is incomplete or lines are missing | Long paste dropped by Packet Tracer | Paste in smaller sections, compare `show running-config` with the `.cfg`, then `write memory` and save the `.pkt` (only M1 saves the main `.pkt`) |

### 8.1 Order of isolation that always works

When something fails, isolate from the bottom up:

1. **Link:** Is `R1 G0/0` up/up? Is the L1 cable on the right ports?
2. **Subinterface:** Is the matching subinterface up/up with the right `encapsulation dot1Q` and IP/mask?
3. **Trunk:** Does `SW1 G0/1` (and the access-switch uplink) carry that VLAN? Check `show interfaces trunk` on both ends.
4. **PC:** Does `ipconfig` show an address, mask, and gateway in the right subnet?
5. **ACL:** Is the inbound ACL on the source subinterface and destination subinterface permitting the pair in both directions? This is M4's rule content, but M3 must know where it sits.

## 9. Packet walkthroughs — what to say when asked to trace traffic

Use the actual PC IPs from the final `.pkt` when demonstrating. The examples below assume `Admin-PC1` is `192.168.10.10`, `Reception-PC1` is `192.168.20.10`, `Lab-PC1` is `192.168.30.10`, and `Patient-PC1` is `192.168.40.10`; your real leases may be `.10` or `.11`.

### 9.1 Allowed flow: `Admin-PC1` → `Patient-PC1`

| Step | Where | What happens |
| --- | --- | --- |
| 1 | `Admin-PC1` | Destination `192.168.40.x` is outside its `/24`, so the PC decides to send to its default gateway `192.168.10.1`. It ARPs for the gateway MAC if not cached. The Ethernet frame leaves the PC **untagged** with destination MAC = router `G0/0` MAC |
| 2 | `SW2-ACCESS` | Receives the frame on access port `Fa0/1` (VLAN 10); learns the source MAC in VLAN 10; forwards it out trunk `G0/1` with an **802.1Q tag for VLAN 10** (VLAN 10 is allowed and is not the native VLAN) |
| 3 | `SW1-CORE` | Receives the tagged frame on `G0/2`; switches it in VLAN 10; forwards it out `G0/1` toward R1, still tagged VLAN 10 (allowed list `10,20,30,40,99`) |
| 4 | `R1-HOSPITAL G0/0` | Reads the 802.1Q tag `10` and hands the frame to subinterface `G0/0.10`. Destination IP is `192.168.40.x`, which is not the router's own address, so the router will route it. Before routing, `ACL_VLAN10_IN` is evaluated inbound: `permit ip 192.168.10.0 0.0.0.255 any` matches, so the packet is permitted |
| 5 | `R1-HOSPITAL` routing | The routing table has `C 192.168.40.0/24 is directly connected, GigabitEthernet0/0.40`. The router decrements the TTL, rewrites the Ethernet header (new source MAC = R1 `G0/0` MAC, new destination MAC = Patient-PC1's MAC learned by ARP), and sends the packet out `G0/0.40` with an **802.1Q tag for VLAN 40** |
| 6 | `SW1-CORE` → `SW3-ACCESS` | The tagged frame enters `SW1 G0/1`, switches in VLAN 40, and leaves `SW1 Fa0/24` tagged VLAN 40 (allowed list `30,40,99`); `SW3` receives it on `G0/1` and switches it in VLAN 40 |
| 7 | `SW3-ACCESS` → `Patient-PC1` | The frame leaves access port `Fa0/3` (VLAN 40) **untagged** (the access port removes the tag) and reaches `Patient-PC1` |
| 8 | Reply path | `Patient-PC1` replies to `192.168.10.x` via its gateway `192.168.40.1`. The frame arrives on `G0/0.40` tagged VLAN 40; `ACL_VLAN40_IN` permits `192.168.40.0/24` → `192.168.10.0/24`; the router routes it out `G0/0.10` tagged VLAN 10, and it travels `SW1` → `SW2` → `Fa0/1` → `Admin-PC1` untagged |

Key points to say out loud:

- One physical router link (`G0/0`) carries the packet **in and out**, with VLAN 10 on the way in and VLAN 40 on the way out. That is Router-on-a-Stick.
- IP addresses stay the same end to end; the VLAN tag and Ethernet MAC addresses change on each link; TTL decreases by 1 at the router.
- Both ACLs are involved in a successful ping: `ACL_VLAN10_IN` permits the request from Admin, and `ACL_VLAN40_IN` permits the reply from Patient. ACLs are stateless, so both directions must be permitted.

### 9.2 Blocked flow: `Reception-PC1` → `Lab-PC1`

1. `Reception-PC1` sees that `192.168.30.x` is outside `192.168.20.0/24`, so it sends the frame to its gateway `192.168.20.1`.
2. `SW2-ACCESS` tags the frame VLAN 20 on its trunk; `SW1-CORE` forwards it tagged VLAN 20 toward R1; the frame arrives on `R1 G0/0` and is handed to subinterface `G0/0.20`.
3. `ACL_VLAN20_IN` is checked inbound, top-down:
   - DHCP permit lines: no match (the packet is ICMP, not UDP/67).
   - `permit icmp 192.168.20.0 0.0.0.255 host 192.168.20.1`: no match (destination is `192.168.30.x`, not the Reception gateway).
   - `permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255`: no match (destination is not Administration).
   - `deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255`: **match**. The packet is dropped and the deny counter increases.
4. The router never forwards the packet out `G0/0.30`. `Lab-PC1` never receives the request, and the ping fails (`Request timed out.` or `Destination host unreachable.` depending on Packet Tracer). This is a **security PASS**, not a routing failure.
5. The reverse direction, `Lab-PC1` → `Reception-PC1`, is blocked independently by the specific deny line in `ACL_VLAN30_IN` on `G0/0.30`.

What M3 says: "The packet reached me correctly on `G0/0.20`. The routes for both VLANs exist and both subinterfaces are up. The inbound ACL on the Reception subinterface dropped it before routing, which is why the ping fails and the counter on the deny line rises." Rule details and counter evidence are M4's part.

### 9.3 Same-VLAN flow: `Lab-PC1` → `Lab-PC2`

Both PCs are on `SW3-ACCESS` in VLAN 30 (`Fa0/1` and `Fa0/2`). `SW3` switches the frame directly between those access ports in VLAN 30. The traffic never reaches `R1`, so the router's subinterfaces, routes, and ACLs are not involved. ARP for `Lab-PC2` is resolved inside VLAN 30. This is why same-VLAN pings succeed for all departments, including Reception ↔ Laboratory within the same VLAN.

### 9.4 Own-gateway ping: `Reception-PC1` → `192.168.20.1`

1. The PC ARPs for `192.168.20.1`; `R1 G0/0.20` answers with the router's `G0/0` MAC.
2. The ICMP echo request arrives tagged VLAN 20 at `G0/0.20`.
3. `ACL_VLAN20_IN` includes `permit icmp 192.168.20.0 0.0.0.255 host 192.168.20.1`, which permits the packet addressed to the router's own gateway IP. (ARP is not filtered because it is not an IP packet.)
4. The router replies from `192.168.20.1` out `G0/0.20` tagged VLAN 20. The inbound ACL does not filter the router-generated echo reply because it is leaving the router; there is no outbound ACL on the subinterface.
5. The switch forwards the reply untagged out the access port to the PC. This is why T08 own-gateway pings can pass even though the inbound ACLs deny most other traffic.

### 9.5 Optional tracert (T13)

- From `Admin-PC1`: `tracert <Patient-PC1 IP>` should show the first hop as `192.168.10.1` (R1) and then `Patient-PC1` as the destination. There is only one router hop in this network.
- From `Reception-PC1`: `tracert <Lab-PC1 IP>` should show the first hop `192.168.20.1` and then timeouts/unreachable; it must not reach the Lab PC. The packet is dropped at `R1` by `ACL_VLAN20_IN`.
- Tracert output format varies by Packet Tracer version; treat T13 as supporting evidence, with T05, T08, T09, and T10/T11 as the authoritative tests.

### 9.6 How DHCP fits (M4 owns it, M3 should be able to explain the path)

- A PC with no address broadcasts a DHCP Discover from `0.0.0.0` to `255.255.255.255` (UDP port 67 on the server side).
- The access switch forwards the broadcast in the PC's VLAN; the trunk carries it tagged with that VLAN to `R1`.
- A subinterface receives it and the router's DHCP server selects the pool whose `network` matches that subinterface's subnet. For example, a request arriving on `G0/0.40` matches `PATIENT_POOL` (`192.168.40.0/24`) and offers an address from `.10`–`.254` with `default-router 192.168.40.1`.
- No `ip helper-address` is needed because the router is directly attached to all four VLANs via its subinterfaces.
- The ACL DHCP permit lines are narrow: they allow client DHCP requests to the broadcast address or the local subnet so the router's DHCP service can receive them, without opening UDP/67 to other departments.

## 10. Verification command cheat sheet

| Command | Run on | What question it answers | Target result for M3 | Gotchas |
| --- | --- | --- | --- | --- |
| `show ip interface brief` | `R1-HOSPITAL` | Are the physical interface and all subinterfaces up with the right IPs? | `G0/0` up/up, unassigned; 4 subinterfaces up/up with `.1` gateways; `G0/1`, `G0/2` admin down | A first "down" right after paste can be spanning-tree/link convergence; wait or Fast Forward Time |
| `show ip route connected` | `R1-HOSPITAL` | Which subnets does R1 know as directly connected? | Four `C` routes: `.10.0/24`, `.20.0/24`, `.30.0/24`, `.40.0/24` on the matching subinterfaces | Fallback: `show ip route` and read the `C` lines |
| `show running-config` | `R1-HOSPITAL` | Are the `G0/0` and subinterface stanzas exactly right? | `no ip address` + `no shutdown` on `G0/0`; matching `encapsulation dot1Q`, IP/mask, and `ip access-group ... in` on each subinterface | Scroll to the `G0/0` section; check values, not spacing or ordering |
| `show interfaces trunk` | `SW1-CORE` | Did `SW1 G0/1` become an active trunk toward R1, and are the allowed VLANs right? | `G0/1`, `G0/2`, `Fa0/24` all trunking, native 99, allowed lists as designed | `G0/1` will not appear before R1 `G0/0` is up; that is expected |
| `show interfaces status` | `SW1-CORE` | Is the link up, and which port is trunk/connected? | `G0/1` connected/trunk toward R1; `G0/2` and `Fa0/24` connected/trunk | Useful when `show interfaces trunk` is empty because a link is down |
| `show access-lists` | `R1-HOSPITAL` | Are ACLs attached and counting drops? (M4 evidence) | Four named ACLs exist; deny counters rise after T10 blocked pings | M4 owns rule content and counters; M3 uses it to explain why a blocked ping fails |
| `ipconfig` | Each PC | Did the PC receive a lease in the right subnet with the right gateway? | Correct `192.168.x.x`, mask `255.255.255.0`, gateway `192.168.x.1` | PC must be set to DHCP; actual host number may be `.10` or `.11` |
| `ping <own gateway>` | Each PC | Can the PC reach its router subinterface? (T08) | Success for all 8 PCs | Repeat once if the first packet times out during ARP |
| `ping <destination PC IP>` | Source PC | Does routing/ACL policy allow or block this pair? (T09/T10) | T09 allowed pairs succeed both ways; T10 Reception ↔ Laboratory fails | Use actual destination IP from `ipconfig`; one-way success indicates a return-path ACL issue |
| `tracert <destination IP>` | PC | What path does the traffic take? (T13 optional) | Admin → Patient: first hop `192.168.10.1`, then Patient PC; blocked path never reaches Lab | Output format varies; supporting evidence only |

**Command hygiene:** run `show` commands from privileged EXEC (`R1-HOSPITAL#` or `SW1-CORE#`). If you are inside `(config)#` or `(config-if)#`, type `end` to return to privileged EXEC before running them. Capture the full window with the device name and command visible for evidence.

## 11. Presentation and discussion preparation

### 11.1 Slide 6 speaking script (about 1:45)

> **Use this script only after the Packet Tracer checkpoint is actually verified.** Before that, say "the design uses…" or "the router will…" instead of claiming live results. Replace anything in brackets with your real observed outcomes.

"Thank you, Ahmed. My part is the router, `R1-HOSPITAL`, and the Router-on-a-Stick configuration that connects our four VLANs.

We have four departments, so we need four default gateways and a way to route between their subnets. The 2911 router has one physical link into `SW1-CORE`: `R1 G0/0` connects to `SW1 G0/1`, and that link is an 802.1Q trunk carrying VLANs 10, 20, 30, 40, and native VLAN 99.

On `R1`, I configured the physical interface `G0/0` with `no ip address` and `no shutdown`. Then I created four logical subinterfaces: `G0/0.10` with `encapsulation dot1Q 10` and `192.168.10.1/24`; `G0/0.20` with `encapsulation dot1Q 20` and `192.168.20.1/24`; `G0/0.30` with `encapsulation dot1Q 30` and `192.168.30.1/24`; and `G0/0.40` with `encapsulation dot1Q 40` and `192.168.40.1/24`. Each subinterface is the default gateway for its department, and those same `.1` addresses are the `default-router` values in Abdallah's DHCP pools.

Because each subinterface is up with a `/24` address, the router automatically installs four directly connected routes, one for each subnet. We do not need OSPF or static routes because there is only one router and all four subnets are directly attached.

The physical interface has no IP on purpose: untagged frames from native VLAN 99 arrive on `G0/0`, which has no Layer 3 gateway, so they are not routed.

When an Admin PC sends to a Patient PC, the frame arrives on `G0/0` tagged VLAN 10, is handled by `G0/0.10`, passes the inbound ACL, is routed out `G0/0.40` tagged VLAN 40, and travels back through the switches to the Patient PC. The reply comes back the same way in reverse, which is why allowed pairs need permits in both departments' ACLs.

After applying the router configuration, `G0/0` is up/up with no IP, all four subinterfaces are up/up, all four connected routes are present, and `SW1-CORE G0/1` is trunking with native VLAN 99 and allowed VLANs `10,20,30,40,99`. [During the demo I'll show `show ip interface brief` and `show ip route connected` on `R1`.]"

### 11.2 Demo step 3 script (about 30 seconds)

You own demo step 3 from `docs/07-presentation-outline.md`:

> On `R1-HOSPITAL`, run `show ip interface brief` and `show ip route connected`.

What to say while the commands run:

> "First, `show ip interface brief`. `G0/0` is up and up, but notice the IP address is unassigned. That is intentional. The four subinterfaces `G0/0.10` through `G0/0.40` are up/up with the gateway addresses: `.10.1`, `.20.1`, `.30.1`, and `.40.1`. `G0/1` and `G0/2` are unused and administratively down. Next, `show ip route connected`: four `C` routes, one for each `/24` subnet, directly connected to the matching subinterface. That is how `R1` knows where every department subnet lives. And as Ahmed showed earlier on `SW1-CORE`, `G0/1` now appears in `show interfaces trunk` as trunking with native VLAN 99 and allowed VLANs 10, 20, 30, 40, and 99 — it came up once `R1 G0/0` was enabled."

If time permits, point to `screenshots/routing/` backups if live CLI output is slow.

### 11.3 Questions the instructor may ask (M3-focused)

| Question | Answer you should be able to give |
| --- | --- |
| What is Router-on-a-Stick and why did you use it here? | It uses one physical router interface connected to a switch trunk, with multiple logical subinterfaces, so one router can be the default gateway for several VLANs. It fits our small topology, needs only one router port, and demonstrates 802.1Q subinterfaces. |
| How can one physical interface have four gateways? | The physical interface `G0/0` carries tagged frames. Each subinterface (`G0/0.10`, `.20`, `.30`, `.40`) has its own IP address, mask, and `encapsulation dot1Q` mapping, so the router treats each as a separate Layer 3 gateway. |
| What does `encapsulation dot1Q 10` actually do? | It tells the router to process frames tagged with VLAN 10 on that subinterface and to add a VLAN 10 tag when sending from that subinterface. The VLAN ID in this command must match the VLAN ID on the switch trunk. |
| Does the `.10` suffix in `G0/0.10` set the VLAN? | No. The suffix is just the subinterface number by convention; the actual VLAN mapping is the `encapsulation dot1Q 10` command. Keeping the numbers matching makes the config readable. |
| Why does `G0/0` have no IP address? | All gateways live on subinterfaces. With no IP on the physical interface, untagged native VLAN 99 frames have no Layer 3 gateway and are not routed. Putting an IP on `G0/0` could also create an overlap or wrongly route untagged traffic. |
| Why is the native VLAN 99, and what happens to untagged frames on the router link? | Native VLAN frames are sent untagged on trunks. VLAN 99 is unused and has no IP interface; untagged frames that reach `R1 G0/0` hit the physical interface, which has no IP, so they are dropped/not routed. |
| Why is there no IP address on `G0/0`, but the subinterfaces are up/up even though they have no `no shutdown`? | Subinterfaces are logical interfaces on the physical `G0/0`; their state follows the physical interface. Once `G0/0` is `no shutdown`, each correctly configured subinterface comes up. The `no shutdown` command only belongs on the physical interface in our file. |
| What routes does R1 have and why no OSPF/RIP/static routes? | Four directly connected `C` routes, one per `/24` subnet attached to a subinterface. With a single router and all four subnets directly connected, there is nothing to advertise or learn; connected routes are automatic. |
| How does R1 know where `192.168.40.0/24` is? | From subinterface `G0/0.40`, which has IP `192.168.40.1/24` and is up/up. That creates the connected route `192.168.40.0/24` via `G0/0.40`; no dynamic routing protocol is needed. |
| Walk me through a packet from Admin to Patient. | Off-subnet destination → PC sends to gateway `.10.1`; SW2 tags VLAN 10; SW1 forwards tag 10 to R1; `G0/0.10` receives it; `ACL_VLAN10_IN` permits it; router looks up `192.168.40.0/24` and forwards out `G0/0.40` tagged VLAN 40; SW1 → SW3 Fa0/24 → access port untagged to Patient PC. The reply follows the reverse path with Patient's ACL permitting the return. See Section 9.1. |
| How does a frame physically get from R1 to SW3-ACCESS? | It travels down the same router link `R1 G0/0` → `SW1 G0/1`, through `SW1`, out `SW1 Fa0/24` (100 Mbps trunk carrying VLANs 30, 40, 99) to `SW3 G0/1`, then out the VLAN 40 access port to the PC. |
| Why is `SW1 Fa0/24` 100 Mbps, and does that break routing? | The 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`), used for R1 and SW2, so the third trunk uses `Fa0/24` at 100 Mbps. It still trunks 802.1Q; routing works, with lower bandwidth for Lab/Patient traffic, which is fine for this lab. |
| If Reception cannot reach Laboratory, why do you also need a rule on Laboratory's ACL? | ACLs are stateless. The rule on `G0/0.20` stops Reception-initiated traffic to Lab; the rule on `G0/0.30` independently stops Lab-initiated traffic to Reception. Blocking in both directions enforces the policy regardless of who starts the flow. |
| If an allowed ping works from A to B, why could it fail from B to A? | The return packet from B is evaluated against B's inbound ACL. If B's ACL does not permit traffic back to A's subnet, the echo reply is dropped. Every allowed pair needs permits in both source ACLs. |
| Where do ACLs run in your routing path? | Inbound on each subinterface, before routing. The packet arrives tagged, is mapped to the subinterface, is checked against that ACL, and only permitted packets are routed out the destination subinterface. |
| Why are there DHCP and gateway-ICMP permits in the ACLs? | The inbound ACL on a subinterface sees DHCP requests from the VLAN and pings addressed to the router's own gateway IP. Those narrow permits keep DHCP and own-gateway pings (T08) working without opening broader traffic. |
| Why can every PC ping its own gateway even though ACLs are applied? | Each ACL has a rule permitting ICMP from its subnet to its gateway IP (`permit icmp <subnet> host <gateway>`); the router-generated echo reply is not filtered by the inbound ACL. |
| Why does a ping to another department's gateway fail for some departments? | That is ACL policy, not a broken gateway. For example, Reception → `192.168.30.1` is denied by `ACL_VLAN20_IN` because Reception-to-Laboratory traffic is blocked. T08 only tests each PC's own gateway. |
| What happens if a subinterface goes down? | Its connected route disappears. PCs in that VLAN lose their gateway and inter-VLAN routing for that subnet stops, while the other up/up subinterfaces keep their routes. `show ip interface brief` and `show ip route connected` reveal the missing subinterface/route. |
| What is a limitation of Router-on-a-Stick? | A single physical router link carries all inter-VLAN traffic in and out, so it is a bandwidth bottleneck and single point of failure; there is no redundancy. For eight PCs in Packet Tracer, it is more than sufficient. |
| Does same-VLAN traffic pass through your router or ACLs? | No. `Lab-PC1` to `Lab-PC2` is switched by `SW3-ACCESS` inside VLAN 30 and never reaches `R1`. That is why intra-VLAN pings pass for all departments, including Reception ↔ Laboratory within the same VLAN. |
| Did you configure DHCP and ACLs too? | The router file is one shared script, so I applied and verified the interface/routing sections. The DHCP pools, excluded addresses, ACL rules, and counter evidence are Abdallah's (M4) part; I confirm the correct ACL is attached inbound on each subinterface and that routing/gateway tests work with those ACLs in place. |
| What did you actually verify so far? | Both offline audit and live Packet Tracer T05 verification: `R1-HOSPITAL` is configured and saved in `Hospital-Network-VLAN.pkt`; `show ip interface brief` confirms `G0/0` up/up (unassigned) and `.10`–`.40` up/up with the four `.1` gateways; `show ip route connected` confirms all four `/24` connected routes; `show running-config` confirms `dot1Q` encapsulation and inbound ACL attachments; and `SW1-CORE` `show interfaces trunk` confirms `Gig0/1` is trunking VLANs `10,20,30,40,99` with native `99`. All T05 screenshots are committed in `screenshots/routing/`. T08/T09 PC pings follow once M4/M5 enable DHCP on the PCs. |
| If a PC can't ping its gateway, how do you troubleshoot? | Bottom-up: check `G0/0` is up/up and L1 cabling; check the subinterface is up/up with the right encap/IP; check the switch trunks carry the VLAN; check the PC's `ipconfig` has a lease and correct gateway; check the ACL gateway permit; retry once for ARP. |
| How would you add a fifth department later? | Add a new VLAN and subnet on the switches/trunk, create a new subinterface with a matching `encapsulation dot1Q` and gateway IP, add a DHCP pool/default-router and ACL rules, update the trunk allowed lists, then update tests and docs together. |

### 11.4 Numbers to remember

| Fact | Value |
| --- | --- |
| Department VLANs / subnets | 4: VLAN 10, 20, 30, 40; `192.168.10.0/24`, `.20.0/24`, `.30.0/24`, `.40.0/24` |
| Router | `R1-HOSPITAL`, Cisco 2911; uses only `G0/0` |
| Router physical link | `R1 G0/0` ↔ `SW1-CORE G0/1`, Copper Straight-Through, 802.1Q trunk |
| Subinterfaces | `G0/0.10`, `G0/0.20`, `G0/0.30`, `G0/0.40` |
| Gateways | `192.168.10.1`, `192.168.20.1`, `192.168.30.1`, `192.168.40.1` |
| Mask | `255.255.255.0` (`/24`) |
| Router trunk allowed VLANs / native | `10,20,30,40,99` / `99` |
| SW2 uplink | `SW1 G0/2` ↔ `SW2 G0/1`, allowed `10,20,99`, native `99` |
| SW3 uplink | `SW1 Fa0/24` ↔ `SW3 G0/1`, allowed `30,40,99`, native `99`, 100 Mbps |
| DHCP range | `.10`–`.254`; `.1`–`.9` excluded (`.1` gateway) |
| Expected first leases | `.10` and `.11` per subnet (actual order may vary) |
| PCs | 8 total, 2 per department |

### 11.5 Self-test: can you explain it without notes?

Try these five tasks on paper; if you can do all five, you are ready for the discussion:

1. Draw the topology in one minute: R1, SW1, SW2, SW3, the three trunk links with VLAN lists, and the eight PCs.
2. Write the `R1` interface block from memory: `G0/0` plus four subinterfaces with `encapsulation dot1Q`, IP/mask, and ACL.
3. State what `show ip interface brief` should show for `G0/0`, `G0/0.10`–`.40`, and `G0/1`/`G0/2`.
4. Trace `Admin-PC1` → `Patient-PC1` hop by hop, naming where the VLAN tag is added, where it is removed, where the ACL is checked, and where the packet is routed.
5. Explain why Reception → Laboratory fails, which ACL and subinterface drop it, and why the reverse direction needs its own rule.

## 12. M3 checklist — honest status

### Offline preparation (complete)

- [x] Read the M3 role, deliverables, and handoff conditions in `docs/01-project-plan.md`, `docs/05-team-tasks.md`, and `docs/02-network-design.md`.
- [x] Cross-checked `configs/R1-HOSPITAL.cfg` interfaces and subinterfaces against the design.
- [x] Cross-checked router subnets and gateways against the DHCP pools and default routers.
- [x] Confirmed `SW1-CORE.cfg` `G0/1` trunk settings match the design (trunk, native 99, allowed `10,20,30,40,99`).
- [x] Ran the static text audit; all checks passed offline (no Packet Tracer claim).
- [x] Created this study and execution workbook.

### Packet Tracer work — Routing Gate (T05 complete, commit `02ca20a`)

- [x] Pull latest `main` with M1's `.pkt` and M2's merged Layer 2 gate (`0fedf71`).
- [x] Confirm Layer 2 gate on `SW1-CORE`: `G0/1`, `G0/2`, `Fa0/24` configured as designed.
- [x] Apply `configs/R1-HOSPITAL.cfg` on `R1-HOSPITAL` in `packet-tracer/Hospital-Network-VLAN.pkt` and save with `write memory`.
- [x] `show ip interface brief` on `R1`: `G0/0` up/up with no IP; `G0/0.10`–`G0/0.40` up/up with the four gateway IPs; `G0/1`/`G0/2` admin down.
- [x] Save `screenshots/routing/r1-show-ip-int-brief.png`.
- [x] `show ip route connected` on `R1`: four `C` `/24` routes on the matching subinterfaces.
- [x] Save `screenshots/routing/r1-show-ip-route-connected.png`.
- [x] `show running-config` on `R1`: verify `G0/0` and all subinterface stanzas; save `screenshots/routing/r1-show-running-g0-0.png`.
- [x] `show interfaces trunk` on `SW1`: `G0/1` now trunking, native 99, allowed `10,20,30,40,99`; updated `screenshots/switches/sw1-show-interfaces-trunk.png`.

### Post-DHCP verification (pending M4/M5)

- [ ] After DHCP works: T08 own-gateway pings pass for all eight PCs; save evidence in `screenshots/testing/`.
- [ ] After DHCP works: T09 authorized inter-VLAN pings pass 10/10 in both directions; save evidence in `screenshots/testing/` and report actual results to M5 for the official test record.
- [ ] Send the final routing handoff update with T08/T09 screenshot paths to Abdallah (M4) and Mohamed (M5).

> This checklist is for M3's own tracking. The repository-level completion checklist in `README.md` and the Gate checklists in `docs/03-implementation-guide.md` stay unchecked until the final `.pkt` and real evidence exist.

## 13. References

| Document | What to use it for |
| --- | --- |
| [`02-network-design.md`](02-network-design.md) | Single source of truth: topology, IP plan, Router-on-a-Stick table (Section 8), ACL policy, traffic flows |
| [`../configs/R1-HOSPITAL.cfg`](../configs/R1-HOSPITAL.cfg) | Complete router configuration: M3 interface block plus M4 DHCP/ACL sections |
| [`../configs/SW1-CORE.cfg`](../configs/SW1-CORE.cfg) | Router-facing trunk and other SW1 trunks |
| [`../configs/README.md`](../configs/README.md) | Paste procedure, apply order, quick verification commands, credentials |
| [`03-implementation-guide.md`](03-implementation-guide.md) | Step-by-step build, Checkpoint 2 router expectations, troubleshooting, integration gates |
| [`04-test-plan.md`](04-test-plan.md) | T05, T08, T09, T10/T11, T13 definitions, naming conventions, results matrix |
| [`05-team-tasks.md`](05-team-tasks.md) | M3 tasks, handoff acceptance conditions, Git workflow |
| [`06-report-template.md`](06-report-template.md) | Where to write the routing section and insert routing figures in the final report |
| [`07-presentation-outline.md`](07-presentation-outline.md) | Slide 6, demo step 3, and general Q&A |
| [`../screenshots/README.md`](../screenshots/README.md) | Screenshot folder layout, naming, evidence index |
| [`../tests/test-results-template.md`](../tests/test-results-template.md) | Official test record where M5 records actual outcomes |
