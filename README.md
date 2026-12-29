# Multi-Site Enterprise Network Lab

A Cisco Packet Tracer portfolio lab connecting a simulated headquarters
in Bangkok to a branch office in Khon Kaen. The project demonstrates
network design, IOS configuration, security policy validation, structured
testing, and troubleshooting across two redundant WAN paths.

**Status:** Week 2 / Day 14 — implementation and regression testing
documented. Manual OSPF primary path restoration verified; automatic
failback and BPDU Guard enforcement remain unresolved. Final device
saves and topology completion were reported by the lab owner; final
save screenshots and the updated Packet Tracer file were not reviewed.

## Network Architecture

```mermaid
flowchart LR
    HQ["HQ Staff / Guest / Admin"] --- HSW["HQ-SW1 | VLANs 10,20,99"]
    HSW ---|"802.1Q trunk"| HR["HQ-R1 | OSPF + DHCP + PAT"]
    HR ---|"Primary: 10.255.0.0/30, cost 10"| BR["BR-R1 | OSPF + DHCP"]
    HR ---|"Backup: 10.255.0.4/30, cost 100"| BR
    BR ---|"802.1Q trunk"| BSW["BR-SW1 | VLANs 10,20,99"]
    BSW --- BPC["BR Staff / Guest / Admin"]
    HR ---|"203.0.113.0/30"| ISP["ISP-R1"]
    ISP --- PS["PUBLIC-SERVER | 198.51.100.10 | DNS/HTTP"]
```

The external server and documentation-only IP ranges represent a
simulated ISP, not real Internet access. The original Week 1 topology
capture is [available here](testing/evidence/Week%201/Day6/day06-topology.png).
The intended final evidence filename is
`testing/evidence/Week 2/Day14/day14-final-topology.png`.

### Addressing and segmentation

| VLAN | Role | HQ subnet | Branch subnet |
|---|---|---|---|
| 10 | STAFF | 10.10.10.0/24 | 10.20.10.0/24 |
| 20 | GUEST | 10.10.20.0/24 | 10.20.20.0/24 |
| 99 | MANAGEMENT | 10.10.99.0/24 | 10.20.99.0/24 |
| 999 | Native / unused | No L3 address | No L3 address |

All routed VLAN gateways end in .1; management switches use .2 and
Admin PCs use .10 within VLAN 99. Staff/Guest DHCP ranges are .100–.199.
Both sites use 198.51.100.10 as DHCP-provided DNS. The simulated website
is `http://www.enterprise.test`.

### Implemented technologies

- VLAN segmentation, 802.1Q trunking and router-on-a-stick.
- OSPFv2 Area 0 with separate primary and backup serial links.
- Local DHCP, centralized NAT/PAT and propagated default routing
  through HQ, plus simulated DNS and HTTP.
- Routed Guest ACL restrictions and SSH-only VTY access limited
  to authorized Admin source addresses.
- Switch port security with one sticky MAC per active port and
  restrict violation mode; 22 unused ports disabled per switch.
- PortFast and BPDU Guard intended on client-facing ports;
  HQ Guest-port configuration verified, enforcement inconclusive.
- Local console authentication, inactivity configuration,
  security regression testing and incident documentation.

## Verification Summary

| Capability | Latest demonstrated result |
|---|---|
| DHCP + DNS + HTTP | All 4 Staff/Guest PCs received correct IPv4/DNS, resolved the FQDN and loaded the HTTP page |
| Routed Guest isolation | Tested Staff/management and ISP transit destinations denied; DHCP and external access allowed |
| Authorized SSH | 8/8 tested Admin sessions succeeded on Day 13 |
| Unauthorized SSH | 16/16 tested Staff/Guest destination attempts denied across Days 13–14 |
| Port security | Unauthorized MAC restrict behavior demonstrated in Day 12; all 6 active client ports retain intended sticky policy |
| WAN failover | Verified during earlier controlled primary outage; BR-Staff/Guest external ICMP passed on backup in Day 13 |
| Primary routing | Day 14 initial BR wrong-next-hop state reproduced; final primary routes correct after manual mitigation |
| BPDU Guard | HQ configuration verified; HQ enforcement inconclusive; direct Branch specific checks deferred |
| Final save / topology | Owner-reported complete; five final captures and actual .pkt not independently reviewed |

Day 14 includes **45 numbered cases: 35 PASS, 1 FAIL, 1 INCONCLUSIVE,
3 OPEN, 5 REPORTED**. The FAIL is preserved as historical evidence of the
Branch route anomaly, with a subsequent successful manual retest.
Across Days 2–14 there are 268 numbered planned/executed cases,
including repeated regressions and retests, not 268 distinct
requirements. See the [full results](testing/test-results.md#day-14---dns-final-verification-and-handoff)
and current retest disposition rather than treating old failures as new
unresolved issues.

## Repository Guide

| Location | Contents |
|---|---|
| [docs/](docs/) | Requirements, addressing, technical design, interface mapping |
| [configs/](configs/) | Documented IOS templates and server setup; not audited device exports |
| [topology/](topology/) | Packet Tracer lab project (maintainer adds latest saved file) |
| [testing/test-plan.md](testing/test-plan.md) | Numbered test cases and methods |
| [testing/test-results.md](testing/test-results.md) | Historical results, evidence links and retest status |
| [troubleshooting/](troubleshooting/) | Subnet mask incident and ongoing OSPF recovery incident |
| [packet-analysis/](packet-analysis/) | Earlier ARP/ICMP and DHCP DORA analysis |

## Run and Verify

1. Open `topology/enterprise-network.pkt` in Packet Tracer after adding
   the latest local saved lab file. Older copies may predate Day 14.
2. Inspect the topology, [IP plan](docs/ip-addressing-plan.md) and
   [configurations](configs/README.md). If reproducing from scratch,
   adapt the documented templates to simulated hardware; do not blindly
   reapply configuration to an already working device.
3. Configure [PUBLIC-SERVER](configs/PUBLIC-SERVER.md) and ensure all
   four DHCP pools advertise 198.51.100.10.
4. Check `show ip ospf neighbor`, `show ip route`, `show ip interface brief`,
   `show vlan brief`, `show interfaces trunk` and `show port-security`.
   Both WAN adjacencies should be FULL and primary next hops should be
   selected.
5. On Staff/Guest PCs, renew DHCP and run `nslookup www.enterprise.test`,
   `ping www.enterprise.test` and open the URL in the browser.
6. Follow the test plan for ACLs, management access and controlled
   WAN failure. Restore the original topology before saving.

## Known Issues and Limitations

- [INC-002: OSPF primary path recovery](troubleshooting/INC-002-ospf-primary-recovery.md)
  remains OPEN. An unexpected backup next hop recurred on Day 14.
  Manual path restoration succeeded in routing-table evidence;
  automatic failback, measured convergence and root cause are unconfirmed.
- HQ BPDU Guard violation evidence showed notconnect rather than a
  confirmed BPDU event or err-disabled state. Branch Part 3 checks,
  exact timeout boundaries and RSA modulus are unverified.
- Each site has a single router and switch. Dual serial links do not
  eliminate device-level single points of failure. The lab exercises
  representative clients, not full employee scale, real traffic loads,
  Internet service or production-level security/availability.
- Final startup persistence and saved .pkt need review. This portfolio
  documentation is evidence-based, not a production readiness claim.

## Publication Hygiene

Do not publish real or reused passwords, credential-bearing screenshots,
private keys, or unreviewed credential-containing files. Exclude the
unsafe Day 13 HQ console screenshot and use
`day14-hq-console-config-clean.png` instead. Rotate any exposed or
reused credentials. IOS templates use placeholders; retain only
disposable lab-only credentials in a shareable .pkt after review.
Preserve both pre- and post-recovery captures, and retain real
file extensions instead of renaming WebP to PNG.

## License

See [LICENSE](LICENSE).
