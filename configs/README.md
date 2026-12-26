# Network Device Configurations

## 1. Overview

This directory contains Cisco IOS configuration
commands for the Multi-Site Enterprise Network Lab.

The network connects a headquarters in Bangkok
and a branch office in Khon Kaen using VLAN
segmentation, inter-VLAN routing, DHCP services
and redundant serial WAN links.

These files contain documented configuration
commands for reproducing the simulated network.

## 2. Device Inventory

| Device | Model | Role | Configuration |
|---|---|---|---|
| HQ-R1 | Cisco 2911 | Headquarters Router | [View Configuration](HQ-R1.txt) |
| BR-R1 | Cisco 2911 | Branch Router | [View Configuration](BR-R1.txt) |
| ISP-R1 | Cisco 2911 | Simulated ISP Router | [View Configuration](ISP-R1.txt) |
| HQ-SW1 | Cisco 2960 | Headquarters Switch | [View Configuration](HQ-SW1.txt) |
| BR-SW1 | Cisco 2960 | Branch Switch | [View Configuration](BR-SW1.txt) |

## 3. Basic Device Configuration

### Implemented Features

- Device hostname configuration
- Interface descriptions
- Login warning banner
- DNS lookup disabled
- Configuration persistence

### Verification Commands

- show running-config
- show startup-config
- show ip interface brief
- show cdp neighbors

## 4. VLAN Configuration

### VLAN Allocation

| VLAN ID | Name | Purpose |
|---|---|---|
| 10 | STAFF | Employee network |
| 20 | GUEST | Guest network |
| 99 | MANAGEMENT | Network administration |
| 999 | NATIVE-UNUSED | Native VLAN and unused ports |

### Switch Port Allocation

The following port assignments apply to both
HQ-SW1 and BR-SW1.

| Interface | Mode | VLAN | Purpose |
|---|---|---|---|
| Fa0/1-8 | Access | 10 | Staff devices |
| Fa0/9-16 | Access | 20 | Guest devices |
| Fa0/17 | Access | 99 | Management devices |
| Fa0/18-24 | Access | 999 | Unused and disabled |
| Gi0/1 | Trunk | 10,20,99,999 | Router uplink |
| Gi0/2 | Access | 999 | Unused and disabled |

### Trunk Configuration

| Parameter | Configuration |
|---|---|
| Interface | GigabitEthernet0/1 |
| Encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| Allowed VLANs | 10, 20, 99, 999 |
| Negotiation | Disabled |
| Remote Device | Local site router |

### Design Rationale

VLAN segmentation separates staff, guest and
management traffic into individual broadcast domains.

Restricting allowed VLANs reduces unnecessary
traffic on trunk links.

VLAN 999 is used as the native VLAN and for
unused access ports.

## 5. Switch Security Configuration

### Implemented Security Features

- Static access port configuration
- Spanning Tree PortFast
- BPDU Guard
- Port security
- Sticky MAC address learning
- Unused port shutdown
- Restricted trunk VLANs

### PortFast and BPDU Guard

| Interface | PortFast | BPDU Guard |
|---|---|---|
| Fa0/1-8 | Enabled | Enabled |
| Fa0/9-16 | Enabled | Enabled |
| Fa0/17 | Enabled | Enabled |
| Gi0/1 | Disabled | Disabled |

PortFast and BPDU Guard are configured on
client-facing access ports.

### Port Security Policy

| Parameter | Configuration |
|---|---|
| Interface | FastEthernet0/1 |
| Maximum MAC Addresses | 1 |
| MAC Learning | Sticky |
| Violation Mode | Restrict |

The restrict violation mode drops frames
from unauthorized source MAC addresses
while maintaining the interface state.

### Verification Commands

- show vlan brief
- show interfaces trunk
- show interfaces status
- show port-security
- show port-security interface fastEthernet0/1
- show spanning-tree interface fastEthernet0/1 detail

Configuration status and functional security
enforcement are tracked separately in the test log.

## 6. Management Network

### Management IP Addresses

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| HQ-SW1 | VLAN 99 | 10.10.99.2/24 | 10.10.99.1 |
| BR-SW1 | VLAN 99 | 10.20.99.2/24 | 10.20.99.1 |
| HQ-Admin | FastEthernet0 | 10.10.99.10/24 | 10.10.99.1 |
| BR-Admin | FastEthernet0 | 10.20.99.10/24 | 10.20.99.1 |

Management devices use static IPv4 addresses
to maintain consistent administration access.

SSH and management access restrictions
will be implemented in a later phase.

## 7. Inter-VLAN Routing

### Architecture

Router-on-a-Stick is implemented at both offices
using IEEE 802.1Q subinterfaces on GigabitEthernet0/0.

The router provides a separate default gateway
for each IPv4 VLAN network.

### HQ-R1 Subinterfaces

| Interface | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| G0/0.10 | 10 | 10.10.10.1 | 255.255.255.0 |
| G0/0.20 | 20 | 10.10.20.1 | 255.255.255.0 |
| G0/0.99 | 99 | 10.10.99.1 | 255.255.255.0 |
| G0/0.999 | 999 | Unassigned | N/A |

### BR-R1 Subinterfaces

| Interface | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| G0/0.10 | 10 | 10.20.10.1 | 255.255.255.0 |
| G0/0.20 | 20 | 10.20.20.1 | 255.255.255.0 |
| G0/0.99 | 99 | 10.20.99.1 | 255.255.255.0 |
| G0/0.999 | 999 | Unassigned | N/A |

VLAN 999 is configured as the native VLAN
without a Layer 3 IP address.

### Implemented Features

- IEEE 802.1Q encapsulation
- VLAN-specific router subinterfaces
- Default gateway configuration
- Inter-VLAN packet forwarding
- Native VLAN configuration

### Verification Commands

- show ip interface brief
- show ip route
- show running-config
- ping
- tracert

Inter-VLAN routing is operational at both sites.

Guest access restrictions will be introduced
during the ACL implementation phase.

## 8. DHCP Configuration

### Architecture

HQ-R1 and BR-R1 provide local DHCP services
for staff and guest networks.

Each router serves its directly connected
client VLANs.

### DHCP Pool Configuration

| Router | Pool Name | Network | Default Gateway |
|---|---|---|---|
| HQ-R1 | HQ-STAFF | 10.10.10.0/24 | 10.10.10.1 |
| HQ-R1 | HQ-GUEST | 10.10.20.0/24 | 10.10.20.1 |
| BR-R1 | BR-STAFF | 10.20.10.0/24 | 10.20.10.1 |
| BR-R1 | BR-GUEST | 10.20.20.0/24 | 10.20.20.1 |

### Designed Address Allocation

| Pool | Start Address | End Address | Designed Capacity |
|---|---|---|---|
| HQ-STAFF | 10.10.10.100 | 10.10.10.199 | 100 |
| HQ-GUEST | 10.10.20.100 | 10.10.20.199 | 100 |
| BR-STAFF | 10.20.10.100 | 10.20.10.199 | 100 |
| BR-GUEST | 10.20.20.100 | 10.20.20.199 | 100 |

### Address Reservation Policy

- Addresses from .1 to .99 are reserved.
- Addresses from .200 to .254 are reserved.
- Addresses from .100 to .199 are intended
  for dynamic client allocation.
- VLAN 99 uses static addressing.
- VLAN 999 has no DHCP pool.

### Observed DHCP Bindings

| Client | Assigned IPv4 Address | Allocation Type |
|---|---|---|
| HQ-Staff | 10.10.10.100 | Automatic |
| HQ-Guest | 10.10.20.100 | Automatic |
| BR-Staff | 10.20.10.100 | Automatic |
| BR-Guest | 10.20.20.100 | Automatic |

### Verification Commands

Router commands:

- show ip dhcp binding
- show ip dhcp pool
- show running-config

Client commands:

- ipconfig
- ping

### Implementation Status

Automatic IPv4 address allocation has been
verified for all four DHCP pools.

Remaining client-side connectivity checks
and live DHCP exclusion verification are
tracked in the test results.

## 9. WAN Connectivity

### WAN Architecture

Two point-to-point serial links connect
the headquarters and branch routers.

The links are designated as primary and backup
paths for the OSPF implementation.

### WAN IP Addressing

| Link | Subnet | HQ-R1 | BR-R1 |
|---|---|---|---|
| Primary | 10.255.0.0/30 | 10.255.0.1 | 10.255.0.2 |
| Backup | 10.255.0.4/30 | 10.255.0.5 | 10.255.0.6 |

### Serial Interface Configuration

| Device | Interface | IP Address | Role |
|---|---|---|---|
| HQ-R1 | S0/0/0 | 10.255.0.1/30 | Primary WAN |
| HQ-R1 | S0/0/1 | 10.255.0.5/30 | Backup WAN |
| BR-R1 | S0/0/0 | 10.255.0.2/30 | Primary WAN |
| BR-R1 | S0/0/1 | 10.255.0.6/30 | Backup WAN |

### DCE/DTE Configuration

| Device | Interface | Serial Role | Clock Rate |
|---|---|---|---|
| HQ-R1 | S0/0/0 | DTE | Received |
| HQ-R1 | S0/0/1 | DTE | Received |
| BR-R1 | S0/0/0 | DCE | 64000 bps |
| BR-R1 | S0/0/1 | DCE | 64000 bps |

BR-R1 provides serial clocking for both WAN links.

### Connectivity Verification

| Source | Destination | Result |
|---|---|---|
| HQ-R1 | 10.255.0.2 | 100% success |
| HQ-R1 | 10.255.0.6 | 100% success |
| BR-R1 | 10.255.0.1 | 100% success |
| BR-R1 | 10.255.0.5 | 100% success |

### Connected WAN Routes

- 10.255.0.0/30 via Serial0/0/0
- 10.255.0.4/30 via Serial0/0/1

### Verification Commands

- show ip interface brief
- show controllers serial 0/0/0
- show controllers serial 0/0/1
- show interfaces serial 0/0/0
- show interfaces serial 0/0/1
- show ip route
- ping

### Implementation Status

Both serial links are operational.

All four serial interfaces are up/up,
and all WAN connectivity tests succeeded.

Primary path selection, dynamic routing and automatic WAN failover
were verified on Day 7. Manual primary path recovery succeeded;
automatic primary path recovery requires further validation.

## 10. OSPF Dynamic Routing
### OSPF Parameters

| Parameter | HQ-R1 | BR-R1 |
|---|---|---|
| Process ID | 1 | 1 |
| Router ID | 1.1.1.1 | 2.2.2.2 |
| Area | 0 | 0 |
| Primary WAN Cost | 10 | 10 |
| Backup WAN Cost | 100 | 100 |

LAN interfaces are passive to prevent
unnecessary OSPF Hello messages.

Both serial WAN interfaces participate
in OSPF neighbor establishment.

### Route Preference

| Path | Interface | Interface Cost | Observed Route Metric |
|---|---|---|---|
| Primary WAN | Serial0/0/0 | 10 | 11 |
| Backup WAN | Serial0/0/1 | 100 | 101 |

### Verification Commands

- show ip ospf neighbor
- show ip ospf interface serial 0/0/0
- show ip ospf interface serial 0/0/1
- show ip route ospf
- ping
- tracert

### Implementation Status

- OSPF dynamic routing verified.
- Inter-site LAN connectivity verified.
- Primary path selection verified.
- Automatic WAN failover verified.
- Manual primary path recovery verified.
- Automatic primary path recovery requires retesting.

See [Troubleshooting Incident INC-002](../troubleshooting/INC-002-ospf-primary-recovery.md).

## 11. ISP Connectivity and Default Routing

### External Network Addressing

| Device | Interface | IPv4 Address | Subnet Mask |
|---|---|---|---|
| HQ-R1 | G0/1 | 203.0.113.2 | 255.255.255.252 |
| ISP-R1 | G0/0 | 203.0.113.1 | 255.255.255.252 |
| ISP-R1 | G0/1 | 198.51.100.1 | 255.255.255.0 |
| PUBLIC-SERVER | F0 | 198.51.100.10 | 255.255.255.0 |

PUBLIC-SERVER uses a static IPv4 configuration with default gateway
`198.51.100.1` and DNS server address `198.51.100.10`.
DNS service operation has not yet been tested.

The simulated ISP and public server use documentation address ranges.
They do not provide access to the real Internet.

### Default Route Configuration

HQ-R1 uses a static default route to ISP-R1 and advertises it into OSPF
process 1:

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
router ospf 1
 default-information originate
exit
```

| Router | Route Type | Destination | Next Hop | Observed Metric |
|---|---|---|---|---|
| HQ-R1 | S* | 0.0.0.0/0 | 203.0.113.1 | [1/0] |
| BR-R1 | O*E2 | 0.0.0.0/0 | 10.255.0.1 (S0/0/0) | [110/1] |

BR-R1 learns the default route dynamically through HQ-R1; no additional
static default route is required on BR-R1.

### Verification Commands

- `show ip interface brief`
- `show ip route`
- `show ip route ospf`
- `ping 203.0.113.1`
- `ping 198.51.100.10`

### Implementation Status

- HQ-to-ISP and ISP-to-server links are operational.
- HQ-R1-to-ISP-R1 and ISP-R1-to-PUBLIC-SERVER ICMP tests passed on retest.
- HQ-R1-to-PUBLIC-SERVER ICMP test passed.
- Static default routing and OSPF default route advertisement verified
  in normal operation.
- HTTP application-level verification was OPEN at the end of Day 8.
  It was subsequently verified by successful HQ-Staff and BR-Staff HTTP
  tests on Day 9.
- NAT/PAT was implemented and LAN-client connectivity was verified on
  Day 9. DNS service verification remains pending.

See the [Day 8 Test Results](../testing/test-results.md#day-8---isp-connectivity-and-default-routing)
for supporting evidence.

## 12. Centralized NAT/PAT

### Architecture

HQ-R1 is the only NAT router. HQ and branch Staff/Guest traffic exits
through HQ-R1 G0/1 using PAT overload on the simulated public address
`203.0.113.2`. BR-R1 uses the OSPF-learned default route from HQ-R1.

### NAT Interface Roles

| HQ-R1 Interface | Role | Purpose |
|---|---|---|
| GigabitEthernet0/0.10 | Inside | HQ Staff VLAN 10 |
| GigabitEthernet0/0.20 | Inside | HQ Guest VLAN 20 |
| Serial0/0/0 | Inside | Primary branch WAN |
| Serial0/0/1 | Inside | Backup branch WAN |
| GigabitEthernet0/1 | Outside | ISP uplink |

### NAT Selection Policy

Standard ACL 1 selects these source networks:

| Network | Wildcard Mask | Action |
|---|---|---|
| 10.10.10.0/24 | 0.0.0.255 | Permit |
| 10.10.20.0/24 | 0.0.0.255 | Permit |
| 10.20.10.0/24 | 0.0.0.255 | Permit |
| 10.20.20.0/24 | 0.0.0.255 | Permit |

Management VLAN 99 is intentionally not included in NAT selection.
ACL 1 is used by the NAT command; it is not an interface access filter
and does not enforce guest isolation. Guest access control is enforced
separately by the Day 10 inbound extended ACLs.

### PAT Configuration

```cisco
access-list 1 permit 10.10.10.0 0.0.0.255
access-list 1 permit 10.10.20.0 0.0.0.255
access-list 1 permit 10.20.10.0 0.0.0.255
access-list 1 permit 10.20.20.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
```

See [HQ-R1 configuration](HQ-R1.txt) for the NAT interface commands.

### Observed PAT Translations

| Protocol | Inside Local | Inside Global | Outside Global |
|---|---|---|---|
| TCP | 10.20.10.100:1025 | 203.0.113.2:1024 | 198.51.100.10:80 |
| TCP | 10.10.10.100:1025 | 203.0.113.2:1025 | 198.51.100.10:80 |

Both TCP sessions share the same outside-facing source IP with different
translated source ports. This verifies PAT operation for both offices.

### Verification Commands

- `show ip nat translations`
- `show ip nat statistics`
- `show access-lists 1`
- `ping 198.51.100.10` (from each Staff/Guest PC)
- Open `http://198.51.100.10` from HQ-Staff and BR-Staff.

### Implementation Status

- All four Staff/Guest PCs successfully reached the simulated public server
  using ICMP; HQ clients passed on retest.
- Both Staff clients successfully loaded the public server's HTTP page.
- Two simultaneous TCP translations shared the same public IP.
- All four NAT ACL entries matched traffic.
- Both serial interfaces are configured as NAT inside. NAT operation
  during backup-path failover remains to be tested.
- DNS service, guest ACL isolation and management access controls are
  not verified by these tests.

See the [Day 9 Test Results](../testing/test-results.md#day-9---natpat-implementation)
for supporting evidence.

## 13. Extended ACL and Guest Network Isolation

### Security Policy

Guest VLAN 20 is filtered at the first routed hop at both sites.
The HQ and branch ACLs are applied inbound to GigabitEthernet0/0.20.
Filtering occurs before forwarded traffic reaches the internal WAN or
the headquarters NAT/PAT router.

| Traffic from Guest VLAN 20 | Action |
|---|---|
| DHCP client broadcasts to 255.255.255.255:67 | Permit |
| DHCP from port 68 to the local router gateway port 67 | Permit |
| ICMP echo to the local Guest gateway | Permit |
| Other IPv4 traffic to 10.0.0.0/8 (including Staff and Management) | Deny |
| IPv4 traffic to 203.0.113.0/30 (ISP transit subnet) | Deny |
| Traffic from the local Guest subnet to other destinations | Permit |
| All remaining traffic | Deny |

These are ordered IPv4 ACL rules. The DHCP and local gateway
exceptions must appear before the internal-network deny. ACL 1
remains unchanged and is used only for NAT/PAT selection.

### HQ-R1 Guest ACL

```cisco
ip access-list extended HQ-GUEST-IN
 permit udp any eq 68 host 255.255.255.255 eq 67
 permit udp any eq 68 host 10.10.20.1 eq 67
 permit icmp 10.10.20.0 0.0.0.255 host 10.10.20.1 echo
 deny ip any 10.0.0.0 0.255.255.255
 deny ip any 203.0.113.0 0.0.0.3
 permit ip 10.10.20.0 0.0.0.255 any
 deny ip any any
exit

interface GigabitEthernet0/0.20
 ip access-group HQ-GUEST-IN in
exit
```

### BR-R1 Guest ACL

```cisco
ip access-list extended BR-GUEST-IN
 permit udp any eq 68 host 255.255.255.255 eq 67
 permit udp any eq 68 host 10.20.20.1 eq 67
 permit icmp 10.20.20.0 0.0.0.255 host 10.20.20.1 echo
 deny ip any 10.0.0.0 0.255.255.255
 deny ip any 203.0.113.0 0.0.0.3
 permit ip 10.20.20.0 0.0.0.255 any
 deny ip any any
exit

interface GigabitEthernet0/0.20
 ip access-group BR-GUEST-IN in
exit
```

### Observed ACL Match Counters

| Rule | HQ-GUEST-IN | BR-GUEST-IN |
|---|---:|---:|
| Unicast DHCP permit | 1 | 1 |
| Local gateway ICMP echo permit | 12 | 4 |
| Internal network deny | 32 | 16 |
| External traffic permit | 13 | 9 |
| ISP transit deny | No matches displayed | No matches displayed |

Counters represent the observed snapshot and may include earlier
or repeated traffic. A DHCP ACL match does not independently prove
a successful lease renewal.

### Verification Commands

HQ-R1:

- `show access-lists HQ-GUEST-IN`
- `show ip interface gigabitEthernet0/0.20`

BR-R1:

- `show access-lists BR-GUEST-IN`
- `show ip interface gigabitEthernet0/0.20`

### Implementation Status

- HQ and BR Guest clients cannot reach the tested Staff hosts or
  management switch addresses at either office.
- Both Guest clients can ping their local gateway and reach the public
  server by ICMP and HTTP. HQ Guest public-server ping passed on retest.
- Both extended ACLs are applied inbound and have deny/permit counters.
- Staff-to-Staff and Staff-to-public-server ICMP regression tests pass.
- Pre-ACL baseline captures were not supplied; no baseline is fabricated.
- DHCP renewal and explicit ISP transit deny functional tests remain OPEN.
- This is routed IPv4 isolation, not stateful firewalling or Layer 2
  client isolation within the same VLAN; SSH authorization is a later stage.

See [Day 10 Test Results](../testing/test-results.md#day-10---extended-acl-and-guest-network-isolation)
for observed evidence.

## 14. Implementation Progress

| Feature | Status |
|---|---|
| Basic Device Configuration | Implemented |
| VLAN Segmentation | Implemented |
| IEEE 802.1Q Trunking | Implemented |
| Management SVI | Implemented |
| PortFast | Configured |
| BPDU Guard | Configured |
| Port Security | Configured |
| Unused Port Shutdown | Implemented |
| Router-on-a-Stick | Implemented |
| Inter-VLAN Routing | Verified |
| DHCP Services | Implemented |
| Primary WAN Connectivity | Verified |
| Backup WAN Connectivity | Verified |
| OSPF Dynamic Routing | Verified |
| Automatic WAN Failover | Verified |
| Automatic Primary Path Recovery | RETEST (INC-002) |
| Manual Primary Path Recovery | Verified |
| ISP Connectivity | Verified (Day 8) |
| Static Default Routing | Verified |
| OSPF Default Route Advertisement | Verified |
| Public Server IPv4 Configuration | Verified |
| Public Server HTTP Service | Verified (Day 9 retest) |
| Public Server DNS Service | Pending |
| NAT/PAT | Verified in normal operation (Day 9) |
| HQ and BR Staff/Guest ICMP to Public Server | Verified |
| HQ and BR Staff HTTP to Public Server | Verified |
| NAT/PAT over Backup WAN | Pending integration test |
| Guest Access Control | Verified for tested routed Staff/Management isolation (Day 10) |
| Guest ICMP and HTTP to Public Server | Verified |
| Guest DHCP Renewal after ACL | OPEN |
| Guest ISP Transit Deny Functional Test | OPEN |
| SSH Remote Management | Pending |
| Final Security Testing | Pending |

## 15. Configuration Management

Configuration files are maintained using Git
and version-controlled through GitHub.

Each implementation stage includes:

- Configuration updates
- Technical documentation
- Verification commands
- Test results
- Supporting evidence
- Relevant troubleshooting records

Configuration changes should be saved on
the simulated devices and in the Packet Tracer
project file.

## 16. Supporting Documents

- [Technical Design](../docs/technical-design.md)
- [IP Addressing Plan](../docs/ip-addressing-plan.md)
- [Interface Mapping](../docs/interface-mapping.md)
- [Network Test Plan](../testing/test-plan.md)
- [Network Test Results](../testing/test-results.md)

## 17. Lab Limitations

- The network operates in Cisco Packet Tracer.
- Configuration files are documented IOS command
  sets rather than raw running-config exports.
- WAN clock rates represent simulated links.
- Physical device performance is outside the scope.
- Security enforcement and automatic WAN recovery
  require additional functional verification.
