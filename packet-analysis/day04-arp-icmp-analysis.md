# Day 4 - ARP and ICMP Packet Analysis

## 1. Objective

Analyze Layer 2 and Layer 3 communication between
different VLANs using Cisco Packet Tracer Simulation Mode.

## 2. Test Environment

| Device | IPv4 Address | VLAN |
|---|---|---|
| HQ-Staff | 10.10.10.100/24 | 10 |
| HQ-Guest | 10.10.20.100/24 | 20 |
| HQ-R1 Staff Gateway | 10.10.10.1/24 | 10 |
| HQ-R1 Guest Gateway | 10.10.20.1/24 | 20 |

## 3. ARP Request Analysis

HQ-Staff initiated communication with HQ-Guest.

Because the destination belongs to a different subnet,
HQ-Staff resolved the MAC address of its default gateway
instead of resolving the destination host directly.

### Captured ARP Fields

| Field | Captured Value |
|---|---|
| Ethernet Frame | Ethernet II |
| Destination MAC | FFFF.FFFF.FFFF |
| Hardware Type | 0x0001 |
| Protocol Type | 0x0800 |
| Hardware Length | 6 bytes |
| Protocol Length | 4 bytes |
| Opcode | 0x0001 (ARP Request) |
| Source MAC | 0030.F216.B1B4 |
| Source IP | 10.10.10.100 |
| Target MAC | 0000.0000.0000 |
| Target IP | 10.10.10.1 |

### Evidence

![ARP Request](../testing/evidence/Week%201/Day4/day04-arp-analysis.png)

### Findings

- ARP uses a Layer 2 broadcast request.
- The target IP is the default gateway.
- ARP broadcasts remain within the local VLAN.
- The resolved MAC address is used for frame delivery to the router.

## 4. ICMP Echo Reply Analysis

An ICMP Echo Reply was inspected at HQ-R1 during
inter-VLAN communication.

This capture was collected before the subnet mask correction.

### Captured Packet Fields

| Field | Value |
|---|---|
| Source IP | 10.10.20.100 |
| Destination IP | 10.10.10.100 |
| IP Protocol | 1 (ICMP) |
| ICMP Type | 0 (Echo Reply) |
| ICMP Code | 0 |
| Inbound TTL | 128 |

### Layer 2 Header Comparison

| Field | Inbound | Outbound |
|---|---|---|
| Source MAC | 00E0.8F1D.CEB7 | 0009.7C99.B301 |
| Destination MAC | 0009.7C99.B301 | 0030.F216.B1B4 |
| Source IP | 10.10.20.100 | 10.10.20.100 |
| Destination IP | 10.10.10.100 | 10.10.10.100 |

### Evidence

![ICMP Analysis](../testing/evidence/Week%201/Day4/day04-icmp-analysis.png)

![ICMP Echo Reply](../testing/evidence/Week%201/Day4/day04-icmp-echo-reply.png)

### Findings

- The router rewrites the Layer 2 Ethernet header.
- Source and destination IPv4 addresses remain unchanged.
- The router forwards traffic between VLANs.
- Router-on-a-Stick uses logical subinterfaces on a single physical interface.

## 5. Packet Forwarding Path

HQ-Staff sends the frame to HQ-SW1 in VLAN 10. HQ-SW1 passes it to HQ-R1 over the trunk. HQ-R1 routes the packet into VLAN 20 and sends it back through HQ-SW1 to HQ-Guest. The ICMP Echo Reply follows the reverse path.

## 6. Traceroute Verification

| Site | Hop 1 (gateway) | Hop 2 (guest) |
|---|---|---|
| HQ | 10.10.10.1 | 10.10.20.100 |
| Branch | 10.20.10.1 | 10.20.20.100 |

## 7. Conclusion

ARP, IEEE 802.1Q trunking, IPv4 routing, and ICMP
work together to enable communication between VLANs.

After correcting the subnet masks, connectivity and
traceroute tests were successfully repeated at both sites.

The results demonstrate functional inter-VLAN routing
and practical packet analysis in a simulated enterprise
network environment.
