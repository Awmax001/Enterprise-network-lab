# INC-002 - OSPF Primary Path Recovery

## Incident Information

| Parameter | Details |
|---|---|
| Incident ID | INC-002 |
| Category | Dynamic Routing |
| Affected Devices | HQ-R1, BR-R1 |
| Protocol | OSPFv2 |
| Severity | Medium |
| Status | OPEN - Day 13 automatic failback failure; Day 14 BR route anomaly recurred; manually mitigated |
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


## 12. Day 13 Retest - Reproduced

### Test Sequence and Evidence

1. Before failure BR-R1 had two FULL adjacencies and selected
   10.255.0.1 / S0/0/0 for HQ VLAN routes and the OSPF default.
2. HQ-R1 S0/0/0 was temporarily shut down. BR-R1 selected
   10.255.0.5 / S0/0/1; the remaining adjacency was FULL.
   BR-Staff and BR-Guest both reached 198.51.100.10 with 4/4 ICMP
   replies. HQ captured BR-Guest NAT/PAT translations while
   the primary WAN was disabled.
3. After re-enabling S0/0/0, both adjacencies returned to FULL.
   However, HQ VLAN routes and the default on BR-R1 remained
   via 10.255.0.5. BR-R1's later route-table retest showed the
   default route age 00:10:04. This is not a measured failure
   or convergence duration.
4. Direct interface inspection on both devices confirmed
   primary cost 10, backup cost 100, Area 0, point-to-point,
   Hello 10/Dead 40, both interfaces up/up with adjacent neighbor.
5. HQ-R1's route table also still selected 10.255.0.6 / S0/0/1
   for all three BR VLANs with metric 11, while its static
   ISP default remained 203.0.113.1.
6. Manual recovery repeated the validated workaround: confirm
   primary is up and adjacent; temporarily shut HQ-R1 S0/0/1;
   confirm primary route, re-enable S0/0/1 and verify both
   adjacencies FULL. Post-workaround captures show the expected
   primary next hops on both devices. Later regression captures
   confirm Staff and Guest external-server connectivity.

| Measurement | Before manual workaround | After manual workaround |
|---|---|---|
| HQ route to Branch networks | 10.255.0.6 / S0/0/1 | 10.255.0.2 / S0/0/0 |
| BR route to HQ networks | 10.255.0.5 / S0/0/1 | 10.255.0.1 / S0/0/0 |
| BR O*E2 default | 10.255.0.5 / S0/0/1 | 10.255.0.1 / S0/0/0 |
| Internal route metric | 11 | 11 |
| Adjacencies | Both FULL | Both FULL |
| Primary/backup costs | 10 / 100 | No permanent cost change |

The mismatch between internal metric and selected next hop was
reproduced. A simulator routing-state issue is a hypothesis,
not an established root cause. No physical IOS device or independent
emulation comparison was performed. The Day 7 OSPF process reset
was unsuccessful; it was not repeated as a Day 13 test.

### Day 13 Evidence

- [Initial BR primary route](../testing/evidence/Week%202/Day13/day13-br-route-before.png)
- [BR backup route](../testing/evidence/Week%202/Day13/day13-br-router-backup.png)
- [NAT/PAT during failure](../testing/evidence/Week%202/Day13/day13-hq-nat-backup.png)
- [Primary restored; BR still using backup](../testing/evidence/Week%202/Day13/day13-br-route-restored.png)
- [BR delayed routing retest](../testing/evidence/Week%202/Day13/day13-br-failback-retest.png)
- [BR verified interface costs](../testing/evidence/Week%202/Day13/day13-br-ospf-cost.png)
- [HQ verified interface costs](../testing/evidence/Week%202/Day13/day13-hq-ospf-cost.png)
- [HQ still using backup](../testing/evidence/Week%202/Day13/day13-hq-route-retest.png)
- [HQ primary route after workaround](../testing/evidence/Week%202/Day13/day13-hq-manual-failback.png)
- [BR primary route after workaround](../testing/evidence/Week%202/Day13/day13-br-manual-failback.png)
- [Later Staff public-server ping](../testing/evidence/Week%202/Day13/day13-br-staff-ssh-regression.png)
- [Later Guest public-server ping](../testing/evidence/Week%202/Day13/day13-br-dhcp-connectivity.png)

### Current Disposition and Next Steps

- Automatic failover: PASS.
- Public-server reachability on backup: PASS for both Branch clients.
- Automatic primary-path recovery: FAIL on both routers (same incident).
- Manual restoration: PASS for both routing tables; later service
  checks succeeded.
- Incident status: OPEN, manually mitigated. Preserve both links
  operational and never save a temporary shutdown as baseline.
- Root cause: unconfirmed. For further analysis, capture synchronized
  route/adjacency/LSDB outputs before and after primary restoration,
  compare with another Packet Tracer reproduction or authorized
  IOS emulation when available, and record measured timing.
- Closure criteria: an independently repeated primary outage and
  restoration automatically selects the primary on both routers with
  both adjacencies FULL, correct forward and reverse paths, and
  successful traffic, without shutting backup or resetting OSPF.

See [Day 13 Test Results](../testing/test-results.md#day-13---integration-and-security-regression).

## 13. Day 14 - Recurrence During Final Verification

The Day 14 initial final routing review captured asymmetric path
selection: HQ-R1 correctly selected primary for Branch LAN routes;
BR-R1 selected backup for all HQ LAN routes and its OSPF default
even though both neighbor pairs were FULL and internal metrics 11.
This is consistent with the earlier incident, not proof of a cause
or an independently timed automatic-failback event.

| Observation | Initial final review | Latest retest |
|---|---|---|
| HQ remote LAN next hop | 10.255.0.2 / S0/0/0 | 10.255.0.2 / S0/0/0 |
| BR remote LAN next hop | 10.255.0.5 / S0/0/1 | 10.255.0.1 / S0/0/0 |
| BR O*E2 default | 10.255.0.5 / S0/0/1 | 10.255.0.1 / S0/0/0 |
| HQ static ISP default | 203.0.113.1 | 203.0.113.1 |
| Remote LAN metric | 11 | 11 |
| OSPF neighbors | Both FULL on both routers | Both FULL on both routers |

Both interface-cost captures confirm primary 10 / backup 100,
Area 0, process 1 and point-to-point links with an adjacent
neighbor. The lab used the previously validated manual workaround;
the HQ cost capture shows the backup interface returned to UP/FULL.
Latest routing tables confirm expected primary paths. An intermediate
backup-down route screenshot and new post-mitigation end-host ping
evidence were not provided. The user reported completing the final
save/topology steps, which were not independently reviewed.

### Day 14 evidence

- [HQ initial route](../testing/evidence/Week%202/Day14/day14-hq-final-routing.png)
- [BR initial wrong next hop](../testing/evidence/Week%202/Day14/day14-br-final-routing.png)
- [HQ cost and backup return](../testing/evidence/Week%202/Day14/day14-hq-ospf-costs.png)
- [BR verified costs](../testing/evidence/Week%202/Day14/day14-br-ospf-costs.png)
- [HQ latest routes and adjacencies](../testing/evidence/Week%202/Day14/day14-hq-final-routing-retest.png)
- [BR latest routes and adjacencies](../testing/evidence/Week%202/Day14/day14-br-final-routing-retest.png)

**Disposition: OPEN — manual mitigation verified in routing tables;
root cause unconfirmed.** Do not claim a permanent fix, simulator bug
as fact, or a measured convergence guarantee. The section 12 closure
criteria remain applicable. Preserve the failure and retest images,
and leave both serial interfaces operational.
