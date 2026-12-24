# Final Network Design

This document is the single source of truth for the hospital network topology, VLANs, addressing, ports, routing, DHCP, and ACL policy. The configurations in [`configs/`](../configs/README.md) implement exactly this design.

## 1. Design goals

The hospital needs four departments to share physical switching infrastructure while remaining logically separated:

- **Administration (VLAN 10)** — management, billing, and hospital records.
- **Reception (VLAN 20)** — patient intake and front-desk services.
- **Laboratory (VLAN 30)** — lab systems and results processing.
- **Patient Services (VLAN 40)** — inpatient and patient-support services.

The design must:

1. Keep each department in its own VLAN and IP subnet.
2. Carry multiple VLANs over shared switch-to-switch and switch-to-router trunks.
3. Route only authorized traffic between VLANs.
4. Assign addresses automatically through DHCP.
5. Block unauthorized communication between Reception and Laboratory in both directions.
6. Remain simple enough to build, test, document, and explain as a five-member team project.

## 2. Topology

```mermaid
flowchart TB
    R1["R1-HOSPITAL<br/>Cisco 2911<br/>Router-on-a-Stick + DHCP + ACLs"]
    SW1["SW1-CORE<br/>Cisco 2960-24TT"]
    SW2["SW2-ACCESS<br/>Cisco 2960-24TT"]
    SW3["SW3-ACCESS<br/>Cisco 2960-24TT"]

    subgraph ADMIN["Administration — VLAN 10 — 192.168.10.0/24"]
        A1["Admin-PC1<br/>Fa0 → SW2 Fa0/1"]
        A2["Admin-PC2<br/>Fa0 → SW2 Fa0/2"]
    end

    subgraph RECEPTION["Reception — VLAN 20 — 192.168.20.0/24"]
        RCP1["Reception-PC1<br/>Fa0 → SW2 Fa0/3"]
        RCP2["Reception-PC2<br/>Fa0 → SW2 Fa0/4"]
    end

    subgraph LAB["Laboratory — VLAN 30 — 192.168.30.0/24"]
        L1["Lab-PC1<br/>Fa0 → SW3 Fa0/1"]
        L2["Lab-PC2<br/>Fa0 → SW3 Fa0/2"]
    end

    subgraph PATIENT["Patient Services — VLAN 40 — 192.168.40.0/24"]
        P1["Patient-PC1<br/>Fa0 → SW3 Fa0/3"]
        P2["Patient-PC2<br/>Fa0 → SW3 Fa0/4"]
    end

    R1 ---|"L1: G0/0 ↔ G0/1<br/>trunk 10,20,30,40,99"| SW1
    SW1 ---|"L2: G0/2 ↔ G0/1<br/>trunk 10,20,99"| SW2
    SW1 ---|"L3: Fa0/24 ↔ G0/1<br/>trunk 30,40,99 (100 Mbps)"| SW3
    A1 --- SW2
    A2 --- SW2
    RCP1 --- SW2
    RCP2 --- SW2
    L1 --- SW3
    L2 --- SW3
    P1 --- SW3
    P2 --- SW3
```

### Physical layout summary

```text
                              [R1-HOSPITAL]
                               Cisco 2911
                     G0/0.10  192.168.10.1/24  (VLAN 10)
                     G0/0.20  192.168.20.1/24  (VLAN 20)
                     G0/0.30  192.168.30.1/24  (VLAN 30)
                     G0/0.40  192.168.40.1/24  (VLAN 40)
                                    |
                          L1: 802.1Q trunk
                          VLANs 10,20,30,40,99
                                    |
                              G0/1 [SW1-CORE]
                     G0/2 /                      \ Fa0/24
         L2: trunk 10,20,99 /                      \ L3: trunk 30,40,99 (100 Mbps)
                         /                          \
              G0/1 [SW2-ACCESS]              G0/1 [SW3-ACCESS]
          Fa0/1-2        Fa0/3-4          Fa0/1-2        Fa0/3-4
          VLAN 10        VLAN 20          VLAN 30        VLAN 40
       Admin-PC1/2  Reception-PC1/2     Lab-PC1/2   Patient-PC1/2
```

`SW1-CORE` has no directly attached PCs. All department PCs connect to the two access switches. The style is a small star-based core/access design with a single router-on-a-stick for Layer 3.

## 3. Design decisions

| Decision | Rationale |
| --- | --- |
| One VLAN and `/24` subnet per department | Gives each department a separate broadcast domain and a simple, consistent addressing plan. |
| Core/access switch design | `SW1-CORE` centralizes trunks; `SW2-ACCESS` and `SW3-ACCESS` group two departments each. Port assignments are easy to explain and test. |
| Third core trunk on FastEthernet | The Cisco 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`). They connect to `R1` (`G0/1`) and `SW2` (`G0/2`), so the trunk to `SW3` uses `Fa0/24`. FastEthernet supports 802.1Q trunking at 100 Mbps, which is sufficient for this eight-PC lab. |
| Router-on-a-Stick | Uses one physical router interface (`G0/0`) with four 802.1Q subinterfaces, matching the VLAN/trunking concepts from Lab 09. |
| No VTP | VLANs are created manually on all switches. This avoids VTP domain/revision issues and keeps the configuration deterministic. |
| Native VLAN 99 on all trunks | All untagged trunk traffic belongs to an unused VLAN with no IP addresses. The router's physical `G0/0` has no IP address, so untagged frames are not routed. |
| Explicit trunk allowed VLAN lists | Each trunk carries only the VLANs it needs. `SW2` uplink carries `10,20,99`; `SW3` uplink carries `30,40,99`; the router trunk carries all four departments plus `99`. |
| Unused ports in VLAN 999, shut down | Separates unused access ports from user VLANs and reduces accidental connections. |
| DHCP on `R1` | One central DHCP service for all four subnets; routers are the natural default gateway and DHCP server in this small design. |
| Addresses `.1`–`.9` excluded per subnet | `.1` is the gateway; `.2`–`.9` are reserved for future static devices such as printers or a server. |
| Extended named ACLs inbound on router subinterfaces | Filters traffic as soon as it enters the router from the source VLAN. One ACL per source department keeps the policy readable and gives per-source counters with `show access-lists`. |
| Administration allowed to all; Reception ↔ Laboratory blocked | Supports normal coordination through Administration and Patient Services while isolating the two departments that do not need direct access to each other. |

## 4. Device inventory

| Device | Model | Role | Interfaces used |
| --- | --- | --- | --- |
| `R1-HOSPITAL` | Cisco 2911 | Router-on-a-Stick, DHCP server, ACL enforcement | `G0/0` physical, `G0/0.10`, `G0/0.20`, `G0/0.30`, `G0/0.40` |
| `SW1-CORE` | Cisco 2960-24TT | Core switch with three trunks | `G0/1`, `G0/2`, `Fa0/24` |
| `SW2-ACCESS` | Cisco 2960-24TT | Access switch for Administration and Reception | `G0/1`, `Fa0/1`–`Fa0/4` |
| `SW3-ACCESS` | Cisco 2960-24TT | Access switch for Laboratory and Patient Services | `G0/1`, `Fa0/1`–`Fa0/4` |
| `Admin-PC1`, `Admin-PC2` | PC-PT | Administration clients | `Fa0` each |
| `Reception-PC1`, `Reception-PC2` | PC-PT | Reception clients | `Fa0` each |
| `Lab-PC1`, `Lab-PC2` | PC-PT | Laboratory clients | `Fa0` each |
| `Patient-PC1`, `Patient-PC2` | PC-PT | Patient Services clients | `Fa0` each |

No optional server is included in the baseline. Adding one later is a design change and requires updating addressing, ACLs, tests, and documentation together.

## 5. VLAN plan

| VLAN ID | VLAN name | Department / use | Subnet | Subnet mask | Default gateway | DHCP pool |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | `ADMINISTRATION` | Administration | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | `ADMIN_POOL` |
| 20 | `RECEPTION` | Reception | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | `RECEPTION_POOL` |
| 30 | `LABORATORY` | Laboratory | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | `LAB_POOL` |
| 40 | `PATIENT_SERVICES` | Patient Services | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | `PATIENT_POOL` |
| 99 | `NATIVE_UNUSED` | Trunk native VLAN only | None | — | None | None |
| 999 | `BLACKHOLE` | Unused access ports | None | — | None | None |

All six VLANs are created on every switch. Only VLANs `10`, `20`, `30`, and `40` carry user traffic. VLAN `99` carries no user traffic and has no Layer 3 interface. VLAN `999` is used only on unused access ports and is never allowed on a trunk.

## 6. IP addressing and DHCP plan

| Department | Network address | Usable host range | Gateway | Excluded from DHCP | DHCP pool range | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| Administration | 192.168.10.0 | 192.168.10.1 – 192.168.10.254 | 192.168.10.1 | 192.168.10.1 – 192.168.10.9 | 192.168.10.10 – 192.168.10.254 | 192.168.10.255 |
| Reception | 192.168.20.0 | 192.168.20.1 – 192.168.20.254 | 192.168.20.1 | 192.168.20.1 – 192.168.20.9 | 192.168.20.10 – 192.168.20.254 | 192.168.20.255 |
| Laboratory | 192.168.30.0 | 192.168.30.1 – 192.168.30.254 | 192.168.30.1 | 192.168.30.1 – 192.168.30.9 | 192.168.30.10 – 192.168.30.254 | 192.168.30.255 |
| Patient Services | 192.168.40.0 | 192.168.40.1 – 192.168.40.254 | 192.168.40.1 | 192.168.40.1 – 192.168.40.9 | 192.168.40.10 – 192.168.40.254 | 192.168.40.255 |

- Lease duration: **7 days** for all pools.
- DNS server: none configured, because the baseline topology has no DNS server.
- The router is the DHCP server for all four VLANs; no `ip helper-address` is needed because each pool is bound to the router's own subinterface subnet.
- **Expected first leases:** `.10` and `.11` in each subnet. Because DHCP allocation order can vary with timing and renewals, a PC may receive `.10` or `.11` regardless of whether it is PC1 or PC2. Test results should record the actual addresses shown by `ipconfig`.

## 7. Link and port plan

### 7.1 Physical links

| Link | Device A | Port A | Device B | Port B | Cable type | Link mode |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | `R1-HOSPITAL` | `G0/0` | `SW1-CORE` | `G0/1` | Copper Straight-Through | 802.1Q trunk (router subinterfaces) |
| L2 | `SW1-CORE` | `G0/2` | `SW2-ACCESS` | `G0/1` | Copper Cross-Over | 802.1Q trunk |
| L3 | `SW1-CORE` | `Fa0/24` | `SW3-ACCESS` | `G0/1` | Copper Cross-Over | 802.1Q trunk (100 Mbps) |
| L4 | `SW2-ACCESS` | `Fa0/1` | `Admin-PC1` | `Fa0` | Copper Straight-Through | Access VLAN 10 |
| L5 | `SW2-ACCESS` | `Fa0/2` | `Admin-PC2` | `Fa0` | Copper Straight-Through | Access VLAN 10 |
| L6 | `SW2-ACCESS` | `Fa0/3` | `Reception-PC1` | `Fa0` | Copper Straight-Through | Access VLAN 20 |
| L7 | `SW2-ACCESS` | `Fa0/4` | `Reception-PC2` | `Fa0` | Copper Straight-Through | Access VLAN 20 |
| L8 | `SW3-ACCESS` | `Fa0/1` | `Lab-PC1` | `Fa0` | Copper Straight-Through | Access VLAN 30 |
| L9 | `SW3-ACCESS` | `Fa0/2` | `Lab-PC2` | `Fa0` | Copper Straight-Through | Access VLAN 30 |
| L10 | `SW3-ACCESS` | `Fa0/3` | `Patient-PC1` | `Fa0` | Copper Straight-Through | Access VLAN 40 |
| L11 | `SW3-ACCESS` | `Fa0/4` | `Patient-PC2` | `Fa0` | Copper Straight-Through | Access VLAN 40 |

### 7.2 Trunk plan

| Trunk link | Switch side | Switchport mode | Native VLAN | Allowed VLANs | Active department VLANs |
| --- | --- | --- | --- | --- | --- |
| `R1 G0/0` ↔ `SW1 G0/1` | `SW1 G0/1` | Trunk | 99 | `10,20,30,40,99` | 10, 20, 30, 40 |
| `SW1 G0/2` ↔ `SW2 G0/1` | Both | Trunk | 99 | `10,20,99` | 10, 20 |
| `SW1 Fa0/24` ↔ `SW3 G0/1` | Both | Trunk | 99 | `30,40,99` | 30, 40 |

The `SW1 Fa0/24` ↔ `SW3 G0/1` trunk negotiates at 100 Mbps. This is intentional: the 2960-24TT has only `G0/1` and `G0/2`, which are used for `R1` and `SW2`.

On `R1`, there is no native-VLAN subinterface. 802.1Q tags from VLANs `10`, `20`, `30`, and `40` are handled by the matching subinterfaces. Any untagged frame reaches the physical `G0/0`, which has no IP address and is not routed.

### 7.3 Switch port assignment table

#### `SW1-CORE`

| Port(s) | Mode | VLAN / allowed VLANs | Connected device | Notes |
| --- | --- | --- | --- | --- |
| `G0/1` | Trunk | Allowed `10,20,30,40,99`; native `99` | `R1-HOSPITAL G0/0` | Router-on-a-Stick trunk |
| `G0/2` | Trunk | Allowed `10,20,99`; native `99` | `SW2-ACCESS G0/1` | Carries Administration and Reception |
| `Fa0/24` | Trunk | Allowed `30,40,99`; native `99` | `SW3-ACCESS G0/1` | Carries Laboratory and Patient Services at 100 Mbps |
| `Fa0/1`–`Fa0/23` | Access | VLAN `999` | None | Unused; administratively down |

`SW1-CORE` has no `G0/3` or `G0/4`: the Cisco 2960-24TT provides only `G0/1` and `G0/2`. Both Gigabit ports are trunks, so the third trunk uses `Fa0/24`.

#### `SW2-ACCESS`

| Port(s) | Mode | VLAN / allowed VLANs | Connected device | Notes |
| --- | --- | --- | --- | --- |
| `Fa0/1` | Access | VLAN 10 | `Admin-PC1` | Administration |
| `Fa0/2` | Access | VLAN 10 | `Admin-PC2` | Administration |
| `Fa0/3` | Access | VLAN 20 | `Reception-PC1` | Reception |
| `Fa0/4` | Access | VLAN 20 | `Reception-PC2` | Reception |
| `Fa0/5`–`Fa0/24` | Access | VLAN `999` | None | Unused; administratively down |
| `G0/1` | Trunk | Allowed `10,20,99`; native `99` | `SW1-CORE G0/2` | Uplink |
| `G0/2` | Access | VLAN `999` | None | Unused; administratively down |

#### `SW3-ACCESS`

| Port(s) | Mode | VLAN / allowed VLANs | Connected device | Notes |
| --- | --- | --- | --- | --- |
| `Fa0/1` | Access | VLAN 30 | `Lab-PC1` | Laboratory |
| `Fa0/2` | Access | VLAN 30 | `Lab-PC2` | Laboratory |
| `Fa0/3` | Access | VLAN 40 | `Patient-PC1` | Patient Services |
| `Fa0/4` | Access | VLAN 40 | `Patient-PC2` | Patient Services |
| `Fa0/5`–`Fa0/24` | Access | VLAN `999` | None | Unused; administratively down |
| `G0/1` | Trunk | Allowed `30,40,99`; native `99` | `SW1-CORE Fa0/24` | Uplink at 100 Mbps |
| `G0/2` | Access | VLAN `999` | None | Unused; administratively down |

## 8. Router-on-a-Stick plan

| Interface | Type | Encapsulation | IP address | Mask | ACL applied inbound |
| --- | --- | --- | --- | --- | --- |
| `G0/0` | Physical | None (802.1Q trunk toward `SW1 G0/1`) | None | — | — |
| `G0/0.10` | Subinterface | `encapsulation dot1Q 10` | 192.168.10.1 | 255.255.255.0 | `ACL_VLAN10_IN` |
| `G0/0.20` | Subinterface | `encapsulation dot1Q 20` | 192.168.20.1 | 255.255.255.0 | `ACL_VLAN20_IN` |
| `G0/0.30` | Subinterface | `encapsulation dot1Q 30` | 192.168.30.1 | 255.255.255.0 | `ACL_VLAN30_IN` |
| `G0/0.40` | Subinterface | `encapsulation dot1Q 40` | 192.168.40.1 | 255.255.255.0 | `ACL_VLAN40_IN` |

`G0/0` is enabled with `no shutdown` and has **no IP address**. Each subinterface inherits the physical interface's operational state. The VLAN ID in `encapsulation dot1Q <id>` must match the VLAN ID on the switch side.

## 9. ACL policy and rules

### 9.1 Policy matrix

| Source VLAN | Administration (10) | Reception (20) | Laboratory (30) | Patient Services (40) | Other destinations |
| --- | --- | --- | --- | --- | --- |
| Administration (10) | Same VLAN | Permit | Permit | Permit | Denied |
| Reception (20) | Permit | Same VLAN | **Deny** | Permit | Denied |
| Laboratory (30) | Permit | **Deny** | Same VLAN | Permit | Denied |
| Patient Services (40) | Permit | Permit | Permit | Same VLAN | Denied |

- "Same VLAN" traffic stays on the switches and never traverses the router, so these ACLs do not affect it.
- "Other destinations" includes any future VLANs or external networks not explicitly permitted. The explicit `deny ip any any` at the end of each restricted ACL provides visible drop counters for these packets.
- Allowed traffic is permitted in both directions: each department's ACL permits its allowed destination subnets, and the destination department's ACL permits the return traffic. There is no stateful firewall inspection in this design.

### 9.2 Where ACLs are applied

Each ACL is a named extended ACL applied **inbound** on the router subinterface for its source VLAN:

| ACL | Applied on | Filters traffic entering from |
| --- | --- | --- |
| `ACL_VLAN10_IN` | `G0/0.10` inbound | Administration PCs |
| `ACL_VLAN20_IN` | `G0/0.20` inbound | Reception PCs |
| `ACL_VLAN30_IN` | `G0/0.30` inbound | Laboratory PCs |
| `ACL_VLAN40_IN` | `G0/0.40` inbound | Patient Services PCs |

Inbound placement means unauthorized traffic is dropped as soon as it reaches the router from the source VLAN, before it can be routed to the destination VLAN.

### 9.3 Rule details

#### `ACL_VLAN10_IN` — Administration

```text
permit udp any host 255.255.255.255 eq 67
permit udp any 192.168.10.0 0.0.0.255 eq 67
permit ip 192.168.10.0 0.0.0.255 any
```

- The first two rules allow local DHCP requests to reach the router's DHCP server.
- The third rule permits Administration traffic to any destination, including all other hospital subnets.
- No explicit deny is required; all IP traffic from the Administration subnet is permitted, and non-matching traffic hits the implicit deny.

#### `ACL_VLAN20_IN` — Reception

```text
permit udp any host 255.255.255.255 eq 67
permit udp any 192.168.20.0 0.0.0.255 eq 67
permit icmp 192.168.20.0 0.0.0.255 host 192.168.20.1
permit ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
deny   ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255
deny   ip any any
```

- DHCP requests and pings to the Reception default gateway (`.20.1`) are allowed.
- Reception can reach Administration (`10.0/24`) and Patient Services (`40.0/24`).
- Traffic from Reception to Laboratory (`30.0/24`) is explicitly denied and counted.
- All other IP traffic is denied.

#### `ACL_VLAN30_IN` — Laboratory

```text
permit udp any host 255.255.255.255 eq 67
permit udp any 192.168.30.0 0.0.0.255 eq 67
permit icmp 192.168.30.0 0.0.0.255 host 192.168.30.1
permit ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
deny   ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
permit ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255
deny   ip any any
```

- DHCP requests and pings to the Laboratory default gateway (`.30.1`) are allowed.
- Laboratory can reach Administration (`10.0/24`) and Patient Services (`40.0/24`).
- Traffic from Laboratory to Reception (`20.0/24`) is explicitly denied and counted.
- All other IP traffic is denied.

#### `ACL_VLAN40_IN` — Patient Services

```text
permit udp any host 255.255.255.255 eq 67
permit udp any 192.168.40.0 0.0.0.255 eq 67
permit icmp 192.168.40.0 0.0.0.255 host 192.168.40.1
permit ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
permit ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
permit ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
deny   ip any any
```

- DHCP requests and pings to the Patient Services default gateway (`.40.1`) are allowed.
- Patient Services can reach Administration, Reception, and Laboratory.
- All other IP traffic is denied.

### 9.4 Why DHCP and gateway rules are inside the ACLs

Because each ACL is applied inbound on the subinterface where the PCs' traffic arrives, it also sees DHCP broadcasts and packets addressed to the router's own gateway IP. Without the DHCP permits, a PC might fail to obtain a lease; without the gateway ICMP permit, `ping <default-gateway>` tests would fail even though the gateway is up. The DHCP rules are deliberately limited to:

1. Broadcast DHCP requests to `255.255.255.255`, and
2. DHCP requests addressed inside the PC's **own** subnet.

This supports DHCP without creating an open UDP/67 path to Laboratory or other VLANs.

## 10. Traffic flow walkthroughs

### 10.1 Allowed flow: `Admin-PC1` → `Reception-PC1`

1. `Admin-PC1` (192.168.10.x) sends an ICMP echo request to its default gateway because Reception is on another subnet.
2. `SW2-ACCESS` switches the frame from `Fa0/1` in VLAN 10 toward its trunk port `G0/1`.
3. The frame travels, tagged with VLAN 10, from `SW2 G0/1` → `SW1 G0/2` → `SW1 G0/1` → `R1 G0/0`.
4. `R1` delivers the frame to subinterface `G0/0.10`. `ACL_VLAN10_IN` permits the traffic because the source is Administration.
5. The router looks up 192.168.20.x and forwards the packet out `G0/0.20`, tagging it with VLAN 20.
6. The frame returns through `SW1` to `SW2`, is switched out `Fa0/3` (VLAN 20), and reaches `Reception-PC1`.
7. The echo reply from Reception to Administration enters `R1 G0/0.20`, where `ACL_VLAN20_IN` permits it because Administration is an allowed destination. It is routed back out `G0/0.10` to `Admin-PC1`.

### 10.2 Blocked flow: `Reception-PC1` → `Lab-PC1`

1. `Reception-PC1` sends an ICMP echo request to 192.168.30.x via its default gateway.
2. The frame reaches `R1 G0/0.20` (VLAN 20).
3. `ACL_VLAN20_IN` checks the packet against the rule `deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255` and drops it.
4. No packet is routed to VLAN 30, so `Lab-PC1` never receives the request and the ping fails.
5. `show access-lists ACL_VLAN20_IN` should show an increasing match count on the deny line after the test.

The reverse direction is blocked independently by `ACL_VLAN30_IN` on `R1 G0/0.30`.

### 10.3 Same-VLAN flow: `Lab-PC1` → `Lab-PC2`

1. `Lab-PC1` and `Lab-PC2` are both access ports in VLAN 30 on `SW3-ACCESS`.
2. `SW3` switches the frame directly between `Fa0/1` and `Fa0/2`.
3. The traffic never reaches `R1`, so router ACLs do not apply. ARP resolution and pings succeed as long as both PCs are in 192.168.30.0/24.

### 10.4 DHCP flow: `Patient-PC1` obtains a lease

1. `Patient-PC1` broadcasts a DHCP Discover from `0.0.0.0` to `255.255.255.255` on VLAN 40.
2. The broadcast is switched through `SW3` → `SW1` → `R1 G0/0`, arriving on subinterface `G0/0.40`.
3. The DHCP permit rule in `ACL_VLAN40_IN` allows the request to reach the router's DHCP server.
4. `R1` selects the `PATIENT_POOL` bound to 192.168.40.0/24 and offers an address from `.10`–`.254` (with `.1`–`.9` excluded).
5. The PC requests the offered address, receives the mask `255.255.255.0` and default router `192.168.40.1`, and the binding appears in `show ip dhcp binding`.

## 11. Assumptions, limitations, and out of scope

- The topology is a **single-site IPv4 lab simulation**; no IPv6, WAN/Internet edge, NAT, wireless LAN, or remote-access VPN is included.
- `R1` and the single core switch are single points of failure. Redundancy (HSRP/VRRP, EtherChannel, dual routers, dual core switches) is outside the scope of this introductory project.
- The `SW1-CORE ↔ SW3-ACCESS` trunk runs on `SW1 Fa0/24` at 100 Mbps because the 2960-24TT has only two Gigabit ports. This is adequate for the lab but would limit Laboratory and Patient Services traffic in a larger network.
- No DNS server, email server, or shared application server is present. The PCs only need IP, mask, and gateway for the required tests.
- The ACLs are stateless extended ACLs, not a stateful firewall. Allowed pairs are therefore permitted symmetrically in both source ACLs.
- SSH, port security, DHCP snooping, and BPDU Guard are optional hardening extensions and are not part of the baseline configuration.
- All credentials in this repository are lab-only values.
- The test results and completion checklist must be verified in Packet Tracer; documentation alone does not count as proof.

## 12. Change control

The design table, configurations, port map, and tests must stay in sync. If the team changes a VLAN ID, subnet, port, ACL rule, or device name:

1. Raise it with Yahia Hany (M1) before editing anything.
2. Update this document, the affected `.cfg` files, README tables, and test plan in the same commit or pull request.
3. Re-run the affected tests and attach fresh evidence.
4. Never change only the `.pkt` file without updating the repository documentation and configurations.
