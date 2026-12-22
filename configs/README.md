# Device configurations

These Cisco IOS command files describe how to rebuild the Packet Tracer lab. They are reference scripts. For the observed device state, see the [test results](../testing/test-results.md#day-5-dhcp).

## Devices

| Router or switch | Model | Role in Week 1 |
|---|---|---|
| [HQ-R1](HQ-R1.txt) | Cisco 2911 | HQ VLAN gateways and local DHCP |
| [BR-R1](BR-R1.txt) | Cisco 2911 | Branch VLAN gateways and local DHCP |
| [ISP-R1](ISP-R1.txt) | Cisco 2911 | Base settings for the planned ISP simulation |
| [HQ-SW1](HQ-SW1.txt) | Cisco 2960 | HQ access ports and trunk |
| [BR-SW1](BR-SW1.txt) | Cisco 2960 | Branch access ports and trunk |

## LAN configuration

Each switch uses Gi0/1 as an 802.1Q trunk to the local router's Gi0/0. The trunk allows VLANs 10, 20, 99 and 999. The router provides one subinterface per VLAN. VLAN 999 is native and has no IP address.

| VLAN | Purpose | Switch ports | HQ gateway | Branch gateway |
|---|---|---|---|---|
| 10 | Staff | Fa0/1–8 | 10.10.10.1/24 | 10.20.10.1/24 |
| 20 | Guest | Fa0/9–16 | 10.10.20.1/24 | 10.20.20.1/24 |
| 99 | Management | Fa0/17 | 10.10.99.1/24 | 10.20.99.1/24 |
| 999 | Native and unused | Fa0/18–24 and Gi0/2, shut down | None | None |

Fa0/1–17 use PortFast and BPDU Guard. Fa0/1 also uses sticky MAC learning with a maximum of one address and restrict mode. Switch management interfaces use 10.10.99.2/24 at HQ and 10.20.99.2/24 at the branch.

## DHCP configuration

Each router serves its local VLANs directly. Use the two pools on the corresponding router. The .1 address in each subnet is the gateway.

| Router | Pool | Designed lease range |
|---|---|---|
| HQ-R1 | HQ-STAFF | 10.10.10.100–10.10.10.199 |
| HQ-R1 | HQ-GUEST | 10.10.20.100–10.10.20.199 |
| BR-R1 | BR-STAFF | 10.20.10.100–10.20.10.199 |
| BR-R1 | BR-GUEST | 10.20.20.100–10.20.20.199 |

The scripts exclude .1–.99 and .200–.254 in each /24. The live exclusion check is tracked as D05-10. Management devices stay on static addressing. The planned simulated DNS server is outside the Day 5 verification scope.

## Verification

On each switch, check VLAN membership, trunking and access port settings.

```text
show vlan brief
show interfaces trunk
show interfaces status
show ip interface brief
show port-security interface fastEthernet0/1
show spanning-tree interface fastEthernet0/1 detail
```

On each site router, check the VLAN interfaces, connected routes and DHCP service.

```text
show ip interface brief
show ip route
show ip dhcp binding
show ip dhcp pool
show running-config
```

For client commands and pass criteria, use the [test plan](../testing/test-plan.md). See the [design](../docs/technical-design.md) for planned WAN routing, failover, NAT/PAT, ACLs and SSH.
