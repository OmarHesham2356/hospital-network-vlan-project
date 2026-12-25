# Hospital Network with VLAN Configuration

A Cisco Packet Tracer team project that segments a hospital network into four departments using VLANs, connects them with Router-on-a-Stick inter-VLAN routing, automates addressing with DHCP, and restricts traffic with ACLs.

> **Status:** The design, addressing plan, and ready-to-apply IOS configurations are complete in this repository. The `.pkt` file, verification screenshots, test evidence, and final report still need to be completed and checked by the team in Cisco Packet Tracer.

## Project at a glance

| Item | Value |
| --- | --- |
| Departments | Administration, Reception, Laboratory, Patient Services |
| VLANs | 10, 20, 30, 40 (plus native VLAN 99 and blackhole VLAN 999) |
| Addressing | One `/24` subnet per department |
| Routing | Router-on-a-Stick with 802.1Q subinterfaces on `R1` |
| Services | DHCP pools for all four departments on `R1` |
| Security | Extended ACLs applied inbound to each router subinterface |
| Devices | 1 × Cisco 2911 router, 3 × Cisco 2960-24TT switches, 8 × PCs |

## Network topology

```mermaid
flowchart TB
    R1["R1-HOSPITAL<br/>Cisco 2911"]
    SW1["SW1-CORE<br/>Cisco 2960-24TT"]
    SW2["SW2-ACCESS<br/>Cisco 2960-24TT"]
    SW3["SW3-ACCESS<br/>Cisco 2960-24TT"]
    A1["Admin-PC1"]
    A2["Admin-PC2"]
    RCP1["Reception-PC1"]
    RCP2["Reception-PC2"]
    L1["Lab-PC1"]
    L2["Lab-PC2"]
    P1["Patient-PC1"]
    P2["Patient-PC2"]

    R1 ---|"G0/0 - G0/1 | 802.1Q trunk: VLANs 10,20,30,40,99"| SW1
    SW1 ---|"G0/2 - G0/1 | trunk: VLANs 10,20,99"| SW2
    SW1 ---|"Fa0/24 - G0/1 | trunk: VLANs 30,40,99 (100 Mbps)"| SW3
    SW2 ---|"Fa0/1 | VLAN 10"| A1
    SW2 ---|"Fa0/2 | VLAN 10"| A2
    SW2 ---|"Fa0/3 | VLAN 20"| RCP1
    SW2 ---|"Fa0/4 | VLAN 20"| RCP2
    SW3 ---|"Fa0/1 | VLAN 30"| L1
    SW3 ---|"Fa0/2 | VLAN 30"| L2
    SW3 ---|"Fa0/3 | VLAN 40"| P1
    SW3 ---|"Fa0/4 | VLAN 40"| P2
```

`SW1-CORE` uses both Gigabit ports: `G0/1` to `R1` and `G0/2` to `SW2`. Because the 2960-24TT has only two Gigabit ports, the trunk to `SW3` uses `Fa0/24` at 100 Mbps.

## VLAN and IP addressing plan

| Department | VLAN ID | VLAN name | Subnet | Mask | Default gateway | DHCP range |
| --- | --- | --- | --- | --- | --- | --- |
| Administration | 10 | `ADMINISTRATION` | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | 192.168.10.10 – 192.168.10.254 |
| Reception | 20 | `RECEPTION` | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | 192.168.20.10 – 192.168.20.254 |
| Laboratory | 30 | `LABORATORY` | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | 192.168.30.10 – 192.168.30.254 |
| Patient Services | 40 | `PATIENT_SERVICES` | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | 192.168.40.10 – 192.168.40.254 |

Addresses `.1`–`.9` in each subnet are excluded from DHCP: `.1` is the gateway, and `.2`–`.9` are reserved for future static devices.

**Support VLANs** (no IP addresses and no DHCP):

| VLAN ID | Name | Purpose |
| --- | --- | --- |
| 99 | `NATIVE_UNUSED` | Unused native VLAN on all 802.1Q trunks |
| 999 | `BLACKHOLE` | Unused access ports are assigned here and administratively shut down |

## Communication policy

The ACLs allow normal hospital workflows while blocking traffic between **Reception** and **Laboratory** in both directions.

| From ↓ / To → | Administration (10) | Reception (20) | Laboratory (30) | Patient Services (40) |
| --- | --- | --- | --- | --- |
| Administration (10) | Same VLAN | ✅ Allow | ✅ Allow | ✅ Allow |
| Reception (20) | ✅ Allow | Same VLAN | ❌ **Block** | ✅ Allow |
| Laboratory (30) | ✅ Allow | ❌ **Block** | Same VLAN | ✅ Allow |
| Patient Services (40) | ✅ Allow | ✅ Allow | ✅ Allow | Same VLAN |

Same-VLAN traffic is switched at Layer 2 and does not pass through the router ACLs. The full ACL logic is documented in [`docs/02-network-design.md`](docs/02-network-design.md).

## Repository map

| Path | Contents |
| --- | --- |
| [`docs/01-project-plan.md`](docs/01-project-plan.md) | Full project plan, scope, team roles, integration sequence, and completion checklist |
| [`docs/02-network-design.md`](docs/02-network-design.md) | Finalized topology, device inventory, port map, VLAN plan, gateway table, ACL design, and traffic flows |
| [`docs/03-implementation-guide.md`](docs/03-implementation-guide.md) | Step-by-step build and configuration instructions, verification checkpoints, and troubleshooting |
| [`docs/04-test-plan.md`](docs/04-test-plan.md) | Test cases, expected results, verification commands, and evidence requirements |
| [`docs/05-team-tasks.md`](docs/05-team-tasks.md) | Member responsibilities, handoffs, and the ready-to-send team message |
| [`docs/06-report-template.md`](docs/06-report-template.md) | Skeleton for the final project report |
| [`docs/07-presentation-outline.md`](docs/07-presentation-outline.md) | Suggested live demonstration flow and slide outline |
| [`docs/08-m3-routing-workbook.md`](docs/08-m3-routing-workbook.md) | M3 routing study and execution workbook: Router-on-a-Stick concepts, offline audit, Packet Tracer runbook, packet walkthroughs, and discussion preparation |
| [`docs/09-m2-switching-workbook.md`](docs/09-m2-switching-workbook.md) | M2 switching study and execution workbook: VLAN/access/trunk concepts, offline `.pkt` and config audit, T02–T04 runbook, and handoff gate |
| [`configs/`](configs/README.md) | Complete, paste-ready IOS configurations for `R1`, `SW1`, `SW2`, and `SW3` |
| [`packet-tracer/README.md`](packet-tracer/README.md) | Device placement, cabling, naming, and `.pkt` file instructions |
| [`screenshots/README.md`](screenshots/README.md) | Screenshot naming, folder structure, and evidence index for verification proof |
| [`tests/test-results-template.md`](tests/test-results-template.md) | Pre-filled test record table for the team to complete with real results |

## Quick start

1. Read [`docs/02-network-design.md`](docs/02-network-design.md) before opening Packet Tracer. Do not improvise a different topology or addressing scheme.
2. Build the physical topology in Cisco Packet Tracer using [`packet-tracer/README.md`](packet-tracer/README.md). Save it as `packet-tracer/Hospital-Network-VLAN.pkt`.
3. Apply the configurations in this order: `SW1-CORE.cfg` → `SW2-ACCESS.cfg` → `SW3-ACCESS.cfg` → `R1-HOSPITAL.cfg`. The exact procedure is in [`docs/03-implementation-guide.md`](docs/03-implementation-guide.md).
4. On every PC, open **Desktop → IP Configuration** and select **DHCP**. Each PC should receive an address ending in `.10` or `.11` in its department subnet.
5. Run the tests in [`docs/04-test-plan.md`](docs/04-test-plan.md), record real results in [`tests/test-results-template.md`](tests/test-results-template.md), and capture screenshots in a `screenshots/` folder.
6. Save the `.pkt` again with **File → Save**, then commit and push the `.pkt`, screenshots, and completed test results.

> **Lab credentials:** The configurations use `admin` / `HospitalLabAdmin` for console login and `HospitalLabEnable` as the enable secret. These credentials are for the isolated Packet Tracer lab only and must never be reused on real equipment.

## Team responsibilities

| Member | Name | Role | Main responsibility | Start with |
| --- | --- | --- | --- | --- |
| M1 | **Yahia Hany** | Project Leader | Network design, topology, IP/VLAN plan, integration, main `.pkt` | Build the topology and integrate all changes |
| M2 | **Ahmed Abdelmaboud** | VLAN & Switch Configuration | VLANs, access ports, trunks, Layer 2 verification | `SW1-CORE.cfg`, `SW2-ACCESS.cfg`, `SW3-ACCESS.cfg` |
| M3 | **Omar Hesham** | Router & Inter-VLAN Routing | Router-on-a-Stick, 802.1Q subinterfaces, gateways | `R1-HOSPITAL.cfg` (interfaces) |
| M4 | **Abdallah** | DHCP & Network Security | DHCP pools, excluded addresses, ACL policy and testing | `R1-HOSPITAL.cfg` (DHCP and ACL sections) |
| M5 | **Mohamed Mamdouh** | End Devices, Testing & Documentation | PCs, DHCP clients, connectivity/ACL tests, screenshots, report | `docs/04-test-plan.md` and `tests/test-results-template.md` |

See [`docs/05-team-tasks.md`](docs/05-team-tasks.md) for detailed tasks, deliverables, and handoff rules.

## Project completion checklist

All items remain unchecked until the team verifies them in Cisco Packet Tracer. The repository provides the blueprint and configurations; it does **not** yet contain tested `.pkt` evidence.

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

The background, full plan, and integration sequence are in [`docs/01-project-plan.md`](docs/01-project-plan.md).
