# PUBLIC-SERVER - Simulated DNS and HTTP

This is a Cisco Packet Tracer server, configured through its GUI,
not an IOS router. The public network is a documentation address
range used only inside the simulation.

| Setting | Value |
|---|---|
| IPv4 address | 198.51.100.10/24 |
| Default gateway | 198.51.100.1 |
| DNS server | 198.51.100.10 |
| DNS A record | www.enterprise.test → 198.51.100.10 |
| HTTP | Enabled; default Packet Tracer page |

## Reproduction

1. Set the static IPv4 address/mask and gateway under Desktop > IP Configuration.
2. Under Services > DNS, enable the service and add an A record
   with name `www.enterprise.test` and address `198.51.100.10`.
3. Under Services > HTTP, ensure HTTP is enabled.
4. Set `dns-server 198.51.100.10` within HQ-STAFF, HQ-GUEST,
   BR-STAFF and BR-GUEST pools, as documented in the router templates.
   Do not regenerate working SSH keys or overwrite local secrets.
5. On each of the four Staff/Guest PCs, run `ipconfig /renew`,
   `nslookup www.enterprise.test` and `ping www.enterprise.test`.
   In Desktop > Web Browser, open `http://www.enterprise.test`.
6. Expected: correct DHCP address, gateway, DNS, name resolution
   to 198.51.100.10, successful ICMP and default HTTP page.

[Day 14 test results](../testing/test-results.md#day-14---dns-final-verification-and-handoff)
record the verified application tests, including the initial HQ-Staff
DNS timeout followed by successful retries. HTTP is only a lab
test service; neither Internet access nor HTTPS was established.
