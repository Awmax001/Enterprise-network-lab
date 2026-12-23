# Network Test Results

## Day 2 - Physical Connectivity Verification

### Test Environment

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960 Switches
- HWIC-2T Serial Modules

### Test Results

| Test ID | Device | Verification | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| D02-01 | HQ-R1 | Interface status | G0/0 up/up | G0/0 up/up | PASS |
| D02-02 | BR-R1 | Interface status | G0/0 up/up | G0/0 up/up | PASS |
| D02-03 | HQ-R1 | CDP discovery | HQ-SW1 detected | HQ-SW1 detected | PASS |
| D02-04 | BR-R1 | CDP discovery | BR-SW1 detected | BR-SW1 detected | PASS |
| D02-05 | HQ-SW1 | Switch port status | Fa0/1, Fa0/9, Fa0/17, Gi0/1 connected | All expected ports connected | PASS |
| D02-06 | BR-SW1 | Switch port status | Fa0/1, Fa0/9, Fa0/17, Gi0/1 connected | All expected ports connected | PASS |

### Evidence

- [HQ Router Interface Status](evidence/Week%201/Day2/day02-hq-interface-status.png)
- [HQ Router CDP Neighbors](evidence/Week%201/Day2/day02-hq-cdp-neighbors.png)
- [HQ Switch Port Status](evidence/Week%201/Day2/day02-hq-switch-ports.png)
- [BR Router Interface Status](evidence/Week%201/Day2/day02-br-interface-status.png)
- [BR Router CDP Neighbors](evidence/Week%201/Day2/day02-br-cdp-neighbors.png)
- [BR Switch Port Status](evidence/Week%201/Day2/day02-br-switch-ports.png)

### Observations

- Both router-to-switch connections are operational.
- CDP confirms the expected neighboring switches.
- Connected switch ports match the interface mapping.
- Both routers recognize the installed serial interfaces.
- WAN interfaces remain administratively disabled.
- VLAN segmentation and IP addressing have not yet
  been implemented.

### Summary

- Total tests: 6
- Passed: 6
- Failed: 0
- Pass rate: 100%

Physical LAN connectivity verification is complete.
WAN connectivity and Layer 3 communication will be
validated in subsequent implementation stages.

## Day 3 - VLAN, Trunk and Switch Security Verification

### Objective

Verify VLAN segmentation, access port assignments,
802.1Q trunk configuration, management interfaces,
and basic switch port security at both office locations.

### Test Results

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

### Evidence

#### Headquarters

- [VLAN Verification](evidence/Week%201/Day3/day03-hq-vlan.png)
- [Trunk Verification](evidence/Week%201/Day3/day03-hq-trunk.png)
- [Switch Port Status](evidence/Week%201/Day3/day03-hq-switch-ports.png)
- [Management SVI](evidence/Week%201/Day3/day03-hq-management-ip.png)
- [Port Security](evidence/Week%201/Day3/day03-hq-port-security.png)

#### Branch Office

- [VLAN Verification](evidence/Week%201/Day3/day03-br-vlan.png)
- [Trunk Verification](evidence/Week%201/Day3/day03-br-trunk.png)
- [Switch Port Status](evidence/Week%201/Day3/day03-br-switch-ports.png)
- [Management SVI](evidence/Week%201/Day3/day03-br-management-ip.png)
- [Port Security](evidence/Week%201/Day3/day03-br-port-security.png)

### Observations

- All planned VLANs are active on both switches.
- Access port assignments match the network design.
- Both uplink interfaces operate in 802.1Q trunk mode.
- Native VLAN 999 is configured on both switch trunks.
- Allowed VLANs are restricted to 10, 20, 99, and 999.
- Unallocated interfaces are administratively disabled.
- Management SVIs are operational at both locations.
- Port security is enabled on FastEthernet0/1.
- No security violations have been recorded.
- No secure MAC addresses have been learned yet.

### Test Summary

- Total tests: 10
- Passed: 10
- Failed: 0
- Pass rate: 100%

### Pending Validation

- PortFast and BPDU Guard verification.
- Sticky MAC address learning.
- Unauthorized MAC address violation testing.
- Management IP reachability.
- Inter-VLAN routing.
- End-to-end connectivity.

The switch-side configuration verification is complete.
Functional connectivity and security enforcement will
be validated in subsequent implementation stages.

## Day 4 - Inter-VLAN Routing Verification

### Objective

Verify Router-on-a-Stick configuration, IPv4 addressing,
default gateway connectivity, inter-VLAN communication,
management access, and ARP/ICMP packet behavior.

### Test Results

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

### Evidence

- [HQ Router Interfaces](evidence/Week%201/Day4/day04-hq-router-interfaces.png)
- [Branch Router Interfaces](evidence/Week%201/Day4/day04-br-router-interfaces.png)
- [HQ Routing Table](evidence/Week%201/Day4/day04-hq-routing-table.png)
- [Branch Routing Table](evidence/Week%201/Day4/day04-br-routing-table.png)
- [HQ Staff Gateway](evidence/Week%201/Day4/day04-hq-staff-gateway.png)
- [HQ Guest Gateway](evidence/Week%201/Day4/day04-hq-guest-gateway.png)
- [HQ Admin Gateway](evidence/Week%201/Day4/day04-hq-admin-gateway.png)
- [Branch Staff Gateway](evidence/Week%201/Day4/day04-br-staff-gateway.png)
- [Branch Guest Gateway](evidence/Week%201/Day4/day04-br-guest-gateway.png)
- [Branch Admin Gateway](evidence/Week%201/Day4/day04-br-admin-gateway.png)
- [HQ Inter-VLAN Routing](evidence/Week%201/Day4/day04-hq-intervlan.png)
- [Branch Inter-VLAN Routing](evidence/Week%201/Day4/day04-br-intervlan.png)
- [HQ Management SVI](evidence/Week%201/Day4/day04-hq-management-ping.png)
- [Branch Management SVI](evidence/Week%201/Day4/day04-br-management-ping.png)
- [ARP Analysis](evidence/Week%201/Day4/day04-arp-analysis.png)
- [ICMP Analysis](evidence/Week%201/Day4/day04-icmp-analysis.png)
- [Packet Simulation](evidence/Week%201/Day4/day04-simulation.png)

### Observations

- All six PCs use the correct /24 subnet mask.
- All default gateways are reachable.
- Inter-VLAN routing operates successfully at both sites.
- Traceroute confirms traffic forwarding through the routers.
- ARP resolves the default gateway MAC address.
- The router rewrites Layer 2 headers during forwarding.
- Initial management SVI tests experienced one timeout.
- Inter-site connectivity is outside the scope of Day 4.

### Troubleshooting

An incorrect subnet mask was identified on all six PCs.

The issue was corrected and connectivity was retested.

See [INC-001](../troubleshooting/INC-001-incorrect-subnet-mask.md).

### Summary

- Total tests: 17
- Passed: 15
- Pending retest confirmation: 2

## Day 5 - DHCP Implementation

### Objective

Implement automatic IPv4 address allocation
for staff and guest VLANs at both office locations.

### DHCP Test Results

| Test ID | Device / Pool | Verification | Actual Result | Status |
|---|---|---|---|---|
| D05-01 | HQ-STAFF | DHCP binding | 10.10.10.100 | PASS |
| D05-02 | HQ-GUEST | DHCP binding | 10.10.20.100 | PASS |
| D05-03 | BR-STAFF | DHCP binding | 10.20.10.100 | PASS |
| D05-04 | BR-GUEST | DHCP binding | 10.20.20.100 | PASS |
| D05-05 | HQ-Staff | IP configuration | Correct IP, subnet mask and gateway | PASS |
| D05-06 | BR-Staff | IP configuration | Correct IP, subnet mask and gateway | PASS |
| D05-07 | HQ-Staff | Local gateway connectivity | 0% packet loss | PASS |
| D05-08 | BR-Staff | Local gateway connectivity | Local gateway ping not confirmed | OPEN |
| D05-09 | Guest clients | IP configuration and gateway connectivity | Client-side verification pending | OPEN |
| D05-10 | HQ-R1 / BR-R1 | DHCP excluded addresses | Running configuration verification pending | OPEN |

### DHCP Binding Information

| Pool | Assigned IP | MAC Address | Allocation Type |
|---|---|---|---|
| HQ-STAFF | 10.10.10.100 | 0030.F216.B1B4 | Automatic |
| HQ-GUEST | 10.10.20.100 | 00E0.8F1D.CEB7 | Automatic |
| BR-STAFF | 10.20.10.100 | 0002.167D.38B6 | Automatic |
| BR-GUEST | 10.20.20.100 | 0003.E468.3785 | Automatic |

### Evidence

- [HQ DHCP Binding and Pools](evidence/Week%201/Day5/day05-hq-dhcp-binding.png)
- [BR DHCP Binding and Pools](evidence/Week%201/Day5/day05-br-dhcp-binding.png)
- [HQ Staff DHCP Verification](evidence/Week%201/Day5/day05-hq-staff-dhcp.png)
- [BR Staff DHCP Verification](evidence/Week%201/Day5/day05-br-staff-dhcp.png)

### Observations

- Four DHCP pools are operational.
- Each pool reports one automatic lease.
- All assigned addresses match the intended subnets.
- HQ-Staff and BR-Staff received the correct
  subnet masks and default gateways.
- HQ-Staff successfully reached its local gateway
  with zero packet loss.
- Management devices retain static IP addresses
  according to the network design.

### Troubleshooting

BR-Staff attempted to ping 10.10.10.1,
which is the headquarters staff gateway.

The local branch gateway returned destination
unreachable messages.

Inter-site routing was not yet implemented
during Day 5.

The correct local gateway for BR-Staff is
10.20.10.1.

### Summary

- Total tests: 10
- Passed: 7
- Pending verification: 3

Automatic DHCP allocation has been verified
for all four client networks.

## Day 6 - WAN Connectivity

### Objective

Establish and verify two point-to-point serial
WAN links between the headquarters and branch office.

### WAN Test Results

| Test ID | Device | Verification | Actual Result | Status |
|---|---|---|---|---|
| D06-01 | HQ-R1 | Serial interfaces | Both interfaces up/up | PASS |
| D06-02 | BR-R1 | Serial interfaces | Both interfaces up/up | PASS |
| D06-03 | HQ-R1 | Serial controller | DTE on both interfaces | PASS |
| D06-04 | BR-R1 | Serial controller | DCE, 64000 bps on both interfaces | PASS |
| D06-05 | HQ-R1 | Primary WAN ping | 5/5, average 8 ms | PASS |
| D06-06 | HQ-R1 | Backup WAN ping | 5/5, average 5 ms | PASS |
| D06-07 | BR-R1 | Primary WAN ping | 5/5, average 7 ms | PASS |
| D06-08 | BR-R1 | Backup WAN ping | 5/5, average 7 ms | PASS |
| D06-09 | HQ-R1 | Routing table | Both WAN networks connected | PASS |
| D06-10 | BR-R1 | Routing table | Both WAN networks connected | PASS |

### Evidence

- [Network Topology](evidence/Week%201/Day6/day06-topology.png)
- [HQ Serial Interfaces](evidence/Week%201/Day6/day06-hq-serial-status.png)
- [BR Serial Interfaces](evidence/Week%201/Day6/day06-br-serial-status.png)
- [HQ DTE Verification](evidence/Week%201/Day6/day06-hq-dte.png)
- [BR DCE Verification](evidence/Week%201/Day6/day06-br-dce.png)
- [HQ WAN Connectivity](evidence/Week%201/Day6/day06-hq-wan-ping.png)
- [BR WAN Connectivity](evidence/Week%201/Day6/day06-br-wan-ping.png)
- [HQ Routing Table](evidence/Week%201/Day6/day06-hq-routing-table.png)
- [BR Routing Table](evidence/Week%201/Day6/day06-br-routing-table.png)

### Observations

- Both serial WAN links are operational.
- All four serial interfaces are up/up.
- BR-R1 provides clocking at 64000 bps.
- HQ-R1 operates as DTE on both links.
- All 20 ICMP echo requests received replies.
- Both routers contain the expected connected WAN routes.
- Remote LAN routes have not yet been configured.
- Automatic WAN failover remains untested.

### Summary

- Total tests: 10
- Passed: 10
- Failed: 0
- Pass rate: 100%

Direct WAN connectivity verification is complete.
The next stage will implement OSPF routing
and validate primary and backup path selection.

## Day 7 - OSPF Dynamic Routing and WAN Failover

### Objective

Implement single-area OSPF, verify inter-site
connectivity, test WAN failover and evaluate
primary path recovery.

### Test Results

| Test ID | Verification | Actual Result | Status |
|---|---|---|---|
| D07-01 | HQ OSPF neighbor | Two FULL adjacencies | PASS |
| D07-02 | BR OSPF neighbor | Two FULL adjacencies | PASS |
| D07-03 | HQ primary routing | S0/0/0, metric 11 | PASS |
| D07-04 | BR primary routing | S0/0/0, metric 11 | PASS |
| D07-05 | HQ to BR connectivity | Initial 25% loss, retest 0% loss | PASS |
| D07-06 | BR to HQ connectivity | 0% packet loss | PASS |
| D07-07 | HQ WAN failover | S0/0/1, metric 101 | PASS |
| D07-08 | BR WAN failover | S0/0/1, metric 101 | PASS |
| D07-09 | Failover connectivity | 4/4 replies via backup WAN | PASS |
| D07-10 | HQ automatic recovery | Backup route remained active | FAIL |
| D07-11 | BR automatic recovery | Backup route remained active | FAIL |
| D07-12 | Connectivity after link restoration | 4/4 replies | PASS |
| D07-13 | HQ manual recovery | Primary next hop restored | PASS |
| D07-14 | BR manual recovery | Primary next hop restored | PASS |
| D07-15 | Manual recovery connectivity | 4/4 replies via primary WAN | PASS |

### Path Selection Results

| Network State | Active Interface | OSPF Metric |
|---|---|---|
| Normal Operation | Serial0/0/0 | 11 |
| Primary WAN Failure | Serial0/0/1 | 101 |
| Initial Automatic Recovery | Serial0/0/1 | Inconsistent |
| Manual Recovery | Serial0/0/0 | 11 |

### Normal Operation Evidence

- [HQ OSPF Neighbor](evidence/Week%201/Day7/day07-hq-ospf-neighbor.png)
- [BR OSPF Neighbor](evidence/Week%201/Day7/day07-br-ospf-neighbor.png)
- [HQ OSPF Routes](evidence/Week%201/Day7/day07-hq-ospf-routes.png)
- [BR OSPF Routes](evidence/Week%201/Day7/day07-br-ospf-routes.png)
- [HQ to BR Connectivity](evidence/Week%201/Day7/day07-hq-to-br-ping.png)
- [BR to HQ Connectivity](evidence/Week%201/Day7/day07-br-to-hq-ping.png)

### WAN Failover Evidence

- [HQ Failover Routes](evidence/Week%201/Day7/day07-failover-hq-routes.png)
- [BR Failover Routes](evidence/Week%201/Day7/day07-failover-br-routes.png)
- [Failover Connectivity](evidence/Week%201/Day7/day07-failover-ping.png)

### Automatic Recovery Evidence

- [HQ Recovery Routes](evidence/Week%201/Day7/day07-recovery-hq-routes.png)
- [BR Recovery Routes](evidence/Week%201/Day7/day07-recovery-br-routes.png)
- [Recovery Connectivity](evidence/Week%201/Day7/day07-recovery-ping.png)

### Manual Recovery Evidence

- [HQ Manual Recovery](evidence/Week%201/Day7/day07-hq-manual-recovery.png)
- [BR Manual Recovery](evidence/Week%201/Day7/day07-br-manual-recovery.png)
- [Manual Recovery Traceroute](evidence/Week%201/Day7/day07-manual-recovery-tracert.png)

### Observations

- Both serial links established FULL OSPF adjacencies.
- Each router learned three remote LAN networks.
- OSPF initially preferred the primary WAN.
- Traffic successfully moved to the backup WAN
  after the primary interface was disabled.
- Automatic return to the primary path did
  not occur as expected during the initial test.
- Manual recovery restored the primary next hops.
- Both serial adjacencies were restored.
- Final HQ-to-BR connectivity achieved zero packet loss.

### Incident Reference

See [INC-002 - OSPF Primary Recovery](../troubleshooting/INC-002-ospf-primary-recovery.md).

### Summary

- Total tests: 15
- Passed: 13
- Failed: 2

OSPF dynamic routing, automatic WAN failover
and manual primary path recovery are verified.

Automatic return to the primary path requires
further validation.

No continuous packet loss or convergence-time
measurement was performed during the transition.
