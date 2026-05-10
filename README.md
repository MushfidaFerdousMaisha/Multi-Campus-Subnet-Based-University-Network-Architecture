# Multi-Campus Subnet-Based University Network Architecture

A Cisco Packet Tracer simulation of a complete five-campus university network featuring static routing, per-campus DHCP, centralized DNS and web hosting  built for CSE350 Data Communications at East West University.

---

## Overview

This project designs and simulates a realistic university network for Stamford University across five separate campuses. All campuses are interconnected through routers using static routing, and the network supports centralized web and DNS services accessible university-wide via a domain name.

---

## Features

- **5 Campus LANs** — each with wired hosts and its own DHCP server for automatic IP assignment
- **Static Routing** — manually configured routing tables on all five routers for full inter-campus connectivity
- **Central Web Server** — hosts the university website, accessible from any campus via `http://www.university.edu.bd`
- **DNS Server** — resolves the university domain name to the web server IP from all campuses
- **Class C IP Addressing** — private `192.168.x.x` range with subnetting across all networks
- **Verified Connectivity** — ping tests and browser access confirmed across all campus pairs

---

## Network Topology

| Campus | LAN Network | Router LAN Interface | DHCP Server IP |
|--------|-------------|----------------------|----------------|
| Campus 1 | 192.168.10.0/24 | 192.168.10.254 | 192.168.10.1 |
| Campus 2 | 192.168.20.0/24 | 192.168.20.254 | 192.168.20.1 |
| Campus 3 (Hub) | 192.168.30.0/24 | 192.168.30.254 | 192.168.30.1 |
| Campus 4 | 192.168.40.0/24 | 192.168.40.254 | 192.168.40.1 |
| Campus 5 | 192.168.50.0/24 | 192.168.50.254 | 192.168.50.1 |

Campus 3 acts as the central hub, connecting to all other campuses via serial links. The DNS server (192.168.30.2) and Web server (192.168.30.3) are both hosted here.

### Inter-Router Serial Links

| Link | Network |
|------|---------|
| Campus 1 ↔ Campus 3 | 192.168.100.0/24 |
| Campus 2 ↔ Campus 3 | 192.168.101.0/24 |
| Campus 3 ↔ Campus 4 | 192.168.102.0/24 |
| Campus 3 ↔ Campus 5 | 192.168.103.0/24 |

---

## Tools Used

- **Cisco Packet Tracer** — network simulation
- **Protocols/Services** — Static Routing, DHCP, DNS, HTTP

---

## Files

| File | Description |
|------|-------------|
| `Multi-Campus Subnet-Based University Network Architecture.pkt` | Cisco Packet Tracer simulation file |
| `Multi-Campus Subnet-Based University Network Architecture Report.pdf` | Full project report with design, configs, and results |

---

## Results

After full configuration, the following were verified successfully:

- Hosts on every campus received IP addresses automatically from their local DHCP server
- Ping tests confirmed connectivity across all campus pairs (Campus 1↔5, Campus 2↔4, Campus 3↔1)
- The university website loaded correctly from all five campuses — both via IP address and via `http://www.university.edu.bd`

---

## Course Details

| | |
|---|---|
| **Course** | CSE350 — Data Communications |
| **Institution** | East West University |
| **Semester** | Fall 2025 |
| **Student** | Mushfida Ferdous Maisha |
| **Student ID** | 2022-3-60-264 |
| **Submitted to** | Md. Khalid Mahbub Khan, Lecturer, Dept. of CSE |
