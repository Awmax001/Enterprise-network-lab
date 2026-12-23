# Day 5 DHCP verification

## Linking the client to the lease

The [Day 4 ARP capture](../testing/evidence/Week%201/Day4/day04-arp-analysis.png) identifies HQ-Staff by hardware address `0030.F216.B1B4`. The [HQ-R1 binding table](../testing/evidence/Week%201/Day5/day05-hq-dhcp-binding.png) lists that same address against the automatic lease `10.10.10.100`. The [client output](../testing/evidence/Week%201/Day5/day05-hq-staff-dhcp.png) shows a /24 mask and gateway `10.10.10.1`.

HQ-Staff used the same IPv4 address during static testing. The hardware address and the automatic binding connect the two observations even though the client IP stayed the same.

## Expected exchange for a new lease

The screenshots record the resulting leases. The following sequence describes what to look for in a new Packet Tracer capture. No four-message capture is included.

| Message | Sender | What to inspect |
|---|---|---|
| DHCPDISCOVER | Client | Client hardware address, transaction ID and broadcast discovery |
| DHCPOFFER | Site router | Offered address, server identifier, mask and router option |
| DHCPREQUEST | Client | Requested address and selected server for this new lease |
| DHCPACK | Site router | Confirmed address, subnet mask and default router |

## Capture procedure

1. Work in a copy of the lab so the original evidence stays intact.
2. Open **Simulation** mode and filter the event list for DHCP.
3. Start a fresh DHCP allocation on a client with no active lease. A renewal may show only a request and acknowledgment.
4. Step through the events with **Capture/Forward**. Match the transaction ID and client hardware address across the messages.
5. Compare the acknowledged address, mask and gateway with `ipconfig` and `show ip dhcp binding`. Record only messages actually observed.

For HQ-Staff, the expected mask is `255.255.255.0` and the router option should identify `10.10.10.1`. A different host address within the planned pool can be valid.

[Client matrix](../testing/test-plan.md) · [Results](../testing/test-results.md#day-5---dhcp-implementation)
