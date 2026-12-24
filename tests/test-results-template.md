# Test Results Record

Copy this template's tables into the final report after running the tests, or fill it in directly and commit it. Do not mark a test PASS without evidence.

## Test session information

| Field | Value |
| --- | --- |
| Team / course / section | |
| Test date | |
| Packet Tracer version | |
| `.pkt` file tested | `packet-tracer/Hospital-Network-VLAN.pkt` |
| Git commit / branch tested | |
| Testers | |
| Overall result | ☐ PASS ☐ FAIL — notes: |

## 1. End-device addressing record

Read each PC's settings from **Desktop → IP Configuration** or `ipconfig`. Each PC's subnet and gateway must match its department. Addresses ending in `.10`/`.11` are typical, but record what was actually assigned.

| PC | Department / VLAN | Expected subnet | Actual IP address | Subnet mask | Default gateway | DHCP lease OK? | Evidence file |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `Admin-PC1` | Administration / 10 | 192.168.10.0/24 | | 255.255.255.0 | 192.168.10.1 | ☐ Yes ☐ No | |
| `Admin-PC2` | Administration / 10 | 192.168.10.0/24 | | 255.255.255.0 | 192.168.10.1 | ☐ Yes ☐ No | |
| `Reception-PC1` | Reception / 20 | 192.168.20.0/24 | | 255.255.255.0 | 192.168.20.1 | ☐ Yes ☐ No | |
| `Reception-PC2` | Reception / 20 | 192.168.20.0/24 | | 255.255.255.0 | 192.168.20.1 | ☐ Yes ☐ No | |
| `Lab-PC1` | Laboratory / 30 | 192.168.30.0/24 | | 255.255.255.0 | 192.168.30.1 | ☐ Yes ☐ No | |
| `Lab-PC2` | Laboratory / 30 | 192.168.30.0/24 | | 255.255.255.0 | 192.168.30.1 | ☐ Yes ☐ No | |
| `Patient-PC1` | Patient Services / 40 | 192.168.40.0/24 | | 255.255.255.0 | 192.168.40.1 | ☐ Yes ☐ No | |
| `Patient-PC2` | Patient Services / 40 | 192.168.40.0/24 | | 255.255.255.0 | 192.168.40.1 | ☐ Yes ☐ No | |

## 2. Baseline verification checks (T01–T06)

| ID | Check | Device(s) | Expected | Actual / notes | Result | Evidence file |
| --- | --- | --- | --- | --- | --- | --- |
| T01 | Topology and inventory | All | 12 devices, 11 correct links | | ☐ PASS ☐ FAIL | |
| T02 | VLANs and access ports | SW1, SW2, SW3 | 6 VLANs per switch, PC ports in VLAN 10/20/30/40 | | ☐ PASS ☐ FAIL | |
| T03 | Trunk configuration | SW1, SW2, SW3 | 5 trunk endpoints, native VLAN 99, allowed lists per design | | ☐ PASS ☐ FAIL | |
| T04 | Unused ports | SW1, SW2, SW3 | Shutdown, access VLAN 999 | | ☐ PASS ☐ FAIL | |
| T05 | Router subinterfaces/routes | R1 | 4 subinterfaces up/up, 4 connected routes, ACLs applied inbound | | ☐ PASS ☐ FAIL | |
| T06 | DHCP | R1 + all PCs | 4 pools, 8 correct leases, none in `.1`–`.9` | | ☐ PASS ☐ FAIL | |

### T03 trunk detail

| Switch | Port | Status seen | Native VLAN seen | Allowed VLANs seen | Result |
| --- | --- | --- | --- | --- | --- |
| `SW1-CORE` | `G0/1` | | | | ☐ PASS ☐ FAIL |
| `SW1-CORE` | `G0/2` | | | | ☐ PASS ☐ FAIL |
| `SW1-CORE` | `Fa0/24` | | | | ☐ PASS ☐ FAIL |
| `SW2-ACCESS` | `G0/1` | | | | ☐ PASS ☐ FAIL |
| `SW3-ACCESS` | `G0/1` | | | | ☐ PASS ☐ FAIL |

## 3. T07 — Intra-VLAN pings

| ID | Source | Destination | Expected | Actual result / message | Result | Evidence file | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T07a | `Admin-PC1` | `Admin-PC2` | Success | | ☐ PASS ☐ FAIL | | |
| T07b | `Reception-PC1` | `Reception-PC2` | Success | | ☐ PASS ☐ FAIL | | |
| T07c | `Lab-PC1` | `Lab-PC2` | Success | | ☐ PASS ☐ FAIL | | |
| T07d | `Patient-PC1` | `Patient-PC2` | Success | | ☐ PASS ☐ FAIL | | |

## 4. T08 — Default gateway pings

Record one result for each PC in the department, or list separate PC1/PC2 results in the notes.

| ID | Source PC(s) | Destination | Expected | Actual result / message | Result | Evidence file | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T08a | `Admin-PC1`, `Admin-PC2` | 192.168.10.1 | Success | | ☐ PASS ☐ FAIL | | |
| T08b | `Reception-PC1`, `Reception-PC2` | 192.168.20.1 | Success | | ☐ PASS ☐ FAIL | | |
| T08c | `Lab-PC1`, `Lab-PC2` | 192.168.30.1 | Success | | ☐ PASS ☐ FAIL | | |
| T08d | `Patient-PC1`, `Patient-PC2` | 192.168.40.1 | Success | | ☐ PASS ☐ FAIL | | |

## 5. T09 — Authorized inter-VLAN pings

| ID | Source | Destination | Policy | Expected | Actual result / message | Result | Evidence file | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T09a | `Admin-PC1` | `Reception-PC1` | Admin ↔ Reception allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09b | `Reception-PC1` | `Admin-PC1` | Admin ↔ Reception allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09c | `Admin-PC1` | `Lab-PC1` | Admin ↔ Laboratory allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09d | `Lab-PC1` | `Admin-PC1` | Admin ↔ Laboratory allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09e | `Admin-PC1` | `Patient-PC1` | Admin ↔ Patient allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09f | `Patient-PC1` | `Admin-PC1` | Admin ↔ Patient allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09g | `Reception-PC1` | `Patient-PC1` | Reception ↔ Patient allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09h | `Patient-PC1` | `Reception-PC1` | Reception ↔ Patient allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09i | `Lab-PC1` | `Patient-PC1` | Laboratory ↔ Patient allowed | Success | | ☐ PASS ☐ FAIL | | |
| T09j | `Patient-PC1` | `Lab-PC1` | Laboratory ↔ Patient allowed | Success | | ☐ PASS ☐ FAIL | | |

## 6. T10 — Blocked inter-VLAN pings

A failed ping is the expected result and counts as **PASS** when the ACL blocks the traffic.

| ID | Source | Destination | Policy | Expected | Actual result / message | Result | Evidence file | Tester |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10a | `Reception-PC1` | `Lab-PC1` | Reception → Laboratory blocked | Ping fails | | ☐ PASS ☐ FAIL | | |
| T10b | `Reception-PC1` | `Lab-PC2` | Reception → Laboratory blocked | Ping fails | | ☐ PASS ☐ FAIL | | |
| T10c | `Lab-PC1` | `Reception-PC1` | Laboratory → Reception blocked | Ping fails | | ☐ PASS ☐ FAIL | | |
| T10d | `Lab-PC1` | `Reception-PC2` | Laboratory → Reception blocked | Ping fails | | ☐ PASS ☐ FAIL | | |

Record the exact message shown by Packet Tracer here:

- T10a message: ______________________________
- T10b message: ______________________________
- T10c message: ______________________________
- T10d message: ______________________________

## 7. T11 — ACL placement and counter verification

### ACL placement

| Subinterface | ACL shown in `show running-config` | Direction | Matches design? |
| --- | --- | --- | --- |
| `G0/0.10` | | in | ☐ Yes ☐ No |
| `G0/0.20` | | in | ☐ Yes ☐ No |
| `G0/0.30` | | in | ☐ Yes ☐ No |
| `G0/0.40` | | in | ☐ Yes ☐ No |

### Deny counter comparison

Record the match count from `show access-lists` **before** and **after** running T10. The specific deny lines should increment for the blocked ICMP pings; the final `deny ip any any` line may also increment for other blocked probes.

| ACL | Deny line | Before T10 | After T10 | Increased? | Evidence file(s) |
| --- | --- | --- | --- | --- | --- |
| `ACL_VLAN10_IN` | N/A (no explicit deny; all Admin IP traffic is permitted) | — | — | — | |
| `ACL_VLAN20_IN` | `deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255` | | | ☐ Yes ☐ No | |
| `ACL_VLAN20_IN` | `deny ip any any` | | | ☐ Yes ☐ No | |
| `ACL_VLAN30_IN` | `deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255` | | | ☐ Yes ☐ No | |
| `ACL_VLAN30_IN` | `deny ip any any` | | | ☐ Yes ☐ No | |
| `ACL_VLAN40_IN` | `deny ip any any` | | | ☐ Yes ☐ No | |

T11 result: ☐ PASS ☐ FAIL — notes: ______________________________________________

## 8. T12 — Persistence after save, close, and reopen

| Check after reopening the `.pkt` | Expected | Actual / notes | Result | Evidence file |
| --- | --- | --- | --- | --- |
| Device names/links | Unchanged, all links green | | ☐ PASS ☐ FAIL | |
| Switch trunks and VLANs | All five trunks up, VLANs intact | | ☐ PASS ☐ FAIL | |
| Router interfaces and ACLs | 4 subinterfaces up, ACLs present | | ☐ PASS ☐ FAIL | |
| PC addressing | Valid leases or automatic renewal | | ☐ PASS ☐ FAIL | |
| Allowed ping (`Admin-PC1` → `Patient-PC1`) | Success | | ☐ PASS ☐ FAIL | |
| Blocked ping (`Reception-PC1` → `Lab-PC1`) | Fails | | ☐ PASS ☐ FAIL | |

T12 result: ☐ PASS ☐ FAIL — notes: ______________________________________________

## 9. T13 — Optional tracert and simulation evidence

| Check | Expected | Actual / notes | Result | Evidence file |
| --- | --- | --- | --- | --- |
| `Admin-PC1` → `Patient-PC1` `tracert` | First hop 192.168.10.1, then destination | | ☐ PASS ☐ FAIL ☐ Not run | |
| `Reception-PC1` → `Lab-PC1` `tracert` | Does not reach Lab; gateway then timeouts/unreachable | | ☐ PASS ☐ FAIL ☐ Not run | |
| Simulation Mode ICMP from Reception to Laboratory | Dropped at `R1-HOSPITAL` | | ☐ PASS ☐ FAIL ☐ Not run | |

## 10. Summary and sign-off

| Test | Result |
| --- | --- |
| T01 Topology and inventory | ☐ PASS ☐ FAIL |
| T02 VLANs and access ports | ☐ PASS ☐ FAIL |
| T03 Trunk configuration | ☐ PASS ☐ FAIL |
| T04 Unused ports | ☐ PASS ☐ FAIL |
| T05 Router subinterfaces and routes | ☐ PASS ☐ FAIL |
| T06 DHCP | ☐ PASS ☐ FAIL |
| T07 Intra-VLAN pings | ☐ PASS ☐ FAIL |
| T08 Gateway pings | ☐ PASS ☐ FAIL |
| T09 Authorized inter-VLAN pings | ☐ PASS ☐ FAIL |
| T10 Blocked inter-VLAN pings | ☐ PASS ☐ FAIL |
| T11 ACL placement and counters | ☐ PASS ☐ FAIL |
| T12 Save/reopen/re-test | ☐ PASS ☐ FAIL |
| T13 Tracert/simulation (optional) | ☐ PASS ☐ FAIL ☐ Not run |

| Role | Name | Signature / initials | Date |
| --- | --- | --- | --- |
| M1 — Yahia Hany — Design & Integration | | | |
| M2 — Ahmed Abdelmaboud — VLAN & Switching | | | |
| M3 — Omar Hesham — Routing | | | |
| M4 — Abdallah — DHCP & Security | | | |
| M5 — Mohamed Mamdouh — Testing & Documentation | | | |

### Failure log

| Failed test | Problem found | Fix applied | Re-test result | Evidence file | Fixed by / date |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
| | | | | | |
| | | | | | |
