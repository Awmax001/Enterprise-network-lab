
# Technical Design Document

## 1. Project Overview

Project: Multi-Site Enterprise Network Lab

This project implements a simulated enterprise network
connecting a headquarters and a branch office.

## 2. Network Architecture

The network consists of two office locations connected
through primary and backup WAN links.

Each office contains an edge router, an access switch,
and separate VLANs for staff, guests, and management.

## 3. Logical Network Topology

![Week 1 logical topology (historical)](../testing/evidence/Week%201/Day6/day06-topology.png)

The current architecture is summarized in the [repository README](../README.md).
Final Day 14 topology is owner-reported; the intended capture is
`testing/evidence/Week 2/Day14/day14-final-topology.png`.

## 4. Design Components

| Component | Technology |
|---|---|
| Network Segmentation | VLAN |
| Trunking | IEEE 802.1Q |
| Inter-VLAN Routing | Router-on-a-Stick |
| Dynamic Routing | OSPF Area 0 |
| IP Allocation | DHCP |
| Simulated name resolution and website | DNS A record / HTTP |
| Internet Access | NAT/PAT |
| Access Control | Extended ACL |
| Device Management | SSH |
| WAN Redundancy | OSPF Cost Manipulation |
| Switch Security | BPDU Guard and Port Security |

## 5. Design Rationale

### VLAN Segmentation

Separates staff, guest, and management traffic into
different broadcast domains.

### Router-on-a-Stick

Provides inter-VLAN routing using a single physical
router interface with multiple subinterfaces.

### OSPF

Provides dynamic route exchange between both offices
and supports dynamic route recovery. Automatic backup failover
was demonstrated, but automatic return to primary is not reliably
verified in this lab (INC-002).

### WAN Redundancy

Uses two WAN links with different OSPF costs.
The primary link is preferred during normal operation.

### Network Security

Uses access control lists to restrict unauthorized
guest access and SSH for secure device administration. Guest ACLs
permit DHCP, local gateway ICMP and external traffic while denying
internal networks and ISP transit addresses. VTY access is restricted
to the two designated Admin addresses. Port security restrict mode
is verified; BPDU Guard enforcement is not conclusively demonstrated.

### Simulated DNS and HTTP

PUBLIC-SERVER (198.51.100.10) hosts an A record for
`www.enterprise.test` and the default Packet Tracer HTTP page.
All four local DHCP pools advertise this server as DNS. No real
Internet services or HTTPS are implied.

## 6. Supporting Documents

- [Network Requirements](requirements.md)
- [IP Addressing Plan](ip-addressing-plan.md)
- [Interface Mapping](interface-mapping.md)

## 7. Design Limitations

- The network uses simulated Cisco devices.
- Each office has a single router and switch.
- WAN link redundancy does not eliminate all single
  points of failure.
- Production-level performance and availability
  are outside the scope of this project.

## 8. Implementation Status

- Week 1: Network fundamentals
- Week 2: Dynamic routing, security, and WAN failover

Day 14 validates VLAN/trunking, active/unused switch ports, sticky
restrict policy, router interfaces, DHCP/DNS and FQDN-based HTTP.
Both OSPF primary routes were verified after manual mitigation;
automatic primary recovery remains open. See
[INC-002](../troubleshooting/INC-002-ospf-primary-recovery.md) and
[Day 14 results](../testing/test-results.md#day-14---dns-final-verification-and-handoff)
for evidence, current limitations and the final save status.
