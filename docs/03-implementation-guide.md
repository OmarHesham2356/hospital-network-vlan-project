# Implementation and Integration Guide

This guide takes the team from a blank Packet Tracer file to a tested, saved hospital network. Follow the steps in order and record checkpoints as you go.

**Before you start:** read [`02-network-design.md`](02-network-design.md) and confirm that every member has the same Packet Tracer version. Do not change VLAN IDs, IP addresses, port numbers, or ACL rules without team agreement.

## 1. Prepare the repository

```text
git clone https://github.com/OmarHesham2356/hospital-network-vlan-project.git
cd hospital-network-vlan-project
```

Create a branch for integration work, for example:

```text
git switch -c integration/network-build
```

If multiple members are working at once, each member should use a separate branch and open a pull request. Yahia Hany (M1) owns merges into `main`. Always `git pull` before starting a new work session.

## 2. Build the physical topology in Packet Tracer

Follow [`packet-tracer/README.md`](../packet-tracer/README.md) for the full instructions. Summary:

1. Create a new blank Packet Tracer file.
2. Place `R1-HOSPITAL` (2911), `SW1-CORE` (2960-24TT), `SW2-ACCESS` (2960-24TT), `SW3-ACCESS` (2960-24TT), and the eight PCs.
3. Rename every device with its exact display name.
4. Connect all 11 links from the cabling table, choosing exact ports.
5. Wait for the switch-to-switch link lights to turn green (or use Fast Forward Time).
6. Save the file as `packet-tracer/Hospital-Network-VLAN.pkt`.

### Checkpoint 0 — Physical build

- [ ] 12 devices are present with exact names.
- [ ] 11 links exist and use the correct ports.
- [ ] `SW1 ↔ SW2` and `SW1 ↔ SW3` links are green.
- [ ] No device has been configured yet.

> At this point the router-facing trunk will not be active: a Cisco router's interfaces are administratively down until configured with `no shutdown`. That is expected.

## 3. Apply the device configurations

The complete scripts are in [`configs/`](../configs/README.md). Apply them in this order:

1. [`SW1-CORE.cfg`](../configs/SW1-CORE.cfg)
2. [`SW2-ACCESS.cfg`](../configs/SW2-ACCESS.cfg)
3. [`SW3-ACCESS.cfg`](../configs/SW3-ACCESS.cfg)
4. [`R1-HOSPITAL.cfg`](../configs/R1-HOSPITAL.cfg)

### 3.1 Paste procedure for each device

1. Open the device and select the **CLI** tab.
2. Press **Enter** until you see `Switch>` or `Router>`. If you see `Would you like to enter the initial configuration dialog? [yes/no]:`, type `no` and press **Enter**.
3. Type `enable` and press **Enter**.
4. Type `configure terminal` and press **Enter**.
5. Open the matching `.cfg` file, select all text, copy it, and paste it into the CLI.
6. Wait until the script finishes and the prompt returns to `<hostname>#`.
7. Confirm `write memory` completed with `[OK]`.

If the paste is interrupted or lines are missed, paste the file in sections and compare `show running-config` with the `.cfg` file.

> **Console login:** After pasting any device configuration, console access uses username `admin` and password `HospitalLabAdmin`. If prompted for an enable secret, it is `HospitalLabEnable`. These are lab-only credentials.

### 3.2 Checkpoint 1 — Layer 2 (after configuring `SW1`, `SW2`, and `SW3`)

On each switch, run:

```text
show vlan brief
show interfaces trunk
show interfaces status
```

Expected VLANs on **every** switch:

| VLAN | Name | Expected access ports after full Layer 2 configuration |
| --- | --- | --- |
| 1 | `default` | None (all unused ports moved to VLAN 999) |
| 10 | `ADMINISTRATION` | `SW2`: `Fa0/1`–`Fa0/2` |
| 20 | `RECEPTION` | `SW2`: `Fa0/3`–`Fa0/4` |
| 30 | `LABORATORY` | `SW3`: `Fa0/1`–`Fa0/2` |
| 40 | `PATIENT_SERVICES` | `SW3`: `Fa0/3`–`Fa0/4` |
| 99 | `NATIVE_UNUSED` | None |
| 999 | `BLACKHOLE` | All unused access ports |

Trunk-port membership does **not** appear in `show vlan brief`; use `show interfaces trunk` for trunks.

Expected trunk state at this checkpoint (before `R1` is configured):

| Device | Port | Native VLAN | Allowed VLANs | State at this checkpoint |
| --- | --- | --- | --- | --- |
| `SW1-CORE` | `G0/2` | 99 | `10,20,99` | Trunking, up |
| `SW1-CORE` | `Fa0/24` | 99 | `30,40,99` | Trunking, up (100 Mbps) |
| `SW2-ACCESS` | `G0/1` | 99 | `10,20,99` | Trunking, up |
| `SW3-ACCESS` | `G0/1` | 99 | `30,40,99` | Trunking, up |
| `SW1-CORE` | `G0/1` | 99 | `10,20,30,40,99` | Configured, but not yet trunking because `R1` is still down |

Expected access-port state:

- `SW2`: `Fa0/1`–`Fa0/2` in VLAN 10 connected; `Fa0/3`–`Fa0/4` in VLAN 20 connected; `Fa0/5`–`Fa0/24` disabled and in VLAN 999; `G0/2` disabled and in VLAN 999.
- `SW3`: `Fa0/1`–`Fa0/2` in VLAN 30 connected; `Fa0/3`–`Fa0/4` in VLAN 40 connected; `Fa0/5`–`Fa0/24` disabled and in VLAN 999; `G0/2` disabled and in VLAN 999.
- `SW1`: `Fa0/1`–`Fa0/23` disabled and in VLAN 999; `G0/1`, `G0/2`, and `Fa0/24` are trunks.

`SW1 Fa0/24` is the trunk to `SW3-ACCESS`; it negotiates at 100 Mbps because the 2960-24TT has only two Gigabit ports (`G0/1` and `G0/2`).

**Do not continue to DHCP tests yet.** `R1` is still unconfigured.

### 3.3 Checkpoint 2 — Router (after configuring `R1-HOSPITAL`)

Paste `R1-HOSPITAL.cfg`, then run:

```text
show ip interface brief
show ip route connected
show access-lists
show ip dhcp pool
show interfaces trunk
```

Expected `show ip interface brief` highlights:

| Interface | Expected IP address | Status / Protocol |
| --- | --- | --- |
| `G0/0` | unassigned | up / up |
| `G0/0.10` | 192.168.10.1 | up / up |
| `G0/0.20` | 192.168.20.1 | up / up |
| `G0/0.30` | 192.168.30.1 | up / up |
| `G0/0.40` | 192.168.40.1 | up / up |
| `G0/1`, `G0/2` | unassigned | administratively down / down |

Expected `show ip route connected` includes:

```text
C    192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
C    192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
C    192.168.30.0/24 is directly connected, GigabitEthernet0/0.30
C    192.168.40.0/24 is directly connected, GigabitEthernet0/0.40
```

Now re-check `SW1-CORE`:

```text
show interfaces trunk
```

`SW1-CORE G0/1` should now appear as trunking, with native VLAN 99 and allowed VLANs `10,20,30,40,99`.

Expected DHCP pools in `show ip dhcp pool`:

| Pool | Network | Default router | Lease |
| --- | --- | --- | --- |
| `ADMIN_POOL` | 192.168.10.0/24 | 192.168.10.1 | 7 days |
| `RECEPTION_POOL` | 192.168.20.0/24 | 192.168.20.1 | 7 days |
| `LAB_POOL` | 192.168.30.0/24 | 192.168.30.1 | 7 days |
| `PATIENT_POOL` | 192.168.40.0/24 | 192.168.40.1 | 7 days |

Expected ACLs: `ACL_VLAN10_IN`, `ACL_VLAN20_IN`, `ACL_VLAN30_IN`, and `ACL_VLAN40_IN` exist, with no unexpected match counts before tests begin (some DHCP matches may appear once PCs request addresses).

`show ip dhcp binding` lists only PCs that have successfully requested a lease. After all eight PCs are set to DHCP in the next section, it should show eight valid bindings.

**Checkpoint 2 passed when:** all four subinterfaces are up with correct addresses, all five expected trunks are visible, the four pools exist, and all four ACLs are defined.

## 4. Configure the end devices

For each of the eight PCs:

1. Open the PC and go to **Desktop → IP Configuration**.
2. Select **DHCP**.
3. Wait a few seconds for the address to appear. Use Fast Forward Time if necessary.
4. Record the IP address, subnet mask, and default gateway.

Expected values:

| PC | Department / VLAN | Expected subnet | Expected mask | Expected gateway | Expected first lease |
| --- | --- | --- | --- | --- | --- |
| `Admin-PC1`, `Admin-PC2` | Administration / 10 | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | `.10` and `.11` |
| `Reception-PC1`, `Reception-PC2` | Reception / 20 | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | `.10` and `.11` |
| `Lab-PC1`, `Lab-PC2` | Laboratory / 30 | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | `.10` and `.11` |
| `Patient-PC1`, `Patient-PC2` | Patient Services / 40 | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | `.10` and `.11` |

The allocation order between PC1 and PC2 can vary; what matters is that both PCs are in the correct subnet with the correct gateway.

### Checkpoint 3 — DHCP

On `R1-HOSPITAL`:

```text
show ip dhcp binding
show ip dhcp pool
```

Expected:

- Eight bindings, two in each of the four subnets.
- No lease is in the excluded `.1`–`.9` range.
- All leases use the correct gateway for their subnet.

On a PC command prompt, run:

```text
ipconfig
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.30.1
ping 192.168.40.1
```

Each PC should be able to ping **its own** default gateway. If a first ping fails, try again once; the first packet may be lost while ARP resolves.

> Pinging another department's gateway tests ACL policy, not just routing. For example, Reception to Laboratory gateway `192.168.30.1` should fail, while Reception to its own `192.168.20.1` should succeed.

**Checkpoint 3 passed when:** all eight PCs have a valid DHCP lease and every PC can ping its own gateway.

## 5. Verify routing and ACLs

Use the test plan in [`04-test-plan.md`](04-test-plan.md) for the full test matrix. At minimum, confirm these headline results before proceeding:

| Test | Expected result |
| --- | --- |
| `Admin-PC1` → `Admin-PC2` | Success (same VLAN 10) |
| `Admin-PC1` → `Reception-PC1` | Success (authorized inter-VLAN) |
| `Admin-PC1` → `Lab-PC1` | Success (authorized inter-VLAN) |
| `Admin-PC1` → `Patient-PC1` | Success (authorized inter-VLAN) |
| `Reception-PC1` → `Patient-PC1` | Success (authorized inter-VLAN) |
| `Lab-PC1` → `Patient-PC1` | Success (authorized inter-VLAN) |
| `Reception-PC1` → `Lab-PC1` | **Fail** (blocked by `ACL_VLAN20_IN`) |
| `Lab-PC1` → `Reception-PC1` | **Fail** (blocked by `ACL_VLAN30_IN`) |

After the two blocked tests, run on `R1-HOSPITAL`:

```text
show access-lists
```

- `ACL_VLAN20_IN` should show an increasing match count on the line `deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255` and/or the final `deny ip any any`.
- `ACL_VLAN30_IN` should show an increasing match count on the line `deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255` and/or the final `deny ip any any`.

Record the actual counts and capture screenshots. Packet Tracer probe packets (ICMP echo, traceroute probes) may hit either the specific deny line or the final deny line, depending on the probe type and how many packets are sent; any increment on a deny line after the blocked test confirms the ACL is filtering.

### Checkpoint 4 — Filtering works

- [ ] All authorized inter-VLAN tests succeed in both directions.
- [ ] Reception → Laboratory fails and increments `ACL_VLAN20_IN` deny counters.
- [ ] Laboratory → Reception fails and increments `ACL_VLAN30_IN` deny counters.
- [ ] PCs in the same department can ping each other.
- [ ] Every PC can ping its own gateway.
- [ ] All PCs still have valid DHCP leases after testing.

## 6. Save and verify persistence

1. On every device, run `write memory` if you made changes after the initial paste.
2. In Packet Tracer, use **File → Save** (not Save As to a different folder).
3. Close the `.pkt` file completely.
4. Reopen `packet-tracer/Hospital-Network-VLAN.pkt`.
5. Wait for links to converge, then re-run the headline tests and `show` commands.

**Checkpoint 5 — Persistence passed when:** the reopened file still has all configurations, all PCs still have leases, authorized pings still work, blocked pings still fail, and all interfaces are in the expected state.

If anything is lost on reopen, a configuration was not saved. Reapply or copy the missing section, run `write memory` on that device, and save the `.pkt` again.

## 7. Troubleshooting

| Symptom | Likely cause | What to check and fix |
| --- | --- | --- |
| `SW1 G0/1` is not listed in `show interfaces trunk` before `R1` is configured | Router interfaces are administratively down by default | Apply `no shutdown` on `R1 G0/0`. Re-check after the router configuration is applied. |
| Switch-to-switch trunk does not come up | Wrong port, cable, or only one end configured as trunk | `show interfaces status`, `show interfaces trunk`, and the relevant uplink stanza (`GigabitEthernet0/1`, `GigabitEthernet0/2`, or `FastEthernet0/24`) in `show running-config`. Verify the cabling table and that both ends have `switchport mode trunk`. |
| Trunk is up but expects the wrong VLANs or native VLAN | Typo in `allowed vlan` or native VLAN mismatch | Compare `show interfaces trunk` on both ends with the trunk plan. Native VLAN must be `99` on every trunk. |
| PC gets `169.254.x.x` or no address | Access port in wrong VLAN, VLAN missing from trunk, DHCP problem, or ACL blocking DHCP | Check `show vlan brief` on the access switch, `show interfaces trunk` on both ends, `show ip dhcp binding` and `show ip dhcp pool` on `R1`, and `show access-lists` for DHCP permit matches. Set the PC back to DHCP or toggle Static → DHCP. |
| PC gets an address from the wrong subnet | Access port assigned to wrong VLAN | `show vlan brief`, and check the port's stanza in `show running-config`; correct `switchport access vlan`. |
| PC can ping its own VLAN but not its gateway | ACL missing the gateway ICMP permit, or router interface down | `show ip interface brief`, `show access-lists`, and the subinterface stanza in `show running-config`. The ACL must include `permit icmp <subnet> host <gateway>`. |
| All inter-VLAN pings fail | Subinterface encapsulation or IP wrong, trunk VLAN not allowed, PC gateway wrong | `show ip interface brief`, `show running-config` (check `G0/0` and subinterfaces), `show interfaces trunk`, and `ipconfig` on the PC. The VLAN ID in `encapsulation dot1Q` must match the VLAN. |
| An allowed flow works one way but not the other | Destination department's ACL lacks the return permit | Remember the ACLs are stateless. Both the source and destination ACLs must permit the pair. Check `ACL_VLAN10_IN` through `ACL_VLAN40_IN`. |
| ACL is not filtering anything | ACL applied to wrong subinterface/direction, or not applied | The matching subinterface stanza in `show running-config` must show `ip access-group ACL_VLANxx_IN in`. Check the exact subinterface number. |
| A blocked ping unexpectedly succeeds | PCs in same VLAN, wrong test addresses, or ACL rule missing | Verify the two PCs are in different VLANs using `ipconfig`. Confirm the specific `deny` rule exists and appears before broader permits in `show access-lists`. |
| First ping fails, later pings succeed | Normal ARP resolution delay | Retry the ping. Record the steady-state result. |
| ACL counters do not increase | Traffic is not reaching that subinterface, ACL is applied elsewhere, or test was run from the wrong PC | Verify source PC IP and VLAN, rerun the test, then `show access-lists`. |
| `% Invalid input detected` while pasting | Wrong CLI mode or unsupported command for the model | Make sure you are in global configuration mode. Re-copy the matching file. Do not add `switchport trunk encapsulation dot1q` on 2960 switches. The 2960-24TT has only `G0/1`–`G0/2`; the third core trunk is `Fa0/24`, so there is no `G0/3` or `G0/4`. |
| Can't log back into console | `login local` is active | Use `admin` / `HospitalLabAdmin`. Wait for the `Username:` prompt and type carefully. |
| `.pkt` won't open on a teammate's PC | Packet Tracer version mismatch | Use the same version across the team, or open/save in the teammate's version. Record the version in the report. |
| Unused ports are still up or in VLAN 1 | Switch script not fully applied | Compare `show running-config` with the switch `.cfg`; reapply the unused-port section and `write memory`. |

## 8. Integration and completion checklist

Use this as the team's gate review. Yahia Hany (M1) signs off after each gate.

### Gate 0 — Repository and roles

- [ ] Every member has cloned the repository.
- [ ] Every member knows their role and has read `docs/02-network-design.md`.
- [ ] One person (Yahia Hany, M1) owns merges to `main`.

### Gate 1 — Physical and Layer 2

- [ ] Topology matches `docs/02-network-design.md` exactly.
- [ ] All 11 links are connected to the correct ports.
- [ ] All VLANs exist on all switches.
- [ ] Access ports are assigned correctly.
- [ ] Trunks are up with the correct native and allowed VLANs.
- [ ] Unused ports are shut down and in VLAN 999.
- [ ] Evidence captured for `show vlan brief`, `show interfaces trunk`, and `show interfaces status`.

### Gate 2 — Routing and DHCP

- [ ] `R1 G0/0` is up/up with no IP address.
- [ ] `G0/0.10`–`G0/0.40` are up/up with the correct encapsulation and IP addresses.
- [ ] Connected routes exist for all four subnets.
- [ ] All four pools exist with correct network, mask, gateway, and lease.
- [ ] `.1`–`.9` are excluded in every subnet.
- [ ] All eight PCs have leases from the correct subnet.
- [ ] `show ip dhcp binding` shows eight valid leases.
- [ ] Every PC can ping its own gateway.
- [ ] Evidence captured for `show ip interface brief`, `show ip route connected`, `show ip dhcp binding`, PC IP Configuration windows, and gateway pings.

The ACLs are loaded together with the router configuration, so do not be surprised if unauthorized pings are already failing during this gate. That is expected; formal ACL testing happens at Gate 3.

### Gate 3 — ACLs and full testing

- [ ] All authorized flows in `docs/04-test-plan.md` pass.
- [ ] Reception ↔ Laboratory fails in both directions.
- [ ] ACL deny counters increase after blocked tests.
- [ ] Same-VLAN pings pass for all four departments.
- [ ] `tests/test-results-template.md` is completed with actual results and tester names.
- [ ] Screenshots are captured and committed under `screenshots/`.

### Gate 4 — Final submission

- [ ] `write memory` has been run on all four devices.
- [ ] `packet-tracer/Hospital-Network-VLAN.pkt` is saved, closed, reopened, and retested.
- [ ] The `.pkt`, screenshots, completed test results, report, and presentation are pushed to GitHub.
- [ ] All members can explain the topology, VLANs, trunks, router subinterfaces, DHCP, and ACL policy.
- [ ] All 14 project completion checklist items in the README are checked with evidence.

## 9. Optional hardening and extensions

These are **not required** for the 14-item checklist. Add them only after the baseline works, and only with Yahia Hany's (M1) approval and a design update.

- Access-port `spanning-tree portfast` and `spanning-tree bpduguard enable` on PC ports.
- Port security on access ports (for example, sticky MAC with a maximum of one MAC address).
- SSH management on `R1` (RSA keys, local user, `transport input ssh`).
- A dedicated management VLAN and switch SVIs with `ip default-gateway`.
- A shared hospital server (for example, DHCP/DNS/HTTP) on its own VLAN, with new ACL rules and tests.
- Redundant links or a second core switch with HSRP/VRRP (well beyond the current scope).

If an extension changes any VLAN, subnet, port, or ACL, update [`02-network-design.md`](02-network-design.md), the `.cfg` files, and [`04-test-plan.md`](04-test-plan.md) in the same pull request.
