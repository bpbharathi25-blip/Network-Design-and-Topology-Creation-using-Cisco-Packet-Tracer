# Network-Design-and-Topology-Creation-using-Cisco-Packet-Tracer

## 1. Project Overview

Network Design and Topology Creation is a networking workshop focused on planning and designing enterprise-level network infrastructures using Cisco Packet Tracer.

The project explores three different enterprise networking scenarios: Campus LAN, Branch Office Network, and Multi-Layer Enterprise Network. Each design consists of multiple networking devices, including routers, switches, workstations, servers, and other end devices.

The main objective is to understand how different network components are organized, interconnected, and managed to establish reliable communication between devices and network segments.

The designs follow fundamental CCNA networking concepts, including IPv4 addressing, subnetting, VLAN segmentation, routing, DHCP, and hierarchical network architecture.

## 2. Project Objectives

- Understand enterprise network architecture and topology design.
- Design three different network scenarios using Cisco Packet Tracer.
- Identify the appropriate networking devices for different environments.
- Plan IPv4 addressing and subnet allocation.
- Understand VLAN segmentation and inter-VLAN communication.
- Explore static routing between geographically separated networks.
- Understand DHCP and centralized server management.
- Study network connectivity, scalability, and reliability.

## 3. Tools and Technologies

| Category | Technologies |
|---|---|
| Network Simulation | Cisco Packet Tracer |
| Networking Devices | Routers, Switches, PCs, Servers |
| Network Protocol | TCP/IP |
| Addressing | IPv4 |
| Network Segmentation | VLAN |
| Routing | Static Routing, Inter-VLAN Routing |
| IP Management | DHCP |
| Verification | Ping, Traceroute |

---

## 4. Lab 1 – Campus LAN Network Design

### 4.1 Introduction

A Campus Local Area Network (LAN) is designed to connect different departments within an educational institution or organization. It provides communication between students, faculty members, administration departments, and centralized servers.

The proposed topology uses multiple routers and switches to establish communication between different departments while maintaining network segmentation.

### 4.2 Network Components

| Device | Quantity |
|---|---:|
| Routers | 3 |
| Switches | 6 |
| PCs | 18 |
| Servers | 2 |
| IoT Devices | 1 |
| **Total Nodes** | **30** |

### 4.3 Network Architecture

The campus network is divided into different departmental segments.

- Administration Department – Handles administrative communication.
- Student Department – Provides connectivity for student workstations.
- Faculty Department – Supports faculty and academic activities.
- Server Network – Provides centralized services and resources.
- IoT Network – Supports connected devices.

### 4.4 Proposed VLAN Segmentation

| VLAN ID | Department | Network |
|---|---|---|
| VLAN 10 | Administration | 192.168.10.0/24 |
| VLAN 20 | Students | 192.168.20.0/24 |
| VLAN 30 | Faculty | 192.168.30.0/24 |
| VLAN 40 | Servers | 192.168.40.0/24 |

### 4.5 Network Design and Communication

The routers provide communication between different network segments, while switches connect end devices within each department.

VLAN segmentation helps separate departmental traffic and improves network organization. Inter-VLAN routing enables communication between authorized VLANs.

**Network Topology Diagram – Lab 1**

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/f443634f-15f9-4605-9845-cf5a77ecfe90" />


*Figure 1: Proposed Campus LAN network topology showing routers, switches, departmental workstations, servers, and network connections.*

---

## 5. Lab 2 – Branch Office Network Design

### 5.1 Introduction

A Branch Office Network connects a central office with multiple remote branches. Such networks are commonly used by banks, educational institutions, companies, and other organizations operating across different locations.

The proposed design establishes communication between the main office and two branch offices using routers, switches, and workstations.

### 5.2 Network Components

| Device | Quantity |
|---|---:|
| Routers | 3 |
| Switches | 5 |
| PCs | 20 |
| Servers | 2 |
| **Total Nodes** | **30** |

### 5.3 Network Architecture

The network consists of three major sections:

- Main Office – Central location responsible for managing the network.
- Branch Office 1 – Remote office connected to the main office.
- Branch Office 2 – Another remote location connected through a separate router.

Each branch maintains its own local network and IP address range.

### 5.4 Proposed IP Addressing Plan

| Network Segment | Network Address |
|---|---|
| Main Office LAN | 192.168.1.0/24 |
| Branch Office 1 LAN | 192.168.2.0/24 |
| Branch Office 2 LAN | 192.168.3.0/24 |
| Router-to-Router WAN Links | 10.0.0.0/30 and 10.0.0.4/30 |

### 5.5 Network Design and Communication

The main router acts as the central connection point between the main office and branch routers.

Static routing is considered to establish communication between different branch networks. Each router maintains routing information to forward packets toward the appropriate destination.

This design demonstrates how organizations can connect multiple locations through a structured network infrastructure.

**Network Topology Diagram – Lab 2**

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/958537eb-82cd-4edf-b765-7c2a00185811" />


*Figure 2: Proposed Branch Office network topology showing the main office, remote branches, routers, switches, and connected workstations.*

---

## 6. Lab 3 – Multi-Layer Enterprise Network Design

### 6.1 Introduction

A Multi-Layer Enterprise Network is a hierarchical network architecture designed to support large organizations with multiple departments and centralized resources.

The proposed design follows a three-layer architecture consisting of the Core Layer, Distribution Layer, and Access Layer.

### 6.2 Network Components

| Device | Quantity |
|---|---:|
| Routers | 3 |
| Switches | 8 |
| PCs | 15 |
| Servers | 4 |
| **Total Nodes** | **30** |

### 6.3 Three-Layer Network Architecture

**1. Core Layer**

The core layer provides high-speed connectivity between different sections of the enterprise network. It acts as the central backbone for network communication.

**2. Distribution Layer**

The distribution layer connects the core and access layers. It supports routing, network segmentation, and traffic management.

**3. Access Layer**

The access layer connects end devices such as computers, printers, and other workstations to the enterprise network.

### 6.4 Server Farm and DHCP

The proposed enterprise network includes a centralized server farm consisting of four servers.

The servers can provide services such as:

- DHCP – Automatically assigns IP addresses to network devices.
- DNS – Resolves domain names into IP addresses.
- Web Server – Hosts internal web applications.
- File Server – Provides centralized file storage and sharing.

### 6.5 Proposed IP Addressing Plan

| Network Segment | Network Address |
|---|---|
| Core Network | 192.168.100.0/24 |
| Distribution Network | 192.168.110.0/24 |
| Access Network | 192.168.120.0/24 |
| Server Farm | 192.168.130.0/24 |

### 6.6 Network Design and Communication

The hierarchical architecture provides structured communication between different departments and centralized services.

The core layer manages backbone connectivity, the distribution layer manages network traffic between segments, and the access layer provides connectivity to end devices.

DHCP simplifies IP address management, while the centralized server farm provides essential network services.

**Network Topology Diagram – Lab 3**

<img width="720" height="330" alt="image" src="https://github.com/user-attachments/assets/9d0f3375-3e22-4c09-8c5b-2a49081b9145" />

*Figure 3: Proposed Multi-Layer Enterprise Network showing core, distribution, and access layers with routers, switches, workstations, and centralized servers.*

---

## 7. IP Addressing and Subnetting Plan

IP addressing is an important part of network design because it identifies devices and enables communication between different network segments.

Private IPv4 address ranges are proposed for the three network designs.

The subnetting approach separates departments, branch offices, and enterprise services into independent logical networks.

The proposed addressing schemes use /24 subnets for LAN segments and /30 subnets for point-to-point router connections.

## 8. Network Architecture and Communication

The three network designs demonstrate different approaches to enterprise communication.

| Topology | Main Networking Concept |
|---|---|
| Campus LAN | VLAN Segmentation and Inter-VLAN Routing |
| Branch Office | Static Routing and WAN Connectivity |
| Multi-Layer Enterprise | Hierarchical Architecture and DHCP |

These architectures demonstrate how routers, switches, and end devices work together to provide communication across different network environments.

## 9. Network Verification Approach

Network connectivity and device configurations can be evaluated using Cisco IOS commands.

The following commands are relevant to the proposed designs:

**Router Interface Verification**
```bash
show ip interface brief
```

**Routing Table Verification**
```bash
show ip route
```

**VLAN Verification**
```bash
show vlan brief
```

**Connectivity Testing**
```bash
ping <destination-ip>
```

**Path Verification**
```bash
tracert <destination-ip>
```

These commands help examine interface status, routing information, VLAN configuration, and end-to-end connectivity.

## 10. Workshop Overview

This project is based on the Cisco Networking Certification (CCNA Practical Labs) workshop titled **Design and Simulate Three Enterprise Network Topologies**.

The workshop focuses on applying networking concepts to three different enterprise scenarios through topology planning, device selection, IP addressing, network segmentation, and routing concepts.

The activity provides an opportunity to understand real-world enterprise network structures and develop practical knowledge of Cisco networking technologies.

## 11. Learning Outcomes

Through this workshop, the following concepts are explored:

- Understanding different enterprise network topologies.
- Learning how routers and switches are used in network infrastructures.
- Understanding IPv4 addressing and subnetting.
- Exploring VLAN segmentation and inter-VLAN routing.
- Understanding static routing between branch networks.
- Learning hierarchical network architecture.
- Understanding DHCP and centralized server management.
- Developing knowledge of network planning and design.

## 12. Conclusion

The Network Design and Topology Creation workshop provides an understanding of how enterprise network infrastructures are planned and organized using Cisco Packet Tracer.

The three proposed designs demonstrate different networking environments, including educational campuses, geographically distributed branch offices, and large enterprise organizations.

By exploring network architecture, device selection, IP addressing, VLAN segmentation, routing, and centralized services, this project strengthens fundamental networking knowledge and provides a foundation for further learning in CCNA networking concepts.
