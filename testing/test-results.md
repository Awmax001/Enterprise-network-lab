

\# Network Test Results



\## Day 2 - Physical Connectivity Verification



\### Test Environment



\- Cisco Packet Tracer

\- Cisco 2911 Routers

\- Cisco 2960 Switches

\- HWIC-2T Serial Modules



\### Test Results



| Test ID | Device | Verification | Expected Result | Actual Result | Status |

|---|---|---|---|---|---|

| D02-01 | HQ-R1 | Interface status | G0/0 up/up | G0/0 up/up | PASS |

| D02-02 | BR-R1 | Interface status | G0/0 up/up | G0/0 up/up | PASS |

| D02-03 | HQ-R1 | CDP discovery | HQ-SW1 detected | HQ-SW1 detected | PASS |

| D02-04 | BR-R1 | CDP discovery | BR-SW1 detected | BR-SW1 detected | PASS |

| D02-05 | HQ-SW1 | Switch port status | Fa0/1, Fa0/9, Fa0/17, Gi0/1 connected | All expected ports connected | PASS |

| D02-06 | BR-SW1 | Switch port status | Fa0/1, Fa0/9, Fa0/17, Gi0/1 connected | All expected ports connected | PASS |



\### Evidence



\- \[HQ Router Interface Status](evidence/day02-hq-interface-status.png)

\- \[HQ Router CDP Neighbors](evidence/day02-hq-cdp-neighbors.png)

\- \[HQ Switch Port Status](evidence/day02-hq-switch-ports.png)

\- \[BR Router Interface Status](evidence/day02-br-interface-status.png)

\- \[BR Router CDP Neighbors](evidence/day02-br-cdp-neighbors.png)

\- \[BR Switch Port Status](evidence/day02-br-switch-ports.png)



\### Observations



\- Both router-to-switch connections are operational.

\- CDP confirms the expected neighboring switches.

\- Connected switch ports match the interface mapping.

\- Both routers recognize the installed serial interfaces.

\- WAN interfaces remain administratively disabled.

\- VLAN segmentation and IP addressing have not yet

&#x20; been implemented.



\### Summary



\- Total tests: 6

\- Passed: 6

\- Failed: 0

\- Pass rate: 100%



Physical LAN connectivity verification is complete.

WAN connectivity and Layer 3 communication will be

validated in subsequent implementation stages.



