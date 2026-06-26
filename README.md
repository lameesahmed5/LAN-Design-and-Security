# Local Area Network (LAN) Simulation & Security Design

A practical, hands-on infrastructure project showcasing the assembly, configuration, testing, and securing of a small-scale Local Area Network (LAN) environment.

## 1. Project Overview
This project simulates a real-world enterprise networking environment where multiple computer nodes are interconnected. The focus is on implementing foundational infrastructure operations including IPv4 static addressing architectures, local data integrity validation, and perimeter firewall security configurations.

## 2. Technical Specifications & Topology
* **Physical Topology:** Star Topology
* **Hardware Setup:** Active workstation endpoints interconnected via a centralized hardware Desktop Router utilizing high-performance USB-A to Ethernet Adapters.
* **Core Frameworks & Tools:** Command Line Tools (ICMP), Advanced Firewall Profiles, Remote Control software, and secure local peer-to-peer messengers.

---

## 3. Implementation Tasks & Operational Milestones

### Task 1: Interface Adaptation & Static IPv4 Assignment
Nodes were wired to the physical router architecture. Workstation networking parameters were manually updated within the Windows OS Network and Sharing control interface. 
* Network boundaries were established by assigning unique static IPv4 hosts under the same subnet block (e.g., `192.168.8.x`).
* Connection stability and structural packet drop integrity were verified using ICMP echoing parameters (`ping` commands) inside the terminal, resulting in a **0% packet loss** status.

### Task 2: Internal Workstation Node Administration
To illustrate automated remote operational accessibility controls inside an internal network framework, remote sessions were deployed across endpoints. Secure credential parameters were established across laptop workstations to evaluate high-availability technical support architectures.

### Task 3: Active Perimeter Firewall Rule Enforcement
Boundary communication policies were evaluated using a local messaging interface. To test stateful defense properties:
1. Communication patterns were analyzed under standard configurations.
2. Inbound/Outbound block policies were injected into the **Windows Defender Firewall with Advanced Security** rules.
3. Access controls successfully restricted data transport validation attempts across software channels.

### Task 4: Hardware MAC Address Access Filtering
A secondary hardware-level validation layer was deployed via the centralized routing platform. Workstation Media Access Control (**MAC Addresses**) were tracked and bound inside the hardware router filtering profiles. Specifying restrictive hardware filtering block modes instantly dropped rogue host access, keeping data traffic authorized.

---

## 4. Analytical Challenges & Resolutions
* **Symptom:** Terminal interfaces reported an unreachable host exception during initial configuration layers.
  * **Resolution:** Network adapters were cross-validated and re-initialized, stabilizing data link layer routing parameters.
* **Symptom:** Peer chat delivery timeouts during initial application blocks.
  * **Resolution:** Workstation state flags were cleared via sequential system restarts, successfully updating protocol cache properties.

---
*Developed as part of the Computer Networks Fundamentals (IT221) course at Princess Noura bint Abdulrahman University.*
