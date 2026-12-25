# Team Tasks, Handoffs, and Collaboration

This document turns the project plan into day-to-day team actions. Every member is responsible for real technical work, not only slides or documentation.

## 1. Ground rules

1. **One design:** [`02-network-design.md`](02-network-design.md) is the single source of truth for device names, ports, VLANs, subnets, DHCP, and ACLs.
2. **One `.pkt` owner:** Only Yahia Hany (M1) edits and saves the main `packet-tracer/Hospital-Network-VLAN.pkt` on `main`. Packet Tracer files are binary, so Git cannot merge changes from two `.pkt` copies. Other members send configurations, verification outputs, and screenshots; Yahia integrates and commits the updated `.pkt`.
3. **Branches and pull requests:** Work on a branch such as `member2-switching`, `member3-routing`, `member4-dhcp-acl`, or `member5-testing-docs`. Open a pull request and ask Yahia Hany (M1) to review and merge.
4. **Sync before you work:** `git pull` before starting each session. Never force-push. Do not overwrite another member's changes.
5. **Document the change:** If something in the design must change, discuss it first, then update the design doc, `.cfg` files, test plan, and `.pkt` together in one pull request.
6. **Evidence over claims:** A checklist item is complete only when the final `.pkt` proves it and the evidence is committed.
7. **Everyone can explain everything:** Each member presents their own part and must be able to answer basic questions about the whole network.

## 2. Role overview

| Member | Name | Role | Technical ownership | Primary files | Main evidence |
| --- | --- | --- | --- | --- | --- |
| M1 | **Yahia Hany** | Project Leader | Design, topology, integration, final `.pkt` | `docs/02-network-design.md`, `packet-tracer/Hospital-Network-VLAN.pkt` | Final topology screenshots, full test sign-off |
| M2 | **Ahmed Abdelmaboud** | VLAN & Switch Engineer | All VLANs, access ports, trunks, unused ports | `configs/SW1-CORE.cfg`, `configs/SW2-ACCESS.cfg`, `configs/SW3-ACCESS.cfg` | `show vlan brief`, `show interfaces trunk`, `show interfaces status` screenshots |
| M3 | **Omar Hesham** | Routing Engineer | Router interfaces, 802.1Q subinterfaces, gateways, inter-VLAN paths | Router interface sections of `configs/R1-HOSPITAL.cfg` | `show ip interface brief`, `show ip route connected`, authorized ping evidence |
| M4 | **Abdallah** | Network Services & Security Engineer | DHCP pools/exclusions and ACL policy | DHCP and ACL sections of `configs/R1-HOSPITAL.cfg` | `show ip dhcp binding`, `show access-lists` before/after, blocked-ping evidence |
| M5 | **Mohamed Mamdouh** | Test & Documentation Lead | PC setup, test execution, screenshots, report, presentation support | `tests/test-results-template.md`, `docs/06-report-template.md` | Completed test record, screenshots, final report sections |

## 3. Member work packages

### Yahia Hany (M1) — Project Leader (Design and Integration)

**Before the build**

- [ ] Confirm every member has read the plan and design document.
- [ ] Create the initial topology in Packet Tracer using `packet-tracer/README.md`.
- [ ] Commit the initial `.pkt` on a branch and merge it to `main` so everyone starts from the same file.
- [ ] Create GitHub Issues for the work packages if the team wants task tracking.

**During integration**

- [ ] Apply or review the three switch configs and confirm Layer 2 with Ahmed (M2).
- [ ] Confirm the router subinterfaces and connected routes with Omar (M3).
- [ ] Confirm DHCP pools and ACL rules with Abdallah (M4).
- [ ] Save a `.pkt` checkpoint after each integration gate in `docs/03-implementation-guide.md`.
- [ ] Resolve merge conflicts in text files; never merge two binary `.pkt` versions blindly.
- [ ] Ensure the `.pkt`, `.cfg` files, design doc, and test plan match.

**Before submission**

- [ ] Reopen the final `.pkt` on a clean session and run the T12 persistence test.
- [ ] Review the completed test results and spot-check screenshots against the actual topology.
- [ ] Confirm all 14 checklist items have evidence.
- [ ] Tag or record the final commit hash in the report.

### Ahmed Abdelmaboud (M2) — VLAN and Switch Configuration

**Study companion:** [`09-m2-switching-workbook.md`](09-m2-switching-workbook.md) explains the switching concepts, records the offline audit of the committed `.pkt` and the three switch configs, and gives the T02–T04 Packet Tracer runbook and handoff statement.

**Tasks**

- [ ] Review the VLAN and port plan in `docs/02-network-design.md`.
- [ ] Apply `configs/SW1-CORE.cfg`, `configs/SW2-ACCESS.cfg`, and `configs/SW3-ACCESS.cfg` (or verify Yahia's application of them).
- [ ] Confirm every VLAN name and ID matches the design on every switch.
- [ ] Confirm access ports: `SW2 Fa0/1`–`Fa0/2` VLAN 10, `SW2 Fa0/3`–`Fa0/4` VLAN 20, `SW3 Fa0/1`–`Fa0/2` VLAN 30, `SW3 Fa0/3`–`Fa0/4` VLAN 40.
- [ ] Confirm trunks: native VLAN 99 and allowed lists as designed. Remember `SW1 G0/1` only becomes a trunk after `R1 G0/0` is enabled, and `SW1 Fa0/24` is the 100 Mbps trunk to `SW3` because the 2960-24TT has only `G0/1` and `G0/2`.
- [ ] Confirm unused ports are shut down in VLAN 999.
- [ ] Run and explain `show vlan brief`, `show interfaces trunk`, `show interfaces status`.
- [ ] Capture and name screenshots in `screenshots/switches/`.
- [ ] Tell Omar (M3) and Yahia (M1) when the Layer 2 gate is ready.

**Commands to be able to explain**

```text
vlan 10
 name ADMINISTRATION
switchport mode access
switchport access vlan 10
switchport mode trunk
switchport trunk native vlan 99
switchport trunk allowed vlan 10,20,99
show vlan brief
show interfaces trunk
show interfaces status
show running-config
```

**Handoff to Omar (M3):** statement that all five trunk endpoints are up with the correct native and allowed VLANs, plus trunk screenshots. Do not hand off while any trunk is down or has the wrong VLAN list.

### Omar Hesham (M3) — Router and Inter-VLAN Routing

**Study companion:** [`08-m3-routing-workbook.md`](08-m3-routing-workbook.md) explains the routing concepts, records the offline static audit, and gives the Packet Tracer runbook, packet walkthroughs, and discussion Q&A.

**Tasks**

- [ ] Review the router subinterface and IP plan in `docs/02-network-design.md`.
- [ ] Apply/verify the router-on-a-stick sections in `configs/R1-HOSPITAL.cfg`:
  - `G0/0`: no IP, `no shutdown`.
  - `G0/0.10`, `.20`, `.30`, `.40`: `encapsulation dot1Q <vlan>`, gateway IP, correct mask.
- [ ] Confirm `SW1 G0/1` becomes a trunk once `R1 G0/0` is up.
- [ ] Run `show ip interface brief`, `show ip route connected`, and `show running-config` (inspect the `G0/0` and subinterface sections).
- [ ] After DHCP is working, run the T08 and T09 tests in `docs/04-test-plan.md` with Abdallah (M4) and Mohamed (M5).
- [ ] Capture router command evidence in `screenshots/routing/` and gateway/allowed inter-VLAN ping evidence in `screenshots/testing/` (per the naming table in `docs/04-test-plan.md`).
- [ ] Explain how a packet from Admin to Patient is tagged, routed, and untagged.

**Commands to be able to explain**

```text
interface g0/0
 no ip address
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
show ip interface brief
show ip route connected
show running-config
```

**Handoff to Abdallah (M4):** statement that all four subinterfaces are up/up with correct IPs, all four connected routes exist, and each PC can ping its own gateway once it has a lease.

### Abdallah (M4) — DHCP and Network Access Control

**Tasks**

- [ ] Review the DHCP and ACL policy in `docs/02-network-design.md`.
- [ ] Apply/verify the DHCP sections: four excluded ranges and four pools with correct network, mask, default router, and 7-day lease.
- [ ] Apply/verify the four named extended ACLs and their inbound placement on `G0/0.10`–`G0/0.40`.
- [ ] Confirm all PCs get leases in the right subnet and no lease falls in `.1`–`.9`.
- [ ] Run `show ip dhcp pool`, `show ip dhcp binding`, and `show access-lists`.
- [ ] Before and after the blocked T10 tests, record ACL deny counters and capture screenshots.
- [ ] Confirm the specific deny lines in `ACL_VLAN20_IN` and `ACL_VLAN30_IN` increment for blocked pings.
- [ ] Explain why both source and destination ACLs must permit an allowed pair (stateless ACLs).
- [ ] Capture evidence in `screenshots/services-security/`.

**Commands to be able to explain**

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp pool ADMIN_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip access-list extended ACL_VLAN20_IN
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255
interface g0/0.20
 ip access-group ACL_VLAN20_IN in
show ip dhcp binding
show ip dhcp pool
show access-lists
show running-config
```

**Handoff to Mohamed (M5):** confirmation that all eight PCs have valid leases and ACL counters prove the blocked flows, plus screenshots. Mohamed still performs the official test run and records the results.

### Mohamed Mamdouh (M5) — End Devices, Testing, and Documentation

**Tasks**

- [ ] Confirm every PC display name and cable port against the design.
- [ ] Set every PC to **DHCP**; record actual IP, mask, and gateway for all eight PCs in `tests/test-results-template.md`.
- [ ] Run T01–T12 in order on the final `.pkt`. Run T13 if time allows.
- [ ] Capture clear, named screenshots for every required test. Store them under `screenshots/`.
- [ ] Record actual ping messages and ACL counter values. Do not write "success" without capturing which addresses were pinged.
- [ ] Mark security tests carefully: a blocked ping is a PASS.
- [ ] Keep a failure log: problem, fix, re-test, evidence.
- [ ] Lead the writing of the final report using `docs/06-report-template.md`; each member writes their own technical section and reviews the whole report.
- [ ] Prepare the demonstration using `docs/07-presentation-outline.md` and practice the live test sequence.

**Commands to be able to explain**

```text
ipconfig
ping 192.168.10.1
ping <another department PC IP>
tracert <destination IP>
```

**Handoff to Yahia (M1):** completed test record, screenshot set, failure log, and report draft. Yahia reviews against the final `.pkt` and signs off Gate 4.

## 4. Handoff and acceptance sequence

| Step | From → To | Artifact | Accepted when |
| --- | --- | --- | --- |
| 1 | Yahia (M1) → All | Initial `.pkt` and design | Topology matches design; all members can open the file |
| 2 | Ahmed (M2) → Omar (M3), Yahia (M1) | L2 verification | All VLANs/access ports correct; switch-to-switch trunks up; unused ports disabled |
| 3 | Omar (M3) → Abdallah (M4), Mohamed (M5) | Routing verification | 4 subinterfaces up/up; 4 connected routes; `SW1 G0/1` trunking |
| 4 | Abdallah (M4) → Mohamed (M5) | DHCP and initial ACL evidence | 8 valid leases; ACLs placed correctly; counters captured before blocks |
| 5 | Mohamed (M5) → Yahia (M1), All | Completed tests and report draft | Every test has actual result, evidence file, and tester |
| 6 | Yahia (M1) → Instructor | Final repository and demo | All 14 checklist items checked; reopened `.pkt` passes T12 |

If an acceptance condition is not met, the receiving member reports the exact failing check and returns it to the owner. Do not mark the handoff complete "for now".

## 5. Git workflow for the team

```text
# Start of every work session
git switch main
git pull

# Create or switch to your branch
git switch -c member2-switching

# Make changes, then inspect them
git status
git diff

# Commit and push
git add <files>
git commit -m "config: verify SW1 trunk and VLAN assignments"
git push -u origin member2-switching
```

Then open a pull request on GitHub. Yahia Hany (M1) reviews and merges. For documentation and screenshots, a simple commit directly on a branch and PR is enough.

### Commit message examples

- `docs: add T03 trunk verification screenshots`
- `config: correct SW3 access port vlan mapping`
- `test: record T09 allowed inter-vlan results`
- `packet-tracer: save tested integration checkpoint`
- `fix: permit admin return traffic in ACL_VLAN20_IN`

### Binary `.pkt` conflict rule

If two branches both modify `Hospital-Network-VLAN.pkt`, Git cannot merge them. Yahia Hany (M1) chooses the correct latest file, re-applies any missing text changes, saves a fresh `.pkt`, and commits it once. If you are not Yahia, do not push a modified main `.pkt` to `main`.

## 6. Short kickoff message for the group chat

> Hi team, our Hospital Network with VLAN Configuration repository is ready: https://github.com/OmarHesham2356/hospital-network-vlan-project
>
> Please read `README.md` and `docs/02-network-design.md` first. The topology, IP/VLAN plan, port assignments, and ready-to-apply device configs are all there.
>
> Our roles:
> - **M1 — Yahia Hany:** Project Leader, design, `.pkt` owner, integration
> - **M2 — Ahmed Abdelmaboud:** VLANs, access ports, and trunk configuration
> - **M3 — Omar Hesham:** Router-on-a-Stick and inter-VLAN routing
> - **M4 — Abdallah:** DHCP pools, exclusions, and ACLs
> - **M5 — Mohamed Mamdouh:** PC setup, full test run, screenshots, and documentation lead
>
> Rule: one topology, one addressing plan, and only Yahia (M1) edits the main `.pkt` on `main`. Use your own branch and open a pull request. Please confirm your role and start with the files listed under your name in `docs/05-team-tasks.md`.
>
> — Yahia Hany (M1)

The full role message with every task is in [`01-project-plan.md`](01-project-plan.md#7-message-to-send-to-the-team).

## 7. Team definition of done

- [ ] Every member has at least one merged contribution containing real technical work.
- [ ] Every member can demonstrate their own part live in Packet Tracer.
- [ ] Every member can answer basic questions about any other member's part.
- [ ] The final `.pkt`, screenshots, completed test record, report, and presentation are in the repository.
- [ ] All 14 checklist items are checked with evidence.
- [ ] No open failures remain in the failure log.
