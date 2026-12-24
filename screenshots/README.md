# Screenshots and Verification Evidence

Store screenshots from the **final, tested** Packet Tracer file in this folder. Create the subfolders when you add evidence:

```text
screenshots/
├── switches/           # show vlan brief, show interfaces trunk, show interfaces status
├── routing/            # show ip interface brief, show ip route connected, show running-config (G0/0 stanzas)
├── services-security/  # show ip dhcp binding/pool, show access-lists before/after, failed pings
├── testing/            # PC IP Configuration, ipconfig, T07–T10 pings, tracert/simulation
└── final/              # reopened .pkt after T12, final topology, final sign-off evidence
```

## Naming rules

- Use lowercase letters, numbers, and hyphens: `sw1-show-vlan-brief.png`, `t09-admin-pc1-to-patient-pc1-pass.png`, `t10-reception-to-lab-fail.png`.
- Include the test ID where applicable.
- Use PNG format.
- Keep each screenshot readable at the size it will appear in the report.

## What makes a good screenshot

- Capture the **whole relevant window**, including the device name and the command or ping output. A cropped output with no device context is weak evidence.
- Show the actual IP addresses used in the test. Do not edit or fabricate screenshots.
- For a failed ping, show the source PC window and the destination IP in the command. Record the exact result message.
- For ACL counters, capture both the "before T10" and "after T10" views.
- Re-take screenshots if the topology or configurations change after the first capture.
- Reference each screenshot by figure number and file name in the final report (see `docs/06-report-template.md`).

## Evidence index

Track the final files here or in `tests/test-results-template.md`:

| Test ID | Description | File | Tester | Date |
| --- | --- | --- | --- | --- |
| T01 | Full topology after convergence | `screenshots/testing/...` | | |
| T02 | SW1/SW2/SW3 `show vlan brief` | `screenshots/switches/...` | | |
| T03 | SW1/SW2/SW3 `show interfaces trunk` | `screenshots/switches/...` | | |
| T04 | Switch `show interfaces status` for unused ports | `screenshots/switches/...` | | |
| T05 | R1 `show ip interface brief` and `show ip route connected` | `screenshots/routing/...` | | |
| T06 | R1 DHCP binding/pool and PC leases | `screenshots/services-security/...` | | |
| T07–T09 | Successful intra-VLAN, gateway, and authorized pings | `screenshots/testing/...` | | |
| T10 | Failed Reception ↔ Laboratory pings | `screenshots/testing/...` | | |
| T11 | ACL counters before and after T10 | `screenshots/services-security/...` | | |
| T12 | Reopened `.pkt` and post-reopen tests | `screenshots/final/...` | | |
| T13 | Optional tracert/simulation evidence | `screenshots/testing/...` | | |
