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





\## Day 3 - VLAN, Trunk and Switch Security Verification



\### Objective



Verify VLAN segmentation, access port assignments,

802.1Q trunk configuration, management interfaces,

and basic switch port security at both office locations.



\### Test Results



| Test ID | Device | Verification | Actual Result | Status |

|---|---|---|---|---|

| D03-01 | HQ-SW1 | VLAN assignment | VLANs 10, 20, 99, 999 correctly assigned | PASS |

| D03-02 | BR-SW1 | VLAN assignment | VLANs 10, 20, 99, 999 correctly assigned | PASS |

| D03-03 | HQ-SW1 | Trunk configuration | Gi0/1 trunking, native VLAN 999 | PASS |

| D03-04 | BR-SW1 | Trunk configuration | Gi0/1 trunking, native VLAN 999 | PASS |

| D03-05 | HQ-SW1 | Switch port status | Active ports connected, unallocated ports disabled | PASS |

| D03-06 | BR-SW1 | Switch port status | Active ports connected, unallocated ports disabled | PASS |

| D03-07 | HQ-SW1 | Management SVI | 10.10.99.2, up/up | PASS |

| D03-08 | BR-SW1 | Management SVI | 10.20.99.2, up/up | PASS |

| D03-09 | HQ-SW1 | Port security status | Enabled, Secure-up, Restrict, maximum 1 MAC | PASS |

| D03-10 | BR-SW1 | Port security status | Enabled, Secure-up, Restrict, maximum 1 MAC | PASS |



\### Evidence



\#### Headquarters



\- \[VLAN Verification](evidence/day03-hq-vlan.png)

\- \[Trunk Verification](evidence/day03-hq-trunk.png)

\- \[Switch Port Status](evidence/day03-hq-switch-ports.png)

\- \[Management SVI](evidence/day03-hq-management-ip.png)

\- \[Port Security](evidence/day03-hq-port-security.png)



\#### Branch Office



\- \[VLAN Verification](evidence/day03-br-vlan.png)

\- \[Trunk Verification](evidence/day03-br-trunk.png)

\- \[Switch Port Status](evidence/day03-br-switch-ports.png)

\- \[Management SVI](evidence/day03-br-management-ip.png)

\- \[Port Security](evidence/day03-br-port-security.png)



\### Observations



\- All planned VLANs are active on both switches.

\- Access port assignments match the network design.

\- Both uplink interfaces operate in 802.1Q trunk mode.

\- Native VLAN 999 is configured on both switch trunks.

\- Allowed VLANs are restricted to 10, 20, 99, and 999.

\- Unallocated interfaces are administratively disabled.

\- Management SVIs are operational at both locations.

\- Port security is enabled on FastEthernet0/1.

\- No security violations have been recorded.

\- No secure MAC addresses have been learned yet.



\### Test Summary



\- Total tests: 10

\- Passed: 10

\- Failed: 0

\- Pass rate: 100%



\### Pending Validation



\- PortFast and BPDU Guard verification.

\- Sticky MAC address learning.

\- Unauthorized MAC address violation testing.

\- Management IP reachability.

\- Inter-VLAN routing.

\- End-to-end connectivity.



The switch-side configuration verification is complete.

Functional connectivity and security enforcement will

be validated in subsequent implementation stages.



\## Day 4 - Inter-VLAN Routing Verification



\### Objective



Verify Router-on-a-Stick configuration, IPv4 addressing,

default gateway connectivity, inter-VLAN communication,

management access, and ARP/ICMP packet behavior.



\### Test Results



| Test ID | Device | Verification | Actual Result | Status |

|---|---|---|---|---|

| D04-01 | HQ-R1 | Router subinterfaces | All configured subinterfaces up/up | PASS |

| D04-02 | BR-R1 | Router subinterfaces | All configured subinterfaces up/up | PASS |

| D04-03 | HQ-R1 | Routing table | Three connected VLAN networks | PASS |

| D04-04 | BR-R1 | Routing table | Three connected VLAN networks | PASS |

| D04-05 | HQ-Staff | Default gateway | 0% packet loss | PASS |

| D04-06 | HQ-Guest | Default gateway | 0% packet loss | PASS |

| D04-07 | HQ-Admin | Default gateway | 0% packet loss | PASS |

| D04-08 | BR-Staff | Default gateway | 0% packet loss | PASS |

| D04-09 | BR-Guest | Default gateway | 0% packet loss | PASS |

| D04-10 | BR-Admin | Default gateway | 0% packet loss | PASS |

| D04-11 | HQ-Staff | Inter-VLAN routing | Ping and traceroute successful | PASS |

| D04-12 | BR-Staff | Inter-VLAN routing | Ping and traceroute successful | PASS |

| D04-13 | HQ-Admin | Management SVI | Initial 25% packet loss | RETEST |

| D04-14 | BR-Admin | Management SVI | Initial 25% packet loss | RETEST |

| D04-15 | HQ-Staff | ARP analysis | Gateway MAC resolution verified | PASS |

| D04-16 | HQ-R1 | ICMP analysis | Layer 2 header changes verified | PASS |

| D04-17 | HQ Network | Packet simulation | ICMP communication successful | PASS |



\### Evidence



\- \[HQ Router Interfaces](evidence/day04-hq-router-interfaces.png)

\- \[Branch Router Interfaces](evidence/day04-br-router-interfaces.png)

\- \[HQ Routing Table](evidence/day04-hq-routing-table.png)

\- \[Branch Routing Table](evidence/day04-br-routing-table.png)

\- \[HQ Staff Gateway](evidence/day04-hq-staff-gateway.png)

\- \[HQ Guest Gateway](evidence/day04-hq-guest-gateway.png)

\- \[HQ Admin Gateway](evidence/day04-hq-admin-gateway.png)

\- \[Branch Staff Gateway](evidence/day04-br-staff-gateway.png)

\- \[Branch Guest Gateway](evidence/day04-br-guest-gateway.png)

\- \[Branch Admin Gateway](evidence/day04-br-admin-gateway.png)

\- \[HQ Inter-VLAN Routing](evidence/day04-hq-intervlan.png)

\- \[Branch Inter-VLAN Routing](evidence/day04-br-intervlan.png)

\- \[HQ Management SVI](evidence/day04-hq-management-ping.png)

\- \[Branch Management SVI](evidence/day04-br-management-ping.png)

\- \[ARP Analysis](evidence/day04-arp-analysis.png)

\- \[ICMP Analysis](evidence/day04-icmp-analysis.png)

\- \[Packet Simulation](evidence/day04-simulation.png)



\### Observations



\- All six PCs use the correct /24 subnet mask.

\- All default gateways are reachable.

\- Inter-VLAN routing operates successfully at both sites.

\- Traceroute confirms traffic forwarding through the routers.

\- ARP resolves the default gateway MAC address.

\- The router rewrites Layer 2 headers during forwarding.

\- Initial management SVI tests experienced one timeout.

\- Inter-site connectivity is outside the scope of Day 4.



\### Troubleshooting



An incorrect subnet mask was identified on all six PCs.



The issue was corrected and connectivity was retested.



See \[INC-001](../troubleshooting/INC-001-incorrect-subnet-mask.md).



\### Summary



\- Total tests: 17

\- Passed: 15

\- Pending retest confirmation: 2



