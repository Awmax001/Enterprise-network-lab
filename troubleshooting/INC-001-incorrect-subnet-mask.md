\# INC-001 - Incorrect Subnet Mask



\## Incident Information



| Field | Details |

|---|---|

| Incident ID | INC-001 |

| Project | Multi-Site Enterprise Network Lab |

| Phase | Day 4 - Inter-VLAN Routing |

| Category | IPv4 Configuration |

| Severity | Medium |

| Status | Resolved |

| Affected Devices | All six client PCs |



\## 1. Problem Description



During Day 4 verification, all six client PCs were found

to be configured with an incorrect subnet mask.



The configured subnet mask was 255.0.0.0 (/8), while

the network design required 255.255.255.0 (/24).



\## 2. Symptoms



\- Incorrect subnet mask displayed by ipconfig.

\- Client addressing did not match the network design.

\- Inter-VLAN ping tests still succeeded despite the

&#x20; incorrect configuration.



\## 3. Investigation



The following commands were used to investigate the issue:



\- ipconfig

\- ping

\- tracert

\- show ip interface brief

\- show ip route



Router interfaces and connected routes were verified

and found to use the correct /24 subnet mask.



The configuration mismatch was isolated to the client PCs.



\## 4. Root Cause



Incorrect subnet masks were assigned during static

IPv4 configuration.



Cisco Packet Tracer may have automatically selected

the classful /8 subnet mask for addresses in the

10.0.0.0 range.



Proxy ARP may explain why some connectivity tests

succeeded despite the incorrect subnet masks.

This behavior was not independently verified.



\## 5. Corrective Actions



1\. Open Desktop > IP Configuration on each PC.

2\. Change the subnet mask to 255.255.255.0.

3\. Preserve the existing IPv4 address and default gateway.

4\. Verify the configuration using ipconfig.

5\. Repeat default gateway connectivity tests.

6\. Repeat inter-VLAN ping and traceroute tests.

7\. Capture a new ARP request in Simulation Mode.



\## 6. Verification Results



| Device | Previous Mask | Corrected Mask | Gateway Test |

|---|---|---|---|

| HQ-Staff | /8 | /24 | PASS |

| HQ-Guest | /8 | /24 | PASS |

| HQ-Admin | /8 | /24 | PASS |

| BR-Staff | /8 | /24 | PASS |

| BR-Guest | /8 | /24 | PASS |

| BR-Admin | /8 | /24 | PASS |



All six PCs successfully reached their default gateways

with 0% packet loss after the correction.



Inter-VLAN ping and traceroute tests also succeeded

at both office locations.



\## 7. Evidence



!\[Corrected HQ Staff Configuration](../testing/evidence/day04-hq-staff-gateway.png)



!\[Corrected Branch Staff Configuration](../testing/evidence/day04-br-staff-gateway.png)



!\[ARP Request After Correction](../testing/evidence/day04-arp-analysis.png)



\## 8. Preventive Actions



\- Verify subnet masks against the IP addressing plan.

\- Validate host configurations before connectivity tests.

\- Do not rely solely on successful ping results.

\- Use DHCP to reduce manual addressing errors.

\- Include subnet validation in future test cases.



\## 9. Lessons Learned



Successful connectivity does not necessarily indicate

that the network configuration is correct.



Network engineers must validate addressing, subnet masks,

routing tables, and packet behavior against the intended

network design.



