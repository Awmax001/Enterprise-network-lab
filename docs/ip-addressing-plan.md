
# IP Addressing Plan

## 1. Addressing Strategy

The network uses private IPv4 addresses from the
10.0.0.0/8 address space.

The second octet identifies the office location,
while the third octet identifies the VLAN.

- Headquarters: 10.10.0.0/16
- Branch Office: 10.20.0.0/16
- WAN Links: 10.255.0.0/24

## 2. VLAN Allocation

| VLAN ID | Name | Purpose |
|---|---|---|
| 10 | STAFF | Employee network |
| 20 | GUEST | Guest network |
| 99 | MANAGEMENT | Network administration |
| 999 | NATIVE-UNUSED | Native and unused ports |

## 3. LAN Subnet Allocation

| Site | VLAN | Network | Gateway |
|---|---|---|---|
| HQ | 10 | 10.10.10.0/24 | 10.10.10.1 |
| HQ | 20 | 10.10.20.0/24 | 10.10.20.1 |
| HQ | 99 | 10.10.99.0/24 | 10.10.99.1 |
| BR | 10 | 10.20.10.0/24 | 10.20.10.1 |
| BR | 20 | 10.20.20.0/24 | 10.20.20.1 |
| BR | 99 | 10.20.99.0/24 | 10.20.99.1 |

## 4. WAN Address Allocation

| Link | Subnet | HQ Address | Remote Address |
|---|---|---|---|
| Primary WAN | 10.255.0.0/30 | 10.255.0.1 | 10.255.0.2 |
| Backup WAN | 10.255.0.4/30 | 10.255.0.5 | 10.255.0.6 |
| HQ-ISP | 203.0.113.0/30 | 203.0.113.2 | 203.0.113.1 |

## 5. Management Addresses

| Device | Interface | IP Address |
|---|---|---|
| HQ-SW1 | VLAN 99 | 10.10.99.2/24 |
| BR-SW1 | VLAN 99 | 10.20.99.2/24 |
| HQ-ADMIN | FastEthernet0 | 10.10.99.10/24 |
| BR-ADMIN | FastEthernet0 | 10.20.99.10/24 |

## 6. DHCP Allocation

| Network | Start Address | End Address |
|---|---|---|
| HQ-STAFF | 10.10.10.100 | 10.10.10.199 |
| HQ-GUEST | 10.10.20.100 | 10.10.20.199 |
| BR-STAFF | 10.20.10.100 | 10.20.10.199 |
| BR-GUEST | 10.20.20.100 | 10.20.20.199 |

Management devices use static IP addresses.

All four DHCP pools exclude .1–.99 and .200–.254 and advertise
DNS server 198.51.100.10. Day 14 verified the four automatic client
leases at .100 in VLANs 10 and 20 at both sites.

## 7. Public Server Network

| Device | Interface | IP Address |
|---|---|---|
| ISP-R1 | G0/1 | 198.51.100.1/24 |
| PUBLIC-SERVER | FastEthernet0 | 198.51.100.10/24 |

Public Server Default Gateway: 198.51.100.1

DNS Server: 198.51.100.10

DNS A record: `www.enterprise.test` → `198.51.100.10` (Day 14).
HTTP validation URL: `http://www.enterprise.test`.
See [PUBLIC-SERVER setup](../configs/PUBLIC-SERVER.md).

The 198.51.100.0/24 and 203.0.113.0/24 networks
are documentation address ranges used for simulation.

## 8. Design Rationale

- /24 subnets provide sufficient capacity for LAN expansion.
- /30 subnets are used for point-to-point WAN connections.
- Separate VLANs reduce broadcast domains.
- Consistent addressing simplifies troubleshooting.
- Management addresses are assigned statically.
