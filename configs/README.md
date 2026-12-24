# Device Configurations

These are complete, paste-ready IOS CLI scripts for the four network devices in the project.

| File | Device | Model | Role |
| --- | --- | --- | --- |
| [`SW1-CORE.cfg`](SW1-CORE.cfg) | `SW1-CORE` | Cisco 2960-24TT | Core/distribution switch; trunks to `R1`, `SW2`, and `SW3` |
| [`SW2-ACCESS.cfg`](SW2-ACCESS.cfg) | `SW2-ACCESS` | Cisco 2960-24TT | Access switch for Administration (VLAN 10) and Reception (VLAN 20) |
| [`SW3-ACCESS.cfg`](SW3-ACCESS.cfg) | `SW3-ACCESS` | Cisco 2960-24TT | Access switch for Laboratory (VLAN 30) and Patient Services (VLAN 40) |
| [`R1-HOSPITAL.cfg`](R1-HOSPITAL.cfg) | `R1-HOSPITAL` | Cisco 2911 | Router-on-a-Stick gateways, DHCP for all four VLANs, and inter-VLAN ACLs |

## Apply in this order

1. `SW1-CORE.cfg`
2. `SW2-ACCESS.cfg`
3. `SW3-ACCESS.cfg`
4. `R1-HOSPITAL.cfg`

The switch configurations are applied first so the VLAN and trunk layer can be checked before routing, DHCP, and ACLs are introduced. The router-facing trunk `SW1 G0/1` only becomes active after `R1 G0/0` is enabled with `no shutdown`; the switch-to-switch trunks (`SW1 G0/2`, `SW1 Fa0/24`, `SW2 G0/1`, `SW3 G0/1`) should come up during this first stage. The router file contains all three router responsibilities (subinterfaces, DHCP, ACLs) and is applied as one script.

## How to paste a configuration

> These files are global-configuration paste scripts, not startup-config files for `copy tftp:...`. Paste each file **at the `(config)#` prompt** after entering `enable` and `configure terminal`. Each file ends with `end` and `write memory`.

For each device, in the order above:

1. Open the device in Cisco Packet Tracer and go to the **CLI** tab.
2. Wait until booting finishes and press **Enter** if needed.
3. At the `Switch>` or `Router>` prompt, type `enable` and press **Enter**.
4. Type `configure terminal` and press **Enter**.
5. Open the matching `.cfg` file in a text editor, copy the **entire** file, and paste it into the Packet Tracer CLI.
6. Wait until the paste finishes and the prompt returns to `SW1-CORE#`, `SW2-ACCESS#`, `SW3-ACCESS#`, or `R1-HOSPITAL#`.
7. Confirm the last command was `write memory` and that it reported `Building configuration...` / `[OK]`.

If Packet Tracer drops lines during a long paste, paste the file in smaller sections (for example, VLANs, then interfaces, then ACLs) and re-check with `show running-config`.

After pasting any device file, the console uses local login. If Packet Tracer asks for credentials, use the table below.

## Lab credentials

| Prompt | Username | Password |
| --- | --- | --- |
| Console login (`User Access Verification`) | `admin` | `HospitalLabAdmin` |
| Enable prompt (`enable secret`) if requested | — | `HospitalLabEnable` |

These credentials are public, lab-only values for this Packet Tracer exercise. Never reuse them on real equipment.

## What each configuration includes

### Switches (`SW1`, `SW2`, `SW3`)

- Hostname and console login using the local `admin` account.
- VLANs `10`, `20`, `30`, `40`, `99` (`NATIVE_UNUSED`), and `999` (`BLACKHOLE`) created manually on every switch. VTP is not used.
- 802.1Q trunk ports with native VLAN `99` and explicit allowed VLAN lists:
  - `SW1 G0/1` → `R1 G0/0`: `10,20,30,40,99`
  - `SW1 G0/2` ↔ `SW2 G0/1`: `10,20,99`
  - `SW1 Fa0/24` ↔ `SW3 G0/1`: `30,40,99` (100 Mbps)
- The `SW1 ↔ SW3` trunk uses `FastEthernet0/24` because the Cisco 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`). `Fa0/24` supports 802.1Q trunking and is ample for this lab; `SW1 Fa0/1`–`Fa0/23` remain unused access ports.
- Correct access-port VLAN assignments for the eight PCs.
- Unused ports placed in VLAN `999` and administratively shut down.

VLANs `30` and `40` exist on `SW2`, and VLANs `10` and `20` exist on `SW3`, but those VLANs are intentionally pruned from the uplinks. Only the active VLANs plus native VLAN `99` are carried on each access uplink.

### Router (`R1-HOSPITAL`)

- Physical `G0/0` with no IP address and `no shutdown`.
- Four 802.1Q subinterfaces:
  - `G0/0.10` → `192.168.10.1/24`
  - `G0/0.20` → `192.168.20.1/24`
  - `G0/0.30` → `192.168.30.1/24`
  - `G0/0.40` → `192.168.40.1/24`
- DHCP excluded ranges `.1`–`.9` in each subnet.
- Four DHCP pools with a 7-day lease and the correct default router:
  - `ADMIN_POOL`, `RECEPTION_POOL`, `LAB_POOL`, `PATIENT_POOL`
- Four named extended ACLs applied **inbound** on the matching subinterface:
  - `ACL_VLAN10_IN` on `G0/0.10`
  - `ACL_VLAN20_IN` on `G0/0.20`
  - `ACL_VLAN30_IN` on `G0/0.30`
  - `ACL_VLAN40_IN` on `G0/0.40`
- ACL policy: all departments can reach Administration and Patient Services; Reception and Laboratory cannot reach each other; Administration can reach every department.

The ACLs include narrow DHCP permits for the local subnet and limited ICMP permits to each PC's own default gateway so DHCP and gateway pings continue to work. Every other unmatched packet is denied.

## Quick verification

```text
! On switches
show vlan brief
show interfaces trunk
show interfaces status
show running-config

! On the router
show ip interface brief
show ip route connected
show ip dhcp binding
show ip dhcp pool
show access-lists
show running-config
```

Expected outputs and test steps are in [`docs/03-implementation-guide.md`](../docs/03-implementation-guide.md) and [`docs/04-test-plan.md`](../docs/04-test-plan.md).

## Important notes

- The configurations were written for **Cisco Packet Tracer** device command sets (2911 and 2960-24TT). No real hardware should be configured from this lab without review.
- Do not add `switchport trunk encapsulation dot1q` on the 2960 switches; those models support 802.1Q trunking directly and may reject that command.
- Do not configure an IP address on `R1 G0/0` itself; all Layer 3 configuration belongs on the subinterfaces.
- If you add a server or another VLAN later, update the design document, all relevant configs and ACLs, and the test plan together.
