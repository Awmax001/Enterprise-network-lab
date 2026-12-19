\# Network Device Configurations



\## Implementation Status



Week 1 - Day 3: VLAN, Trunk and Switch Security



\## Device Inventory



| Device | Model | Role | Configuration |

|---|---|---|---|

| HQ-R1 | Cisco 2911 | Headquarters Router | \[Configuration](HQ-R1.txt) |

| BR-R1 | Cisco 2911 | Branch Router | \[Configuration](BR-R1.txt) |

| ISP-R1 | Cisco 2911 | ISP Router | \[Configuration](ISP-R1.txt) |

| HQ-SW1 | Cisco 2960 | Headquarters Switch | \[Configuration](HQ-SW1.txt) |

| BR-SW1 | Cisco 2960 | Branch Switch | \[Configuration](BR-SW1.txt) |



\## Implemented Features



\- Basic device configuration

\- Interface descriptions

\- VLAN segmentation

\- Access port configuration

\- IEEE 802.1Q trunking

\- Native VLAN configuration

\- Allowed VLAN restriction

\- Management SVI

\- Spanning Tree PortFast

\- BPDU Guard configuration

\- Sticky MAC address configuration

\- Port security with restrict violation mode

\- Unallocated port shutdown



\## VLAN Assignment



| VLAN ID | Name | Interfaces |

|---|---|---|

| 10 | STAFF | Fa0/1-8 |

| 20 | GUEST | Fa0/9-16 |

| 99 | MANAGEMENT | Fa0/17 |

| 999 | NATIVE-UNUSED | Fa0/18-24, Gi0/2 |



\## Management IP Addressing



| Device | IP Address | Default Gateway |

|---|---|---|

| HQ-SW1 | 10.10.99.2/24 | 10.10.99.1 |

| BR-SW1 | 10.20.99.2/24 | 10.20.99.1 |



\## Trunk Configuration



\- Interface: GigabitEthernet0/1

\- Encapsulation: IEEE 802.1Q

\- Native VLAN: 999

\- Allowed VLANs: 10, 20, 99, 999



\## Port Security Policy



\- Interface: FastEthernet0/1

\- Maximum MAC addresses: 1

\- MAC learning: Sticky

\- Violation mode: Restrict



\## Verification Commands



\- show vlan brief

\- show interfaces trunk

\- show interfaces status

\- show ip interface brief

\- show port-security interface fastEthernet0/1

\- show spanning-tree interface fastEthernet0/1 detail

\- show running-config



\## Pending Implementation



\- Router-on-a-Stick

\- Inter-VLAN Routing

\- DHCP

\- WAN Connectivity

\- OSPF

\- WAN Failover

\- NAT/PAT

\- Access Control Lists

\- SSH Remote Management



\## Test Results



See \[Network Test Results](../testing/test-results.md).



\## Notes



These files contain documented Cisco IOS configuration

commands for reproducing the network lab.



They are not raw running-config exports.



Functional connectivity and security enforcement

require further testing.



Simulation Environment: Cisco Packet Tracer.



\## Day 4 - Inter-VLAN Routing



Router-on-a-Stick was implemented at both office locations

using IEEE 802.1Q subinterfaces.



\### Gateway Configuration



| VLAN | Purpose | HQ Gateway | Branch Gateway |

|---|---|---|---|

| 10 | Staff | 10.10.10.1/24 | 10.20.10.1/24 |

| 20 | Guest | 10.10.20.1/24 | 10.20.20.1/24 |

| 99 | Management | 10.10.99.1/24 | 10.20.99.1/24 |

| 999 | Native VLAN | No IP | No IP |



\### Implemented Features



\- Router-on-a-Stick architecture

\- IEEE 802.1Q encapsulation

\- VLAN-specific default gateways

\- Native VLAN configuration

\- Inter-VLAN communication

\- Static IPv4 addressing



\### Verification Commands



\- show ip interface brief

\- show ip route

\- show running-config

\- ping

\- tracert



\### Current Limitations



\- DHCP has not been implemented.

\- WAN connectivity has not been configured.

\- OSPF routing has not been implemented.

\- Inter-VLAN access control will be implemented later.



