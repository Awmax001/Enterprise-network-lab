# INC-002 - OSPF Primary Path Recovery

## Incident Information

| Parameter | Details |
|---|---|
| Incident ID | INC-002 |
| Category | Dynamic Routing |
| Affected Devices | HQ-R1, BR-R1 |
| Protocol | OSPFv2 |
| Severity | Medium |
| Status | Mitigated - Further Validation Required |
| Environment | Cisco Packet Tracer |

## 1. Problem Description

During WAN failover testing, the primary
serial interface was temporarily disabled.

OSPF successfully selected the backup WAN.

After the primary interface was restored,
both OSPF adjacencies returned to FULL.

However, the routing tables continued
to use the backup WAN interface.

## 2. Expected Behavior

The primary WAN has an OSPF interface cost
of 10, while the backup WAN has a cost of 100.

Once the primary link is operational and
OSPF converges, the lower-cost path should
be selected.

## 3. Observed Behavior

- Both serial interfaces were up/up.
- Both OSPF adjacencies were FULL.
- Primary interface cost was 10.
- Backup interface cost was 100.
- Route metrics eventually showed 11.
- The next hops still referenced the backup WAN.
- Traceroute confirmed traffic used the backup path.

## 4. Troubleshooting Commands

- show ip interface brief
- show ip ospf neighbor
- show ip ospf interface serial 0/0/0
- show ip ospf interface serial 0/0/1
- show ip route ospf
- ping
- tracert

## 5. Root Cause Assessment

The observed routing state was inconsistent
with the configured OSPF interface costs.

A routing-state inconsistency within the
simulation environment is suspected.

The underlying root cause was not conclusively
identified.

## 6. Initial Recovery Attempt

The OSPF process was reset using:

    clear ip ospf process

OSPF adjacencies were successfully re-established.

However, the routing tables continued to use
the backup WAN next hops.

This recovery attempt was unsuccessful.

## 7. Successful Manual Recovery

The following actions were performed on HQ-R1:

1. Confirm the primary WAN was operational.
2. Temporarily disable Serial0/0/1.
3. Verify routing through Serial0/0/0.
4. Re-enable Serial0/0/1.
5. Verify both OSPF adjacencies.
6. Verify routing tables on HQ-R1 and BR-R1.
7. Repeat end-to-end connectivity tests.

The primary WAN next hops were restored
after this procedure.

## 8. Verification Results

| Verification | Final Result |
|---|---|
| HQ OSPF Adjacencies | Both FULL |
| BR OSPF Adjacencies | Both FULL |
| HQ Active Next Hop | 10.255.0.2 |
| BR Active Next Hop | 10.255.0.1 |
| Active Interface | Serial0/0/0 |
| OSPF Route Metric | 11 |
| HQ-to-BR ICMP Replies | 4/4 |
| Packet Loss | 0% |

## 9. Evidence

### Before Recovery

- [HQ Unexpected Route](../testing/evidence/Week%201/Day7/day07-recovery-hq-routes.png)
- [BR Unexpected Route](../testing/evidence/Week%201/Day7/day07-recovery-br-routes.png)

### After Manual Recovery

- [HQ Routing Verification](../testing/evidence/Week%201/Day7/day07-hq-manual-recovery.png)
- [BR Routing Verification](../testing/evidence/Week%201/Day7/day07-br-manual-recovery.png)
- [End-to-End Traceroute](../testing/evidence/Week%201/Day7/day07-manual-recovery-tracert.png)

## 10. Lessons Learned

- A FULL OSPF adjacency alone does not confirm
  correct forwarding behavior.
- Successful ping results do not establish
  that the intended path is being used.
- Routing metrics, next hops and traceroute
  should be examined together.
- Automatic failover and automatic recovery
  must be validated separately.
- Manual recovery procedures should be
  documented with supporting evidence.

## 11. Remaining Validation

The primary path was restored manually
and both WAN links are operational.

Automatic return to the primary path
requires an additional independent retest.
