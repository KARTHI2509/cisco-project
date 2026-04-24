# Cyber Shield - Enterprise Network Security (Cisco Packet Tracer)

This repository contains Cisco Packet Tracer network simulations and report documents for the internship project:

**Project title:** Cyber Shield: Defending the Network  
**Domain:** Enterprise/Educational Network Security  
**Tools used:** Cisco Packet Tracer, Cisco IOS CLI

## Repository Contents

### Packet Tracer files
- `cyberkarthi.pkt`
- `cyberkarthi2.pkt`
- `cyberkarthimain.pkt`

These `.pkt` files represent different stages/versions of the network security implementation in Packet Tracer.

### Report files (local reference)
- `reporteditcorrect27.docx`
- `reporteditcorrect27[1]original.docx`
- Additional evaluation forms are present in this folder.

The report describes the complete design, implementation, and validation process of the project.

## Project Overview (from report)

The project addresses three major security problems commonly found in educational institution networks:
- Flat network design without proper segmentation.
- Insecure remote access.
- Unrestricted web usage.

## Security Solution Implemented

1. **VLAN Segmentation**
- VLAN 10: Faculty (`10.10.10.0/24`)
- VLAN 20: Student (`10.10.20.0/24`)
- VLAN 30: Admin (`10.10.30.0/24`)
- VLAN 50: Server (`10.10.50.0/24`)
- Inter-VLAN routing is handled by a Layer 3 CoreSwitch.

2. **VPN Access Control**
- VPN client subnet: `172.16.1.0/24`
- VPN users are allowed to reach Faculty and Server networks.
- VPN users are denied access to Student and Admin networks using ACLs.

3. **DNS-Based Web Filtering**
- DNS server hosted in Server VLAN (`10.10.50.10`).
- Blocked domains are redirected to a local block page.
- Educational domains resolve to legitimate IP addresses.

## Key Outcome

Testing in Packet Tracer confirms:
- VLAN isolation works.
- ACL policies are enforced correctly.
- VPN access is role-based.
- DNS filtering is consistent across local and VPN users.

## Notes

- `.pkt` files should be opened using Cisco Packet Tracer.
- The report provides full topology, configuration commands, and testing evidence.
