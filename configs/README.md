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
| Fa0/1 | Access | 10 | Staff device |
| Fa0/2-8 | Access | 999 | Unused and disabled |
| Fa0/9 | Access | 20 | Guest device |
| Fa0/10-16 | Access | 999 | Unused and disabled |
| Fa0/17 | Access | 99 | Management devices |
| Fa0/18-24 | Access | 999 | Unused and disabled |
| Gi0/1 | Trunk | 10,20,99,999 | Router uplink |
| Gi0/2 | Access | 999 | Unused and disabled |

The above assignments reflect the Day 12 hardened state, reconfirmed on Day 14. Earlier
Staff/Guest access ranges were initial allocations, not the current
enabled-port inventory. There are 22 disabled ports per switch.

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
| Fa0/1 | Enabled | Enabled |
| Fa0/9 | Enabled | Enabled |
| Fa0/17 | Enabled | Enabled |
| Gi0/1 | Disabled | Disabled |

PortFast and BPDU Guard are intended on active client-facing
access ports; direct inspection and an actual BPDU Guard violation
test are separate from the Day 12 port-security tests.
Unused parking ports are administratively disabled; their residual
STP settings were not inspected.

### Port Security Policy

| Parameter | Configuration |
|---|---|
| Interfaces | Fa0/1, Fa0/9 and Fa0/17 (both switches) |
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
- show port-security address
- show port-security interface fastEthernet0/9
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

SSH-only VTY access and the Admin source ACL were implemented in Day 11 and tested across Days 13–14.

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

Guest access restrictions were implemented in Day 10 and tested again in Day 13.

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

All four pools advertise DNS server `198.51.100.10` (Day 14).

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

Day 14 directly verified all exclusion ranges, four bindings, and four DHCP pool DNS options. All four clients resolved and pinged the server by FQDN. See Day 14 results.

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
- Automatic primary path recovery failed again on Day 13; Day 14 reproduced an unexpected BR backup next hop. Manual restoration passed; INC-002 remains OPEN.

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
Day 14 verified its DNS A record and all four Staff/Guest client queries. See [PUBLIC-SERVER setup](PUBLIC-SERVER.md).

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
  Day 9. Day 14 subsequently verified DNS and HTTP by name from all four clients.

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
- Both serial interfaces are configured as NAT inside. Day 13 verified
  both Branch clients reaching the external server during primary
  failure, with direct BR-Guest NAT mapping evidence.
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
- DHCP renewal and explicit ISP transit deny functional tests were OPEN at the Day 10 baseline; both sites passed the Day 13 regression.
- This is routed IPv4 isolation, not stateful firewalling or Layer 2
  client isolation within the same VLAN; SSH authorization is documented separately below.

See [Day 10 Test Results](../testing/test-results.md#day-10---extended-acl-and-guest-network-isolation)
for observed evidence.

## 14. SSH Remote Management

### Management Access Policy

| Device | Management IPv4 Address |
|---|---|
| HQ-R1 | 10.10.99.1 |
| HQ-SW1 | 10.10.99.2 |
| BR-R1 | 10.20.99.1 |
| BR-SW1 | 10.20.99.2 |

Both authorized administrator PCs are in their site's VLAN 99:
`10.10.99.10` (HQ-Admin) and `10.20.99.10` (BR-Admin).
The intended VTY policy permits only those source addresses and SSH.
The simulated ISP router is outside the enterprise management scope.

| Source / Service | Intended Access |
|---|---|
| HQ-Admin and BR-Admin with valid credentials | Permit SSH |
| Other IPv4 source addresses (including Staff and Guest) | Deny VTY access |
| Telnet, including from authorized Admin PCs | Deny |

ACL 15 is a standard VTY access list, distinct from NAT ACL 1 and the
inbound extended Guest ACLs. Source IP filtering is not a substitute
for individual authentication or a production firewall.

### Configuration Template

The following commands document the intended policy for HQ-R1,
BR-R1, HQ-SW1 and BR-SW1. Replace the secret placeholder before entering
the commands. RSA generation is interactive; select 2048 bits if supported
by the simulator and verify the resulting key on the device. Apply the VTY
settings to all existing VTY ranges (adapt the range if necessary).

```cisco
ip domain-name enterprise.lab
! Replace placeholder with a unique local lab secret before executing.
username netadmin privilege 15 secret REPLACE_WITH_UNIQUE_LAB_SECRET
! Interactive RSA generation: specify 2048 bits if supported.
! Verify key size on the actual device; avoid regenerating an existing key unnecessarily.
crypto key generate rsa
ip ssh version 2
! Day 12 supersedes the initial SSH authentication settings.
ip ssh time-out 60
ip ssh authentication-retries 2

access-list 15 permit host 10.10.99.10
access-list 15 permit host 10.20.99.10
access-list 15 deny any

! Apply this policy to every existing VTY range on the target device.
line vty 0 15
 login local
 transport input ssh
 access-class 15 in
 exec-timeout 5 0
exit
```

The actual credential, password hash and private key are intentionally
omitted. Do not paste the placeholder as a real credential or publish
credentials in screenshots. The configuration files are reproducible
command templates, not audited running-config exports.

### Observed SSH and ACL Status

At the Day 11 baseline, all four devices reported SSH version 2.0,
authentication timeout 120 seconds and three retries. Day 12
subsequently verified version 2.0, authentication timeout 60 seconds
and two retries on all four devices (see Section 15). Authentication
timeout is not the same as VTY inactivity timeout.

| Device | HQ-Admin permit matches | BR-Admin permit matches | Deny any matches |
|---|---:|---:|---:|
| HQ-R1 | 7 | 2 | 16 |
| BR-R1 | 2 | 2 | 32 |
| HQ-SW1 | 3 | 2 | 15 |
| BR-SW1 | 2 | 2 | 32 |

Counters are cumulative snapshots and are not counts of SSH sessions.

### Verification Commands

- `show ip ssh`
- `show access-lists 15`
- Inspect all `line vty` sections of `show running-config` locally
  (capture only VTY lines, without secrets or password hashes).
- From authorized Admin PCs: `ssh -l netadmin <management-ip>`.
- From Staff PCs: attempt SSH to the local router and switch.
- From authorized Admin PCs: attempt Telnet to the local router and switch.

### Implementation Status

- Both Admin PCs reached all four managed devices through SSH.
- Four Staff SSH attempts (local router and switch at each office)
  were refused.
- Four Telnet attempts from the corresponding Admin PCs ended without
  an interactive session. A TCP connection briefly opened and was
  then immediately closed; this is not proof that TCP port 23 was
  filtered at the network layer.
- The BR Telnet test was repeated from BR-Admin's local command
  prompt; the earlier attempt originated inside an SSH session on HQ-SW1.
- Direct VTY configuration inspections were OPEN after Day 11;
  Day 13 verified both VTY ranges on all four devices.
- All eight Admin SSH sessions passed again on Day 13. Seven of
  eight Staff and all eight Guest SSH destinations were verified
  denied; the eighth Staff target (BR-Staff to BR-R1) passed the negative retest on Day 14.
- RSA modulus and measured SSH idle timeout remain additional checks.

See [Day 11 Test Results](../testing/test-results.md#day-11---ssh-remote-management)
for supporting evidence.

## 15. Day 12 - Network Security Hardening

### Layer 2 Hardening

On HQ-SW1 and BR-SW1, only Fa0/1 (STAFF), Fa0/9 (GUEST),
Fa0/17 (MANAGEMENT) and Gi0/1 (router trunk) are assigned for
active connections. All 22 remaining access ports per switch are
assigned to parking VLAN 999 and administratively disabled.

Each active client-facing port has a maximum of one MAC address,
sticky learning and restrict violation mode. The original connected
clients were allowed to generate traffic before the negative test.

| Device | Fa0/1 (VLAN 10) | Fa0/9 (VLAN 20) | Fa0/17 (VLAN 99) |
|---|---|---|---|
| HQ-SW1 | 0030.F216.B1B4 | 00E0.8F1D.CEB7 | 000D.BD1E.2244 |
| BR-SW1 | 0002.167D.38B6 | 0003.E468.3785 | 0000.0CA5.E401 |

These are observed simulator MAC addresses, not portable static
configuration. The templates enable sticky learning rather than
hard-coding MAC addresses; re-learn only trusted endpoints in a
fresh lab. Save the verified learned addresses on the devices.

A controlled replacement of each Guest PC with PC-TEST on Fa0/9
produced 100% gateway ping loss, security violation count 5 and
Secure-up port status on both switches. After reconnecting the
original clients, the gateway and external server ICMP tests both
returned 4/4 replies at both sites.

Do not remove sticky entries or reset a port simply to bypass a
violation. A planned endpoint replacement requires authorized
change control and revalidation.

### Management Plane Hardening

| Parameter | Day 11 baseline | Day 12 setting |
|---|---|---|
| SSH version | 2.0 | 2.0 |
| SSH authentication timeout | 120 seconds | 60 seconds |
| SSH authentication retries | 3 | 2 |
| Console authentication | Not verified | Local user authentication |
| Console inactivity timeout | Not verified | 5 minutes (intended) |
| Console logging | Not verified | Synchronous (intended) |

All four enterprise devices reported the new SSH parameters.
The Day 11 ACL 15 and SSH-only VTY policy are retained; full direct
VTY review and authorized SSH regression subsequently passed in Day 13;
the one remaining Staff negative destination was verified denied on Day 14.

Incremental management policy (already implemented in the lab):

```cisco
ip ssh time-out 60
ip ssh authentication-retries 2
line console 0
 login local
 exec-timeout 5 0
 logging synchronous
exit
```

Verify that the local account works before setting console login.
Console logins succeeded on all four devices. The routers reached
privileged EXEC (#); both switches reached user EXEC (>), so use
`enable` for privileged verification on the switches. The account
privilege was not directly inspected; the full configuration files
retain the Day 11 intended account template and must not be blindly
reapplied to running equipment.

On Day 12, console line configuration was captured on BR-R1 and
both switches; all four console logins succeeded. Day 13 subsequently
verified the HQ-R1 line configuration and observed idle expiration
and reauthentication on all four devices. The exact expiration
instant was not measured. Day 14 provided a clean HQ-R1 console capture; exclude the credential-bearing Day 13 original.

### Verification Commands

- `show interfaces status`
- `show vlan brief`
- `show port-security`
- `show port-security address`
- `show port-security interface fa0/9`
- `show ip ssh`
- `show running-config | section line con`
- Local Console login using the authorized account
- Idle-session expiration and reauthentication (observed Day 13); precise five-minute boundary measurement pending
- `write memory` after verification; save the Packet Tracer project

See [Day 12 Test Results](../testing/test-results.md#day-12---network-security-hardening).
This is an evidence-backed educational configuration template; it
is not a full audited running-config or a production security claim.

## 16. Day 13 - Integration and Regression Status

No permanent IOS changes are required for the observed Day 13
integration outcomes. The Day 12 device templates remain the
intended configuration; preserve the actual local accounts and
do not regenerate SSH keys or paste secret placeholders into a
running device.

- Centralized NAT/PAT and OSPF default-route propagation supported
  BR-Staff and BR-Guest traffic on the surviving backup WAN.
  Direct ICMP NAT translation evidence was captured for BR-Guest;
  individual BR-Staff mapping evidence remains optional follow-up.
- Automatic return to primary reproduced INC-002. Both routers
  had FULL adjacencies and correct interface costs but used backup
  next hops. The manual workaround restored the primary selection
  with both links FULL; it did not fix the root cause.
- Guest leases renewed correctly and both Guest clients reached
  their gateways and public server. Both ISP transit IPs were
  denied; both ACLs showed eight transit-deny matches.
- Both VTY ranges on all four devices were verified in running
  configuration. Eight authorized SSH sessions succeeded; fifteen
  of sixteen negative destinations were demonstrated denied.
  BR-Staff to BR-R1 (10.20.99.1) remains OPEN.
- Console login and inactivity expiration were observed for all
  four devices; exact expiration timing was not established.
- DNS addresses remain unconfigured on the tested Guest PCs.
  Direct inspection of DHCP exclusions, pending management ICMP,
  BR-Staff gateway ping, RSA modulus, precise timeout and BPDU
  Guard enforcement remain separate follow-up checks.

See [Day 13 test results](../testing/test-results.md#day-13---integration-and-security-regression)
and [INC-002](../troubleshooting/INC-002-ospf-primary-recovery.md).
Do not commit screenshots containing credential text, hashes
or private keys. Verify both WAN links are operational before
saving the simulated devices and project file.

## Day 14 - DNS and Final Verification

The Day 13 section is a historical snapshot. Day 14 closes the
missing management ICMP, BR-Staff gateway, exclusions and SSH
destination checks and supplies clean HQ console evidence.
DNS service and the four DHCP DNS options are the only permanent
Day 14 changes. The simulated HTTP service is accessible by name
from both Staff and both Guest PCs. Configuration inspection
confirms the intended final VLAN, trunk, ports, sticky restrict
policy, router interfaces and DHCP settings at both sites.

HQ Fa0/9 BPDU Guard is configured, but the attempted violation was
INCONCLUSIVE (notconnect without a BPDU-specific event).
The Branch test was deferred. Do not claim enforcement.
BR-R1 again selected the backup despite FULL adjacencies; the
latest post-mitigation routes use primary on both sites. INC-002
remains OPEN with root cause unconfirmed. Four device saves and
final topology are owner-reported, not independently reviewed.

- [Day 14 results](../testing/test-results.md#day-14---dns-final-verification-and-handoff)
- [PUBLIC-SERVER setup](PUBLIC-SERVER.md)
- [INC-002](../troubleshooting/INC-002-ospf-primary-recovery.md)

## 17. Implementation Progress

| Feature | Status |
|---|---|
| Basic Device Configuration | Implemented |
| VLAN Segmentation | Implemented |
| IEEE 802.1Q Trunking | Implemented |
| Management SVI | Implemented |
| PortFast | Configured |
| BPDU Guard | Intended on active ports; HQ Fa0/9 confirmed, enforcement INCONCLUSIVE; BR Part 3 evidence OPEN |
| Port Security | Verified on active ports; Guest restrict enforcement tested (Day 12) |
| Unused Port Shutdown | Verified (22 per switch; VLAN 999) |
| Router-on-a-Stick | Implemented |
| Inter-VLAN Routing | Verified |
| DHCP Services | Implemented |
| Primary WAN Connectivity | Verified |
| Backup WAN Connectivity | Verified |
| OSPF Dynamic Routing | Verified |
| Automatic WAN Failover | Verified |
| Automatic Primary Path Recovery | FAIL on Day 13; unexpected BR backup route reproduced Day 14 (INC-002 OPEN) |
| Manual Primary Path Recovery | Day 14 latest primary next hops and both FULL verified |
| ISP Connectivity | Verified (Day 8) |
| Static Default Routing | Verified |
| OSPF Default Route Advertisement | Verified |
| Public Server IPv4 Configuration | Verified |
| Public Server HTTP Service | Verified (Day 9 retest) |
| Public Server DNS Service | A record and 4/4 clients verified Day 14 |
| NAT/PAT | Verified in normal operation (Day 9) |
| HQ and BR Staff/Guest ICMP to Public Server | Verified |
| HQ and BR Staff HTTP to Public Server | Verified; all four Staff/Guest HTTP by name on Day 14 |
| NAT/PAT over Backup WAN | BR Staff/Guest reachability verified; direct BR-Guest translation captured (Day 13) |
| Guest Access Control | Verified for tested routed Staff/Management isolation (Day 10) |
| Guest ICMP and HTTP to Public Server | Verified |
| Guest DHCP Renewal after ACL | Verified both sites (Day 13) |
| Guest ISP Transit Deny Functional Test | Verified both sites (Day 13) |
| SSH Remote Management | All eight authorized sessions verified again (Day 13) |
| Staff SSH Restrictions | 8/8 tested destinations denied across Days 13–14 |
| Guest SSH Restrictions | All 8 tested destinations denied (Day 13) |
| Telnet Interactive Session Restrictions | Verified (Day 11) |
| VTY Configuration Review | Verified both VTY ranges on all four devices (Day 13) |
| SSH Authentication Hardening | Verified configured values (60 seconds; 2 retries) |
| Console Local Authentication | Verified login on all four devices |
| Console Line Configuration | Verified on all four devices; clean HQ-R1 evidence reviewed Day 14 |
| Console Idle Timeout Behavior | Verified idle logout/relogin; exact five-minute expiration not measured |
| Final Security Testing | Partial: BPDU enforcement, RSA modulus and exact timeout behavior unresolved |
| Final Configuration Persistence | Owner-reported completed; five handoff captures not reviewed |

## 18. Configuration Management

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

## 19. Supporting Documents

- [Technical Design](../docs/technical-design.md)
- [IP Addressing Plan](../docs/ip-addressing-plan.md)
- [Interface Mapping](../docs/interface-mapping.md)
- [Network Test Plan](../testing/test-plan.md)
- [Network Test Results](../testing/test-results.md)

## 20. Lab Limitations

- The network operates in Cisco Packet Tracer.
- Configuration files are documented IOS command
  sets rather than raw running-config exports.
- WAN clock rates represent simulated links.
- Physical device performance is outside the scope.
- Security enforcement and automatic WAN recovery
  require additional functional verification.
