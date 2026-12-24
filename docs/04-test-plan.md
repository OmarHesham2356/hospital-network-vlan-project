# Test Plan and Verification Matrix

This test plan proves that the hospital network meets the project requirements. Record real outcomes in [`tests/test-results-template.md`](../tests/test-results-template.md) and store screenshots under `screenshots/`.

> **Important:** A failed ping from Reception to Laboratory is a **PASS** for the security test. A successful ping where the policy says "block" is a **FAIL**.

## 1. Test environment and rules

- Test the **final saved `.pkt`** after all configurations and DHCP settings are complete.
- Use **Realtime** mode for ping and DHCP tests. Use **Simulation** mode only for optional packet-flow demonstrations.
- Wait for all link lights to converge before testing. Use **Fast Forward Time** if DHCP is slow.
- Record the actual IP address shown on each PC; do not assume PC1 always receives `.10`. DHCP lease order can vary.
- A test passes only when the observed result matches the expected result **and** the screenshot/log evidence is saved.
- Capture the full relevant window: device name, command or ping output, and source/destination context. Avoid cropped screenshots that could belong to any device.
- Unless a test says otherwise, source and destination addresses are the DHCP leases of the named PCs.
- For every ping, send at least four packets (`ping <ip>` in the PC Command Prompt sends four by default). If the first packet times out because of ARP, repeat once and record the steady-state result.
- Use `tests/test-results-template.md` for the official record; the tables below define the cases.

### Naming convention for evidence

| Area | Folder | Example file name |
| --- | --- | --- |
| Switch VLAN/trunk checks | `screenshots/switches/` | `sw1-show-vlan-brief.png` |
| Routing checks | `screenshots/routing/` | `r1-show-ip-int-brief.png` |
| DHCP and ACL checks | `screenshots/services-security/` | `r1-show-ip-dhcp-binding.png` |
| End-device tests | `screenshots/testing/` | `t09-admin-pc1-to-patient-pc1-pass.png` |
| Persistence | `screenshots/final/` | `t12-reopened-topology.png` |

## 2. Baseline health checks (before functional tests)

Run these commands and capture screenshots or save the text output:

```text
! On SW1-CORE, SW2-ACCESS, SW3-ACCESS
show vlan brief
show interfaces trunk
show interfaces status

! On R1-HOSPITAL
show ip interface brief
show ip route connected
show ip dhcp pool
show ip dhcp binding
show access-lists
show running-config
```

If a baseline check fails, fix it using the troubleshooting table in [`03-implementation-guide.md`](03-implementation-guide.md#7-troubleshooting) before running the functional tests.

## 3. Test cases

### T01 — Physical topology and device inventory

| Field | Detail |
| --- | --- |
| Objective | Confirm the physical build matches the design |
| Method | Compare the Packet Tracer workspace and link table with `docs/02-network-design.md`; check link lights |
| Expected | Exactly 12 devices with correct names: 1 × 2911, 3 × 2960-24TT, 8 × PC-PT. All 11 links use the designed ports. Used links are green after convergence; no unexpected links. |
| Evidence | Full topology screenshot showing device names and link labels; inventory checklist |

### T02 — VLAN existence and access-port assignments

| Field | Detail |
| --- | --- |
| Objective | Verify all VLANs exist and every access port is in the correct VLAN |
| Commands | `show vlan brief` on each switch |
| Expected | VLANs `10 ADMINISTRATION`, `20 RECEPTION`, `30 LABORATORY`, `40 PATIENT_SERVICES`, `99 NATIVE_UNUSED`, `999 BLACKHOLE` exist on every switch. On `SW2`, `Fa0/1`–`Fa0/2` are in VLAN 10 and `Fa0/3`–`Fa0/4` in VLAN 20. On `SW3`, `Fa0/1`–`Fa0/2` are in VLAN 30 and `Fa0/3`–`Fa0/4` in VLAN 40. No PC port is in VLAN 1. |
| Evidence | `sw1-show-vlan-brief.png`, `sw2-show-vlan-brief.png`, `sw3-show-vlan-brief.png` |

### T03 — Trunk configuration

| Field | Detail |
| --- | --- |
| Objective | Verify all five trunk endpoints use 802.1Q, native VLAN 99, and the correct allowed VLANs |
| Commands | `show interfaces trunk` on each switch |
| Expected | See the trunk verification table below |
| Evidence | `sw1-show-interfaces-trunk.png`, `sw2-show-interfaces-trunk.png`, `sw3-show-interfaces-trunk.png` |

Expected trunk verification table:

| Switch | Port | Status | Native VLAN | Allowed VLANs | Encapsulation |
| --- | --- | --- | --- | --- | --- |
| `SW1-CORE` | `G0/1` | trunking | 99 | `10,20,30,40,99` | `802.1q` |
| `SW1-CORE` | `G0/2` | trunking | 99 | `10,20,99` | `802.1q` |
| `SW1-CORE` | `Fa0/24` | trunking | 99 | `30,40,99` | `802.1q` |
| `SW2-ACCESS` | `G0/1` | trunking | 99 | `10,20,99` | `802.1q` |
| `SW3-ACCESS` | `G0/1` | trunking | 99 | `30,40,99` | `802.1q` |

Note: `show interfaces trunk` output in Packet Tracer may list the allowed VLANs as a range/list depending on IOS formatting. Confirm the allowed set equals the table, and confirm the native VLAN is 99 on every trunk. `SW1-CORE Fa0/24` is a FastEthernet trunk at 100 Mbps because the 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`).

### T04 — Unused-port and blackhole VLAN checks

| Field | Detail |
| --- | --- |
| Objective | Verify unused ports are shutdown and isolated in VLAN 999 |
| Commands | `show interfaces status`, `show running-config` on each switch |
| Expected | `SW1`: `Fa0/1`–`Fa0/23` disabled, access VLAN 999; `G0/1`, `G0/2`, and `Fa0/24` are trunks. `SW2`: `Fa0/5`–`Fa0/24` and `G0/2` disabled, access VLAN 999. `SW3`: same as `SW2`. No unused port is in VLAN 1 or VLAN 10–40. |
| Evidence | `sw1-show-interfaces-status.png`, `sw2-show-interfaces-status.png`, `sw3-show-interfaces-status.png` |

### T05 — Router-on-a-Stick subinterfaces and routes

| Field | Detail |
| --- | --- |
| Objective | Verify the four gateways and connected routes |
| Commands | `show ip interface brief`, `show ip route connected`, and `show running-config` on `R1-HOSPITAL` (inspect the `G0/0` and subinterface stanzas) |
| Expected | `G0/0` up/up with no IP address; `G0/0.10`–`G0/0.40` up/up with `192.168.10.1`, `192.168.20.1`, `192.168.30.1`, `192.168.40.1` / `255.255.255.0`; `encapsulation dot1Q 10/20/30/40` on the matching subinterface; four connected `/24` routes; the correct ACL applied inbound on each subinterface. |
| Evidence | `r1-show-ip-int-brief.png`, `r1-show-ip-route-connected.png`, `r1-show-running-g0-0.png` |

### T06 — DHCP pool configuration and leases

| Field | Detail |
| --- | --- |
| Objective | Prove DHCP automatically addresses all eight PCs from the correct scopes |
| Commands | On each PC: **Desktop → IP Configuration → DHCP**, then `ipconfig` in Command Prompt. On `R1`: `show ip dhcp pool`, `show ip dhcp binding`, and `show running-config` (inspect the excluded-address lines). |
| Expected | Four pools exist with the right network, mask, default router, and 7-day lease. `.1`–`.9` are excluded in each subnet. All eight PCs show a valid IP in their department subnet, mask `255.255.255.0`, and the correct default gateway. `show ip dhcp binding` lists eight leases, none in `.1`–`.9`, two per subnet. |
| Evidence | `r1-show-ip-dhcp-binding.png`, `r1-show-ip-dhcp-pool.png`, one IP Configuration screenshot per department (at minimum), and `ipconfig` output for all eight PCs |

### T07 — Intra-VLAN connectivity

| Field | Detail |
| --- | --- |
| Objective | Prove PCs in the same department can communicate through their access switch |
| Method | From each PC1, `ping` the department's PC2 |
| Expected | All pings succeed; Layer 2 switching, no router involvement |
| Evidence | Screenshot or recorded output for each department |

| Test | Source | Destination | Expected |
| --- | --- | --- | --- |
| T07a | `Admin-PC1` | `Admin-PC2` | Success |
| T07b | `Reception-PC1` | `Reception-PC2` | Success |
| T07c | `Lab-PC1` | `Lab-PC2` | Success |
| T07d | `Patient-PC1` | `Patient-PC2` | Success |

### T08 — Default gateway reachability

| Field | Detail |
| --- | --- |
| Objective | Prove every department can reach its own router gateway |
| Method | From each PC, `ping <own default gateway>` |
| Expected | All pings succeed; gateway IPs are `.1` in each subnet |
| Evidence | Record per-PC results and at least one screenshot per department |

| Test | Source | Destination | Expected |
| --- | --- | --- | --- |
| T08a | `Admin-PC1`, `Admin-PC2` | 192.168.10.1 | Success |
| T08b | `Reception-PC1`, `Reception-PC2` | 192.168.20.1 | Success |
| T08c | `Lab-PC1`, `Lab-PC2` | 192.168.30.1 | Success |
| T08d | `Patient-PC1`, `Patient-PC2` | 192.168.40.1 | Success |

### T09 — Authorized inter-VLAN communication

| Field | Detail |
| --- | --- |
| Objective | Prove every permitted pair communicates in both directions |
| Method | From the source PC Command Prompt, `ping <destination PC IP>` for every row below |
| Expected | Every row succeeds with 0% loss after ARP resolution |
| Evidence | At least one screenshot per allowed department pair plus the completed results table |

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

Optional reinforcement: repeat selected rows using PC2 to confirm the ACLs apply to all hosts, not just PC1.

### T10 — Blocked inter-VLAN communication

| Field | Detail |
| --- | --- |
| Objective | Prove Reception and Laboratory cannot communicate in either direction |
| Method | First capture T11 baseline counters, then run each ping below, then capture T11 post-test counters |
| Expected | Every row **fails**: replies time out or the PC reports destination host unreachable. No echo reply from the destination PC. This is a security PASS. |
| Evidence | Screenshot of each failed ping (ideally showing source PC and destination IP), plus the T11 counter screenshots |

| Test | Source | Destination | Policy | Expected |
| --- | --- | --- | --- | --- |
| T10a | `Reception-PC1` | `Lab-PC1` | Reception → Laboratory blocked | **Fail** (ping times out / unreachable) |
| T10b | `Reception-PC1` | `Lab-PC2` | Reception → Laboratory blocked | **Fail** |
| T10c | `Lab-PC1` | `Reception-PC1` | Laboratory → Reception blocked | **Fail** |
| T10d | `Lab-PC1` | `Reception-PC2` | Laboratory → Reception blocked | **Fail** |

Record the exact Packet Tracer message (for example, `Request timed out.` or `Destination host unreachable.`) because the wording can depend on the probe and Packet Tracer version. The key evidence is that no echo reply succeeds and the ACL deny counter increases.

### T11 — ACL definitions, placement, and hit counters

| Field | Detail |
| --- | --- |
| Objective | Prove the ACLs are correctly defined/applied and are actively dropping blocked traffic |
| Commands | `show access-lists` and `show running-config` on `R1-HOSPITAL` (inspect the `G0/0.10`–`G0/0.40` stanzas) |
| Expected | All four named ACLs exist with the designed rule order. Each is applied with `ip access-group ACL_VLANxx_IN in` on its matching subinterface. After T10, the specific deny line in each ACL (`Reception → Laboratory` and `Laboratory → Reception`) and/or the final `deny ip any any` has a higher match count than the pre-test baseline. |
| Evidence | `r1-show-access-lists-before.png`, `r1-show-access-lists-after.png`, `r1-show-acl-interfaces.png` |

Counter procedure:

1. Run `show access-lists` on `R1` and record the match counts for the deny lines in `ACL_VLAN20_IN` and `ACL_VLAN30_IN`. Save a screenshot.
2. Run the T10 tests.
3. Run `show access-lists` again. The deny line counters should have increased. For ICMP pings, the specific deny rule (for example, `deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255`) should match. If any other blocked probes reach the ACL, the final `deny ip any any` counter will increase. Both indicate the ACL is filtering.
4. Save a second screenshot.

Expected ACL placement:

| Subinterface | ACL | Direction |
| --- | --- | --- |
| `G0/0.10` | `ACL_VLAN10_IN` | in |
| `G0/0.20` | `ACL_VLAN20_IN` | in |
| `G0/0.30` | `ACL_VLAN30_IN` | in |
| `G0/0.40` | `ACL_VLAN40_IN` | in |

### T12 — Save, close, reopen, and re-test

| Field | Detail |
| --- | --- |
| Objective | Prove the final `.pkt` is self-contained and persistent |
| Steps | Run `write memory` on all four devices; **File → Save**; close Packet Tracer or close the file; reopen `packet-tracer/Hospital-Network-VLAN.pkt`; wait for convergence |
| Expected | All device names, ports, and configurations remain. All trunks are up. All eight PCs have valid addresses (or renew automatically). At least one allowed ping (for example, `Admin-PC1` → `Patient-PC1`) succeeds and the blocked test (`Reception-PC1` → `Lab-PC1`) still fails. `show access-lists` still shows the ACLs. |
| Evidence | Reopened topology screenshot, post-reopen allowed ping, post-reopen blocked ping, post-reopen `show ip dhcp binding` or PC `ipconfig` |

### T13 — Path and packet-flow verification (optional supporting evidence)

| Field | Detail |
| --- | --- |
| Objective | Show the routed path for an allowed flow and where a blocked flow is stopped |
| Tools | `tracert <destination IP>` on a PC; Packet Tracer Simulation Mode |
| Expected | `Admin-PC1` → `Patient-PC1`: `tracert` shows the first hop as `192.168.10.1` and then the destination (one router hop in this single-router design). `Reception-PC1` → `Lab-PC1`: `tracert` does not reach the Laboratory PC; it shows the Reception gateway and then timeouts/unreachable. In Simulation Mode, an ICMP echo from Reception to Laboratory is dropped at `R1-HOSPITAL`. |
| Evidence | Optional screenshots `t13-tracert-allowed.png`, `t13-tracert-blocked.png`, `t13-simulation-acl-drop.png` |

Packet Tracer's `tracert` output format and probe behavior can vary by version. Treat this test as supporting evidence; T09–T11 are the authoritative routing/ACL tests.

## 4. Summary results matrix

Fill this after running every test. The detailed record belongs in [`tests/test-results-template.md`](../tests/test-results-template.md).

| ID | Test | Expected | Actual | Result (PASS/FAIL) | Evidence file(s) | Tester / date |
| --- | --- | --- | --- | --- | --- | --- |
| T01 | Topology and inventory | Match design | | | | |
| T02 | VLANs and access ports | Match plan | | | | |
| T03 | Trunks | 5 trunk endpoints correct | | | | |
| T04 | Unused ports | Shutdown, VLAN 999 | | | | |
| T05 | Router subinterfaces/routes | 4 gateways up | | | | |
| T06 | DHCP | 8 correct leases | | | | |
| T07 | Intra-VLAN pings | 4/4 success | | | | |
| T08 | Gateway pings | 8/8 success | | | | |
| T09 | Authorized inter-VLAN | 10/10 success | | | | |
| T10 | Blocked inter-VLAN | 4/4 blocked | | | | |
| T11 | ACL placement/counters | Correct, counters rise | | | | |
| T12 | Save/reopen/re-test | Persists and passes | | | | |
| T13 | Tracert/simulation (optional) | Consistent with policy | | | | |

## 5. Requirement-to-test traceability

| Requirement / checklist item | Verified by |
| --- | --- |
| Complete hospital topology in Cisco Packet Tracer | T01, T12 |
| Four VLANs created and configured | T02 |
| Correct access-port assignments | T02 |
| Trunk links configured and verified | T03 |
| Router-on-a-Stick configured | T05 |
| Four working default gateways | T05, T08 |
| DHCP working for all four departments | T06 |
| ACLs configured and tested | T10, T11 |
| Successful communication within each VLAN | T07 |
| Successful authorized inter-VLAN communication | T09 |
| Unauthorized communication successfully blocked | T10, T11 |
| Final `.pkt` file saved and tested | T12 |
| Project report completed | [`06-report-template.md`](06-report-template.md) and test evidence |
| Presentation and demonstration prepared | [`07-presentation-outline.md`](07-presentation-outline.md) and live demo |

## 6. Test completion checklist

- [ ] T01–T12 executed on the final `.pkt`.
- [ ] Every test has actual results and tester names in the template.
- [ ] Screenshots are saved with consistent names in the correct folders.
- [ ] All authorized tests pass.
- [ ] All blocked tests fail and ACL counters confirm why.
- [ ] T12 passed after closing and reopening the file.
- [ ] Any failed test has a documented fix, re-test, and updated evidence.
