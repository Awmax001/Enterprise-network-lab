
# Network Requirements

## 1. Project Background

This project simulates an enterprise network connecting
a headquarters in Bangkok and a branch office in Khon Kaen.

The network is designed to provide reliable connectivity,
network segmentation, controlled access, centralized
internet access, and simplified network management.

## 2. Business Requirements

- Support 50 employees at the headquarters.
- Support 30 employees at the branch office.
- Provide separate networks for staff, guests, and administrators.
- Enable communication between both offices.
- Provide redundant WAN connectivity.
- Protect internal network resources from unauthorized access.
- Support future network expansion.

## 3. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Implement VLAN segmentation. |
| FR-02 | Implement IEEE 802.1Q trunking. |
| FR-03 | Enable inter-VLAN routing. |
| FR-04 | Provide automatic IP allocation using DHCP. |
| FR-05 | Implement OSPF dynamic routing. |
| FR-06 | Provide primary and backup WAN links. |
| FR-07 | Implement automatic WAN failover. |
| FR-08 | Provide centralized internet access through HQ. |
| FR-09 | Implement NAT/PAT. |
| FR-10 | Restrict guest access using ACLs. |
| FR-11 | Enable secure device management using SSH. |
| FR-12 | Implement basic switch security. |
| FR-13 | Provide simulated DNS name resolution and HTTP access for Staff and Guest clients (added Day 14). |

## 4. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 | Maintain a consistent IP addressing scheme. |
| NFR-02 | Support network scalability. |
| NFR-03 | Minimize unnecessary network access. |
| NFR-04 | Maintain documented device configurations. |
| NFR-05 | Provide reproducible network test cases. |
| NFR-06 | Document incidents and troubleshooting procedures. |

## 5. Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- Wireshark
- Python
- Git and GitHub
- Draw.io
- Visual Studio Code

## 6. Project Constraints

- The network is implemented in a simulated environment.
- The project must be completed within six weeks.
- Physical devices are represented by simulated devices; employee
  counts are design targets, not simulated concurrency/load tests.
- Internet access is represented by a simulated ISP and public server.
- WAN redundancy does not provide device-level redundancy.

## 7. Acceptance Criteria

- All VLANs operate according to the network design.
- Staff and guest devices receive valid DHCP configurations.
- Authorized staff can communicate between both offices.
- Guest access to internal networks is restricted.
- WAN traffic can recover through the backup link.
- Authorized administrators can manage network devices securely.
- Network configurations and test results are documented.
- All Staff and Guest test PCs can resolve and load the simulated
  HTTP server by DNS name.

These criteria describe design targets, not a claim of full
acceptance. See [current test results](../testing/test-results.md)
for remaining limitations.
