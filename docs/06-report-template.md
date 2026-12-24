# Hospital Network with VLAN Configuration — Final Report

> **How to use this template:** Replace every bracketed placeholder, delete these instruction blockquotes before submission, and insert **real** test results from [`tests/test-results-template.md`](../tests/test-results-template.md). Do not write that tests passed until they have actually been run in the final Packet Tracer file. Export the finished report to the format your instructor requires (Word, PDF, or a shared document) and keep the Markdown source in this repository.

## Cover page

| Field | Value |
| --- | --- |
| Course | [Course code and title] |
| Instructor | [Instructor name] |
| Section / group | [Section and group number] |
| Semester / term | [Term and year] |
| Submission date | [Date] |
| University / department | [University, faculty, department] |
| Project title | Hospital Network with VLAN Configuration |
| Repository | https://github.com/OmarHesham2356/hospital-network-vlan-project |
| Packet Tracer version | [Version used for the final `.pkt`] |

| Team member | Student ID | Role |
| --- | --- | --- |
| Yahia Hany | [ID] | M1 — Project Leader: Network Design and Integration |
| Ahmed Abdelmaboud | [ID] | M2 — VLAN and Switch Configuration |
| Omar Hesham | [ID] | M3 — Router and Inter-VLAN Routing |
| Abdallah | [ID] | M4 — DHCP and Network Access Control |
| Mohamed Mamdouh | [ID] | M5 — End Devices, Testing, and Documentation |

## Abstract

[Write 150–250 words after the project is complete. State the problem, the four-VLAN hospital design, the technologies used (802.1Q trunking, Router-on-a-Stick, DHCP, extended ACLs), how the network was tested, and the headline result: authorized communication works within and between permitted departments while Reception–Laboratory traffic is blocked. Mention that the work was completed and verified in Cisco Packet Tracer.]

## Table of contents

[Generate an automatic table of contents in your word processor after finalizing the headings.]

---

## 1. Introduction

### 1.1 Background

[Introduce the hospital scenario. A hospital has four departments — Administration, Reception, Laboratory, and Patient Services — that need to share network infrastructure while keeping their traffic logically separated.]

### 1.2 Problem statement

[Describe what happens when all hospital computers share one flat network: a single broadcast domain, no separation between departmental traffic, unnecessary access between departments, and harder management and troubleshooting.]

### 1.3 Objectives

The project objectives are to:

1. Segment the four hospital departments using VLANs 10, 20, 30, and 40.
2. Assign each department its own IPv4 subnet.
3. Configure access ports and 802.1Q trunks across three switches.
4. Implement Router-on-a-Stick inter-VLAN routing on one router.
5. Provide automatic addressing through four DHCP pools.
6. Control inter-VLAN traffic with extended ACLs, blocking Reception ↔ Laboratory in both directions.
7. Verify the complete design through documented connectivity and security tests.

### 1.4 Scope and limitations

- **In scope:** one hospital site simulated in Cisco Packet Tracer; one router, three switches, eight PCs; four department VLANs; support VLANs 99 and 999; Router-on-a-Stick; DHCP; ACLs; testing.
- **Out of scope:** Internet/WAN connectivity, NAT, IPv6, wireless, servers, redundancy protocols, and production security hardening.
- **Limitations:** [State the limitations that matter for the discussion, for example: single router and core switch are single points of failure; Packet Tracer behavior is a simulation and not identical to production hardware; credentials are lab-only; no DNS or shared application server.]

## 2. Technical Background

> Keep this section concise unless your instructor expects a detailed theoretical review. Define each concept in your own words and connect it to the design.

### 2.1 VLANs and broadcast domains

[Explain that a VLAN is a logical Layer 2 segmentation of a physical switch. Each VLAN is its own broadcast domain. Relate this to the four departments and why separating broadcast traffic and Layer 2 reachability matters.]

### 2.2 Access ports, trunk links, and IEEE 802.1Q

[Explain the difference between an access port (one VLAN, usually an end device) and a trunk port (multiple VLANs between network devices). Explain how 802.1Q adds a VLAN tag to Ethernet frames and why a native VLAN handles untagged traffic. Mention native VLAN 99 in this design.]

### 2.3 Inter-VLAN routing and Router-on-a-Stick

[Explain why hosts in different VLANs/subnets need a Layer 3 device to communicate. Describe Router-on-a-Stick: one physical router interface connected by a trunk, with logical subinterfaces configured using `encapsulation dot1Q <vlan>` and one default gateway IP each.]

### 2.4 Dynamic Host Configuration Protocol (DHCP)

[Explain the DORA process at a high level (Discover, Offer, Request, Acknowledge), the role of the default router option, and why addresses are excluded from a pool. Mention the seven-day lease and the `.1`–`.9` exclusions.]

### 2.5 Access control lists (ACLs)

[Explain how extended ACLs match source/destination IP and protocol/port information, how they are applied to an interface and direction, and why the implicit deny at the end matters. Explain that standard ACLs are not stateful, so return traffic for an allowed pair must be permitted in the destination department's ACL.]

## 3. Network Design

### 3.1 Requirements

[Summarize the functional requirements: four VLANs/subnets, access-port assignments, trunks, router-on-a-stick, DHCP for all departments, ACLs, and tests. A compact table is encouraged.]

### 3.2 Topology

[Insert the final topology diagram from `README.md` as a figure. If you use other diagramming software, make sure it matches the final `.pkt` exactly. Number and caption the figure.]

**Figure 3.1 — Hospital network topology.** [Caption describing router, core switch, access switches, trunks, and department VLANs.]

[Also include a screenshot of the final Packet Tracer workspace as a second topology figure, for example Figure 3.2.]

### 3.3 Device inventory

| Device | Model | Role | Interfaces used |
| --- | --- | --- | --- |
| `R1-HOSPITAL` | Cisco 2911 | Router-on-a-Stick, DHCP server, ACLs | `G0/0`, `G0/0.10`–`G0/0.40` |
| `SW1-CORE` | Cisco 2960-24TT | Core/distribution switch | `G0/1`, `G0/2`, `Fa0/24` |
| `SW2-ACCESS` | Cisco 2960-24TT | Administration and Reception access switch | `G0/1`, `Fa0/1`–`Fa0/4` |
| `SW3-ACCESS` | Cisco 2960-24TT | Laboratory and Patient Services access switch | `G0/1`, `Fa0/1`–`Fa0/4` |
| Eight PCs | PC-PT | Department end devices | `Fa0` each |

### 3.4 VLAN and IP addressing plan

| Department | VLAN ID | VLAN name | Network | Mask | Default gateway | DHCP range |
| --- | --- | --- | --- | --- | --- | --- |
| Administration | 10 | `ADMINISTRATION` | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | 192.168.10.10–254 |
| Reception | 20 | `RECEPTION` | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | 192.168.20.10–254 |
| Laboratory | 30 | `LABORATORY` | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | 192.168.30.10–254 |
| Patient Services | 40 | `PATIENT_SERVICES` | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | 192.168.40.10–254 |

[Add a sentence about support VLANs 99 (native, unused) and 999 (blackhole for unused access ports).]

### 3.5 Port and trunk plan

[Insert a compact port assignment table. Refer to `docs/02-network-design.md` for the full tables; the report should be readable on its own, so include at least the access-port and trunk tables.]

| Device | Port(s) | Mode | VLAN / allowed VLANs | Connected to |
| --- | --- | --- | --- | --- |
| `R1-HOSPITAL` | `G0/0` → `SW1-CORE G0/1` | 802.1Q trunk | Subinterfaces for VLAN 10, 20, 30, 40 | `SW1-CORE` |
| `SW1-CORE` | `G0/2` ↔ `SW2-ACCESS G0/1` | Trunk | Allowed `10,20,99`, native `99` | `SW2-ACCESS` |
| `SW1-CORE` | `Fa0/24` ↔ `SW3-ACCESS G0/1` | Trunk | Allowed `30,40,99`, native `99` | `SW3-ACCESS` |
| `SW2-ACCESS` | `Fa0/1`–`Fa0/2` | Access | VLAN 10 | `Admin-PC1`, `Admin-PC2` |
| `SW2-ACCESS` | `Fa0/3`–`Fa0/4` | Access | VLAN 20 | `Reception-PC1`, `Reception-PC2` |
| `SW3-ACCESS` | `Fa0/1`–`Fa0/2` | Access | VLAN 30 | `Lab-PC1`, `Lab-PC2` |
| `SW3-ACCESS` | `Fa0/3`–`Fa0/4` | Access | VLAN 40 | `Patient-PC1`, `Patient-PC2` |

[Explain trunk pruning: the `SW2` uplink carries only VLANs 10 and 20 plus native 99; the `SW3` uplink carries only VLANs 30 and 40 plus native 99; the router trunk carries all four department VLANs plus 99. Explain why unused ports are in VLAN 999 and shut down. Also explain that the 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`), so the `SW3` trunk uses `SW1 Fa0/24` at 100 Mbps.]

### 3.6 Routing and DHCP design

[Describe the router subinterfaces and gateways, and the four DHCP pools with `.1`–`.9` exclusions. Mention that the router is the DHCP server for the directly connected subnets, so no DHCP relay (`ip helper-address`) is needed in this design.]

### 3.7 ACL policy

[Insert the policy matrix from `README.md` and explain the rule: Administration and Patient Services can reach all departments, while Reception and Laboratory are blocked from reaching each other. Describe where the ACLs are applied: inbound on each router subinterface. Explain the DHCP and gateway ICMP permits in each ACL and why they are necessary.]

### 3.8 Design decisions and trade-offs

[Discuss at least three decisions and their trade-offs, for example:

- Why three switches with a core/access split instead of one switch.
- Why Router-on-a-Stick instead of a Layer 3 switch.
- Why native VLAN 99 and VLAN 999 are used.
- Why ACLs are placed inbound on subinterfaces.
- Why VTP is not used.
- What single points of failure exist.]

## 4. Implementation

### 4.1 Build sequence

[Describe how the topology was built: devices placed and named, cabling completed, configurations applied in order, PCs set to DHCP, tests run. Include the actual build/integration dates if relevant.]

### 4.2 Switch configuration

[Summarize the switch configuration: VLAN creation, access ports, trunks, native VLAN 99, unused ports. Include only key configuration excerpts, not the entire file. Explain how `SW1 G0/1` came up only after `R1 G0/0` was enabled with `no shutdown`, and why the `SW3` trunk uses `SW1 Fa0/24` at 100 Mbps. Include a screenshot of `show vlan brief` and `show interfaces trunk` from the final network for at least the core switch and one access switch.]

### 4.3 Router-on-a-Stick

[Show a short excerpt of the router subinterfaces and explain the encapsulation, IP addressing, and `no shutdown` on the physical interface. Include the `show ip interface brief` and `show ip route connected` screenshots from the final network.]

### 4.4 DHCP

[Summarize the four excluded ranges and pools. Include the `show ip dhcp pool` and `show ip dhcp binding` screenshots from the final network. Report the actual leases assigned to the eight PCs in a table or refer to Section 5.]

### 4.5 ACL configuration

[Summarize the four named ACLs and their placement. Include the rule logic, particularly the two `deny` rules between 192.168.20.0/24 and 192.168.30.0/24 and the final `deny ip any any`. Explain the DHCP/gateway permits. Include the `show access-lists` screenshot from before the blocked tests.]

### 4.6 End devices

[Describe how each PC was named, connected, and set to DHCP. Mention that no static IPs are configured on the PCs in the final network.]

### 4.7 Problems encountered and solutions

[Describe real issues the team faced and how they were resolved. If everything worked on the first attempt, describe the verification steps and any configuration details that needed extra attention. Examples of honest technical issues to discuss: checking the 2960-24TT port count and moving the `SW3` trunk to `SW1 Fa0/24` (2960-24TT has only `G0/1` and `G0/2`); bringing up `R1 G0/0` before checking the router-facing trunk; ensuring return traffic is permitted by the destination ACL; keeping trunk allowed VLAN lists and access VLANs consistent; waiting for spanning-tree convergence or ARP before recording ping results.]

| Problem | Cause | Fix | Verification after fix |
| --- | --- | --- | --- |
| [Problem 1] | [Cause] | [Fix] | [Evidence/test ID] |
| [Problem 2] | [Cause] | [Fix] | [Evidence/test ID] |

> Only include problems that actually occurred. Do not invent issues for the report.

## 5. Testing and Results

### 5.1 Test environment and method

[State the Packet Tracer version, test date, `.pkt` commit/branch, and testers. Explain that tests were run in Realtime mode, pings used four packets by default, and results were recorded in the test record. Explain that a failed ping for a blocked path is a security PASS.]

### 5.2 Baseline, VLAN, trunk, routing, and DHCP results (T01–T06)

[Summarize results from the completed test record. Insert key screenshots: VLANs, trunks, router interfaces, DHCP bindings. Report actual PC addresses from the addressing table.]

| Test | Description | Result | Evidence |
| --- | --- | --- | --- |
| T01 | Topology and inventory | [PASS/FAIL] | [Figure / file] |
| T02 | VLANs and access ports | [PASS/FAIL] | [Figure / file] |
| T03 | Trunk configuration | [PASS/FAIL] | [Figure / file] |
| T04 | Unused ports | [PASS/FAIL] | [Figure / file] |
| T05 | Router subinterfaces and routes | [PASS/FAIL] | [Figure / file] |
| T06 | DHCP pools and leases | [PASS/FAIL] | [Figure / file] |

### 5.3 Intra-VLAN, gateway, and authorized inter-VLAN results (T07–T09)

[Report how many tests passed out of how many. Include a compact results matrix and at least two screenshots of successful authorized pings: one with Administration as source and one showing Patient Services or another non-Administration pair.]

| Source department | To Administration | To Reception | To Laboratory | To Patient Services |
| --- | --- | --- | --- | --- |
| Administration | Same VLAN: [result] | [result] | [result] | [result] |
| Reception | [result] | Same VLAN: [result] | **Blocked: [result]** | [result] |
| Laboratory | [result] | **Blocked: [result]** | Same VLAN: [result] | [result] |
| Patient Services | [result] | [result] | [result] | Same VLAN: [result] |

[Replace bracketed cells with actual observed results, for example "PASS (4/4)" and record the tested IP addresses in the test record.]

### 5.4 Blocked inter-VLAN results and ACL counters (T10–T11)

[Describe the Reception → Laboratory and Laboratory → Reception ping tests. State the exact messages shown. Include screenshots of the failed pings. Insert the before/after ACL deny counter table from the completed test record and explain what the increase proves.]

| ACL | Deny rule | Matches before T10 | Matches after T10 | Increase |
| --- | --- | --- | --- | --- |
| `ACL_VLAN20_IN` | [exact deny line] | [number] | [number] | [number] |
| `ACL_VLAN30_IN` | [exact deny line] | [number] | [number] | [number] |
| [other lines if applicable] | [line] | [number] | [number] | [number] |

### 5.5 Persistence and optional path verification (T12–T13)

[Report the result of closing and reopening the `.pkt`, including post-reopen allowed and blocked pings. If T13 was performed, summarize the `tracert` output and any Simulation Mode evidence.]

### 5.6 Requirements traceability

| Requirement / checklist item | Verified by | Result | Evidence location |
| --- | --- | --- | --- |
| Complete hospital topology in Packet Tracer | T01, T12 | [PASS/FAIL] | [files/figures] |
| Four VLANs created and configured | T02 | [PASS/FAIL] | [files/figures] |
| Correct access-port assignments | T02 | [PASS/FAIL] | [files/figures] |
| Trunk links configured and verified | T03 | [PASS/FAIL] | [files/figures] |
| Router-on-a-Stick configured | T05 | [PASS/FAIL] | [files/figures] |
| Four working default gateways | T05, T08 | [PASS/FAIL] | [files/figures] |
| DHCP working for all four departments | T06 | [PASS/FAIL] | [files/figures] |
| ACLs configured and tested | T10, T11 | [PASS/FAIL] | [files/figures] |
| Successful communication within each VLAN | T07 | [PASS/FAIL] | [files/figures] |
| Successful authorized inter-VLAN communication | T09 | [PASS/FAIL] | [files/figures] |
| Unauthorized communication successfully blocked | T10, T11 | [PASS/FAIL] | [files/figures] |
| Final `.pkt` file saved and tested | T12 | [PASS/FAIL] | [file link/commit] |
| Project report completed | This report | [PASS/FAIL] | — |
| Presentation and demonstration prepared | Demo rehearsal | [PASS/FAIL] | [slides link] |

### 5.7 Screenshot evidence index

| Figure | Description | File |
| --- | --- | --- |
| Figure 5.1 | [e.g., Topology with all links up] | `screenshots/testing/...` |
| Figure 5.2 | [e.g., SW1 `show vlan brief`] | `screenshots/switches/...` |
| Figure 5.3 | [e.g., SW1 `show interfaces trunk`] | `screenshots/switches/...` |
| Figure 5.4 | [e.g., R1 `show ip interface brief`] | `screenshots/routing/...` |
| Figure 5.5 | [e.g., R1 `show ip dhcp binding`] | `screenshots/services-security/...` |
| Figure 5.6 | [e.g., Admin → Patient ping succeeds] | `screenshots/testing/...` |
| Figure 5.7 | [e.g., Reception → Laboratory ping fails] | `screenshots/testing/...` |
| Figure 5.8 | [e.g., ACL counters before and after] | `screenshots/services-security/...` |
| Figure 5.9 | [e.g., Reopened `.pkt` after T12] | `screenshots/final/...` |

[Add or remove rows as needed. Every screenshot referenced in the report must exist in the repository, and every figure must be numbered and captioned in the text.]

## 6. Discussion

### 6.1 Key findings

[Interpret the results. For example: VLANs isolated broadcast domains; trunks carried only intended VLANs; Router-on-a-Stick enabled allowed inter-VLAN communication; DHCP delivered correct leases; ACLs blocked Reception ↔ Laboratory while allowing all other inter-department pairs; deny counters proved the blocked packets reached and were dropped by the ACLs.]

### 6.2 Limitations

[Discuss the limits of the design and the test environment. For example: single router and core switch are single points of failure; the `SW3` uplink is limited to 100 Mbps because `SW1` has only two Gigabit ports; one-way ACL mistakes can break return traffic because ACLs are stateless; Packet Tracer simplifies some real IOS behavior; no production hardening; no server or external network; only eight PCs; no redundancy.]

### 6.3 Lessons learned

[Each member can contribute one or two sentences. Focus on technical and teamwork lessons: designing before configuring, verifying each layer before moving on, understanding return traffic in ACLs, valuing source control and evidence, and communicating changes.]

### 6.4 Future improvements

[Suggest realistic next steps: add port security and BPDU Guard, enable SSH and a management VLAN, add a shared server in a separate VLAN, add redundant links with EtherChannel and HSRP/VRRP, add IPv6, or add a firewall/IDS in a more advanced course.]

## 7. Conclusion

[Restate the objective and summarize what was built and proven. State clearly that the hospital network was implemented in Cisco Packet Tracer with four VLANs and subnets, 802.1Q trunks, Router-on-a-Stick, four DHCP pools, and ACLs. Report the final result of the tests: all requirements met (or note any remaining limitations). Mention what the team learned and how the design could be extended.]

## References

> Use a consistent citation style required by your instructor. Include only sources the team actually used. Verify every URL and access date. The following are examples of the types of sources to cite; replace or complete them.

1. [Cisco Systems. *Catalyst 2960 Switch Software Configuration Guide* — add exact document title/version and URL.]
2. [Cisco Systems. *Cisco IOS IP Addressing Services Configuration Guide* — add exact document title and URL.]
3. [Cisco Systems. *Cisco IOS Security Configuration Guide: Access Control Lists* — add exact document title and URL.]
4. [Author. "Network Segmentation Using VLANs and Secure Inter-VLAN Routing (Cisco Packet Tracer)." Medium. URL: https://medium.com/@cahyanifebrianti2/network-segmentation-using-vlans-and-secure-inter-vlan-routing-cisco-packet-tracer-d457b311f5b2 — accessed [date].]
5. [Course lab manual or textbook reference for Lab 09 / VLAN and trunking, if applicable.]
6. [Any additional RFC or textbook source actually used.]

## Appendices

### Appendix A — Full device configurations

[Link or attach the four configuration files: `configs/R1-HOSPITAL.cfg`, `configs/SW1-CORE.cfg`, `configs/SW2-ACCESS.cfg`, `configs/SW3-ACCESS.cfg`. If the report must be self-contained, paste the final `show running-config` outputs here. Make sure they match the final `.pkt`.]

### Appendix B — Completed test record

[Link to `tests/test-results-template.md` or paste the completed tables here, including actual leases, ping results, exact ping messages, ACL counters, and the failure log.]

### Appendix C — Team contributions and individual reflections

| Member | Technical contribution | Main commits / files | Evidence / test IDs | Presentation section |
| --- | --- | --- | --- | --- |
| **Yahia Hany** (M1) | [Topology, `.pkt`, integration, final T12] | [files/commits] | [T01, T12, sign-off] | Introduction, design, conclusion |
| **Ahmed Abdelmaboud** (M2) | [Switch configs, VLANs, trunks, unused ports] | [files/commits] | [T02–T04] | VLANs and switching demo |
| **Omar Hesham** (M3) | [Router-on-a-Stick, subinterfaces, routing tests] | [files/commits] | [T05, T08–T09] | Routing demo |
| **Abdallah** (M4) | [DHCP pools, ACLs, counter verification] | [files/commits] | [T06, T10–T11] | DHCP and security demo |
| **Mohamed Mamdouh** (M5) | [PC setup, full test run, screenshots, report lead] | [files/commits] | [all tests, test record] | Testing results and lessons learned |

**Individual reflections (one short paragraph each):**

- **Yahia Hany (M1):** [What I contributed, what I learned about design/integration, what I would improve.]
- **Ahmed Abdelmaboud (M2):** [What I contributed, what I learned about VLANs/trunks, what I would improve.]
- **Omar Hesham (M3):** [What I contributed, what I learned about routing/802.1Q, what I would improve.]
- **Abdallah (M4):** [What I contributed, what I learned about DHCP/ACLs, what I would improve.]
- **Mohamed Mamdouh (M5):** [What I contributed, what I learned about testing/documentation, what I would improve.]

### Appendix D — AI or external assistance disclosure (if required)

[If your course requires disclosure of AI tools, tutors, or external help, state here what was used and how the team verified the work. Otherwise delete this appendix.]
