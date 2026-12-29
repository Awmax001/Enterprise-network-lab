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

## Day 8 - ISP Connectivity and Default Routing

### Objective

Verify the headquarters connection to the simulated ISP, public server
IPv4 addressing, router-level connectivity, and OSPF default route
advertisement to the branch office.

### Test Results

| Test ID | Device | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D08-01 | HQ-R1 | G0/1 interface status | 203.0.113.2, up/up | PASS | [Screenshot](evidence/Week%202/Day8/day08-hq-isp-interface.png) |
| D08-02 | ISP-R1 | G0/0 interface status | 203.0.113.1, up/up | PASS | [Screenshot](evidence/Week%202/Day8/day08-isp-interface-status.png) |
| D08-03 | ISP-R1 | G0/1 interface status | 198.51.100.1, up/up | PASS | [Screenshot](evidence/Week%202/Day8/day08-isp-interface-status.png) |
| D08-04 | PUBLIC-SERVER | Static IPv4 configuration | All four IPv4 fields match the design | PASS | [Screenshot](evidence/Week%202/Day8/day08-public-server-ip.webp) |
| D08-05 | HQ-R1 | ping 203.0.113.1 | Initial 4/5 (80%); retest 5/5 (100%) | PASS | [Screenshot](evidence/Week%202/Day8/day08-hq-isp-ping.png) |
| D08-06 | ISP-R1 | ping 198.51.100.10 | Initial 4/5 (80%); retest 5/5 (100%) | PASS | [Screenshot](evidence/Week%202/Day8/day08-isp-server-ping.png) |
| D08-07 | HQ-R1 | show ip route | S* 0.0.0.0/0 [1/0] via 203.0.113.1 | PASS | [Screenshot](evidence/Week%202/Day8/day08-hq-default-route.png) |
| D08-08 | BR-R1 | show ip route and show ip route ospf | O*E2 0.0.0.0/0 [110/1] via 10.255.0.1, S0/0/0 | PASS | [Screenshot](evidence/Week%202/Day8/day08-br-default-route.png) |
| D08-09 | HQ-R1 | ping 198.51.100.10 | 5/5 (100%) | PASS | [Screenshot](evidence/Week%202/Day8/day08-hq-server-ping.png) |
| D08-10 | Network topology | Visual link status | Both ISP-facing links indicate active status | PASS | [Screenshot](evidence/Week%202/Day8/day08-topology.webp) |
| D08-11 | PUBLIC-SERVER | HTTP service and browser test | Initially OPEN; Day 9 retest confirmed successful HTTP from both Staff PCs | PASS (Day 9 retest) | [HQ HTTP](evidence/Week%202/Day9/day09-hq-staff-http.webp), [BR HTTP](evidence/Week%202/Day9/day09-br-staff-http.webp) |

### Routing Verification

| Router | Route Type | Destination | Next Hop | Route Metric |
|---|---|---|---|---|
| HQ-R1 | S* | 0.0.0.0/0 | 203.0.113.1 | [1/0] |
| BR-R1 | O*E2 | 0.0.0.0/0 | 10.255.0.1 (Serial0/0/0) | [110/1] |

### Observations

- HQ-R1 G0/1 and ISP-R1 G0/0 and G0/1 were observed in the up/up state.
- The public server's IPv4 address, subnet mask, default gateway and DNS address match the addressing plan.
- The first HQ-to-ISP ping and the first ISP-to-server ping each received four
  of five replies. Both retests received five of five replies. ARP resolution
  is a plausible explanation for the initial timeout, but the cause was not
  confirmed by packet capture.
- HQ-R1 has a static default route and BR-R1 has learned an OSPF external
  type 2 default route through the primary serial WAN.
- HQ-R1 reached PUBLIC-SERVER with five of five replies.
- The supplied topology screenshot shows the HQ-to-ISP and ISP-to-server links active.
- HTTP functionality was not demonstrated on Day 8. Successful HTTP
  access from HQ-Staff and BR-Staff on Day 9 provides equivalent
  application-level verification. No local server browser screenshot was
  supplied. DNS service functionality remains untested.
- Successful router-originated pings do not prove LAN-client access or NAT/PAT functionality.

### Summary

- Total tests: 11
- Day 8 initial results: 10 PASS, 0 FAIL, 1 OPEN (D08-11).
- After Day 9 HTTP retest: 11 PASS, 0 FAIL, 0 OPEN.

ISP connectivity and normal-operation default routing are verified.
HTTP service was subsequently verified through both Staff clients after
PAT implementation on Day 9. Day 7's automatic primary path recovery
incident remains open for further validation.

## Day 9 - NAT/PAT Implementation

### Objective

Verify centralized PAT overload on HQ-R1, simulated public server
connectivity from all four Staff/Guest PCs, and application-level HTTP
access from both Staff PCs.

### Test Results

| Test ID | Device | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D09-01 | HQ-Staff | ping 198.51.100.10 | Initial 2/4 (50% loss); retest 4/4 (0% loss) | PASS | [Screenshot](evidence/Week%202/Day9/day09-hq-staff-ping.webp) |
| D09-02 | HQ-Guest | ping 198.51.100.10 | Initial 2/4 (50% loss); retest 4/4 (0% loss) | PASS | [Screenshot](evidence/Week%202/Day9/day09-hq-guest-ping.png) |
| D09-03 | BR-Staff | ping 198.51.100.10 | 4/4 replies (0% loss) | PASS | [Screenshot](evidence/Week%202/Day9/day09-br-staff-ping.png) |
| D09-04 | BR-Guest | ping 198.51.100.10 | 4/4 replies (0% loss) | PASS | [Screenshot](evidence/Week%202/Day9/day09-br-guest-ping.png) |
| D09-05 | HQ-Staff | Browse http://198.51.100.10 | Default page displayed | PASS | [Screenshot](evidence/Week%202/Day9/day09-hq-staff-http.webp) |
| D09-06 | BR-Staff | Browse http://198.51.100.10 | Default page displayed | PASS | [Screenshot](evidence/Week%202/Day9/day09-br-staff-http.webp) |
| D09-07 | HQ-R1 | show ip nat translations | HQ and BR TCP sessions translated to 203.0.113.2:1025 and :1024 | PASS | [Screenshot](evidence/Week%202/Day9/day09-nat-translations.png) |
| D09-08 | HQ-R1 | show ip nat statistics | Expected interfaces; 2 dynamic extended translations; 34 hits | PASS | [Screenshot](evidence/Week%202/Day9/day09-nat-statistics.png) |
| D09-09 | HQ-R1 | show access-lists 1 | Four permits with 18, 16, 10 and 8 matches | PASS | [Screenshot](evidence/Week%202/Day9/day09-nat-acl.png) |

### Observed NAT Translations

| Protocol | Inside Global | Inside Local | Outside Local | Outside Global |
|---|---|---|---|---|
| TCP | 203.0.113.2:1024 | 10.20.10.100:1025 | 198.51.100.10:80 | 198.51.100.10:80 |
| TCP | 203.0.113.2:1025 | 10.10.10.100:1025 | 198.51.100.10:80 | 198.51.100.10:80 |

The two HTTP connections share the same inside-global IPv4 address
while their translated source ports distinguish the sessions.

### NAT Statistics

| Statistic | Observed Value |
|---|---|
| Total translations | 2 (0 static, 2 dynamic, 2 extended) |
| NAT hits | 34 |
| NAT misses | 26 |
| Expired translations | 24 |
| Outside interface | GigabitEthernet0/1 |
| Inside interfaces | Serial0/0/0, Serial0/0/1, GigabitEthernet0/0.10, GigabitEthernet0/0.20 |

These counters represent a point-in-time capture. NAT misses must
not be interpreted as an ICMP packet-loss count.

### NAT ACL Verification

| Network | Wildcard Mask | Action | Observed Matches |
|---|---|---|---|
| HQ Staff (10.10.10.0/24) | 0.0.0.255 | Permit | 18 |
| HQ Guest (10.10.20.0/24) | 0.0.0.255 | Permit | 16 |
| BR Staff (10.20.10.0/24) | 0.0.0.255 | Permit | 10 |
| BR Guest (10.20.20.0/24) | 0.0.0.255 | Permit | 8 |

### Observations

- HQ-Staff and HQ-Guest each initially received two of four replies.
  Both retests succeeded with four of four replies and zero loss.
  The cause of the initial timeouts was not confirmed.
- BR-Staff and BR-Guest each received four of four replies.
- Staff PCs at both offices successfully displayed the Public Server HTTP
  page, resolving D08-11 through a later application-level retest.
- The observed PAT translations demonstrate distinct TCP source ports
  using the same global IP for HQ and BR clients.
- NAT ACL 1 selected traffic from all four Staff/Guest subnets.
- Both serial interfaces are NAT inside; this configuration supports
  testing PAT on either WAN path, but actual NAT/PAT performance during
  failover has not yet been verified.
- Guest isolation, Management VLAN access policy and DNS functionality
  require separate tests. The lab represents simulated Internet access.

### Summary

- Total tests: 9
- Passed: 9
- Failed: 0
- Open: 0
- Pass rate: 100% after retests

Centralized NAT/PAT is verified for normal operation. Next stage:
implement Guest VLAN ACL isolation while preserving required connectivity.

## Day 10 - Extended ACL and Guest Network Isolation

### Objective

Verify routed IPv4 Guest isolation at both office sites while
maintaining permitted public-server access and Staff connectivity.

### Test Results

| Test ID | Device | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D10-01 | HQ-Guest | ping 10.10.10.100 (HQ-Staff) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-guest-staff-deny.png) |
| D10-02 | HQ-Guest | ping 10.20.10.100 (BR-Staff) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-guest-staff-deny.png) |
| D10-03 | HQ-Guest | ping 10.10.99.2 (HQ-SW1 management) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-guest-management-deny.png) |
| D10-04 | HQ-Guest | ping 10.20.99.2 (BR-SW1 management) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-guest-management-deny.png) |
| D10-05 | HQ-Guest | ping 10.10.20.1 (own gateway) | 4/4 replies; 0% loss | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-guest-public-ping.png) |
| D10-06 | HQ-Guest | ping 198.51.100.10 (Public Server) | Initial 2/4 replies (50% loss); retest 4/4 (0% loss) | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-guest-public-ping.png) |
| D10-07 | HQ-Guest | Browse http://198.51.100.10 | Default page displayed | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-guest-http.webp) |
| D10-08 | BR-Guest | ping 10.10.10.100 (HQ-Staff) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-guest-staff-deny.png) |
| D10-09 | BR-Guest | ping 10.20.10.100 (BR-Staff) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-guest-staff-deny.png) |
| D10-10 | BR-Guest | ping 10.10.99.2 (HQ-SW1 management) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-guest-management-deny.png) |
| D10-11 | BR-Guest | ping 10.20.99.2 (BR-SW1 management) | 0/4 replies; 100% loss; destination host unreachable from local gateway | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-guest-management-deny.png) |
| D10-12 | BR-Guest | ping 10.20.20.1 (own gateway) | 4/4 replies; 0% loss | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-guest-public-ping.png) |
| D10-13 | BR-Guest | ping 198.51.100.10 (Public Server) | 4/4 replies; 0% loss | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-guest-public-ping.png) |
| D10-14 | BR-Guest | Browse http://198.51.100.10 | Default page displayed | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-guest-http.webp) |
| D10-15 | HQ-R1 | show access-lists HQ-GUEST-IN; show ip interface g0/0.20 | Correct inbound ACL; internal deny 32, gateway ICMP 12, external permit 13 matches | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-acl.png) |
| D10-16 | BR-R1 | show access-lists BR-GUEST-IN; show ip interface g0/0.20 | Correct inbound ACL; internal deny 16, gateway ICMP 4, external permit 9 matches | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-acl.png) |
| D10-17 | HQ-Staff | ping 10.20.10.100 (remote Staff) | 4/4 replies; 0% loss | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-staff-regression.png) |
| D10-18 | HQ-Staff | ping 198.51.100.10 (Public Server) | 4/4 replies; 0% loss | PASS | [Screenshot](evidence/Week%202/Day10/day10-hq-staff-regression.png) |
| D10-19 | BR-Staff | ping 10.10.10.100 (remote Staff) | 4/4 replies; 0% loss | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-staff-regression.png) |
| D10-20 | BR-Staff | ping 198.51.100.10 (Public Server) | 4/4 replies; 0% loss | PASS | [Screenshot](evidence/Week%202/Day10/day10-br-staff-regression.png) |
| D10-21 | HQ-Guest | Release/renew DHCP lease; verify IP, mask and gateway | Not yet verified; ACL shows a unicast DHCP rule match but no renewal result | OPEN | Pending capture |
| D10-22 | BR-Guest | Release/renew DHCP lease; verify IP, mask and gateway | Not yet verified; ACL shows a unicast DHCP rule match but no renewal result | OPEN | Pending capture |
| D10-23 | HQ-Guest | ping ISP transit addresses 203.0.113.1 and 203.0.113.2 | Rule configured; no separate functional test or match counter supplied | OPEN | Pending capture |
| D10-24 | BR-Guest | ping ISP transit addresses 203.0.113.1 and 203.0.113.2 | Rule configured; no separate functional test or match counter supplied | OPEN | Pending capture |

### Access Policy Verification

| Source | HQ Staff | BR Staff | HQ Management | BR Management | Local Gateway | Public Server ICMP | Public Server HTTP |
|---|---|---|---|---|---|---|---|
| HQ-Guest | DENY | DENY | DENY | DENY | PERMIT | PERMIT (retest) | PERMIT |
| BR-Guest | DENY | DENY | DENY | DENY | PERMIT | PERMIT | PERMIT |

DENY and PERMIT describe the observed outcomes for the tested
destinations. All eight prohibited ICMP tests produced 100% packet
loss and destination-unreachable messages from the local gateway.

### ACL Verification

| Router | Interface | Applied Inbound ACL | Status |
|---|---|---|---|
| HQ-R1 | GigabitEthernet0/0.20 | HQ-GUEST-IN | up/up |
| BR-R1 | GigabitEthernet0/0.20 | BR-GUEST-IN | up/up |

| Rule | HQ-R1 Matches | BR-R1 Matches |
|---|---:|---:|
| Permit unicast DHCP to local gateway | 1 | 1 |
| Permit ICMP echo to local gateway | 12 | 4 |
| Deny internal 10.0.0.0/8 | 32 | 16 |
| Permit external traffic from local Guest subnet | 13 | 9 |
| Deny ISP transit 203.0.113.0/30 | Not displayed | Not displayed |

Counters are cumulative at capture time, not packet totals assigned
to a particular test run.

### Observations

- Both Guest hosts were denied access to the tested local and remote
  Staff and management switch IPs. Inbound ACL bindings and internal
  deny match counters support the observed filtering behavior.
- Both Guest hosts received four of four replies from their local gateway.
- HQ-Guest initially received two of four Public Server ping replies.
  Its retest received four of four replies (0% loss); the cause of
  the initial timeout was not established.
- BR-Guest reached the Public Server with four of four replies.
- Both Guest browsers loaded the Public Server page over HTTP.
- Staff-to-Staff and Staff-to-Public Server pings succeeded in both
  directions, confirming the tested traffic was not disrupted.
- Twelve post-ACL evidence images were supplied. The two optional
  before-ACL captures were not supplied; no before/after baseline
  comparison can be claimed.
- Both DHCP unicast permit rules had a match, but a fresh lease or
  successful DHCP renewal was not demonstrated. The ISP transit deny
  rules were present, but no direct ISP transit ping test was supplied.
- Guest isolation within the same VLAN, IPv6, SSH restrictions and
  NAT/PAT during WAN failover are outside the verified scope.

### Summary

- Total tests: 24
- Passed: 20
- Failed: 0
- Open: 4 (two DHCP renewal tests and two ISP transit deny tests)
- Post-ACL evidence images: 12

All executed Guest-isolation and Staff regression test cases passed,
including expected denials. Further DHCP and transit-address functional
verification remains OPEN. Next stage: SSH remote management and
management-plane access control.

## Day 11 - SSH Remote Management

### Objective

Verify secure remote administration of HQ-R1, BR-R1, HQ-SW1 and
BR-SW1 through SSH version 2; test authorized and unauthorized client
access and denial of interactive Telnet sessions.

### Test Results

| Test ID | Device / Source | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D11-01 | HQ-R1 | show ip ssh; show access-lists 15 | SSH 2.0 enabled; ACL permit hits 7 (HQ), 2 (BR); deny hits 16 | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-router-ssh.webp) |
| D11-02 | BR-R1 | show ip ssh; show access-lists 15 | SSH 2.0 enabled; ACL permit hits 2 (HQ), 2 (BR); deny hits 32 | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-router-ssh.webp) |
| D11-03 | HQ-SW1 | show ip ssh; show access-lists 15 | SSH 2.0 enabled; ACL permit hits 3 (HQ), 2 (BR); deny hits 15 | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-switch-ssh.webp) |
| D11-04 | BR-SW1 | show ip ssh; show access-lists 15 | SSH 2.0 enabled; ACL permit hits 2 (HQ), 2 (BR); deny hits 32 | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-switch-ssh.webp) |
| D11-05 | HQ-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Initial login rejected; subsequent authenticated session reached HQ-R1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-admin-local-ssh.webp) |
| D11-06 | HQ-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Authenticated session reached BR-R1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-admin-remote-ssh.webp) |
| D11-07 | HQ-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Authenticated session reached HQ-SW1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-admin-local-ssh.webp) |
| D11-08 | HQ-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Authenticated session reached BR-SW1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-admin-remote-ssh.webp) |
| D11-09 | BR-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Authenticated session reached HQ-R1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-admin-remote-ssh.webp) |
| D11-10 | BR-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Initial login rejected; subsequent authenticated session reached BR-R1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-admin-local-ssh.webp) |
| D11-11 | BR-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Authenticated session reached HQ-SW1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-admin-remote-ssh.webp) |
| D11-12 | BR-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Initial login rejected; subsequent authenticated session reached BR-SW1# | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-admin-local-ssh.webp) |
| D11-13 | HQ-Staff | ssh -l netadmin 10.10.99.1 (local Router) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-staff-ssh-deny.webp) |
| D11-14 | HQ-Staff | ssh -l netadmin 10.10.99.2 (local Switch) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-staff-ssh-deny.webp) |
| D11-15 | BR-Staff | ssh -l netadmin 10.20.99.1 (local Router) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-staff-ssh-deny.webp) |
| D11-16 | BR-Staff | ssh -l netadmin 10.20.99.2 (local Switch) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-staff-ssh-deny.webp) |
| D11-17 | HQ-Admin | telnet 10.10.99.1 | TCP connection opened, then immediately closed by remote host; no login prompt or CLI | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-telnet-deny.webp) |
| D11-18 | HQ-Admin | telnet 10.10.99.2 | TCP connection opened, then immediately closed by remote host; no login prompt or CLI | PASS | [Screenshot](evidence/Week%202/Day11/day11-hq-telnet-deny.webp) |
| D11-19 | BR-Admin | telnet 10.20.99.1 | TCP connection opened, then immediately closed by remote host; no login prompt or CLI | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-telnet-deny%281%29.webp) |
| D11-20 | BR-Admin | telnet 10.20.99.2 | TCP connection opened, then immediately closed by remote host; no login prompt or CLI | PASS | [Screenshot](evidence/Week%202/Day11/day11-br-telnet-deny%281%29.webp) |
| D11-21 | HQ-R1 | Inspect all VTY ranges in running configuration | Direct VTY configuration capture not supplied; functional SSH and denial tests passed | OPEN | Pending capture |
| D11-22 | BR-R1 | Inspect all VTY ranges in running configuration | Direct VTY configuration capture not supplied; functional SSH and denial tests passed | OPEN | Pending capture |
| D11-23 | HQ-SW1 | Inspect all VTY ranges in running configuration | Direct VTY configuration capture not supplied; functional SSH and denial tests passed | OPEN | Pending capture |
| D11-24 | BR-SW1 | Inspect all VTY ranges in running configuration | Direct VTY configuration capture not supplied; functional SSH and denial tests passed | OPEN | Pending capture |

### SSH Version and ACL Validation

All four devices reported SSH enabled, version 2.0, authentication
timeout 120 seconds and three retries.

| Device | HQ-Admin permit matches | BR-Admin permit matches | Deny any matches |
|---|---:|---:|---:|
| HQ-R1 | 7 | 2 | 16 |
| BR-R1 | 2 | 2 | 32 |
| HQ-SW1 | 3 | 2 | 15 |
| BR-SW1 | 2 | 2 | 32 |

### Management Access Matrix

| Source | HQ-R1 SSH | HQ-SW1 SSH | BR-R1 SSH | BR-SW1 SSH |
|---|---|---|---|---|
| HQ-Admin | PERMIT | PERMIT | PERMIT | PERMIT |
| BR-Admin | PERMIT | PERMIT | PERMIT | PERMIT |
| HQ-Staff | DENY | DENY | Not tested | Not tested |
| BR-Staff | Not tested | Not tested | DENY | DENY |

### Observations

- Both administrator PCs successfully authenticated and reached
  the privileged CLI of all four devices. Some attempts initially
  returned `Login invalid` and then authenticated successfully;
  no credentials are recorded here.
- The four local Staff connection attempts returned
  `Connection refused by remote host`. ACL 15 has deny-any
  matches on every managed device.
- From HQ-Admin and BR-Admin, the two local Telnet attempts per PC
  opened a connection briefly, then the remote host closed it
  without presenting a login prompt or CLI. The tested interactive
  Telnet access was denied, but TCP port filtering was not verified.
- The first BR Telnet capture showed attempts originating on HQ-SW1
  while BR-Admin still had an active SSH session. It was not accepted
  as a BR-Admin functional test. The corrected capture
  [BR-Admin Telnet retest](evidence/Week%202/Day11/day11-br-telnet-deny%281%29.webp)
  shows exiting to the PC command prompt and both attempts being
  closed by the branch devices.
- Direct VTY running-configuration captures were not supplied;
  four inspections remain OPEN despite the successful functional
  tests. Exact RSA modulus and SSH inactivity timeout behavior were
  not verified by the supplied images.
- This evidence does not include explicit cross-site Staff denials
  or Guest SSH denial tests. No conclusions about production-grade
  management-plane security or network-layer Telnet port filtering
  are drawn from the lab.

### Summary

- Total tests: 24
- Passed: 20
- Failed: 0
- Open: 4 (direct VTY configuration inspection on four managed devices)
- Accepted evidence images: 12

All executed Day 11 functional SSH and Telnet tests passed.
The next stage is network security hardening and integration
verification.


## Day 12 - Network Security Hardening

### Objective

Verify active-port restrictions, parking VLAN 999, sticky MAC
learning and enforcement, Guest connectivity recovery, SSH
authentication tuning and local console protection.

### Test Results

| Test ID | Device / Source | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D12-01 | HQ-SW1 | show interfaces status | Fa0/2-8, Fa0/10-16, Fa0/18-24 and Gi0/2 disabled; Fa0/1, Fa0/9, Fa0/17 and Gi0/1 connected | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-unused-ports%281%29.png) |
| D12-02 | BR-SW1 | show interfaces status | Fa0/2-8, Fa0/10-16, Fa0/18-24 and Gi0/2 disabled; Fa0/1, Fa0/9, Fa0/17 and Gi0/1 connected | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-unused-ports%281%29.png) |
| D12-03 | HQ-SW1 | show vlan brief | Fa0/1 in VLAN 10; Fa0/9 in VLAN 20; Fa0/17 in VLAN 99; all 22 unused ports in VLAN 999 | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-vlan999%281%29.png) |
| D12-04 | BR-SW1 | show vlan brief | Fa0/1 in VLAN 10; Fa0/9 in VLAN 20; Fa0/17 in VLAN 99; all 22 unused ports in VLAN 999 | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-vlan999%281%29.png) |
| D12-05 | HQ-SW1 | show port-security; show port-security address; show port-security interface fa0/9 | Fa0/1, Fa0/9 and Fa0/17 each MaxSecureAddr=1, CurrentAddr=1, restrict; three SecureSticky entries; initial count 0 | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-port-security-sticky.png) |
| D12-06 | BR-SW1 | show port-security; show port-security address; show port-security interface fa0/9 | Fa0/1, Fa0/9 and Fa0/17 each MaxSecureAddr=1, CurrentAddr=1, restrict; three SecureSticky entries; initial count 0 | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-port-security-sticky.png) |
| D12-07 | PC-TEST (HQ) | Ping 10.10.20.1 from temporary replacement on Fa0/9 | 4 sent, 0 received (100% loss) | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-unauthorized-pc.webp) |
| D12-08 | PC-TEST (BR) | Ping 10.20.20.1 from temporary replacement on Fa0/9 | 4 sent, 0 received (100% loss) | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-unauthorized-pc.webp) |
| D12-09 | HQ-SW1 | show port-security interface fa0/9 after unauthorized traffic | Restrict; Secure-up; sticky count 1; violation count 5; log reports MAC 0002.4A5D.D036 | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-port-security-violation-test.png) |
| D12-10 | BR-SW1 | show port-security interface fa0/9 after unauthorized traffic | Restrict; Secure-up; sticky count 1; violation count 5; log reports MAC 0002.4A5D.D036 | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-port-security-violation-test.png) |
| D12-11 | HQ-Guest | Reconnect original PC; ping 10.10.20.1 and 198.51.100.10 | Gateway 4/4 and external server 4/4 (0% loss each) | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-guest-post-violation.png) |
| D12-12 | BR-Guest | Reconnect original PC; ping 10.20.20.1 and 198.51.100.10 | Gateway 4/4 and external server 4/4 (0% loss each) | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-guest-post-violation.png) |
| D12-13 | HQ-R1 | show ip ssh | SSH enabled version 2.0; 60 seconds; 2 retries | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-router-hardening.webp) |
| D12-14 | BR-R1 | show ip ssh | SSH enabled version 2.0; 60 seconds; 2 retries | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-router-hardening.webp) |
| D12-15 | HQ-SW1 | show ip ssh | SSH enabled version 2.0; 60 seconds; 2 retries | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-switch-hardening%281%29.webp) |
| D12-16 | BR-SW1 | show ip ssh | SSH enabled version 2.0; 60 seconds; 2 retries | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-switch-hardening%281%29.webp) |
| D12-17 | HQ-R1 | show running-config (line con 0) | Direct console line capture pending; login successful | OPEN | Pending: day12-hq-router-console-security.png |
| D12-18 | BR-R1 | show running-config (line con 0) | All three commands present | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-console-login.webp) |
| D12-19 | HQ-SW1 | show running-config (line con 0) | All three commands present | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-switch-console-login.webp) |
| D12-20 | BR-SW1 | show running-config (line con 0) | All three commands present | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-switch-console-login.webp) |
| D12-21 | HQ-R1 | Exit console; reauthenticate as netadmin | Login initially rejected; successful retry reached HQ-R1# | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-console-login.webp) |
| D12-22 | BR-R1 | Exit console; reauthenticate as netadmin | netadmin authenticated; reached BR-R1# | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-console-login.webp) |
| D12-23 | HQ-SW1 | Exit console; reauthenticate as netadmin | netadmin authenticated; reached HQ-SW1> | PASS | [Screenshot](evidence/Week%202/Day12/day12-hq-switch-console-login.webp) |
| D12-24 | BR-SW1 | Exit console; reauthenticate as netadmin | netadmin authenticated; reached BR-SW1> | PASS | [Screenshot](evidence/Week%202/Day12/day12-br-switch-console-login.webp) |
| D12-25 | HQ-R1 | Leave authenticated console idle for 5 minutes; verify logout | Timed inactivity test not performed | OPEN | Pending timed capture |
| D12-26 | BR-R1 | Leave authenticated console idle for 5 minutes; verify logout | Timed inactivity test not performed | OPEN | Pending timed capture |
| D12-27 | HQ-SW1 | Leave authenticated console idle for 5 minutes; verify logout | Timed inactivity test not performed | OPEN | Pending timed capture |
| D12-28 | BR-SW1 | Leave authenticated console idle for 5 minutes; verify logout | Timed inactivity test not performed | OPEN | Pending timed capture |

### Switch Security and Endpoint Recovery

| Device | Staff sticky MAC (Fa0/1) | Guest sticky MAC (Fa0/9) | Admin sticky MAC (Fa0/17) | Guest violation count |
|---|---|---|---|---:|
| HQ-SW1 | 0030.F216.B1B4 | 00E0.8F1D.CEB7 | 000D.BD1E.2244 | 5 |
| BR-SW1 | 0002.167D.38B6 | 0003.E468.3785 | 0000.0CA5.E401 | 5 |

| Verification | HQ | Branch |
|---|---|---|
| Unused ports disabled in VLAN 999 | 22 | 22 |
| Sticky MAC entries before violation | 3 | 3 |
| Violation count before test | 0 | 0 |
| Unauthorized PC gateway echo replies | 0/4 | 0/4 |
| Violation mode / port state | Restrict / Secure-up | Restrict / Secure-up |
| Authorized Guest gateway echo replies after recovery | 4/4 | 4/4 |
| Authorized Guest external-server echo replies after recovery | 4/4 | 4/4 |

Violation counter values are simulator snapshots of detected
violations, not counts of lost ICMP echo packets.

### Management Hardening

| Device | SSH Version | Authentication Timeout | Retries | Console Config | Console Login | Timed Idle Logout |
|---|---|---|---|---|---|---|
| HQ-R1 | 2.0 | 60 s | 2 | OPEN | PASS (#) | OPEN |
| BR-R1 | 2.0 | 60 s | 2 | PASS | PASS (#) | OPEN |
| HQ-SW1 | 2.0 | 60 s | 2 | PASS | PASS (>) | OPEN |
| BR-SW1 | 2.0 | 60 s | 2 | PASS | PASS (>) | OPEN |

The observed login prompt level differs between the routers and
switches. Successful user EXEC login is sufficient for local
authentication verification; it does not prove privilege level 15.

### Retest History and Observations

- Initial captures still showed reserved Staff/Guest ports enabled,
  port security on Fa0/1 only, or the old SSH settings (120 seconds,
  three retries). The corrected captures show all unused ports
  disabled in VLAN 999, all three active access ports secured,
  and new SSH parameters on all four devices.
- After configuring port security, some Guest/Admin ports initially
  showed zero learned MAC addresses. These partial captures did
  not prove sticky enforcement. Traffic from the original clients
  produced one learned SecureSticky address on each of the six
  active access ports before controlled violation testing.
- Both Guest negative tests generated security violation logs
  with unauthorized MAC 0002.4A5D.D036 on Fa0/9. The port remained
  Secure-up in restrict mode, and the subsequent legitimate
  Guest traffic returned successfully. No shutdown-mode recovery
  or sticky reset was needed for the demonstrated behavior.
- Initially HQ-R1 rejected console authentication. A later image
  shows the authorized account successfully reaching HQ-R1#.
  The exact cause of the earlier login rejection is not confirmed.
- BR-R1 and both switches show the console line commands and a
  successful login in the same screenshot. HQ-R1 login is verified
  but its separate console line configuration capture is pending.
- SSH parameter verification does not establish actual authentication
  timer enforcement, post-change SSH access from all clients, or
  five-minute console session expiration. No timed idle test was
  provided. Direct VTY inspection, RSA key size and prior OPEN
  results remain unresolved from earlier days.
- Day 12 did not test BPDU Guard against an actual incoming BPDU,
  MAC spoofing, same-VLAN Guest isolation, IPv6, or security under
  WAN failover. Final integration testing is still required.
- Configuration persistence after all Day 12 changes and final .pkt
  save were requested, but not independently verified here.

### Evidence File Mapping

The evidence table refers to the actual submitted retest filenames,
including `.webp` extensions and `(1)` suffixes where applicable.
The final sticky-MAC screenshots were supplied with timestamped
filenames; save/rename the final HQ and BR images as
`day12-hq-port-security-sticky.png` and
`day12-br-port-security-sticky.png`, respectively. The original HQ
and BR files were named `Screenshot 2026-12-28 012223(1).png`
and `Screenshot 2026-12-28 012338(1).png`, respectively.
Earlier port-security captures with zero learned Guest/Admin MACs
and earlier violation captures with zero violations are not the
final accepted enforcement evidence.

All link paths assume the captures are copied into
`testing/evidence/Week 2/Day12/` in the user's Git repository;
this documentation package does not embed the image files.

### Summary

- Total tests: 28
- Passed: 23
- Failed (final outcome): 0
- Open: 5 (HQ-R1 console line inspection and four timed console idle logout tests)
- Cumulative planned numbered test cases through Day 12: 164

All executed Day 12 tests passed on their final attempt. Layer 2
hardening, controlled Guest violation/recovery, SSH parameter
settings and authorized console authentication are demonstrated.
The five explicit OPEN items and earlier integration gaps must
remain visible; do not describe the whole lab as fully verified.


## Day 13 - Integration and Security Regression

### Objective

Test primary and backup WAN connectivity, centralized NAT/PAT and
routing recovery; validate DHCP, ACL and management security
after hardening. Earlier day sections remain historical records
of their original execution. The retest disposition table below
states the latest result for previously unresolved cases.

### Part 1 - WAN and NAT/PAT Integration

| Test ID | Device / Source | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D13-01 | BR-R1 | show ip ospf neighbor; show ip route (baseline) | Both FULL; HQ routes [110/11] and O*E2 default [110/1] via primary | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-route-before.png) |
| D13-02 | BR-Staff | Ping 198.51.100.10 before failure | Initial 2/4 (50% loss), retest 4/4 (0% loss); cause not established | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-staff-before.png) |
| D13-03 | BR-Guest | Ping 198.51.100.10 before failure | 4/4 replies, 0% loss | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-guest-before.webp) |
| D13-04 | BR-R1 | After HQ S0/0/0 shutdown, show ip ospf neighbor; show ip route | One FULL adjacency on S0/0/1; HQ routes [110/101]; O*E2 default [110/1] via 10.255.0.5 | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-router-backup.png) |
| D13-05 | BR-Staff | Ping 198.51.100.10 during primary WAN outage | 4/4 replies, 0% loss | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-staff-backup.png) |
| D13-06 | BR-Guest | Ping 198.51.100.10 during primary WAN outage | 4/4 replies, 0% loss | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-guest-backup.png) |
| D13-07 | HQ-R1 | show ip nat translations; show ip nat statistics while primary WAN down | Four dynamic ICMP entries for BR-Guest 10.20.20.100 translated to 203.0.113.2 toward 198.51.100.10. Both serial interfaces listed as inside. BR-Staff functional ping passed, its per-host translation was not captured. | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-nat-backup.png) |
| D13-08 | BR-R1 | After primary link re-enabled, show ip ospf neighbor | Both FULL (primary 10.255.0.1; backup 10.255.0.5) | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-route-restored.png) |
| D13-09 | HQ-R1 | Automatic primary path recovery to BR VLANs | All three routes still via 10.255.0.6/S0/0/1 with [110/11]; HQ static ISP default unchanged | FAIL | [Screenshot](evidence/Week%202/Day13/day13-hq-route-retest.png) |
| D13-10 | BR-R1 | Automatic primary path recovery of HQ VLANs and default route | HQ routes [110/11] and default [110/1] remain via 10.255.0.5/S0/0/1 after both adjacencies FULL and subsequent retest | FAIL | [Evidence 1](evidence/Week%202/Day13/day13-br-route-restored.png); [Evidence 2](evidence/Week%202/Day13/day13-br-failback-retest.png) |
| D13-11 | BR-Staff | Ping 198.51.100.10 after primary link restoration | 4/4 replies; still using backup based on contemporaneous routing snapshot (not proof of automatic failback) | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-staff-restored.png) |
| D13-12 | BR-Guest | Ping 198.51.100.10 after primary link restoration | 4/4 replies; still using backup based on contemporaneous routing snapshot (not proof of automatic failback) | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-guest-restored.png) |
| D13-13 | HQ-R1 | show ip ospf interface serial0/0/0; show ip ospf interface serial0/0/1 | Costs 10 and 100; Area 0; point-to-point; Hello 10/Dead 40; one adjacent neighbor on each | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-ospf-cost.png) |
| D13-14 | BR-R1 | show ip ospf interface serial0/0/0; show ip ospf interface serial0/0/1 | Costs 10 and 100; Area 0; point-to-point; Hello 10/Dead 40; one adjacent neighbor on each | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-ospf-cost.png) |
| D13-15 | HQ-R1 | After manual failback and re-enabling backup, show ip ospf neighbor; show ip route | Both FULL; BR VLAN routes [110/11] via 10.255.0.2/S0/0/0 | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-manual-failback.png) |
| D13-16 | BR-R1 | After manual failback and re-enabling backup, show ip ospf neighbor; show ip route | Both FULL; HQ VLAN routes [110/11] and default [110/1] via 10.255.0.1/S0/0/0 | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-manual-failback.png) |
| D13-17 | BR-Staff | Public server ICMP after manual recovery (subsequent regression) | Later BR-Staff regression capture shows two 4/4 public-server pings; dedicated immediate manual-recovery capture not supplied | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-staff-ssh-regression.png) |
| D13-18 | BR-Guest | Public server ICMP after manual recovery (subsequent regression) | Later DHCP connectivity capture shows 4/4 public-server replies; dedicated immediate manual-recovery capture not supplied | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-dhcp-connectivity.png) |

### Part 2 - DHCP and ACL Regression

| Test ID | Device / Source | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D13-19 | HQ-Guest | ipconfig /release; /renew; /all | Release cleared IPv4 config; renewed 10.10.20.100/24; gateway and DHCP server 10.10.20.1; DNS 0.0.0.0 | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-dhcp-renew.png) |
| D13-20 | BR-Guest | ipconfig /release; /renew; /all | Release cleared IPv4 config; renewed 10.20.20.100/24; gateway and DHCP server 10.20.20.1; DNS 0.0.0.0 | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-dhcp-renew.png) |
| D13-21 | HQ-Guest | Ping 10.10.20.1 and 198.51.100.10 after DHCP renewal | Gateway 4/4; public server 4/4; 0% loss for both | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-dhcp-connectivity.png) |
| D13-22 | BR-Guest | Ping 10.20.20.1 and 198.51.100.10 after DHCP renewal | Gateway 4/4; public server 4/4; 0% loss for both | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-dhcp-connectivity.png) |
| D13-23 | HQ-Guest | Ping 203.0.113.1 and 203.0.113.2 | Both tests 0/4; local gateway 10.10.20.1 returned Destination host unreachable | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-isp-transit-deny.png) |
| D13-24 | BR-Guest | Ping 203.0.113.1 and 203.0.113.2 | Both tests 0/4; local gateway 10.20.20.1 returned Destination host unreachable | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-isp-transit-deny.png) |
| D13-25 | HQ-R1 | show access-lists HQ-GUEST-IN | Cumulative matches: DHCP broadcast 5, gateway ICMP 4, ISP transit deny 8, external permit 4; no before/after counter delta established | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-acl-regression.png) |
| D13-26 | BR-R1 | show access-lists BR-GUEST-IN | Cumulative matches: DHCP broadcast 5, gateway ICMP 4, ISP transit deny 8, external permit 28; no before/after counter delta established | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-acl-regression.png) |

### Part 3 - Management Security Regression

| Test ID | Device / Source | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D13-27 | HQ-R1 | show running-config (all line vty sections) | All four commands on both VTY ranges | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-router-vty.webp) |
| D13-28 | BR-R1 | show running-config (all line vty sections) | All four commands on both VTY ranges | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-router-vty.webp) |
| D13-29 | HQ-SW1 | show running-config (all line vty sections) | All four commands on both VTY ranges | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-switch-vty.png) |
| D13-30 | BR-SW1 | show running-config (all line vty sections) | All four commands on both VTY ranges | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-switch-vty.webp) |
| D13-31 | HQ-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Authenticated; reached HQ-R1# | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-admin-local-ssh%281%29.webp) |
| D13-32 | HQ-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Earlier login rejection(s); successful retry reached HQ-SW1> | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-admin-local-ssh%281%29.webp) |
| D13-33 | HQ-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Authenticated; reached BR-R1# | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-admin-remote-ssh%281%29.webp) |
| D13-34 | HQ-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Earlier login rejection(s); successful retry reached BR-SW1> | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-admin-remote-ssh%281%29.webp) |
| D13-35 | BR-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Earlier login rejection(s); successful retry reached BR-R1# | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-admin-remote-ssh.webp) |
| D13-36 | BR-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Authenticated; reached BR-SW1> | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-admin-local-ssh.webp) |
| D13-37 | BR-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Earlier login rejection(s); successful retry reached HQ-R1# | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-admin-remote-ssh.webp) |
| D13-38 | BR-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Earlier login rejection(s); successful retry reached HQ-SW1> | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-admin-remote-ssh.webp) |
| D13-39 | HQ-Staff | ssh -l netadmin 10.10.99.1 (HQ-R1) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-staff-ssh-regression.webp) |
| D13-40 | HQ-Staff | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-staff-ssh-regression.webp) |
| D13-41 | HQ-Staff | ssh -l netadmin 10.20.99.1 (BR-R1) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-staff-ssh-regression.webp) |
| D13-42 | HQ-Staff | ssh -l netadmin 10.20.99.2 (BR-SW1) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-staff-ssh-regression.webp) |
| D13-43 | BR-Staff | ssh -l netadmin 10.10.99.1 (HQ-R1) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-staff-ssh-regression.png) |
| D13-44 | BR-Staff | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-staff-ssh-regression.png) |
| D13-45 | BR-Staff | ssh -l netadmin 10.20.99.1 (BR-R1) | Destination omitted in submitted capture; 10.10.99.2 tested twice | OPEN | Pending: day13-br-staff-ssh-retest.png |
| D13-46 | BR-Staff | ssh -l netadmin 10.20.99.2 (BR-SW1) | Connection refused by remote host | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-staff-ssh-regression.png) |
| D13-47 | HQ-Guest | ssh -l netadmin 10.10.99.1 (HQ-R1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-guest-ssh-deny.png) |
| D13-48 | HQ-Guest | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-guest-ssh-deny.png) |
| D13-49 | HQ-Guest | ssh -l netadmin 10.20.99.1 (BR-R1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-guest-ssh-deny.png) |
| D13-50 | HQ-Guest | ssh -l netadmin 10.20.99.2 (BR-SW1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-guest-ssh-deny.png) |
| D13-51 | BR-Guest | ssh -l netadmin 10.10.99.1 (HQ-R1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-guest-ssh-deny.png) |
| D13-52 | BR-Guest | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-guest-ssh-deny.png) |
| D13-53 | BR-Guest | ssh -l netadmin 10.20.99.1 (BR-R1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-guest-ssh-deny.png) |
| D13-54 | BR-Guest | ssh -l netadmin 10.20.99.2 (BR-SW1) | Connection timed out; remote host not responding (Guest ingress ACL can block before VTY; no isolated VTY attribution) | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-guest-ssh-deny.png) |

### Part 4 - Console Security

| Test ID | Device / Source | Verification | Actual Result | Status | Evidence |
|---|---|---|---|---|---|
| D13-55 | HQ-R1 | show running-config (line con 0) | All three commands visible in submitted private capture. New clean screenshot required for publication. | PASS | Verified privately; pending safe capture: day13-hq-console-config-clean.png |
| D13-56 | HQ-R1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Console returned to login; reauthentication succeeded. Simulated clock before/after 07:34:54 to 08:07:39 (about 32 min 45 s); exact disconnect instant not captured | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-router-console-timeout.webp) |
| D13-57 | BR-R1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Console returned to login; reauthentication succeeded. Simulated clock before/after 07:41:59 to 08:07:47 (about 25 min 48 s); exact disconnect instant not captured | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-router-console-timeout.webp) |
| D13-58 | HQ-SW1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Console returned to login; reauthentication succeeded. Simulated clock before/after 07:47:41 to 08:13:33 (about 25 min 53 s); exact disconnect instant not captured | PASS | [Screenshot](evidence/Week%202/Day13/day13-hq-switch-console-timeout.webp) |
| D13-59 | BR-SW1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Console returned to login; reauthentication succeeded. Simulated clock before/after 07:47:55 to 08:13:50 (about 25 min 55 s); exact disconnect instant not captured | PASS | [Screenshot](evidence/Week%202/Day13/day13-br-switch-console-timeout.webp) |


### WAN Routing and NAT Findings

| Stage | BR routes to HQ VLANs | BR default next hop | HQ routes to BR VLANs | Outcome |
|---|---|---|---|---|
| Before primary shutdown | 10.255.0.1 / S0/0/0, metric 11 | 10.255.0.1 | Not captured in this stage | Normal operation |
| Primary down | 10.255.0.5 / S0/0/1, metric 101 | 10.255.0.5 | Not independently captured in this stage | Failover PASS |
| Primary restored | 10.255.0.5 / S0/0/1, metric 11 | 10.255.0.5 | 10.255.0.6 / S0/0/1, metric 11 | Automatic failback FAIL |
| After manual workaround; both links FULL | 10.255.0.1 / S0/0/0, metric 11 | 10.255.0.1 | 10.255.0.2 / S0/0/0, metric 11 | Manual recovery PASS |

Primary link restoration alone did not restore the desired path.
Both routers retained the backup next hop despite FULL adjacencies
and correct costs (primary 10, backup 100) while internal route
metrics showed 11. A later BR routing retest showed the default
route still on backup with a route age of 00:10:04; route age is
not downtime or convergence time. Root cause remains unconfirmed.
See [INC-002](../troubleshooting/INC-002-ospf-primary-recovery.md).

Both Branch clients reached simulated public server 198.51.100.10
over the surviving WAN. The HQ translation table showed four
dynamic ICMP translations for BR-Guest 10.20.20.100 to inside
global address 203.0.113.2, and NAT statistics listed both WAN
serial interfaces as inside. BR-Staff also passed its functional
ping, but its individual NAT mapping was not captured. These
captures do not measure outage duration, throughput or production
availability.

The manual-return routing evidence shows both links FULL and the
desired primary next hops. Subsequent Staff and Guest ICMP captures
demonstrate restored service; no claim of an independently captured
immediate post-manual ping or Day 13 traceroute is made.

### DHCP and ACL Results

| Guest | Renewed IPv4 | Gateway / DHCP Server | DNS | Gateway Ping | External Ping | ISP transit deny |
|---|---|---|---|---|---|---|
| HQ | 10.10.20.100/24 | 10.10.20.1 | 0.0.0.0 | 4/4 | 4/4 | Both destinations 0/4 |
| BR | 10.20.20.100/24 | 10.20.20.1 | 0.0.0.0 | 4/4 | 4/4 | Both destinations 0/4 |

| Access list | DHCP broadcast permit matches | Gateway echo permit matches | ISP transit deny matches | Guest external permit matches |
|---|---:|---:|---:|---:|
| HQ-GUEST-IN | 5 | 4 | 8 | 4 |
| BR-GUEST-IN | 5 | 4 | 8 | 28 |

Counters are cumulative snapshots, not measured increments per
test. DNS configuration/name resolution remains unverified;
the simulated external server was reached by IPv4 address.

### SSH Access Matrix (Observed)

| Source | HQ-R1 | HQ-SW1 | BR-R1 | BR-SW1 |
|---|---|---|---|---|
| HQ-Admin | PERMIT | PERMIT | PERMIT | PERMIT |
| BR-Admin | PERMIT | PERMIT | PERMIT | PERMIT |
| HQ-Staff | DENY | DENY | DENY | DENY |
| BR-Staff | DENY | DENY | OPEN | DENY |
| HQ-Guest | DENY | DENY | DENY | DENY |
| BR-Guest | DENY | DENY | DENY | DENY |

All eight authorized SSH sessions were eventually authenticated.
Earlier rejection of some login attempts did not establish the
cause of the authentication failures. On both switches the observed
User EXEC prompt (>) indicates a successful login, not a verified
privilege-15 session. BR-Admin authenticated to BR-R1 in the
second (remote-labeled) capture after earlier failed attempts.

All four devices explicitly showed VTY 0-4 and 5-15 with
`access-class 15 in`, `exec-timeout 5 0`, `login local`, and
`transport input ssh`. Fifteen of sixteen unique non-admin SSH
targets were demonstrated denied. The BR-Staff test initially
included an invalid concatenated command and then repeated
10.10.99.2; the missing BR-R1 address 10.20.99.1 remains OPEN.
Guest timeouts establish tested end-to-end policy outcomes; they
do not isolate VTY ACL enforcement from the inbound Guest ACL.

### Console Security Results

| Device | Configured Idle Timeout | Session expired | Reauthentication | Clock gap (approx.) |
|---|---|---|---|---|
| HQ-R1 | 5 min | Observed | Successful | 32 min 45 s |
| BR-R1 | 5 min | Observed | Successful | 25 min 48 s |
| HQ-SW1 | 5 min | Observed | Successful | 25 min 53 s |
| BR-SW1 | 5 min | Observed | Successful | 25 min 55 s |

The clock gaps are simulator before/after login measurements,
not the time of disconnect. They establish idle session expiration
and reauthentication following the user's inactivity test,
not exact enforcement at the five-minute boundary. The original
HQ-R1 console-config screenshot showed the required commands but
also contained possible credential text entered into the visible
Username field. Do not publish that image. Retake a clean capture
and rotate any actual credential that was exposed, including any
reused credential, before publishing or distributing the lab.

### Retest Disposition of Earlier Cases

Historical rows and summaries above are retained as originally
recorded. These latest dispositions supersede the corresponding
earlier status when assessing current readiness.

| Earlier Test ID | Previous status | Current disposition | Day 13 evidence |
|---|---|---|---|
| D04-13, D04-14 | RETEST | Direct management-SVI ICMP retest remains pending; management SSH reached switches | SSH matrix; not equivalent to ICMP test |
| D05-08 | OPEN | OPEN: BR-Staff direct local-gateway ping not supplied | Pending |
| D05-09 | OPEN | PASS: both Guest leases and gateways verified | D13-19 through D13-22 |
| D05-10 | OPEN | OPEN: direct DHCP excluded-address inspection not supplied | Pending |
| D07-10 | FAIL | FAIL: automatic HQ primary recovery again unsuccessful | D13-09 |
| D07-11 | FAIL | FAIL: automatic BR primary recovery again unsuccessful | D13-10 |
| D10-21 | OPEN | PASS: HQ Guest renewal | D13-19 |
| D10-22 | OPEN | PASS: BR Guest renewal | D13-20 |
| D10-23 | OPEN | PASS: HQ ISP transit denial | D13-23, D13-25 |
| D10-24 | OPEN | PASS: BR ISP transit denial | D13-24, D13-26 |
| D11-21 through D11-24 | OPEN | PASS: direct inspection of both VTY ranges on all four devices | D13-27 through D13-30 |
| D12-17 | OPEN | PASS: HQ-R1 settings verified privately; sanitized publishable evidence pending | D13-55 |
| D12-25 through D12-28 | OPEN | PASS: idle logout and reauthentication observed; exact five-minute boundary still not measured | D13-56 through D13-59 |

### Evidence Naming and Publication

Keep actual file extensions and corrected capture suffixes; the
links refer to intended Git repository paths. For the initial
timestamped diagnostic screenshots, use these filenames previously
assigned during the lab:

| Original submitted filename | Repository filename |
|---|---|
| image(20261228-092429).png | day13-br-failback-retest.png |
| image(20261228-092446).png | day13-br-ospf-cost.png |
| image(20261228-092615).png | day13-hq-ospf-cost.png |
| image(20261228-092643).png | day13-hq-route-retest.png |
| image(20261228-092857).png | day13-hq-manual-failback.png |
| image(20261228-092911).png | day13-br-manual-failback.png |

The two dedicated immediate post-manual recovery captures were
not separately supplied; the result table cites later successful
ICMP evidence. Before publication, replace the credential-bearing
console configuration capture with the subsequently reviewed
[clean Day 14 capture](evidence/Week%202/Day14/day14-hq-console-config-clean.png). Do not stage the unsafe
original `day13-hq-console-config.webp`. The missing BR-Staff to BR-R1 test was subsequently verified
in [Day 14](evidence/Week%202/Day14/day14-br-staff-ssh-retest.webp).
The historical Day 13 row remains unchanged. This archive contains documentation only, not evidence
images or the Packet Tracer project.

### Summary

| Part | Planned cases | Passed | Failed | Open |
|---|---:|---:|---:|---:|
| WAN and NAT/PAT integration | 18 | 16 | 2 | 0 |
| DHCP and ACL regression | 8 | 8 | 0 | 0 |
| Management security regression | 28 | 27 | 0 | 1 |
| Console security | 5 | 5 | 0 | 0 |
| Total Day 13 | 59 | 56 | 2 | 1 |

Passes include observed console inactivity behavior (not precise
threshold measurement) and later service recovery. Total numbered
planned cases across Day 2-13: 223, including regression cases.
The two failback failures refer to the same open incident
(INC-002), not two distinct root causes. Manual restoration
succeeded and normal WAN routing was re-established. One
SSH destination remains untested. The Day 13 lab result is not
a claim of complete final validation.

No permanent configuration change was required by the Day 13
tests. Both links were observed restored; final write-memory
and .pkt persistence are still to be verified. Credential-safe
publication, outstanding prior cases, DNS, isolated BPDU Guard,
RSA modulus, exact timeout behavior and any further required
end-to-end verification remain follow-up tasks.


## Day 14 - DNS, Final Verification and Handoff

### Scope and recorded change

Both DHCP exclusion configurations were checked. All four router
DHCP pools now include `dns-server 198.51.100.10`, and PUBLIC-SERVER
has the A record `www.enterprise.test -> 198.51.100.10`. All four
Staff/Guest PCs received the expected DNS option and resolved,
pinged and opened the simulated server by name. No permanent
NAT, ACL, WAN cost or switch-policy change was required for this
stage. Day 14 final routing checks reproduced INC-002 on BR-R1;
the latest routing captures confirm recovery with both links FULL.

### Test results

| Test ID | Part | Device | Verification | Expected | Actual | Status | Evidence |
|---|---|---|---|---|---|---|---|
| D14-01 | Prior-case retests | HQ-Admin | Ping local management SVI 10.10.99.2 | 4/4 replies | 4/4, 0% loss | PASS | [day14-hq-admin-svi.webp](evidence/Week%202/Day14/day14-hq-admin-svi.webp) |
| D14-02 | Prior-case retests | BR-Admin | Ping local management SVI 10.20.99.2 | 4/4 replies | Initial 3/4 (25% loss); retest 4/4, 0% loss | PASS | [day14-br-admin-svi.png](evidence/Week%202/Day14/day14-br-admin-svi.png) |
| D14-03 | Prior-case retests | BR-Staff | Ping local gateway 10.20.10.1 | 4/4 replies | 4/4, 0% loss | PASS | [day14-br-staff-gateway.webp](evidence/Week%202/Day14/day14-br-staff-gateway.webp) |
| D14-04 | Prior-case retests | HQ-R1 | DHCP exclusions and bindings | Exclude .1–99 and .200–254 in VLAN 10/20; leases in .100–199 | All four exclusion lines present; automatic leases 10.10.10.100 and 10.10.20.100 | PASS | [day14-hq-dhcp-exclusions.png](evidence/Week%202/Day14/day14-hq-dhcp-exclusions.png) |
| D14-05 | Prior-case retests | BR-R1 | DHCP exclusions and bindings | Exclude .1–99 and .200–254 in VLAN 10/20; leases in .100–199 | All four exclusion lines present; automatic leases 10.20.10.100 and 10.20.20.100 | PASS | [day14-br-dhcp-exclusions.png](evidence/Week%202/Day14/day14-br-dhcp-exclusions.png) |
| D14-06 | Prior-case retests | BR-Staff | SSH to BR-R1 10.20.99.1 | Unauthorized SSH denied | Connection refused by remote host twice | PASS | [day14-br-staff-ssh-retest.webp](evidence/Week%202/Day14/day14-br-staff-ssh-retest.webp) |
| D14-07 | Prior-case retests | HQ-R1 | Clean console configuration evidence | login local; exec-timeout 5 0; logging synchronous | All three visible; no credential entered in visible Username field | PASS | [day14-hq-console-config-clean.png](evidence/Week%202/Day14/day14-hq-console-config-clean.png) |
| D14-08 | DNS and HTTP | PUBLIC-SERVER | DNS A record | www.enterprise.test resolves to 198.51.100.10 | A record visible; successful client resolution independently confirms service | PASS | [day14-dns-server-config.webp](evidence/Week%202/Day14/day14-dns-server-config.webp) |
| D14-09 | DNS and HTTP | HQ-Staff | DHCP renewal, nslookup and FQDN ping | 10.10.10.100/24, gateway 10.10.10.1, DNS 198.51.100.10; resolution and 4/4 ICMP | Correct IP, mask, gateway and DNS; name resolves to 198.51.100.10; 4/4 replies. Initial lookup timed out; subsequent lookups passed. | PASS | [day14-hq-staff-dns.png](evidence/Week%202/Day14/day14-hq-staff-dns.png) |
| D14-10 | DNS and HTTP | HQ-Guest | DHCP renewal, nslookup and FQDN ping | 10.10.20.100/24, gateway 10.10.20.1, DNS 198.51.100.10; resolution and 4/4 ICMP | Correct IP, mask, gateway and DNS; name resolves to 198.51.100.10; 4/4 replies. | PASS | [day14-hq-guest-dns.png](evidence/Week%202/Day14/day14-hq-guest-dns.png) |
| D14-11 | DNS and HTTP | BR-Staff | DHCP renewal, nslookup and FQDN ping | 10.20.10.100/24, gateway 10.20.10.1, DNS 198.51.100.10; resolution and 4/4 ICMP | Correct IP, mask, gateway and DNS; name resolves to 198.51.100.10; 4/4 replies. | PASS | [day14-br-staff-dns.png](evidence/Week%202/Day14/day14-br-staff-dns.png) |
| D14-12 | DNS and HTTP | BR-Guest | DHCP renewal, nslookup and FQDN ping | 10.20.20.100/24, gateway 10.20.20.1, DNS 198.51.100.10; resolution and 4/4 ICMP | Correct IP, mask, gateway and DNS; name resolves to 198.51.100.10; 4/4 replies. | PASS | [day14-br-guest-dns.png](evidence/Week%202/Day14/day14-br-guest-dns.png) |
| D14-13 | DNS and HTTP | HQ-Staff | HTTP by DNS name | Load http://www.enterprise.test | Default Cisco Packet Tracer HTTP page rendered at requested URL | PASS | [day14-hq-staff-http-dns.webp](evidence/Week%202/Day14/day14-hq-staff-http-dns.webp) |
| D14-14 | DNS and HTTP | HQ-Guest | HTTP by DNS name | Load http://www.enterprise.test | Default Cisco Packet Tracer HTTP page rendered at requested URL | PASS | [day14-hq-guest-http-dns.webp](evidence/Week%202/Day14/day14-hq-guest-http-dns.webp) |
| D14-15 | DNS and HTTP | BR-Staff | HTTP by DNS name | Load http://www.enterprise.test | Default Cisco Packet Tracer HTTP page rendered at requested URL | PASS | [day14-br-staff-http-dns.webp](evidence/Week%202/Day14/day14-br-staff-http-dns.webp) |
| D14-16 | DNS and HTTP | BR-Guest | HTTP by DNS name | Load http://www.enterprise.test | Default Cisco Packet Tracer HTTP page rendered at requested URL | PASS | [day14-br-guest-http-dns.webp](evidence/Week%202/Day14/day14-br-guest-http-dns.webp) |
| D14-17 | BPDU Guard | HQ-SW1 Fa0/9 | Inspect access-port configuration | PortFast and BPDU Guard enabled | Both commands present; sticky restrict also configured | PASS | [day14-hq-bpduguard-config.png](evidence/Week%202/Day14/day14-hq-bpduguard-config.png) |
| D14-18 | BPDU Guard | HQ-SW1 Fa0/9 | Controlled unauthorized-switch test | BPDU Guard event or err-disabled state | notconnect; interface down/down (disabled); no BPDU-specific log captured | INCONCLUSIVE | [day14-hq-bpduguard-violation.png](evidence/Week%202/Day14/day14-hq-bpduguard-violation.png) |
| D14-19 | BPDU Guard | HQ-SW1 Fa0/9 | Restore original Guest access port | Port connected after recovery | shutdown/no shutdown; Fa0/9 connected; VLAN 20 | PASS | [day14-hq-bpduguard-recovery.png](evidence/Week%202/Day14/day14-hq-bpduguard-recovery.png) |
| D14-20 | BPDU Guard | HQ-Guest | Local gateway and FQDN connectivity | 4/4 to 10.10.20.1 and www.enterprise.test | 4/4 both; 0% loss; correct IP/DNS visible; earlier DHCP request failed | PASS | [day14-hq-guest-bpdu-recovery.png](evidence/Week%202/Day14/day14-hq-guest-bpdu-recovery.png) |
| D14-21 | BPDU Guard | BR-SW1 Fa0/9 | Inspect access-port configuration | PortFast and BPDU Guard enabled | Direct Part 3 evidence not supplied; deferred by lab owner | OPEN | Not supplied (deferred) |
| D14-22 | BPDU Guard | BR-SW1 Fa0/9 | Controlled unauthorized-switch test | BPDU Guard event or err-disabled state | Direct Part 3 evidence not supplied; deferred by lab owner | OPEN | Not supplied (deferred) |
| D14-23 | BPDU Guard | BR-SW1 Fa0/9 | Restore original Guest access port | Port connected after recovery | Direct Part 3 evidence not supplied; deferred by lab owner | OPEN | Not supplied (deferred) |
| D14-24 | BPDU Guard | BR-Guest | Local gateway and FQDN connectivity | 4/4 to 10.20.20.1 and www.enterprise.test | 4/4 both, 0% loss; does not demonstrate preceding BR BPDU Guard violation/recovery | PASS | [day14-br-guest-bpdu-recovery.png](evidence/Week%202/Day14/day14-br-guest-bpdu-recovery.png) |
| D14-25 | Final configuration and persistence | HQ-R1 | Initial final routing check | Both FULL; remote LAN routes metric 11 via 10.255.0.2/S0/0/0; intended default | Two FULL adjacencies; all three BR LAN routes metric 11 via 10.255.0.2/S0/0/0; static ISP default 203.0.113.1 | PASS | [day14-hq-final-routing.png](evidence/Week%202/Day14/day14-hq-final-routing.png) |
| D14-26 | Final configuration and persistence | BR-R1 | Initial final routing check | Both FULL; remote LAN routes metric 11 via 10.255.0.1/S0/0/0; intended default | Two FULL adjacencies; all three HQ LAN routes metric 11 and O*E2 default via backup 10.255.0.5/S0/0/1 | FAIL | [day14-br-final-routing.png](evidence/Week%202/Day14/day14-br-final-routing.png) |
| D14-27 | Final configuration and persistence | HQ-R1 | show ip interface brief | Operational router subinterfaces and WAN; HQ ISP up/up | G0/0 and .10/.20/.99/.999, both serials up/up; correct addresses; HQ G0/1 up/up | PASS | [day14-hq-final-interfaces.png](evidence/Week%202/Day14/day14-hq-final-interfaces.png) |
| D14-28 | Final configuration and persistence | BR-R1 | show ip interface brief | Operational router subinterfaces and WAN; HQ ISP up/up | G0/0 and .10/.20/.99/.999, both serials up/up; correct addresses; unused G0/1 administratively down | PASS | [day14-br-final-interfaces.png](evidence/Week%202/Day14/day14-br-final-interfaces.png) |
| D14-29 | Final configuration and persistence | HQ-R1 | DHCP pool configuration and bindings | Both pools have correct gateways, DNS 198.51.100.10 and valid leases | Both pools show correct networks/gateways/DNS; leases 10.10.10.100 and 10.10.20.100 | PASS | [day14-hq-final-dhcp.png](evidence/Week%202/Day14/day14-hq-final-dhcp.png) |
| D14-30 | Final configuration and persistence | BR-R1 | DHCP pool configuration and bindings | Both pools have correct gateways, DNS 198.51.100.10 and valid leases | Both pools show correct networks/gateways/DNS; leases 10.20.10.100 and 10.20.20.100 | PASS | [day14-br-final-dhcp.png](evidence/Week%202/Day14/day14-br-final-dhcp.png) |
| D14-31 | Final configuration and persistence | HQ-SW1 | VLAN and trunk | Fa0/1 VLAN10, Fa0/9 VLAN20, Fa0/17 VLAN99; Gi0/1 trunk native 999; allow 10,20,99,999 | All expected VLANs/ports; Gi0/1 trunking and all four VLANs forwarding | PASS | [day14-hq-final-vlan-trunk.png](evidence/Week%202/Day14/day14-hq-final-vlan-trunk.png) |
| D14-32 | Final configuration and persistence | BR-SW1 | VLAN and trunk | Fa0/1 VLAN10, Fa0/9 VLAN20, Fa0/17 VLAN99; Gi0/1 trunk native 999; allow 10,20,99,999 | All expected VLANs/ports; Gi0/1 trunking and all four VLANs forwarding | PASS | [day14-br-final-vlan-trunk.webp](evidence/Week%202/Day14/day14-br-final-vlan-trunk.webp) |
| D14-33 | Final configuration and persistence | HQ-SW1 | Switch port status | Four active links; 22 unused ports disabled in VLAN999 | All four connected; all 22 unused disabled | PASS | [day14-hq-final-switch-status.png](evidence/Week%202/Day14/day14-hq-final-switch-status.png) |
| D14-34 | Final configuration and persistence | BR-SW1 | Switch port status | Four active links; 22 unused ports disabled in VLAN999 | All four connected; all 22 unused disabled | PASS | [day14-br-final-switch-status.png](evidence/Week%202/Day14/day14-br-final-switch-status.png) |
| D14-35 | Final configuration and persistence | HQ-SW1 | Port security and sticky MAC table | Max/current 1 each; restrict; three authorized sticky entries | All three active access ports max/current 1; restrict; original three sticky MACs; zero current violations | PASS | [day14-hq-final-port-security.png](evidence/Week%202/Day14/day14-hq-final-port-security.png) |
| D14-36 | Final configuration and persistence | BR-SW1 | Port security and sticky MAC table | Max/current 1 each; restrict; three authorized sticky entries | All three active access ports max/current 1; restrict; original three sticky MACs; zero current violations | PASS | [day14-br-final-port-security.png](evidence/Week%202/Day14/day14-br-final-port-security.png) |
| D14-37 | Final configuration and persistence | HQ-R1 | OSPF serial interface costs | Primary 10, backup 100; both up/up and adjacent | Both costs as designed; process 1 Area 0, both interfaces point-to-point and adjacent | PASS | [day14-hq-ospf-costs.png](evidence/Week%202/Day14/day14-hq-ospf-costs.png) |
| D14-38 | Final configuration and persistence | BR-R1 | OSPF serial interface costs | Primary 10, backup 100; both up/up and adjacent | Both costs as designed; process 1 Area 0, both interfaces point-to-point and adjacent | PASS | [day14-br-ospf-costs.png](evidence/Week%202/Day14/day14-br-ospf-costs.png) |
| D14-39 | Final configuration and persistence | HQ-R1 | Routing retest after manual mitigation | Both FULL and primary next hop 10.255.0.2; intended default | Both FULL; all remote LAN routes metric 11 through 10.255.0.2/S0/0/0; static default 203.0.113.1 | PASS | [day14-hq-final-routing-retest.png](evidence/Week%202/Day14/day14-hq-final-routing-retest.png) |
| D14-40 | Final configuration and persistence | BR-R1 | Routing retest after manual mitigation | Both FULL and primary next hop 10.255.0.1; intended default | Both FULL; all remote LAN routes metric 11 through 10.255.0.1/S0/0/0; O*E2 default [110/1] via 10.255.0.1 | PASS | [day14-br-final-routing-retest.png](evidence/Week%202/Day14/day14-br-final-routing-retest.png) |
| D14-41 | Final configuration and persistence | HQ-R1 | write memory | [OK] after final verification | Lab owner reported completion; save image not submitted for independent review | REPORTED | Expected: `day14-hq-r1-save.png` (owner-reported; not reviewed) |
| D14-42 | Final configuration and persistence | BR-R1 | write memory | [OK] after final verification | Lab owner reported completion; save image not submitted for independent review | REPORTED | Expected: `day14-br-r1-save.png` (owner-reported; not reviewed) |
| D14-43 | Final configuration and persistence | HQ-SW1 | write memory | [OK] after final verification | Lab owner reported completion; save image not submitted for independent review | REPORTED | Expected: `day14-hq-sw1-save.png` (owner-reported; not reviewed) |
| D14-44 | Final configuration and persistence | BR-SW1 | write memory | [OK] after final verification | Lab owner reported completion; save image not submitted for independent review | REPORTED | Expected: `day14-br-sw1-save.png` (owner-reported; not reviewed) |
| D14-45 | Final configuration and persistence | Packet Tracer | Final topology and .pkt save | No temporary test switch; intended links connected; project saved | Lab owner reported completion; final topology capture and .pkt bytes not supplied | REPORTED | Expected: `day14-final-topology.png` (owner-reported; not reviewed) |

### Final addressing and services

| Client | Lease /24 | Gateway | DNS | FQDN ping | HTTP by name |
|---|---|---|---|---|---|---|
| HQ-Staff | 10.10.10.100 | 10.10.10.1 | 198.51.100.10 | 4/4 | Loaded |
| HQ-Guest | 10.10.20.100 | 10.10.20.1 | 198.51.100.10 | 4/4 | Loaded |
| BR-Staff | 10.20.10.100 | 10.20.10.1 | 198.51.100.10 | 4/4 | Loaded |
| BR-Guest | 10.20.20.100 | 10.20.20.1 | 198.51.100.10 | 4/4 | Loaded |

HQ-Staff had an initial DNS timeout before successful retries.
BR-Admin had an initial ICMP timeout before a 4/4 direct retest.
Initial failure causes are unconfirmed. HTTP evidence shows the
default simulated Cisco Packet Tracer page, not a custom web app.

### Retest disposition

Historical Day 2–13 rows remain unchanged; use this register as
the latest disposition of their corresponding cases.

| Earlier case | Day 14 current disposition | New case |
|---|---|---|
| D04-13, D04-14 | PASS: both local management-SVI ICMP tests now 4/4 on retest | D14-01–02 |
| D05-08 | PASS: BR-Staff local gateway 4/4 | D14-03 |
| D05-10 | PASS: both routers' DHCP exclusions directly inspected | D14-04–05 |
| D13-45 | PASS: missing BR-Staff negative SSH target denied twice; all eight Staff and eight Guest negative destinations verified across Days 13–14 | D14-06 |
| D12-17 / D13-55 | PASS: clean HQ console config evidence now reviewed | D14-07 |
| D05-09 | PASS: both Guest IPv4/gateway/DNS configurations confirmed | D14-10, D14-12 |
| D07-10/11; D13-09/10 | Automatic failback remains FAIL/OPEN incident; latest HQ primary state correct, BR wrong next hop reproduced; manual mitigation verified | D14-25–26, D14-39–40 |

The Day 13 console privacy issue is resolved for the replacement
capture, not necessarily for credentials that may have been exposed.
Exclude the unsafe original and rotate any actual exposed/reused
credentials before publication. Prior test results do not prove
precise timeout thresholds or RSA modulus.

### BPDU Guard disposition

HQ Fa0/9 running configuration shows both PortFast and BPDU Guard.
The attempted violation produced `notconnect` and down/down
(disabled), not a conclusively BPDU-triggered err-disabled event.
No BPDU-specific log was demonstrated; record INCONCLUSIVE rather
than PASS or a confirmed mechanism failure. HQ Fa0/9 returned to
connected after shutdown/no shutdown; each Guest PC reached its
gateway and simulated public server by name (4/4). Branch Part 3
direct switch configuration, test and recovery captures were deferred.
Final switch checks confirm all links returned to their expected
state, but are not proof that the Branch BPDU-specific test occurred.
Do not conclude that the simulator itself is defective.

### Final routing and known issue

Both router interface-cost captures show primary 10 and backup 100.
Initial HQ routes used 10.255.0.2/S0/0/0 correctly. Initial BR routes
to all three HQ VLANs and OSPF default used 10.255.0.5/S0/0/1 despite
FULL neighbors and metric 11 on internal routes. After manual
mitigation, both neighbor pairs were FULL; HQ and BR remote LAN
routes were via 10.255.0.2 and 10.255.0.1 respectively (S0/0/0,
metric 11); BR O*E2 default was [110/1] via 10.255.0.1.
The HQ capture includes the backup interface returning to UP/FULL.
No separate synchronized intermediate capture or new post-mitigation
endpoint ping was submitted. The incident remains OPEN, not a
verified permanent fix. See [INC-002](../troubleshooting/INC-002-ospf-primary-recovery.md).

### Evidence naming and persistence

The table uses canonical repository filenames and the observed
extensions. Keep one best capture for each filename: remove browser
duplicate suffixes such as (1)/(2) after checking the actual bytes;
do not change .webp into .png by renaming. The updated
`day14-br-admin-svi.png` includes the successful second ping.
Rename the three newly submitted timestamped files as follows:

| Submitted filename | Canonical filename |
|---|---|
| image(20261229-155618).png | day14-br-ospf-costs.png |
| image(20261229-155705).png | day14-hq-final-routing-retest.png |
| image(20261229-155743).png | day14-br-final-routing-retest.png |

Keep the original BR final-routing failure image as well as both
successful routing retests. The owner reported that final saves and
topology were completed. The four `write memory` screenshots,
final topology and latest .pkt have not been supplied for review,
so five cases are REPORTED, not PASS. This documentation overlay
does not include images or the .pkt. Add the existing evidence
and actual updated .pkt locally before committing, after privacy review.

### Summary

| Part | Numbered cases | PASS | FAIL | INCONCLUSIVE | OPEN | REPORTED |
|---|---|---|---|---|---|---|
| Prior-case retests | 7 | 7 | 0 | 0 | 0 | 0 |
| DNS and HTTP | 9 | 9 | 0 | 0 | 0 | 0 |
| BPDU Guard | 8 | 4 | 0 | 1 | 3 | 0 |
| Final configuration and persistence | 21 | 15 | 1 | 0 | 0 | 5 |
| Total Day 14 | 45 | 35 | 1 | 1 | 3 | 5 |

The 45 numbered cases include the original routing failure and later
passes, 3 deferred Branch-specific BPDU checks, and 5 owner-reported
handoff/persistence checks. There are 37 reviewed outcomes (35 PASS,
1 FAIL, 1 INCONCLUSIVE), 3 deferred, and 5 reported. These counts are
not 45 unique requirements or a claim of production readiness.
The planned Day 14 evidence list is 42 captures (37 reviewed,
5 reported). Numbered Day 2–14 cases total 268 including regression
and retests. The historical Day 13 failures and gaps remain visible
as history; the Day 14 register records their latest disposition.
