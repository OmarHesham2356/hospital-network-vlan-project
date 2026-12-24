# Hospital Network with VLAN Configuration — Team Project Plan

## 1. What are we building?

**Selected project:** Hospital Network with VLAN Configuration.

We are going to simulate a hospital network using Cisco Packet Tracer. The hospital has four departments:

- **Administration**
- **Reception**
- **Laboratory**
- **Patient Services**

Each department will have its own logically separated network using VLANs.

### Why are we doing this?

Imagine that all hospital computers are connected to the same network. This creates several problems:

- All departments share the same broadcast domain.
- Network traffic is not properly separated.
- Departments might access resources they should not access.
- Managing the network becomes more difficult.

Our solution is to use VLANs. A VLAN allows us to logically separate devices into different networks even when they are connected to the same physical switch infrastructure.

**Main objective:** Build a hospital network where departments are separated, but authorized communication between them is still possible.

The finalized design that implements this plan is in [`02-network-design.md`](02-network-design.md). The team must use that single design rather than creating separate topologies.

## 2. What are we going to implement?

| Component | Purpose |
| --- | --- |
| VLANs | Separate the four hospital departments |
| IP addressing | Give each department its own subnet |
| Switch configuration | Assign ports to the correct VLANs |
| Trunking | Carry multiple VLANs between network devices |
| Inter-VLAN routing | Allow communication between different VLANs |
| DHCP | Automatically assign IP addresses |
| ACLs | Control which departments can communicate |
| Testing | Verify connectivity and access restrictions |

The core of the project is VLAN configuration and inter-VLAN communication. DHCP and ACLs make the project more complete and demonstrate additional networking knowledge.

### Technical scope

- **1 router:** Cisco 2911 (`R1-HOSPITAL`).
- **3 switches:** Cisco 2960-24TT (`SW1-CORE`, `SW2-ACCESS`, `SW3-ACCESS`).
- **8 PCs:** 2 per department.
- **4 VLANs and 4 subnets:** VLANs 10, 20, 30, and 40.
- **Router-on-a-Stick:** four 802.1Q router subinterfaces.
- **DHCP:** four pools, one per department.
- **ACLs:** extended ACLs controlling inter-VLAN communication.
- **Optional extension:** a shared hospital server is not part of the baseline scope. It may be added only after team agreement and a design update.

## 3. Network topology and VLAN design

### 3.1 Conceptual topology

```text
                         [R1 – Hospital Router]
                     Inter-VLAN Routing + DHCP + ACLs
                              802.1Q Trunk
                                    |
                         [SW1 – Core/Distribution]
                            VLANs 10, 20, 30, 40
                             /                  \
                            /                    \
                  [SW2 – Access]            [SW3 – Access]
                  /            \            /            \
          Administration  Reception   Laboratory   Patient Services
             VLAN 10        VLAN 20      VLAN 30          VLAN 40
             2 PCs           2 PCs        2 PCs            2 PCs
```

### 3.2 Finalized architecture

| Device | Model | Role |
| --- | --- | --- |
| `R1-HOSPITAL` | Cisco 2911 | Router-on-a-Stick, DHCP server, inter-VLAN ACLs |
| `SW1-CORE` | Cisco 2960-24TT | Core switch with trunks to `R1`, `SW2-ACCESS`, and `SW3-ACCESS` |
| `SW2-ACCESS` | Cisco 2960-24TT | Access switch for Administration (VLAN 10) and Reception (VLAN 20) |
| `SW3-ACCESS` | Cisco 2960-24TT | Access switch for Laboratory (VLAN 30) and Patient Services (VLAN 40) |
| `Admin-PC1`, `Admin-PC2` | PC-PT | Administration end devices |
| `Reception-PC1`, `Reception-PC2` | PC-PT | Reception end devices |
| `Lab-PC1`, `Lab-PC2` | PC-PT | Laboratory end devices |
| `Patient-PC1`, `Patient-PC2` | PC-PT | Patient Services end devices |

The exact switch-to-department port assignments are finalized in [`02-network-design.md`](02-network-design.md). Do not connect a PC to a different switch port without updating the design and configurations.

The original concept was inspired by the article [Network Segmentation Using VLANs and Secure Inter-VLAN Routing (Cisco Packet Tracer)](https://medium.com/@cahyanifebrianti2/network-segmentation-using-vlans-and-secure-inter-vlan-routing-cisco-packet-tracer-d457b311f5b2). The device names, ports, addressing, and policies in this repository are the agreed design for this team.

### 3.3 IP addressing and VLAN plan

| Department | VLAN ID | VLAN name | Network | Subnet mask | Default gateway |
| --- | --- | --- | --- | --- | --- |
| Administration | 10 | `ADMINISTRATION` | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 |
| Reception | 20 | `RECEPTION` | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 |
| Laboratory | 30 | `LABORATORY` | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 |
| Patient Services | 40 | `PATIENT_SERVICES` | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 |

All department subnets use the subnet mask `255.255.255.0`.

For example:

- Administration PCs receive addresses from `192.168.10.0/24`.
- Reception PCs receive addresses from `192.168.20.0/24`.
- Laboratory PCs receive addresses from `192.168.30.0/24`.
- Patient Services PCs receive addresses from `192.168.40.0/24`.

### 3.4 Router subinterfaces

The router has four logical subinterfaces on one physical connection:

| Interface | VLAN | IP address | Mask |
| --- | --- | --- | --- |
| `G0/0.10` | 10 | 192.168.10.1 | 255.255.255.0 |
| `G0/0.20` | 20 | 192.168.20.1 | 255.255.255.0 |
| `G0/0.30` | 30 | 192.168.30.1 | 255.255.255.0 |
| `G0/0.40` | 40 | 192.168.40.1 | 255.255.255.0 |

This is called **Router-on-a-Stick**. The router uses one physical connection to the switch, with multiple logical subinterfaces to route traffic between VLANs. It is directly related to the VLAN and trunking concepts practiced in Lab 09.

### 3.5 DHCP and ACL summary

- Each subnet has a DHCP pool on `R1`; `.1`–`.9` are excluded from each pool.
- The router provides the default gateway and DHCP service for every department.
- Extended ACLs are applied inbound on the router subinterfaces.
- Administration can reach all departments. Patient Services can reach all departments.
- **Reception and Laboratory cannot communicate with each other** in either direction.
- Full rule explanations and traffic-flow walkthroughs are in [`02-network-design.md`](02-network-design.md).

### 3.6 Addressing of support VLANs

| VLAN ID | Name | Purpose | IP addressing |
| --- | --- | --- | --- |
| 99 | `NATIVE_UNUSED` | Native VLAN on all trunks | None |
| 999 | `BLACKHOLE` | Unused access ports, administratively down | None |

## 4. Responsibilities of all five members

Each member owns one technical area and contributes directly to the working project. Everyone should also understand the whole design because any member may be asked to explain or troubleshoot any part during the presentation.

### Team roster

| Member | Name | Role |
| --- | --- | --- |
| M1 | **Yahia Hany** | Project Leader — Network Design and Integration |
| M2 | **Ahmed Abdelmaboud** | VLAN and Switch Configuration |
| M3 | **Omar Hesham** | Router and Inter-VLAN Routing |
| M4 | **Abdallah** | DHCP and Network Access Control |
| M5 | **Mohamed Mamdouh** | End Devices, Testing and Documentation |

### M1 — Yahia Hany: Project Leader (Network Design and Integration)

**Responsibility:** Network design, physical topology, and integration.

**Tasks:**

1. Design the complete hospital network topology.
2. Decide the devices, connections, and department distribution.
3. Finalize the IP addressing and VLAN table.
4. Create the initial Packet Tracer file.
5. Integrate the configurations delivered by other members.
6. Make sure all configurations work together.
7. Maintain the main `.pkt` file and coordinate all changes.

**Deliverables:**

- Network topology diagram.
- IP addressing and VLAN plan.
- Main `Hospital-Network-VLAN.pkt` project file.
- Final integrated network.

**Where to work in this repository:**

- [`02-network-design.md`](02-network-design.md), [`packet-tracer/README.md`](../packet-tracer/README.md), [`06-report-template.md`](06-report-template.md)
- Review and merge changes from Ahmed, Omar, Abdallah, and Mohamed; keep `.pkt`, configs, and docs aligned.

### M2 — Ahmed Abdelmaboud: VLAN and Switch Configuration

**Responsibility:** Configure the hospital switches.

**Tasks:**

1. Configure the three switches.
2. Create VLAN 10, 20, 30, and 40 (plus support VLANs 99 and 999).
3. Assign switch access ports to the correct VLANs.
4. Configure trunk ports between switches.
5. Configure the trunk connection between the core switch and router.
6. Verify VLAN and trunk configurations.

**Commands and concepts to handle:**

- `vlan`
- `switchport mode access`
- `switchport access vlan`
- `switchport mode trunk`
- `switchport trunk native vlan`
- `switchport trunk allowed vlan`
- `show vlan brief`
- `show interfaces trunk`
- `show interfaces status`

**Deliverables:**

- Configured switches.
- Port assignment table.
- Screenshots of VLAN and trunk verification.

**Where to work in this repository:**

- [`configs/SW1-CORE.cfg`](../configs/SW1-CORE.cfg), [`configs/SW2-ACCESS.cfg`](../configs/SW2-ACCESS.cfg), [`configs/SW3-ACCESS.cfg`](../configs/SW3-ACCESS.cfg)
- Tests `T02`–`T04` in [`04-test-plan.md`](04-test-plan.md)

### M3 — Omar Hesham: Router and Inter-VLAN Routing

**Responsibility:** Make communication between VLANs possible.

**Tasks:**

1. Configure the hospital router.
2. Configure the physical interface connected to the switch.
3. Create four router subinterfaces.
4. Configure `encapsulation dot1Q` for each VLAN.
5. Assign the default gateway IP addresses.
6. Verify communication between different VLANs.

**Commands and concepts to handle:**

- `interface g0/0`
- `interface g0/0.10`
- `encapsulation dot1Q 10`
- `ip address`
- `no shutdown`
- `show ip interface brief`
- `show ip route`
- `ping`

**Deliverables:**

- Configured router.
- Four working VLAN gateways.
- Successful inter-VLAN ping tests.

**Where to work in this repository:**

- Router subinterface sections of [`configs/R1-HOSPITAL.cfg`](../configs/R1-HOSPITAL.cfg)
- Tests `T05`, `T08`, and `T09` in [`04-test-plan.md`](04-test-plan.md)
- [`08-m3-routing-workbook.md`](08-m3-routing-workbook.md) — M3 study and execution workbook

### M4 — Abdallah: DHCP and Network Access Control

**Responsibility:** Automate addressing and control communication.

**Tasks:**

1. Configure DHCP pools for all four VLANs.
2. Exclude gateway and reserved addresses.
3. Configure the correct subnet mask and default gateway for each pool.
4. Configure ACLs to control communication between departments.
5. Define which departments are allowed or denied access.
6. Test DHCP allocation and ACL rules.

**Commands and concepts to handle:**

- `ip dhcp excluded-address`
- `ip dhcp pool`
- `network`
- `default-router`
- `ip dhcp binding`
- `access-list` / `ip access-list extended`
- `ip access-group`
- `show access-lists`
- `show ip dhcp binding`
- `show ip dhcp pool`

**Deliverables:**

- Four working DHCP pools.
- ACL configuration.
- DHCP and access-control test results.

**Where to work in this repository:**

- DHCP and ACL sections of [`configs/R1-HOSPITAL.cfg`](../configs/R1-HOSPITAL.cfg)
- Tests `T06` (DHCP), `T10` (blocked pings), and `T11` (ACL placement and counters) in [`04-test-plan.md`](04-test-plan.md)

### M5 — Mohamed Mamdouh: End Devices, Testing and Documentation

**Responsibility:** Prepare the end devices and prove that the network works.

**Tasks:**

1. Add and label all hospital PCs.
2. Connect PCs to their assigned switch ports.
3. Configure PCs to obtain IP addresses automatically.
4. Test connectivity within each department.
5. Test inter-VLAN communication.
6. Test the ACL restrictions.
7. Capture screenshots of successful and unsuccessful tests.
8. Prepare the testing and documentation sections of the report.

**Commands and tools:**

- `ipconfig`
- `ping`
- `tracert`
- Packet Tracer Simulation Mode
- **Desktop → IP Configuration → DHCP**

**Deliverables:**

- Configured end devices.
- Testing results.
- Screenshots.
- Documentation of the testing process.

**Where to work in this repository:**

- [`tests/test-results-template.md`](../tests/test-results-template.md)
- [`04-test-plan.md`](04-test-plan.md), [`06-report-template.md`](06-report-template.md), `screenshots/`

## 5. How the five parts connect

The work follows this sequence. Do not let everyone independently build a different Packet Tracer network.

1. **Yahia Hany (M1) — Design:** Finalize topology, IP addressing, VLAN IDs, and switch port assignments. *(Completed in this repository; Yahia builds the `.pkt` from it.)*
2. **Ahmed Abdelmaboud (M2) — Switching:** Configure VLANs and trunk connections according to the agreed design.
3. **Omar Hesham (M3) — Routing:** Configure Router-on-a-Stick and test the four gateways.
4. **Abdallah (M4) — DHCP and ACLs:** Configure automatic IP addressing and departmental access policies.
5. **Mohamed Mamdouh (M5) — Testing:** Connect the end devices, test the complete network, and document the results.
6. **Yahia Hany (M1) + Everyone — Integration:** Combine the work, troubleshoot issues, and prepare the final presentation.

### Integration rules

- One topology, one addressing plan, one port map.
- Share changes through Git commits or pull requests rather than separate `.pkt` files with different names.
- Never force-push or overwrite a teammate's work. Rebase or merge carefully and tell Yahia Hany (M1) before changing the main `.pkt`.
- Any change to VLANs, IP addresses, ports, or ACLs must be reflected in [`02-network-design.md`](02-network-design.md), the `.cfg` files, and the test plan.
- Save the `.pkt` after every successful integration checkpoint so progress is not lost.
- Screenshots and test results must come from the **final** topology, not from an earlier draft.

### Suggested deliverables map

| Deliverable | Owner | Location in repository |
| --- | --- | --- |
| Topology diagram and addressing plan | Yahia Hany (M1) | `docs/02-network-design.md`, `README.md` |
| Main `.pkt` file | Yahia Hany (M1) | `packet-tracer/Hospital-Network-VLAN.pkt` |
| Switch configurations and port table | Ahmed Abdelmaboud (M2) | `configs/SW1-CORE.cfg`, `configs/SW2-ACCESS.cfg`, `configs/SW3-ACCESS.cfg` |
| VLAN/trunk verification screenshots | Ahmed Abdelmaboud (M2) | `screenshots/switches/` |
| Router-on-a-Stick configuration | Omar Hesham (M3) | `configs/R1-HOSPITAL.cfg` (router interfaces) |
| Router verification evidence and gateway/inter-VLAN ping evidence | Omar Hesham (M3) | `screenshots/routing/` (show commands) and `screenshots/testing/` (T08/T09 pings) |
| DHCP and ACL configuration | Abdallah (M4) | `configs/R1-HOSPITAL.cfg` (DHCP + ACL sections) |
| DHCP lease and ACL verification screenshots | Abdallah (M4) | `screenshots/services-security/` |
| PC setup, connectivity tests, ACL tests | Mohamed Mamdouh (M5) | `tests/test-results-template.md`, `screenshots/testing/` |
| Final report | Mohamed Mamdouh (M5) lead, all review | `docs/06-report-template.md` (copy or export to final report) |
| Presentation and live demo | All members | `docs/07-presentation-outline.md` |

Create the `screenshots/` subfolders as needed. Use clear filenames such as `sw1-show-vlan-brief.png`, `r1-show-ip-int-brief.png`, `reception-to-lab-ping-fail.png`, and so on.

## 6. Final project checklist

**Project completion: 0/14** at the start. Nothing below should be checked until it has been verified in the saved Packet Tracer file.

- [ ] Complete hospital topology in Cisco Packet Tracer
- [ ] Four VLANs created and configured
- [ ] Correct access-port assignments
- [ ] Trunk links configured and verified
- [ ] Router-on-a-Stick configured
- [ ] Four working default gateways
- [ ] DHCP working for all four departments
- [ ] ACLs configured and tested
- [ ] Successful communication within each VLAN
- [ ] Successful authorized inter-VLAN communication
- [ ] Unauthorized communication successfully blocked
- [ ] Final `.pkt` file saved and tested
- [ ] Project report completed
- [ ] Presentation and demonstration prepared

The detailed integration gate checklist is in [`03-implementation-guide.md`](03-implementation-guide.md#8-integration-and-completion-checklist).

## 7. Message to send to the team

Here is a ready-to-send kickoff message from Yahia Hany (M1). The team names are already filled in; add the repository link if it is not shown as a clickable link in your chat app.

---

### Hospital Network with VLAN Configuration — Task Distribution

Guys, since we have selected the **Hospital Network with VLAN Configuration** project and we are five members, I've divided the project into five responsibilities so everyone knows exactly what they need to do.

#### Our project idea

We will simulate a hospital network using Cisco Packet Tracer, consisting of four departments:

1. Administration – VLAN 10
2. Reception – VLAN 20
3. Laboratory – VLAN 30
4. Patient Services – VLAN 40

Each department will have its own subnet, and we will configure inter-VLAN routing to allow authorized communication.

#### Task distribution

**M1 — Yahia Hany – Network Design & Integration**

- Design the complete network topology.
- Prepare the IP addressing and VLAN table.
- Decide device connections and switch port assignments.
- Create and maintain the main Packet Tracer file.
- Integrate everyone's configurations.

**M2 — Ahmed Abdelmaboud – VLAN & Switch Configuration**

- Configure all switches.
- Create VLANs 10, 20, 30, and 40.
- Assign switch ports to their respective VLANs.
- Configure trunk connections between switches and the router.
- Verify VLANs and trunk ports.

**M3 — Omar Hesham – Router & Inter-VLAN Routing**

- Configure the hospital router.
- Implement Router-on-a-Stick.
- Create four subinterfaces.
- Configure 802.1Q encapsulation.
- Assign gateway IP addresses.
- Test communication between VLANs.

**M4 — Abdallah – DHCP & Network Security**

- Configure DHCP pools for all four VLANs.
- Configure excluded IP addresses and default gateways.
- Implement ACLs to control communication between departments.
- Define permitted and restricted communication.
- Test DHCP and ACL configurations.

**M5 — Mohamed Mamdouh – End Devices, Testing & Documentation**

- Add and connect hospital PCs.
- Configure PCs to obtain IP addresses automatically.
- Test connectivity within and between departments.
- Test ACL restrictions.
- Capture screenshots of the results.
- Prepare the testing and documentation sections.

#### Proposed technical requirements

- 1 Router
- 3 Switches
- At least 8 PCs (2 per department)
- 4 VLANs
- 4 separate subnets
- Inter-VLAN Routing
- DHCP
- ACLs

#### Important

Everyone should understand their assigned part, prepare their configuration, and document what they implement.

We will use one agreed topology and one IP addressing plan. No one should independently change VLAN IDs, subnet addresses, or device connections without coordinating with the team.

The finalized topology, IP addressing plan, switch port table, and configurations are now in the GitHub repository: https://github.com/OmarHesham2356/hospital-network-vlan-project. Read `docs/02-network-design.md` first, then use the matching files for your part.

After completing the individual tasks, we will integrate everything into one Packet Tracer project and test the complete network together.

**Our goal is to have a fully working hospital network, not just a topology that looks good.**

---

## 8. Advice before starting

One thing I strongly recommend: **don't start configuring devices until the design lead, Yahia Hany (M1), finalizes the topology and IP addressing plan.**

Otherwise, you might end up with:

- Different IP addressing schemes.
- Incorrect switch port assignments.
- Mismatched trunk configurations.
- Router subinterfaces that don't match the VLANs.

Also, each member should understand the complete project, not only their assigned section. Your professor might ask any member to explain or troubleshoot any part.

The best next step is to finalize the actual Packet Tracer topology and port-by-port connection table, which will serve as the common blueprint for all five members. **That blueprint is now finalized in [`02-network-design.md`](02-network-design.md); the next step is to build it in Packet Tracer using [`packet-tracer/README.md`](../packet-tracer/README.md).**

## 9. Definition of done

The project is finished only when all of the following are true:

1. A teammate who was not involved in building a section can open the final `.pkt` and explain how that section works.
2. All 14 checklist items are verified and checked with evidence.
3. The saved `.pkt` passes the test plan after being closed and reopened.
4. The repository contains the final `.pkt`, screenshots, completed test results, and final report.
5. Every member can demonstrate at least one technical part and answer questions about the overall design.
