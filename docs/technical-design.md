

\# Technical Design Document



\## 1. Project Overview



Project: Multi-Site Enterprise Network Lab



This project implements a simulated enterprise network

connecting a headquarters and a branch office.



\## 2. Network Architecture



The network consists of two office locations connected

through primary and backup WAN links.



Each office contains an edge router, an access switch,

and separate VLANs for staff, guests, and management.



\## 3. Logical Network Topology



!\[Network Topology](../topology/logical-topology.jpg)



\## 4. Design Components



| Component | Technology |

|---|---|

| Network Segmentation | VLAN |

| Trunking | IEEE 802.1Q |

| Inter-VLAN Routing | Router-on-a-Stick |

| Dynamic Routing | OSPF Area 0 |

| IP Allocation | DHCP |

| Internet Access | NAT/PAT |

| Access Control | Extended ACL |

| Device Management | SSH |

| WAN Redundancy | OSPF Cost Manipulation |

| Switch Security | BPDU Guard and Port Security |



\## 5. Design Rationale



\### VLAN Segmentation



Separates staff, guest, and management traffic into

different broadcast domains.



\### Router-on-a-Stick



Provides inter-VLAN routing using a single physical

router interface with multiple subinterfaces.



\### OSPF



Provides dynamic route exchange between both offices

and supports automatic route recovery.



\### WAN Redundancy



Uses two WAN links with different OSPF costs.

The primary link is preferred during normal operation.



\### Network Security



Uses access control lists to restrict unauthorized

guest access and SSH for secure device administration.



\## 6. Supporting Documents



\- \[Network Requirements](requirements.md)

\- \[IP Addressing Plan](ip-addressing-plan.md)

\- \[Interface Mapping](interface-mapping.md)



\## 7. Design Limitations



\- The network uses simulated Cisco devices.

\- Each office has a single router and switch.

\- WAN link redundancy does not eliminate all single

&#x20; points of failure.

\- Production-level performance and availability

&#x20; are outside the scope of this project.



\## 8. Implementation Status



\- Week 1: Network fundamentals

\- Week 2: Dynamic routing, security, and WAN failover



Implementation and testing results will be updated

as the project progresses.



