# Presentation and Live Demonstration Guide

Target length: **12–15 minutes** plus questions. Adjust to your instructor's time limit. Every member speaks and demonstrates at least one technical part.

**Team:** M1 Yahia Hany (Project Leader / Design & Integration), M2 Ahmed Abdelmaboud (VLAN & Switching), M3 Omar Hesham (Router & Inter-VLAN Routing), M4 Abdallah (DHCP & ACLs), M5 Mohamed Mamdouh (Testing & Documentation).

## 1. Slide and speaker plan

| # | Slide / section | Speaker | Time | Key content |
| --- | --- | --- | --- | --- |
| 1 | Title and team | Yahia (M1) | 0:30 | Project title, course, team names and roles |
| 2 | Problem and objectives | Yahia (M1) | 1:15 | Flat hospital network problems; why VLANs; main objective; project scope (1 router, 3 switches, 8 PCs, 4 VLANs) |
| 3 | Topology | Yahia (M1) | 1:15 | Topology diagram: `R1` on a trunk to `SW1-CORE`, `SW2-ACCESS` for Admin/Reception, `SW3-ACCESS` for Lab/Patient; no PC on core |
| 4 | VLAN and IP addressing plan | Ahmed (M2) | 1:30 | VLAN table (10/20/30/40), subnets, gateways, support VLANs 99 and 999; native VLAN 99, blackhole 999 |
| 5 | Switching and trunking | Ahmed (M2) | 1:45 | Access-port table; trunk allowed lists; why `SW2` uplink is pruned to 10,20,99 and `SW3` to 30,40,99; why `SW1` uses `Fa0/24` at 100 Mbps for the `SW3` trunk (2960-24TT has only `G0/1`–`G0/2`); unused ports shut down; no VTP |
| 6 | Router-on-a-Stick and inter-VLAN routing | Omar (M3) | 1:45 | `G0/0` with four 802.1Q subinterfaces; gateway IPs; no IP on physical interface; how a tagged frame is routed and retagged |
| 7 | DHCP and ACL policy | Abdallah (M4) | 1:45 | Four pools; `.1`–`.9` excluded; 7-day lease; policy matrix; ACLs inbound on subinterfaces; DHCP/gateway permits; why return traffic must be permitted |
| 8 | Testing approach and results | Mohamed (M5) | 1:30 | Test scope T01–T12; 4/4 intra-VLAN pass, 10/10 authorized inter-VLAN pass, 4/4 blocked tests fail as required; ACL counters; T12 reopen test; link to evidence |
| 9 | Live demonstration | All (Mohamed/M5 leads) | 3:00 | See demo script below; each owner demonstrates their part |
| 10 | Limitations, lessons learned, conclusion | Yahia (M1) + one sentence from each member | 1:00 | Single points of failure, stateless ACLs, Packet Tracer limits; what the team learned; future improvements |
| 11 | Questions | All | remaining | See Q&A preparation below |

**Total:** about 15 minutes including the demo, excluding questions.

## 2. Slide content notes

### Slide 1 — Title

- Project title: **Hospital Network with VLAN Configuration**.
- Course, section, instructor, date.
- Team members and one-line roles.
- Repository link or QR code if allowed.

### Slide 2 — Problem and objectives

- Use two columns: "Flat network problems" vs "Our VLAN solution".
- State the objective in one sentence: *separate the four departments while allowing authorized communication*.
- Mention scope plainly: Packet Tracer simulation, not a production hospital network.

### Slide 3 — Topology

- Show the diagram from `README.md`.
- Point out the three trunk links and which VLANs each carries.
- Emphasize that each access switch handles two departments, and `SW1-CORE` has no PCs.

### Slide 4 — VLAN and IP addressing

- Table: Department, VLAN, subnet, gateway.
- Note the `/24` mask for all four departments and `.1`–`.9` excluded from DHCP.
- Mention support VLANs 99 (`NATIVE_UNUSED`) and 999 (`BLACKHOLE`) exist only for trunk hygiene and unused ports.

### Slide 5 — Switching and trunking

- Access ports: `SW2 Fa0/1-2` → VLAN 10, `SW2 Fa0/3-4` → VLAN 20, `SW3 Fa0/1-2` → VLAN 30, `SW3 Fa0/3-4` → VLAN 40.
- Trunks: router link on `SW1 G0/1` allows 10,20,30,40,99; `SW2` uplink (`SW1 G0/2`) allows 10,20,99; `SW3` uplink (`SW1 Fa0/24`) allows 30,40,99. All native VLAN 99.
- Port layout: the 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`); they connect to `R1` and `SW2`, so the `SW3` trunk uses `Fa0/24` at 100 Mbps.
- Unused ports: VLAN 999 + `shutdown`.
- Mention that `SW1 G0/1` only trunks once `R1 G0/0` is up.

### Slide 6 — Router-on-a-Stick

- Show a simple diagram: one physical `G0/0` link → four logical subinterfaces.
- Table: `G0/0.10` → 192.168.10.1, `.20` → 192.168.20.1, `.30` → 192.168.30.1, `.40` → 192.168.40.1.
- Explain the sequence: PC sends to gateway → switch tags frame with VLAN → router subinterface receives → ACL checks → router routes to destination subnet → frame tagged with destination VLAN.
- Note that the physical interface has no IP address and untagged frames are not routed.

### Slide 7 — DHCP and ACLs

- DHCP pools and excluded ranges; no relay needed because the router is directly connected to each subnet.
- Policy matrix (✅/❌) from `README.md`.
- ACL placement: `ACL_VLAN10_IN` on `G0/0.10`, etc., all inbound.
- Two key ideas:
  1. ACLs are stateless, so allowed pairs must be permitted in both the source and destination ACLs.
  2. DHCP and gateway ICMP permits are included so clients can get leases and ping their own gateway. The DHCP permit is limited to the local subnet/broadcast, not an open path to other VLANs.

### Slide 8 — Testing and results

- Include only **real completed results** from `tests/test-results-template.md`; do not present planned results as completed.
- A compact scorecard: T01–T06 baseline, T07 4/4, T08 8/8, T09 10/10, T10 4/4 blocked, T11 counters increased, T12 reopened and retested.
- Show one screenshot of a failed Reception → Laboratory ping and one screenshot of an incremented deny counter.
- Mention any failed test that was fixed and re-tested (honest troubleshooting is a strength).

### Slide 9 — Live demonstration

- See the demo script below. Keep the `.pkt` already open and zoomed to fit before you start.

### Slide 10 — Limitations, lessons, conclusion

- Limitations: single router/core switch are single points of failure; `SW3` uplink is limited to 100 Mbps because `SW1` has only two Gigabit ports; no redundancy; no servers/DNS; stateless ACLs; lab-only credentials; Packet Tracer is a simulation.
- Lessons: design before configuring; verify layer by layer; test both allowed and blocked paths; capture evidence; keep one source of truth in Git.
- Future work: port security, DHCP snooping, SSH, management VLAN, redundant links/HSRP, shared server VLAN.
- Close with one sentence: the hospital network separates all four departments, provides automatic addressing, and enforces the communication policy.

## 3. Live demonstration script

Practice this exact sequence at least twice. Divide the speaking so each owner demonstrates their own configuration or evidence.

### Before the demo

- [ ] Open the final, tested `packet-tracer/Hospital-Network-VLAN.pkt` and save it once. Close other heavy applications.
- [ ] Wait for all links to converge and set Packet Tracer to Realtime mode.
- [ ] Arrange the topology so device names and link lights are visible; zoom to fit the workspace.
- [ ] Open the PC IP Configuration / Command Prompt windows you plan to use, or close them to avoid clutter.
- [ ] Have the final test results and key screenshots ready in a backup folder or slide in case the live demo has a technical problem.
- [ ] Know the console credentials: username `admin`, password `HospitalLabAdmin`, enable secret `HospitalLabEnable`.
- [ ] Confirm the exact PC IPs of at least `Admin-PC1`, `Reception-PC1`, `Lab-PC1`, and `Patient-PC1` from the saved file. Do not read old IPs from memory; DHCP leases can differ.

### Demo flow (about 3 minutes)

| Step | Owner | Action | Expected result | Time |
| --- | --- | --- | --- | --- |
| 1 | Yahia (M1) | Show topology and state the four VLANs/trunks | All links green; names visible | 0:20 |
| 2 | Ahmed (M2) | On `SW1-CORE`, run `show vlan brief` and `show interfaces trunk`; optionally on `SW2-ACCESS`, run `show vlan brief` | Six VLANs present; five trunk endpoints (across switches) with correct native 99 and allowed lists | 0:40 |
| 3 | Omar (M3) | On `R1-HOSPITAL`, run `show ip interface brief` and `show ip route connected` | `G0/0` up with no IP; four subinterfaces up/up with correct IPs; four connected routes | 0:30 |
| 4 | Abdallah (M4) | On `R1-HOSPITAL`, run `show ip dhcp binding` and `show access-lists` | Eight leases, two per subnet; four ACLs listed; record baseline deny counters | 0:30 |
| 5 | Mohamed (M5) / Omar (M3) | On `Admin-PC1`, run `ipconfig`, then `ping <Patient-PC1 IP>`; optionally ping `Reception-PC1` | PC has 192.168.10.x lease; ping succeeds (authorized path) | 0:25 |
| 6 | Abdallah (M4) / Mohamed (M5) | On `Reception-PC1`, run `ipconfig`, then `ping <Lab-PC1 IP>`; also from `Lab-PC1`, ping `<Reception-PC1 IP>` if time | Both pings fail; no replies from destination | 0:25 |
| 7 | Abdallah (M4) | Back on `R1-HOSPITAL`, run `show access-lists` again | Deny counters for the Reception/Lab rules have increased since step 4 | 0:15 |
| 8 | Mohamed (M5) | Show the reopened `.pkt` test result from T12 (`screenshots/final/`) or state that the tests passed after reopening | Evidence that the final file is self-contained | 0:15 |

If time is short, demo steps 2, 4, 5, 6, and 7 are the minimum set. Do not skip the blocked ping and counter check.

### Backup plan

If Packet Tracer or the classroom computer has a problem:

1. Keep the final `.pkt` in the GitHub repository and on a USB drive as a backup.
2. Have the key screenshots (topology, trunks, router interfaces, DHCP bindings, ACL counters, allowed ping, blocked ping) available in the slides or an offline folder.
3. If DHCP fails only on the demo machine after opening, wait 10 seconds or select DHCP again; if it still fails, use the recorded evidence and explain what should happen. Do not debug unrelated issues in front of the class for more than a minute.

## 4. Questions the instructor may ask

Prepare short, confident answers and be ready to point to the relevant command or config line.

| Question | Answer to prepare |
| --- | --- |
| What is a VLAN and why use it here? | A logical Layer 2 segmentation; each department is a separate broadcast domain and subnet even though switches are shared. |
| What is the difference between an access port and a trunk port? | Access carries one VLAN for an end device; trunk carries multiple VLANs between network devices using 802.1Q tags. |
| What does 802.1Q do? | Inserts a VLAN tag into Ethernet frames on trunk links so the receiving device knows which VLAN a frame belongs to. |
| Why is the native VLAN set to 99? | Native VLAN handles untagged traffic on the trunk; 99 is unused and has no IP interface, so untagged frames cannot reach a user VLAN. |
| Why does the router's physical interface have no IP? | All Layer 3 gateways live on the subinterfaces; untagged frames hitting `G0/0` have no gateway and are not routed. |
| How does Router-on-a-Stick route between VLANs? | Traffic reaches the router on a tagged VLAN subinterface; the router strips the tag, applies the inbound ACL, routes to the destination subnet, and sends it back tagged with the destination VLAN. |
| Why is incoming traffic for Reception from Laboratory blocked? | On `G0/0.30`, `ACL_VLAN30_IN` has `deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255` before any broader permit. |
| If Reception cannot reach Laboratory, why do you also need a rule on Laboratory's ACL? | The ACLs are stateless. Blocking in both directions ensures each source VLAN enforces the policy and prevents Lab-initiated traffic to Reception. |
| Why do allowed pairs still work if ACLs are stateless? | Each department's ACL permits the allowed destination subnets, and the destination department's ACL also permits the return traffic. |
| Why are there DHCP and ICMP rules before the deny rules? | Inbound ACLs on the router subinterfaces see DHCP requests and pings to the router's own gateway. Permitting these keeps DHCP and gateway tests working. The DHCP permit is scoped to broadcasts and the local subnet. |
| How does DHCP work across VLANs without `ip helper-address`? | The router is directly attached to all four VLANs via subinterfaces and has a pool for each connected subnet, so it receives the broadcast DHCP requests directly and selects the matching pool. |
| Why exclude `.1`–`.9`? | `.1` is the gateway and `.2`–`.9` are reserved for future static devices such as printers or servers; excluding them prevents address conflicts. |
| Why only 2 PCs per department? | It is enough to demonstrate intra-VLAN and inter-VLAN behavior with a manageable topology; more PCs would use the same VLAN/subnet configuration. |
| Why 2960 switches and a 2911 router? | They are standard Packet Tracer models that support the required 802.1Q trunking, subinterfaces, DHCP, and extended ACLs for this lab. |
| Why does the `SW3` trunk use `Fa0/24`? | The 2960-24TT has only two Gigabit ports, `G0/1` and `G0/2`, which connect to `R1` and `SW2`. `Fa0/24` still supports 802.1Q trunking at 100 Mbps, which is sufficient for the lab. |
| What happens to a frame in the same VLAN, such as Lab-PC1 to Lab-PC2? | `SW3-ACCESS` switches it directly between access ports in VLAN 30; it never reaches the router ACLs. |
| What is a single point of failure in this design? | `R1-HOSPITAL` is the only router and `SW1-CORE` is the only core switch; if either fails, inter-VLAN or cross-switch communication is affected. Redundancy is future work. |
| How do you know the ACL actually dropped packets and not something else? | The deny counters in `show access-lists` increased after the blocked pings, and the allowed paths still worked at the same time. |
| What would you improve with more time? | [Pick real improvements: port security/BPDU Guard, SSH and management VLAN, server VLAN, redundant links with HSRP/VRRP, IPv6.] |

## 5. Final presentation checklist

- [ ] Slides contain only real results; no placeholder or invented numbers.
- [ ] Every member has a speaking part and knows the demo step they own.
- [ ] The demo was rehearsed end-to-end at least twice on the final `.pkt`.
- [ ] Key commands and PC IPs are written on a small cue sheet.
- [ ] Backup screenshots are available offline.
- [ ] Repository link/QR code works and the final commit is pushed.
- [ ] The presentation fits the time limit (rehearse with a timer).
- [ ] Every member can answer the Q&A questions above without reading from notes.
