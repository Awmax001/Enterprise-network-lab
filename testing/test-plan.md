# Network Test Plan

## 1. Overview

This document defines the verification procedures
and acceptance criteria for the Multi-Site Enterprise
Network Lab.

The test plan covers physical connectivity,
VLAN segmentation, switch security, inter-VLAN
routing, DHCP services, redundant WAN connectivity, OSPF,
ISP connectivity, default routing, centralized NAT/PAT, guest access control
and SSH remote management.

## 2. Test Environment

| Component | Specification |
|---|---|
| Simulation Platform | Cisco Packet Tracer |
| Router | Cisco 2911 |
| Switch | Cisco 2960 |
| WAN Module | HWIC-2T |
| Client Devices | PC-PT |
| Network Sites | Headquarters and Branch Office |
| Network Protocol | IPv4 |

## 3. Test Methodology

- Verify physical connectivity before Layer 2 testing.
- Verify VLAN membership and trunk configuration.
- Verify IP addressing and routing tables.
- Perform ICMP connectivity tests.
- Inspect protocol behavior using Simulation Mode.
- Record actual results and supporting screenshots.
- Retest failed cases after corrective actions.

## 4. Test Status Definitions

| Status | Description |
|---|---|
| PASS | Actual result meets the expected result |
| FAIL | Actual result does not meet the expected result |
| OPEN | Verification is pending |
| RETEST | Additional verification is required |
| N/A | Test case is not applicable |
| INCONCLUSIVE | Test attempted; evidence does not isolate the expected mechanism |
| REPORTED | Lab owner reported completion; independent evidence not reviewed |

## 5. Day 1 - Network Design Review

### Objective

Validate the network design before implementation.

### Design Checklist

- Verify the logical network topology.
- Verify device inventory and interface mapping.
- Verify VLAN allocation.
- Verify IPv4 subnet allocation.
- Verify default gateway addresses.
- Verify DHCP allocation ranges.
- Verify primary and backup WAN addressing.
- Confirm that IP subnets do not overlap.

### Reference Documents

- [Network Requirements](../docs/requirements.md)
- [Technical Design](../docs/technical-design.md)
- [IP Addressing Plan](../docs/ip-addressing-plan.md)
- [Interface Mapping](../docs/interface-mapping.md)

## 6. Day 2 - Physical Connectivity

### Objective

Verify device connectivity and interface availability
at both office locations.

### Test Cases

| Test ID | Device | Verification Command | Expected Result |
|---|---|---|---|
| D02-01 | HQ-R1 | show ip interface brief | G0/0 up/up |
| D02-02 | BR-R1 | show ip interface brief | G0/0 up/up |
| D02-03 | HQ-R1 | show cdp neighbors | HQ-SW1 detected |
| D02-04 | BR-R1 | show cdp neighbors | BR-SW1 detected |
| D02-05 | HQ-SW1 | show interfaces status | Expected client and uplink ports connected |
| D02-06 | BR-SW1 | show interfaces status | Expected client and uplink ports connected |

### Acceptance Criteria

- Both router-to-switch links are operational.
- Connected devices match the interface mapping.
- CDP identifies the expected neighboring devices.
- Required serial interfaces are available.

## 7. Day 3 - VLAN, Trunk and Switch Security

### Objective

Verify network segmentation, trunk configuration,
management interfaces and basic Layer 2 security.

### Test Cases

| Test ID | Device | Verification Command | Expected Result |
|---|---|---|---|
| D03-01 | HQ-SW1 | show vlan brief | VLANs 10, 20, 99 and 999 configured |
| D03-02 | BR-SW1 | show vlan brief | VLANs 10, 20, 99 and 999 configured |
| D03-03 | HQ-SW1 | show interfaces trunk | Gi0/1 trunking with native VLAN 999 |
| D03-04 | BR-SW1 | show interfaces trunk | Gi0/1 trunking with native VLAN 999 |
| D03-05 | HQ-SW1 | show interfaces status | Active ports connected and unused ports disabled |
| D03-06 | BR-SW1 | show interfaces status | Active ports connected and unused ports disabled |
| D03-07 | HQ-SW1 | show ip interface brief | VLAN 99 at 10.10.99.2 up/up |
| D03-08 | BR-SW1 | show ip interface brief | VLAN 99 at 10.20.99.2 up/up |
| D03-09 | HQ-SW1 | show port-security interface fa0/1 | Port security enabled with maximum one MAC |
| D03-10 | BR-SW1 | show port-security interface fa0/1 | Port security enabled with maximum one MAC |

### Additional Security Verification

- Verify PortFast on client-facing interfaces.
- Verify BPDU Guard configuration.
- Verify sticky MAC address learning.
- Verify port security violation mode.
- Verify allowed VLANs on trunk interfaces.

### Acceptance Criteria

- Access ports belong to the assigned VLANs.
- Trunk ports allow VLANs 10, 20, 99 and 999.
- Native VLAN configuration matches at both ends.
- Management SVIs are operational.
- Unused switch ports are administratively disabled.
- Basic switch security settings match the design.

## 8. Day 4 - Inter-VLAN Routing

### Objective

Verify Router-on-a-Stick, IPv4 addressing,
local gateway connectivity and packet forwarding.

### Test Cases

| Test ID | Device | Verification | Expected Result |
|---|---|---|---|
| D04-01 | HQ-R1 | show ip interface brief | Required subinterfaces up/up |
| D04-02 | BR-R1 | show ip interface brief | Required subinterfaces up/up |
| D04-03 | HQ-R1 | show ip route | Three connected LAN networks |
| D04-04 | BR-R1 | show ip route | Three connected LAN networks |
| D04-05 | HQ-Staff | ping 10.10.10.1 | 100% success |
| D04-06 | HQ-Guest | ping 10.10.20.1 | 100% success |
| D04-07 | HQ-Admin | ping 10.10.99.1 | 100% success |
| D04-08 | BR-Staff | ping 10.20.10.1 | 100% success |
| D04-09 | BR-Guest | ping 10.20.20.1 | 100% success |
| D04-10 | BR-Admin | ping 10.20.99.1 | 100% success |
| D04-11 | HQ-Staff | Ping and traceroute to HQ-Guest | Successful inter-VLAN communication |
| D04-12 | BR-Staff | Ping and traceroute to BR-Guest | Successful inter-VLAN communication |
| D04-13 | HQ-Admin | ping 10.10.99.2 | Management SVI reachable |
| D04-14 | BR-Admin | ping 10.20.99.2 | Management SVI reachable |
| D04-15 | HQ-Staff | ARP packet inspection | Default gateway MAC resolved |
| D04-16 | HQ-R1 | ICMP packet inspection | Layer 2 headers rewritten during routing |
| D04-17 | HQ Network | Packet Tracer Simulation Mode | Successful ICMP packet forwarding |

### Acceptance Criteria

- All client subnet masks match the addressing plan.
- All local default gateways are reachable.
- Inter-VLAN routing operates at both locations.
- Management interfaces are reachable.
- ARP and ICMP behavior matches the network design.

If an initial ping experiences packet loss,
repeat the test and record both results.

Guest restrictions will be implemented
during the ACL configuration phase.

## 9. Day 5 - DHCP Implementation

### Objective

Verify automatic IPv4 address allocation
for staff and guest networks.

### Expected DHCP Configuration

| Client | Expected IP Range | Subnet Mask | Gateway |
|---|---|---|---|
| HQ-Staff | 10.10.10.100-199 | 255.255.255.0 | 10.10.10.1 |
| HQ-Guest | 10.10.20.100-199 | 255.255.255.0 | 10.10.20.1 |
| BR-Staff | 10.20.10.100-199 | 255.255.255.0 | 10.20.10.1 |
| BR-Guest | 10.20.20.100-199 | 255.255.255.0 | 10.20.20.1 |

### Test Cases

| Test ID | Device | Verification | Expected Result |
|---|---|---|---|
| D05-01 | HQ-R1 | show ip dhcp binding | Valid HQ-STAFF lease |
| D05-02 | HQ-R1 | show ip dhcp binding | Valid HQ-GUEST lease |
| D05-03 | BR-R1 | show ip dhcp binding | Valid BR-STAFF lease |
| D05-04 | BR-R1 | show ip dhcp binding | Valid BR-GUEST lease |
| D05-05 | HQ-Staff | ipconfig | Correct IP, subnet mask and gateway |
| D05-06 | BR-Staff | ipconfig | Correct IP, subnet mask and gateway |
| D05-07 | HQ-Staff | ping 10.10.10.1 | 100% success |
| D05-08 | BR-Staff | ping 10.20.10.1 | 100% success |
| D05-09 | Guest Clients | ipconfig and local gateway ping | Correct configuration and successful ping |
| D05-10 | HQ-R1 / BR-R1 | show running-config | Correct DHCP excluded ranges |

### Verification Procedure

1. Enable DHCP on staff and guest PCs.
2. Verify assigned addresses using ipconfig.
3. Verify DHCP bindings on the site routers.
4. Inspect DHCP pool information.
5. Test connectivity to each local default gateway.
6. Verify excluded address ranges.
7. Record results and supporting evidence.

### Acceptance Criteria

- All four DHCP pools provide valid addresses.
- Addresses fall within the planned ranges.
- Clients receive the correct subnet masks.
- Clients receive the correct default gateways.
- Local gateway connectivity tests succeed.
- Reserved infrastructure addresses are excluded.
- Management devices retain static addressing.

## 10. Day 6 - WAN Connectivity

### Objective

Verify the primary and backup serial WAN links
between HQ-R1 and BR-R1.

### Expected WAN Configuration

| Link | Interface | HQ Address | BR Address | Subnet |
|---|---|---|---|---|
| Primary | S0/0/0 | 10.255.0.1 | 10.255.0.2 | 10.255.0.0/30 |
| Backup | S0/0/1 | 10.255.0.5 | 10.255.0.6 | 10.255.0.4/30 |

### Serial Clocking

| Device | Interface | Role | Clock Rate |
|---|---|---|---|
| HQ-R1 | S0/0/0 | DTE | Received |
| HQ-R1 | S0/0/1 | DTE | Received |
| BR-R1 | S0/0/0 | DCE | 64000 bps |
| BR-R1 | S0/0/1 | DCE | 64000 bps |

### Test Cases

| Test ID | Device | Verification | Expected Result |
|---|---|---|---|
| D06-01 | HQ-R1 | show ip interface brief | Both serial interfaces up/up |
| D06-02 | BR-R1 | show ip interface brief | Both serial interfaces up/up |
| D06-03 | HQ-R1 | show controllers serial 0/0/0 and 0/0/1 | DTE on both interfaces |
| D06-04 | BR-R1 | show controllers serial 0/0/0 and 0/0/1 | DCE with 64000 bps |
| D06-05 | HQ-R1 | ping 10.255.0.2 | 100% success |
| D06-06 | HQ-R1 | ping 10.255.0.6 | 100% success |
| D06-07 | BR-R1 | ping 10.255.0.1 | 100% success |
| D06-08 | BR-R1 | ping 10.255.0.5 | 100% success |
| D06-09 | HQ-R1 | show ip route | Both WAN subnets directly connected |
| D06-10 | BR-R1 | show ip route | Both WAN subnets directly connected |

### Acceptance Criteria

- All four serial interfaces are up/up.
- Serial IP addresses match the addressing plan.
- DCE and DTE roles are correctly assigned.
- Both DCE interfaces provide the expected clock rate.
- Primary WAN connectivity succeeds in both directions.
- Backup WAN connectivity succeeds in both directions.
- Both WAN subnets appear in both routing tables.

Inter-site LAN routing and automatic WAN failover
will be verified after OSPF implementation.

## 11. Day 7 - OSPF and WAN Failover Test Plan

### Objective

Verify OSPF neighbor establishment, dynamic
route advertisement, preferred path selection,
WAN failover and primary link recovery.

### Test Cases

| Test ID | Verification | Expected Result |
|---|---|---|
| D07-01 | HQ show ip ospf neighbor | Two FULL adjacencies |
| D07-02 | BR show ip ospf neighbor | Two FULL adjacencies |
| D07-03 | HQ show ip route ospf | Remote routes via S0/0/0 |
| D07-04 | BR show ip route ospf | Remote routes via S0/0/0 |
| D07-05 | HQ-Staff ping and tracert to BR-Staff | Successful communication via primary WAN |
| D07-06 | BR-Staff ping and tracert to HQ-Staff | Successful communication via primary WAN |
| D07-07 | HQ routing after primary failure | Routes via S0/0/1 |
| D07-08 | BR routing after primary failure | Routes via S0/0/1 |
| D07-09 | Connectivity after failover | Successful communication via backup WAN |
| D07-10 | HQ automatic primary recovery | Routes return to S0/0/0 |
| D07-11 | BR automatic primary recovery | Routes return to S0/0/0 |
| D07-12 | Connectivity after primary restoration | Successful communication |
| D07-13 | HQ manual recovery verification | Correct primary next hop |
| D07-14 | BR manual recovery verification | Correct primary next hop |
| D07-15 | Manual recovery connectivity | Successful ping and primary path traceroute |

### Acceptance Criteria

- Both WAN links establish FULL OSPF adjacencies.
- Remote LAN routes are dynamically learned.
- The primary WAN is preferred during normal operation.
- The backup WAN is selected after primary failure.
- Client connectivity succeeds after convergence.
- The primary path is selected after link recovery.

### Incident Handling

If automatic primary path recovery fails,
record the routing state and perform controlled
troubleshooting.

Manual recovery results must be recorded
separately from automatic recovery results.

## 12. Day 8 - ISP Connectivity and Default Routing

### Objective

Verify the headquarters connection to the simulated ISP, static public
server IPv4 configuration, upstream connectivity, and default route
distribution from HQ-R1 to BR-R1 using OSPF.

### Expected Addressing

| Device | Interface | IPv4 Address |
|---|---|---|
| HQ-R1 | G0/1 | 203.0.113.2/30 |
| ISP-R1 | G0/0 | 203.0.113.1/30 |
| ISP-R1 | G0/1 | 198.51.100.1/24 |
| PUBLIC-SERVER | F0 | 198.51.100.10/24 |

PUBLIC-SERVER default gateway: `198.51.100.1`.
Configured DNS server address: `198.51.100.10`.

### Test Cases

| Test ID | Device | Verification | Expected Result |
|---|---|---|---|
| D08-01 | HQ-R1 | G0/1 interface status | 203.0.113.2, up/up |
| D08-02 | ISP-R1 | G0/0 interface status | 203.0.113.1, up/up |
| D08-03 | ISP-R1 | G0/1 interface status | 198.51.100.1, up/up |
| D08-04 | PUBLIC-SERVER | Static IPv4 configuration | 198.51.100.10/24, gateway 198.51.100.1, DNS 198.51.100.10 |
| D08-05 | HQ-R1 | ping 203.0.113.1 | 5/5 ICMP replies |
| D08-06 | ISP-R1 | ping 198.51.100.10 | 5/5 ICMP replies |
| D08-07 | HQ-R1 | show ip route | S* 0.0.0.0/0 via 203.0.113.1 |
| D08-08 | BR-R1 | show ip route and show ip route ospf | O*E2 0.0.0.0/0 via 10.255.0.1 on S0/0/0 |
| D08-09 | HQ-R1 | ping 198.51.100.10 | 5/5 ICMP replies |
| D08-10 | Network topology | Visual link status | Both ISP-facing links active |
| D08-11 | PUBLIC-SERVER | HTTP service and browser test (local or authorized LAN client after NAT) | HTTP enabled and default page loads |
 
### Acceptance Criteria

- HQ-R1 and ISP-R1 interfaces are up/up and match the addressing plan.
- PUBLIC-SERVER uses the planned static IPv4 address, mask, gateway and DNS address.
- All three router-originated ICMP tests achieve 100% success.
- HQ-R1 installs the expected static default route via ISP-R1.
- BR-R1 learns the OSPF external type 2 default route through HQ-R1.
- The network topology shows both ISP-facing links active.
- The server HTTP service is enabled and a browser loads the default page.
  A successful authorized LAN-client HTTP test after NAT is accepted as
  equivalent application-level evidence; record any later retest separately.

### Scope and Evidence

This stage verifies router-level external connectivity, not actual Internet
access. LAN-client public server access and NAT/PAT are scheduled for Day 9.
DNS service and default route failover need separate functional verification.

Store screenshots in `testing/evidence/Week 2/Day8/`. Record observed
results in [Network Test Results](test-results.md).

## 13. Day 9 - NAT/PAT Implementation

### Objective

Verify centralized PAT overload through HQ-R1 for Staff and Guest VLANs
at both office locations. Demonstrate application-level HTTP access and
translation of multiple inside-local addresses to one outside IP.

### Test Cases

| Test ID | Device | Verification | Expected Result |
|---|---|---|---|
| D09-01 | HQ-Staff | ping 198.51.100.10 | 4/4 replies (0% loss) |
| D09-02 | HQ-Guest | ping 198.51.100.10 | 4/4 replies (0% loss) |
| D09-03 | BR-Staff | ping 198.51.100.10 | 4/4 replies (0% loss) |
| D09-04 | BR-Guest | ping 198.51.100.10 | 4/4 replies (0% loss) |
| D09-05 | HQ-Staff | Browse http://198.51.100.10 | Public Server default page loads |
| D09-06 | BR-Staff | Browse http://198.51.100.10 | Public Server default page loads |
| D09-07 | HQ-R1 | show ip nat translations | Multiple inside-local addresses share 203.0.113.2 using distinct TCP ports |
| D09-08 | HQ-R1 | show ip nat statistics | Four inside interfaces, one outside interface, active translations and NAT hits |
| D09-09 | HQ-R1 | show access-lists 1 | All four Staff/Guest subnets permitted and matched by observed traffic |
 
### Acceptance Criteria

- All four Staff and Guest PCs reach PUBLIC-SERVER by ICMP with zero
  packet loss on successful retest.
- HQ-Staff and BR-Staff can load the HTTP page at 198.51.100.10.
- PAT translation entries show shared global IP 203.0.113.2 and distinct
  TCP ports for the two observed client sessions.
- HQ-R1 G0/1 is outside; G0/0.10, G0/0.20, S0/0/0 and S0/0/1 are inside.
- Standard ACL 1 selects all four Staff/Guest subnets.
- NAT/PAT over the backup WAN and guest access restrictions must be
  validated separately.

### Scope and Evidence

The public server and ISP are part of the simulation. These tests use
the server IP directly, so DNS service is not tested. Management
VLAN 99 is outside the NAT selection policy.

Store screenshots in `testing/evidence/Week 2/Day9/`. Record observed
results in [Network Test Results](test-results.md).

## 14. Day 10 - Extended ACL and Guest Network Isolation

### Objective

Enforce routed IPv4 separation of Guest VLAN 20 from Staff and
Management networks at both locations while preserving local gateway
ping, DHCP, permitted external access and Staff connectivity.

### Test Cases

| Test ID | Device | Verification | Expected Result |
|---|---|---|---|
| D10-01 | HQ-Guest | ping 10.10.10.100 (HQ-Staff) | Denied; 0/4 echo replies |
| D10-02 | HQ-Guest | ping 10.20.10.100 (BR-Staff) | Denied; 0/4 echo replies |
| D10-03 | HQ-Guest | ping 10.10.99.2 (HQ-SW1 management) | Denied; 0/4 echo replies |
| D10-04 | HQ-Guest | ping 10.20.99.2 (BR-SW1 management) | Denied; 0/4 echo replies |
| D10-05 | HQ-Guest | ping 10.10.20.1 (own gateway) | 4/4 replies |
| D10-06 | HQ-Guest | ping 198.51.100.10 (Public Server) | 4/4 replies |
| D10-07 | HQ-Guest | Browse http://198.51.100.10 | Default page loads |
| D10-08 | BR-Guest | ping 10.10.10.100 (HQ-Staff) | Denied; 0/4 echo replies |
| D10-09 | BR-Guest | ping 10.20.10.100 (BR-Staff) | Denied; 0/4 echo replies |
| D10-10 | BR-Guest | ping 10.10.99.2 (HQ-SW1 management) | Denied; 0/4 echo replies |
| D10-11 | BR-Guest | ping 10.20.99.2 (BR-SW1 management) | Denied; 0/4 echo replies |
| D10-12 | BR-Guest | ping 10.20.20.1 (own gateway) | 4/4 replies |
| D10-13 | BR-Guest | ping 198.51.100.10 (Public Server) | 4/4 replies |
| D10-14 | BR-Guest | Browse http://198.51.100.10 | Default page loads |
| D10-15 | HQ-R1 | show access-lists HQ-GUEST-IN; show ip interface g0/0.20 | Correct rules, hit counters and inbound binding |
| D10-16 | BR-R1 | show access-lists BR-GUEST-IN; show ip interface g0/0.20 | Correct rules, hit counters and inbound binding |
| D10-17 | HQ-Staff | ping 10.20.10.100 (remote Staff) | 4/4 replies |
| D10-18 | HQ-Staff | ping 198.51.100.10 (Public Server) | 4/4 replies |
| D10-19 | BR-Staff | ping 10.10.10.100 (remote Staff) | 4/4 replies |
| D10-20 | BR-Staff | ping 198.51.100.10 (Public Server) | 4/4 replies |
| D10-21 | HQ-Guest | Release/renew DHCP lease; verify IP, mask and gateway | Valid 10.10.20.0/24 lease and gateway 10.10.20.1 |
| D10-22 | BR-Guest | Release/renew DHCP lease; verify IP, mask and gateway | Valid 10.20.20.0/24 lease and gateway 10.20.20.1 |
| D10-23 | HQ-Guest | ping ISP transit addresses 203.0.113.1 and 203.0.113.2 | Both destinations denied |
| D10-24 | BR-Guest | ping ISP transit addresses 203.0.113.1 and 203.0.113.2 | Both destinations denied |

### Acceptance Criteria

- HQ and BR Guests receive no ICMP echo replies from either Staff
  host or either management switch IP.
- Guests can ping their own default gateway and the simulated public server.
- Both Guest clients load the public server HTTP page.
- Both extended ACLs are correctly attached inbound on G0/0.20 and
  demonstrate deny and permit matches.
- Both Staff clients retain inter-site and public-server ICMP access.
- Both Guest DHCP clients can obtain a valid new lease after ACL activation.
- Guest traffic to the two ISP transit IPs is denied.

A blocked ping is a PASS when denial is the expected result. A
failed positive-connectivity test requires retest and recorded findings.

### Scope and Evidence

The initial before-ACL baseline captures are recommended for comparison
but are not numbered test cases. If not captured, record the limitation
without removing an active policy solely to create evidence.

Test the two DHCP renewals and ISP transit-address denies separately;
a configured ACL or an unrelated hit counter is not conclusive proof
of these functional results. The policy does not isolate same-VLAN
Layer 2 communication and does not test IPv6 traffic.

Store screenshots in `testing/evidence/Week 2/Day10/`. Record observed
results in [Network Test Results](test-results.md).

## 15. Day 11 - SSH Remote Management

### Objective

Verify secure management access to both routers and both switches
using SSH version 2 and source restrictions for the two administrator
PCs, while denying the tested Staff SSH and Telnet sessions.

### Test Cases

| Test ID | Device / Source | Verification | Expected Result |
|---|---|---|---|
| D11-01 | HQ-R1 | show ip ssh; show access-lists 15 | SSH v2 enabled and ACL 15 permits HQ/BR Admin only |
| D11-02 | BR-R1 | show ip ssh; show access-lists 15 | SSH v2 enabled and ACL 15 permits HQ/BR Admin only |
| D11-03 | HQ-SW1 | show ip ssh; show access-lists 15 | SSH v2 enabled and ACL 15 permits HQ/BR Admin only |
| D11-04 | BR-SW1 | show ip ssh; show access-lists 15 | SSH v2 enabled and ACL 15 permits HQ/BR Admin only |
| D11-05 | HQ-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Authenticated SSH login succeeds |
| D11-06 | HQ-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Authenticated SSH login succeeds |
| D11-07 | HQ-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Authenticated SSH login succeeds |
| D11-08 | HQ-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Authenticated SSH login succeeds |
| D11-09 | BR-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Authenticated SSH login succeeds |
| D11-10 | BR-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Authenticated SSH login succeeds |
| D11-11 | BR-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Authenticated SSH login succeeds |
| D11-12 | BR-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Authenticated SSH login succeeds |
| D11-13 | HQ-Staff | ssh -l netadmin 10.10.99.1 (local Router) | No authenticated SSH session |
| D11-14 | HQ-Staff | ssh -l netadmin 10.10.99.2 (local Switch) | No authenticated SSH session |
| D11-15 | BR-Staff | ssh -l netadmin 10.20.99.1 (local Router) | No authenticated SSH session |
| D11-16 | BR-Staff | ssh -l netadmin 10.20.99.2 (local Switch) | No authenticated SSH session |
| D11-17 | HQ-Admin | telnet 10.10.99.1 | No interactive Telnet session |
| D11-18 | HQ-Admin | telnet 10.10.99.2 | No interactive Telnet session |
| D11-19 | BR-Admin | telnet 10.20.99.1 | No interactive Telnet session |
| D11-20 | BR-Admin | telnet 10.20.99.2 | No interactive Telnet session |
| D11-21 | HQ-R1 | Inspect all VTY ranges in running configuration | login local, transport input ssh, access-class 15 in, exec-timeout 5 0 |
| D11-22 | BR-R1 | Inspect all VTY ranges in running configuration | login local, transport input ssh, access-class 15 in, exec-timeout 5 0 |
| D11-23 | HQ-SW1 | Inspect all VTY ranges in running configuration | login local, transport input ssh, access-class 15 in, exec-timeout 5 0 |
| D11-24 | BR-SW1 | Inspect all VTY ranges in running configuration | login local, transport input ssh, access-class 15 in, exec-timeout 5 0 |

### Acceptance Criteria

- SSH version 2 is enabled and ACL 15 contains an exclusive permit
  for each authorized administrator IP followed by deny any.
- HQ-Admin and BR-Admin each authenticate to all four devices.
- Local Staff SSH connections to the router and switch are refused.
- Telnet attempts from both Admin PCs to their local router and
  switch do not provide an interactive login or CLI.
- Inspect every VTY range directly to confirm local authentication,
  SSH-only transport, ACL 15 and five-minute inactivity timeout.
  Do not expose passwords or hashes in evidence.

### Scope and Evidence

Use the actual Admin PC command prompt (`C:\>`) for each test, rather
than an existing SSH session on a network device. Close each SSH
session before the next attempt. Inspect the configured RSA modulus
and verify remaining cross-site Staff/Guest denials and timeout
behavior during integration testing.

Store screenshots in `testing/evidence/Week 2/Day11/`. Record observed
results in [Network Test Results](test-results.md).

## 16. Day 12 - Network Security Hardening

### Objective

Verify least-exposure switch-port allocation, sticky MAC enforcement
on active client ports, Guest recovery after a controlled violation,
and hardened SSH and local console settings at both sites.

### Test Cases

| Test ID | Device / Source | Verification | Expected Result |
|---|---|---|---|
| D12-01 | HQ-SW1 | show interfaces status | 22 unused ports disabled; active client ports and Gi0/1 connected |
| D12-02 | BR-SW1 | show interfaces status | 22 unused ports disabled; active client ports and Gi0/1 connected |
| D12-03 | HQ-SW1 | show vlan brief | Active access ports in VLANs 10, 20, 99; unused ports in VLAN 999 |
| D12-04 | BR-SW1 | show vlan brief | Active access ports in VLANs 10, 20, 99; unused ports in VLAN 999 |
| D12-05 | HQ-SW1 | show port-security; show port-security address; show port-security interface fa0/9 | Three access ports, one sticky MAC each, restrict, zero violations before negative test |
| D12-06 | BR-SW1 | show port-security; show port-security address; show port-security interface fa0/9 | Three access ports, one sticky MAC each, restrict, zero violations before negative test |
| D12-07 | PC-TEST (HQ) | Ping 10.10.20.1 from temporary replacement on Fa0/9 | No gateway echo replies from unauthorized MAC |
| D12-08 | PC-TEST (BR) | Ping 10.20.20.1 from temporary replacement on Fa0/9 | No gateway echo replies from unauthorized MAC |
| D12-09 | HQ-SW1 | show port-security interface fa0/9 after unauthorized traffic | Violation count increases; port remains Secure-up |
| D12-10 | BR-SW1 | show port-security interface fa0/9 after unauthorized traffic | Violation count increases; port remains Secure-up |
| D12-11 | HQ-Guest | Reconnect original PC; ping 10.10.20.1 and 198.51.100.10 | Both destinations reply after recovery |
| D12-12 | BR-Guest | Reconnect original PC; ping 10.20.20.1 and 198.51.100.10 | Both destinations reply after recovery |
| D12-13 | HQ-R1 | show ip ssh | Version 2.0, authentication timeout 60 seconds, retries 2 |
| D12-14 | BR-R1 | show ip ssh | Version 2.0, authentication timeout 60 seconds, retries 2 |
| D12-15 | HQ-SW1 | show ip ssh | Version 2.0, authentication timeout 60 seconds, retries 2 |
| D12-16 | BR-SW1 | show ip ssh | Version 2.0, authentication timeout 60 seconds, retries 2 |
| D12-17 | HQ-R1 | show running-config (line con 0) | login local; exec-timeout 5 0; logging synchronous |
| D12-18 | BR-R1 | show running-config (line con 0) | login local; exec-timeout 5 0; logging synchronous |
| D12-19 | HQ-SW1 | show running-config (line con 0) | login local; exec-timeout 5 0; logging synchronous |
| D12-20 | BR-SW1 | show running-config (line con 0) | login local; exec-timeout 5 0; logging synchronous |
| D12-21 | HQ-R1 | Exit console; reauthenticate as netadmin | Valid local credentials permit console login |
| D12-22 | BR-R1 | Exit console; reauthenticate as netadmin | Valid local credentials permit console login |
| D12-23 | HQ-SW1 | Exit console; reauthenticate as netadmin | Valid local credentials permit console login |
| D12-24 | BR-SW1 | Exit console; reauthenticate as netadmin | Valid local credentials permit console login |
| D12-25 | HQ-R1 | Leave authenticated console idle for 5 minutes; verify logout | Console session expires and requires reauthentication |
| D12-26 | BR-R1 | Leave authenticated console idle for 5 minutes; verify logout | Console session expires and requires reauthentication |
| D12-27 | HQ-SW1 | Leave authenticated console idle for 5 minutes; verify logout | Console session expires and requires reauthentication |
| D12-28 | BR-SW1 | Leave authenticated console idle for 5 minutes; verify logout | Console session expires and requires reauthentication |

### Execution and Acceptance Criteria

- On both switches, verify the 22 unused interfaces are disabled
  and parked in VLAN 999. Keep Gi0/1 as the router trunk.
- Before introducing the test PC, confirm that each original Staff,
  Guest and Admin client MAC is learned as SecureSticky. Save the
  known-good configuration and Packet Tracer backup.
- Test one site at a time. Temporarily disconnect only the original
  Guest cable from Fa0/9; attach PC-TEST with a different MAC and an
  unused local Guest IP address. Generate gateway ping traffic.
- A correct restrict-mode denial has no gateway echo replies,
  a positive violation counter and Secure-up port status. Reconnect
  the original Guest PC without removing its sticky MAC entry;
  verify both local gateway and simulated external server reachability.
- Verify SSH v2, 60-second authentication timeout and two retries on
  all four managed devices. Authentication timeout and EXEC inactivity
  timeout are different properties.
- Confirm console local authentication works using authorized
  credentials. Verify the line configuration independently of login
  behavior, and test five-minute authenticated inactivity separately.
- Verify access and save configuration on each device before closing
  the simulated lab. Never capture or commit passwords or hashes.

### Scope and Evidence

Store original captures and retests in
`testing/evidence/Week 2/Day12/`. Earlier captures showing
incomplete configuration are historical baseline evidence, not
successful enforcement proof. The ISP router is outside this
enterprise hardening scope. BPDU Guard violation testing, direct
inspection of all VTY lines, post-hardening SSH reachability and
full WAN/NAT/ACL regression remain part of integration testing.

Record evidence-backed outcomes in [Network Test Results](test-results.md).

## 17. Day 13 - Integration and Security Regression

### Objective

Verify the integration of redundant WAN routing, default-route
propagation, centralized NAT/PAT, Guest DHCP and ACLs, SSH management
and local console authentication. Revisit previous incomplete cases
and distinguish automatic path recovery from a manual workaround.

### Part 1 - WAN and NAT/PAT Integration

| Test ID | Device / Source | Verification | Expected Result |
|---|---|---|---|
| D13-01 | BR-R1 | show ip ospf neighbor; show ip route (baseline) | Both neighbors FULL; HQ routes and default via 10.255.0.1/S0/0/0 |
| D13-02 | BR-Staff | Ping 198.51.100.10 before failure | 4/4 after convergence |
| D13-03 | BR-Guest | Ping 198.51.100.10 before failure | 4/4 replies |
| D13-04 | BR-R1 | After HQ S0/0/0 shutdown, show ip ospf neighbor; show ip route | Backup FULL; HQ routes and default via 10.255.0.5/S0/0/1 |
| D13-05 | BR-Staff | Ping 198.51.100.10 during primary WAN outage | 4/4 replies over surviving WAN |
| D13-06 | BR-Guest | Ping 198.51.100.10 during primary WAN outage | 4/4 replies over surviving WAN |
| D13-07 | HQ-R1 | show ip nat translations; show ip nat statistics while primary WAN down | Active Branch NAT translation to 203.0.113.2 and reachable public server |
| D13-08 | BR-R1 | After primary link re-enabled, show ip ospf neighbor | Both adjacencies FULL again |
| D13-09 | HQ-R1 | Automatic primary path recovery to BR VLANs | 10.20.10.0/24, 10.20.20.0/24 and 10.20.99.0/24 via 10.255.0.2/S0/0/0 |
| D13-10 | BR-R1 | Automatic primary path recovery of HQ VLANs and default route | Via 10.255.0.1/S0/0/0 |
| D13-11 | BR-Staff | Ping 198.51.100.10 after primary link restoration | 4/4 replies |
| D13-12 | BR-Guest | Ping 198.51.100.10 after primary link restoration | 4/4 replies |
| D13-13 | HQ-R1 | show ip ospf interface serial0/0/0; show ip ospf interface serial0/0/1 | Primary cost 10, backup 100, both up/up |
| D13-14 | BR-R1 | show ip ospf interface serial0/0/0; show ip ospf interface serial0/0/1 | Primary cost 10, backup 100, both up/up |
| D13-15 | HQ-R1 | After manual failback and re-enabling backup, show ip ospf neighbor; show ip route | Both FULL; all BR VLAN routes via primary 10.255.0.2 |
| D13-16 | BR-R1 | After manual failback and re-enabling backup, show ip ospf neighbor; show ip route | Both FULL; HQ VLANs and default via primary 10.255.0.1 |
| D13-17 | BR-Staff | Public server ICMP after manual recovery (subsequent regression) | 4/4 replies in restored network |
| D13-18 | BR-Guest | Public server ICMP after manual recovery (subsequent regression) | 4/4 replies in restored network |

### Part 2 - DHCP and ACL Regression

| Test ID | Device / Source | Verification | Expected Result |
|---|---|---|---|
| D13-19 | HQ-Guest | ipconfig /release; /renew; /all | Fresh valid Guest DHCP lease and local gateway |
| D13-20 | BR-Guest | ipconfig /release; /renew; /all | Fresh valid Guest DHCP lease and local gateway |
| D13-21 | HQ-Guest | Ping 10.10.20.1 and 198.51.100.10 after DHCP renewal | 4/4 replies from each |
| D13-22 | BR-Guest | Ping 10.20.20.1 and 198.51.100.10 after DHCP renewal | 4/4 replies from each |
| D13-23 | HQ-Guest | Ping 203.0.113.1 and 203.0.113.2 | No successful echo replies; ISP transit denied |
| D13-24 | BR-Guest | Ping 203.0.113.1 and 203.0.113.2 | No successful echo replies; ISP transit denied |
| D13-25 | HQ-R1 | show access-lists HQ-GUEST-IN | DHCP/gateway/external permits and transit deny show activity |
| D13-26 | BR-R1 | show access-lists BR-GUEST-IN | DHCP/gateway/external permits and transit deny show activity |

### Part 3 - Management Security Regression

| Test ID | Device / Source | Verification | Expected Result |
|---|---|---|---|
| D13-27 | HQ-R1 | show running-config (all line vty sections) | VTY 0-4 and 5-15: access-class 15 in, exec-timeout 5 0, login local, transport input ssh |
| D13-28 | BR-R1 | show running-config (all line vty sections) | VTY 0-4 and 5-15: access-class 15 in, exec-timeout 5 0, login local, transport input ssh |
| D13-29 | HQ-SW1 | show running-config (all line vty sections) | VTY 0-4 and 5-15: access-class 15 in, exec-timeout 5 0, login local, transport input ssh |
| D13-30 | BR-SW1 | show running-config (all line vty sections) | VTY 0-4 and 5-15: access-class 15 in, exec-timeout 5 0, login local, transport input ssh |
| D13-31 | HQ-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Authenticated CLI session |
| D13-32 | HQ-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Authenticated CLI session |
| D13-33 | HQ-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Authenticated CLI session |
| D13-34 | HQ-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Authenticated CLI session |
| D13-35 | BR-Admin | ssh -l netadmin 10.20.99.1 (BR-R1) | Authenticated CLI session |
| D13-36 | BR-Admin | ssh -l netadmin 10.20.99.2 (BR-SW1) | Authenticated CLI session |
| D13-37 | BR-Admin | ssh -l netadmin 10.10.99.1 (HQ-R1) | Authenticated CLI session |
| D13-38 | BR-Admin | ssh -l netadmin 10.10.99.2 (HQ-SW1) | Authenticated CLI session |
| D13-39 | HQ-Staff | ssh -l netadmin 10.10.99.1 (HQ-R1) | No SSH authentication/session; source denied |
| D13-40 | HQ-Staff | ssh -l netadmin 10.10.99.2 (HQ-SW1) | No SSH authentication/session; source denied |
| D13-41 | HQ-Staff | ssh -l netadmin 10.20.99.1 (BR-R1) | No SSH authentication/session; source denied |
| D13-42 | HQ-Staff | ssh -l netadmin 10.20.99.2 (BR-SW1) | No SSH authentication/session; source denied |
| D13-43 | BR-Staff | ssh -l netadmin 10.10.99.1 (HQ-R1) | No SSH authentication/session; source denied |
| D13-44 | BR-Staff | ssh -l netadmin 10.10.99.2 (HQ-SW1) | No SSH authentication/session; source denied |
| D13-45 | BR-Staff | ssh -l netadmin 10.20.99.1 (BR-R1) | No SSH authentication/session; source denied |
| D13-46 | BR-Staff | ssh -l netadmin 10.20.99.2 (BR-SW1) | No SSH authentication/session; source denied |
| D13-47 | HQ-Guest | ssh -l netadmin 10.10.99.1 (HQ-R1) | No SSH authentication/session; policy denies Guest access |
| D13-48 | HQ-Guest | ssh -l netadmin 10.10.99.2 (HQ-SW1) | No SSH authentication/session; policy denies Guest access |
| D13-49 | HQ-Guest | ssh -l netadmin 10.20.99.1 (BR-R1) | No SSH authentication/session; policy denies Guest access |
| D13-50 | HQ-Guest | ssh -l netadmin 10.20.99.2 (BR-SW1) | No SSH authentication/session; policy denies Guest access |
| D13-51 | BR-Guest | ssh -l netadmin 10.10.99.1 (HQ-R1) | No SSH authentication/session; policy denies Guest access |
| D13-52 | BR-Guest | ssh -l netadmin 10.10.99.2 (HQ-SW1) | No SSH authentication/session; policy denies Guest access |
| D13-53 | BR-Guest | ssh -l netadmin 10.20.99.1 (BR-R1) | No SSH authentication/session; policy denies Guest access |
| D13-54 | BR-Guest | ssh -l netadmin 10.20.99.2 (BR-SW1) | No SSH authentication/session; policy denies Guest access |

### Part 4 - Console Security

| Test ID | Device / Source | Verification | Expected Result |
|---|---|---|---|
| D13-55 | HQ-R1 | show running-config (line con 0) | login local; exec-timeout 5 0; logging synchronous |
| D13-56 | HQ-R1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Old console session expires; new login required |
| D13-57 | BR-R1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Old console session expires; new login required |
| D13-58 | HQ-SW1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Old console session expires; new login required |
| D13-59 | BR-SW1 | Leave authenticated console idle beyond configured timeout; reauthenticate | Old console session expires; new login required |

### Execution and Acceptance Criteria

- Record the primary path and normal traffic before inducing a
  controlled primary WAN outage. Temporarily shut HQ-R1 S0/0/0
  only; wait for backup routing and test BR Staff/Guest reachability.
  Verify NAT translations on HQ-R1 while the primary is down.
- Restore S0/0/0. Both adjacencies must return to FULL; verify next
  hops on both routers, not just the OSPF metric or successful ping.
  If the primary is not automatically selected, record the failure
  before applying a documented recovery procedure.
- Verify primary cost 10, backup cost 100 on each router. With the
  primary up and adjacent, the authorized workaround temporarily
  disables the backup interface, verifies primary routing, then
  restores the backup and verifies both adjacencies and primary
  routes. Never save a shutdown state as the normal configuration.
- Release and renew Guest leases on both sites. Verify correct
  IPv4 and gateway, then test local gateway/public server ICMP and
  expected denial of both ISP transit addresses. Confirm ACL rule
  matches; counters are cumulative unless a controlled before/after
  measurement is taken.
- Inspect both VTY ranges on every managed device. Use each Admin
  PC to authenticate to all four devices and exit each session
  before the next attempt. Test both Staff and both Guest PCs
  against all four management IPs. An expected refusal/timeout
  is a pass; Guest ACL filtering can occur before VTY handling.
- Verify HQ-R1 console settings. Leave authenticated console sessions
  inactive beyond the configured timeout and verify reauthentication
  is required. To establish the precise five-minute boundary,
  separately observe when the session expires.
- Preserve original failed attempts, corrected tests and a separate
  retest register. Never commit passwords, hashes or accidentally
  typed credential text in evidence images.

### Evidence and Scope

Store captures in `testing/evidence/Week 2/Day13/`. The 59
numbered cases include repeated regression checks; they are not
59 new unique functional requirements. Use Day 13 results and
the retest register to update the disposition of earlier tests.
DNS, BPDU Guard enforcement, RSA modulus, precise inactivity
threshold and remaining prior direct checks require separate
validation. See [INC-002](../troubleshooting/INC-002-ospf-primary-recovery.md)
and [Network Test Results](test-results.md#day-13---integration-and-security-regression).

## 18. Day 14 - DNS, Final Verification and Handoff

### Scope

Close previously open ICMP/DHCP/SSH evidence gaps; enable DNS on
PUBLIC-SERVER and advertise DNS through all four DHCP pools. Verify
client name resolution and HTTP, attempt isolated BPDU Guard
enforcement, and check final device configuration and routing.
Do not claim full automatic failback or BPDU Guard enforcement
without direct supporting evidence.

### Test Cases

| Test ID | Part | Device | Verification | Expected result |
|---|---|---|---|---|
| D14-01 | Prior-case retests | HQ-Admin | Ping local management SVI 10.10.99.2 | 4/4 replies |
| D14-02 | Prior-case retests | BR-Admin | Ping local management SVI 10.20.99.2 | 4/4 replies |
| D14-03 | Prior-case retests | BR-Staff | Ping local gateway 10.20.10.1 | 4/4 replies |
| D14-04 | Prior-case retests | HQ-R1 | DHCP exclusions and bindings | Exclude .1–99 and .200–254 in VLAN 10/20; leases in .100–199 |
| D14-05 | Prior-case retests | BR-R1 | DHCP exclusions and bindings | Exclude .1–99 and .200–254 in VLAN 10/20; leases in .100–199 |
| D14-06 | Prior-case retests | BR-Staff | SSH to BR-R1 10.20.99.1 | Unauthorized SSH denied |
| D14-07 | Prior-case retests | HQ-R1 | Clean console configuration evidence | login local; exec-timeout 5 0; logging synchronous |
| D14-08 | DNS and HTTP | PUBLIC-SERVER | DNS A record | www.enterprise.test resolves to 198.51.100.10 |
| D14-09 | DNS and HTTP | HQ-Staff | DHCP renewal, nslookup and FQDN ping | 10.10.10.100/24, gateway 10.10.10.1, DNS 198.51.100.10; resolution and 4/4 ICMP |
| D14-10 | DNS and HTTP | HQ-Guest | DHCP renewal, nslookup and FQDN ping | 10.10.20.100/24, gateway 10.10.20.1, DNS 198.51.100.10; resolution and 4/4 ICMP |
| D14-11 | DNS and HTTP | BR-Staff | DHCP renewal, nslookup and FQDN ping | 10.20.10.100/24, gateway 10.20.10.1, DNS 198.51.100.10; resolution and 4/4 ICMP |
| D14-12 | DNS and HTTP | BR-Guest | DHCP renewal, nslookup and FQDN ping | 10.20.20.100/24, gateway 10.20.20.1, DNS 198.51.100.10; resolution and 4/4 ICMP |
| D14-13 | DNS and HTTP | HQ-Staff | HTTP by DNS name | Load http://www.enterprise.test |
| D14-14 | DNS and HTTP | HQ-Guest | HTTP by DNS name | Load http://www.enterprise.test |
| D14-15 | DNS and HTTP | BR-Staff | HTTP by DNS name | Load http://www.enterprise.test |
| D14-16 | DNS and HTTP | BR-Guest | HTTP by DNS name | Load http://www.enterprise.test |
| D14-17 | BPDU Guard | HQ-SW1 Fa0/9 | Inspect access-port configuration | PortFast and BPDU Guard enabled |
| D14-18 | BPDU Guard | HQ-SW1 Fa0/9 | Controlled unauthorized-switch test | BPDU Guard event or err-disabled state |
| D14-19 | BPDU Guard | HQ-SW1 Fa0/9 | Restore original Guest access port | Port connected after recovery |
| D14-20 | BPDU Guard | HQ-Guest | Local gateway and FQDN connectivity | 4/4 to 10.10.20.1 and www.enterprise.test |
| D14-21 | BPDU Guard | BR-SW1 Fa0/9 | Inspect access-port configuration | PortFast and BPDU Guard enabled |
| D14-22 | BPDU Guard | BR-SW1 Fa0/9 | Controlled unauthorized-switch test | BPDU Guard event or err-disabled state |
| D14-23 | BPDU Guard | BR-SW1 Fa0/9 | Restore original Guest access port | Port connected after recovery |
| D14-24 | BPDU Guard | BR-Guest | Local gateway and FQDN connectivity | 4/4 to 10.20.20.1 and www.enterprise.test |
| D14-25 | Final configuration and persistence | HQ-R1 | Initial final routing check | Both FULL; remote LAN routes metric 11 via 10.255.0.2/S0/0/0; intended default |
| D14-26 | Final configuration and persistence | BR-R1 | Initial final routing check | Both FULL; remote LAN routes metric 11 via 10.255.0.1/S0/0/0; intended default |
| D14-27 | Final configuration and persistence | HQ-R1 | show ip interface brief | Operational router subinterfaces and WAN; HQ ISP up/up |
| D14-28 | Final configuration and persistence | BR-R1 | show ip interface brief | Operational router subinterfaces and WAN; HQ ISP up/up |
| D14-29 | Final configuration and persistence | HQ-R1 | DHCP pool configuration and bindings | Both pools have correct gateways, DNS 198.51.100.10 and valid leases |
| D14-30 | Final configuration and persistence | BR-R1 | DHCP pool configuration and bindings | Both pools have correct gateways, DNS 198.51.100.10 and valid leases |
| D14-31 | Final configuration and persistence | HQ-SW1 | VLAN and trunk | Fa0/1 VLAN10, Fa0/9 VLAN20, Fa0/17 VLAN99; Gi0/1 trunk native 999; allow 10,20,99,999 |
| D14-32 | Final configuration and persistence | BR-SW1 | VLAN and trunk | Fa0/1 VLAN10, Fa0/9 VLAN20, Fa0/17 VLAN99; Gi0/1 trunk native 999; allow 10,20,99,999 |
| D14-33 | Final configuration and persistence | HQ-SW1 | Switch port status | Four active links; 22 unused ports disabled in VLAN999 |
| D14-34 | Final configuration and persistence | BR-SW1 | Switch port status | Four active links; 22 unused ports disabled in VLAN999 |
| D14-35 | Final configuration and persistence | HQ-SW1 | Port security and sticky MAC table | Max/current 1 each; restrict; three authorized sticky entries |
| D14-36 | Final configuration and persistence | BR-SW1 | Port security and sticky MAC table | Max/current 1 each; restrict; three authorized sticky entries |
| D14-37 | Final configuration and persistence | HQ-R1 | OSPF serial interface costs | Primary 10, backup 100; both up/up and adjacent |
| D14-38 | Final configuration and persistence | BR-R1 | OSPF serial interface costs | Primary 10, backup 100; both up/up and adjacent |
| D14-39 | Final configuration and persistence | HQ-R1 | Routing retest after manual mitigation | Both FULL and primary next hop 10.255.0.2; intended default |
| D14-40 | Final configuration and persistence | BR-R1 | Routing retest after manual mitigation | Both FULL and primary next hop 10.255.0.1; intended default |
| D14-41 | Final configuration and persistence | HQ-R1 | write memory | [OK] after final verification |
| D14-42 | Final configuration and persistence | BR-R1 | write memory | [OK] after final verification |
| D14-43 | Final configuration and persistence | HQ-SW1 | write memory | [OK] after final verification |
| D14-44 | Final configuration and persistence | BR-SW1 | write memory | [OK] after final verification |
| D14-45 | Final configuration and persistence | Packet Tracer | Final topology and .pkt save | No temporary test switch; intended links connected; project saved |

### Method and evidence

- Store captures under `testing/evidence/Week 2/Day14/` with
  canonical names listed in the results. Preserve the original BR
  routing failure image and the subsequent retest.
- Only DNS settings were added permanently on Day 14: one server
  A record and DNS option on four router DHCP pools. Do not
  alter ACL/NAT/OSPF policies or sticky MAC addresses to force passes.
- BPDU Guard: on an isolated test connection, inspect the access
  port before testing, look for a BPDU-specific event or err-disabled
  state, remove the test link, reconnect the original client, and
  verify recovery. Lack of direct evidence is INCONCLUSIVE or OPEN.
- If both links are FULL but an incorrect next hop persists,
  document INC-002, verify costs, use the previously validated
  manual mitigation in this lab, and verify both adjacencies and
  primary routes after restoring the backup. Never save a temporary
  shutdown as the baseline.
- Save only after verification. Owner-reported saves and topology
  are not independently verified until the five captures and
  actual .pkt are reviewed. The Day 14 overlay contains documents
  and templates, not those images or .pkt.
- Keep credential-bearing captures out of Git, rotate exposed/reused
  secrets, and use the clean Day 14 console screenshot instead.

## 19. Test Coverage Summary

| Phase | Test Cases |
|---|---|
| Day 1 - Network Design Review | Design checklist |
| Day 2 - Physical Connectivity | 6 |
| Day 3 - VLAN and Switch Security | 10 |
| Day 4 - Inter-VLAN Routing | 17 |
| Day 5 - DHCP Implementation | 10 |
| Day 6 - WAN Connectivity | 10 |
| Day 7 - OSPF and WAN Failover | 15 |
| Day 8 - ISP Connectivity and Default Routing | 11 |
| Day 9 - NAT/PAT Implementation | 9 |
| Day 10 - Extended ACL and Guest Network Isolation | 24 |
| Day 11 - SSH Remote Management | 24 |
| Day 12 - Network Security Hardening | 28 |
| Day 13 - Integration and Security Regression | 59 |
| Day 14 - DNS, Final Verification and Handoff | 45 |
| Total Numbered Test Cases | 268 |

## 20. Test Evidence Management

Screenshots are stored in `testing/evidence/` and organized by week and day.

- Week 1: `testing/evidence/Week 1/Day2/` through `Day7/`.
- Week 2: `testing/evidence/Week 2/Day8/` and subsequent day folders.

Each test result should include supporting evidence
when available.

Actual results and test execution status are recorded in:

[Network Test Results](test-results.md)

## 21. Remaining Verification

- INC-002 remains OPEN: Day 14 reproduced the Branch wrong-next-hop
  state; latest routing tables passed after manual mitigation. An
  independent automatic failback test, measured convergence, and
  root-cause analysis are still needed.
- HQ BPDU Guard enforcement INCONCLUSIVE; direct Branch
  configuration, enforcement and Part 3 recovery OPEN. Test separately
  without weakening port security. Guest connectivity alone is not proof.
- RSA modulus, measured SSH idle behavior, and exact console timeout
  boundary remain unverified.
- Optional: direct BR-Staff PAT translation while on backup WAN.
- Review the four save captures, final topology image, and actual
  saved Packet Tracer file; confirm configuration persistence without
  overwriting working state or claiming automatic recovery.
- Credential-safe publication: use Day 14 clean console evidence;
  exclude the unsafe Day 13 original and rotate any exposed credentials.
