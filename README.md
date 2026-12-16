# Enterprise-Network-Design-and-Security-Using-Cisco-Packet-Tracer

Category:Computer Networking & Cybersecurity  
Tools:Cisco Packet Tracer  
Equipment:Cisco 2911 Router, Cisco Catalyst 2960 Switches  
Project Status: Infrastructure configured and connectivity tests performed.

# 1. Project Overview

This project focuses on designing, implementing, and securing an enterprise network infrastructure for a company organized into three departments:

- Administration
- Information Technology (IT)
- Accounting

The main objective is to build a segmented network architecture in which each department operates within its own logical network, while IP address allocation is centralized and interdepartmental communication is controlled.

Network security is implemented using VLAN segmentation and Extended Access Control Lists (ACLs).

# 2. Project Objectives

- Design an enterprise network architecture.
- Segment the network using VLANs.
- Configure IEEE 802.1Q trunk links.
- Implement inter-VLAN routing.
- Centralize IP address allocation using a DHCP server.
- Configure DHCP relay on the router.
- Implement network security policies using Extended ACLs.
- Isolate departments according to their responsibilities.
- Test network connectivity and access restrictions.
- Save device configurations.

# 3. Network Architecture

The infrastructure consists of:

| Device | Quantity | Function |
|---|---:|---|
| Cisco 2911 Router | 1 | Inter-VLAN routing |
| Cisco Catalyst 2960 Switches | 2 | Network switching |
| Server | 1 | DHCP and DNS |
| Workstations | 45 | End-user devices |

# Department Organization

- Administration: 20 workstations.
- IT: 15 workstations.
- Accounting: 10 workstations.

The Cisco 2911 router provides inter-VLAN routing through 802.1Q-configured subinterfaces.

The server is connected to the router through a dedicated network segment.

# 4. IP Addressing Scheme

| Department | VLAN | Network | Default Gateway |
|---|---:|---|---|
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 20 | 192.168.20.0/24 | 192.168.20.1 |
| Accounting | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Server Network | — | 192.168.200.0/24 | 192.168.200.1 |

# Server Configuration

- IP Address: 192.168.200.2
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.200.1
- DNS Server: 192.168.200.2

# 5. Inter-VLAN Routing Configuration

The Cisco 2911 router uses a Router-on-a-Stick architecture.

The following subinterfaces were configured:

- GigabitEthernet0/0.10: Administration.
- GigabitEthernet0/0.20: IT.
- GigabitEthernet0/0.30: Accounting.

Each subinterface uses IEEE 802.1Q encapsulation and an IP address corresponding to its VLAN gateway.

The server is connected to the dedicated server network through GigabitEthernet0/2.

## 6. DHCP Services

A centralized DHCP server dynamically assigns IP configuration parameters to end-user devices.

Three DHCP pools were configured:

| Pool | Starting IP Address | Maximum Clients |
|---|---|---:|
| ADMIN | 192.168.10.10 | 20 |
| IT | 192.168.20.10 | 15 |
| ACCOUNTING | 192.168.30.10 | 10 |

DHCP relay was configured on all three router subinterfaces using the `ip helper-address` command.

Dynamic IP address allocation was successfully tested on the workstations.

# 7. Network Security Using Extended ACLs

Extended Access Control Lists were configured on the router to control communication between departments.

# Security Policy

| Source | Destination | Policy |
|---|---|---|
| Administration | IT | Denied |
| Administration | Accounting | Denied |
| Accounting | Administration | Denied |
| Accounting | IT | Denied |
| IT | Administration | Allowed for tested traffic |
| IT | Accounting | Allowed for tested traffic |
| Departments | Server | Allowed |

# Administration ACL

An ACL named ADMIN_ACL was configured and applied inbound on GigabitEthernet0/0.10.

It allows access to the server, blocks communication with the IT and Accounting networks, and permits other destinations.

An additional ICMP echo-reply rule allows IT workstations to receive replies to ping requests they initiate.

### Accounting ACL

An ACL named COMPTA_ACL was configured and applied inbound on GigabitEthernet0/0.30.

It blocks communication initiated toward the Administration and IT networks while maintaining access to the server.

An additional ICMP echo-reply rule allows replies to ping requests initiated by IT.

**Technical note:** ICMP reply permissions do not provide general access for IT maintenance. TCP and UDP return traffic must be addressed through additional rules tailored to the required services.

# 8. Testing and Validation

The following tests were performed:

| Test | Result |
|---|---|
| DHCP automatic IP assignment | Successful |
| VLAN 10 to VLAN 20 gateway | Successful |
| VLAN 10 to VLAN 30 gateway | Successful |
| VLAN 10 to server | Successful |
| VLAN 10 to VLAN 20 workstation | Blocked after ACL implementation |
| VLAN 30 to VLAN 10 workstation | Blocked after ACL implementation |
| VLAN 30 to VLAN 20 workstation | Blocked after ACL implementation |
| IT to Administration | Successful after ICMP reply permission |
| IT to Accounting | Successful after ICMP reply permission |
| IT to server | Successful |

Testing confirmed the operation of inter-VLAN routing, DHCP services, and the main network segmentation rules.

# 9. Configuration Backup

All three network devices were configured and their running configurations were saved to startup configuration using:
copy running-config startup-config

Devices:
- Cisco 2911 Router.
- Switch S1.
- Switch S2.

# 10. Technical Skills Demonstrated

- Cisco Packet Tracer
- Network Switching and Routing
- VLAN Configuration and 802.1Q Trunking
- Router-on-a-Stick
- DHCP and DHCP Relay
- IPv4 Addressing and Subnetting
- Extended Access Control Lists
- Network Segmentation
- ICMP Connectivity Testing
- Network Troubleshooting
- Technical Documentation

# 11. Future Improvements

Potential improvements to extend this infrastructure include:

- Implement targeted TCP and UDP rules for IT maintenance.
- Fully test DNS resolution.
- Implement server access restrictions based on required services.
- Secure network device management access.
- Evaluate firewall deployment with stateful inspection.
- Implement network monitoring.
- Document security tests and failure scenarios.

# Conclusion

This project demonstrates the implementation of a segmented enterprise network infrastructure featuring centralized IP address allocation, inter-VLAN routing, and access control between departments.
