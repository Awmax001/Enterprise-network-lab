

\# Interface Mapping



\## 1. Device Inventory



| Hostname | Model | Role |

|---|---|---|

| HQ-R1 | Cisco 2911 | Headquarters Router |

| BR-R1 | Cisco 2911 | Branch Router |

| ISP-R1 | Cisco 2911 | ISP Router |

| HQ-SW1 | Cisco 2960 | Headquarters Access Switch |

| BR-SW1 | Cisco 2960 | Branch Access Switch |

| HQ-STAFF | PC-PT | Staff Client |

| HQ-GUEST | PC-PT | Guest Client |

| HQ-ADMIN | PC-PT | Administrator |

| BR-STAFF | PC-PT | Staff Client |

| BR-GUEST | PC-PT | Guest Client |

| BR-ADMIN | PC-PT | Administrator |

| PUBLIC-SERVER | Server-PT | Public HTTP and DNS Server |



\## 2. Network Connections



| Source | Interface | Destination | Interface |

|---|---|---|---|

| HQ-R1 | G0/0 | HQ-SW1 | G0/1 |

| BR-R1 | G0/0 | BR-SW1 | G0/1 |

| HQ-R1 | S0/0/0 | BR-R1 | S0/0/0 |

| HQ-R1 | S0/0/1 | BR-R1 | S0/0/1 |

| HQ-R1 | G0/1 | ISP-R1 | G0/0 |

| ISP-R1 | G0/1 | PUBLIC-SERVER | F0 |

| HQ-SW1 | F0/1 | HQ-STAFF | F0 |

| HQ-SW1 | F0/9 | HQ-GUEST | F0 |

| HQ-SW1 | F0/17 | HQ-ADMIN | F0 |

| BR-SW1 | F0/1 | BR-STAFF | F0 |

| BR-SW1 | F0/9 | BR-GUEST | F0 |

| BR-SW1 | F0/17 | BR-ADMIN | F0 |



\## 3. Switch Port Allocation



The following port allocation applies to both switches.



| Interface | Mode | VLAN | Purpose |

|---|---|---|---|

| F0/1-8 | Access | 10 | Staff |

| F0/9-16 | Access | 20 | Guest |

| F0/17 | Access | 99 | Management |

| F0/18-24 | Access | 999 | Unused |

| G0/1 | Trunk | 10,20,99,999 | Router Uplink |

| G0/2 | Access | 999 | Unused |



\## 4. Interface Naming



Serial interface numbers may vary depending on the

installed HWIC-2T module slot.



Interface names must be verified during implementation.



