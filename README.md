# Network Design and Topology Creation using Cisco Packet Tracer

## 1. Project Overview

This project focuses on designing and documenting three different enterprise network topologies using Cisco Packet Tracer. It demonstrates Campus LAN design, Branch Office connectivity, and Multi-Layer Enterprise Network architecture.

The project covers network topology creation, VLAN segmentation, IPv4 addressing, static routing, DHCP configuration, and network connectivity verification.

The main objective is to understand how networking devices are interconnected and how communication is established between different network segments in an enterprise environment.

## 2. Objectives

- Design three different enterprise network topologies.
- Understand the roles of routers, switches, PCs, and servers.
- Implement logical network segmentation using VLANs.
- Understand IPv4 addressing and subnetting.
- Understand static routing between different networks.
- Explore DHCP services for automatic IP address allocation.
- Verify network connectivity using ping and Cisco IOS commands.

## 3. Tools and Technologies

| Category | Technology |
|---|---|
| Network Simulation | Cisco Packet Tracer |
| Network Devices | Routers, Switches, PCs, Servers |
| Network Protocol | TCP/IP |
| Addressing | IPv4 |
| Network Segmentation | VLAN |
| Routing | Static Routing |
| IP Management | DHCP |
| Verification | Ping, Traceroute, Cisco IOS Commands |

---

# 4. Lab 1 – Campus LAN Network Design

## 4.1 Overview

The Campus LAN topology represents a network connecting multiple buildings and departments within an organization. It includes routers, switches, PCs, printers, servers, and cloud connectivity.

The network is divided into different departmental segments to improve organization and network traffic management.

## 4.2 Network Components

- Routers for communication between different network segments.
- Switches for connecting computers and other devices.
- PCs and printers for departmental connectivity.
- Servers for providing centralized services.
- Cloud connectivity for external network communication.

## 4.3 Campus LAN Topology

The following diagram illustrates the overall campus network structure, including different buildings, departmental connections, routers, switches, and end devices.

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/c60db6f0-067a-47a4-b2a9-84b6edad3559" />


*Figure 1: Campus LAN topology designed using Cisco Packet Tracer.*

## 4.4 VLAN Configuration

Virtual LANs (VLANs) are used to logically separate network devices into different groups. This improves network organization and helps manage departmental traffic.

The VLAN configuration includes:

| VLAN ID | VLAN Name |
|---|---|
| 10 | IT |
| 20 | HR |
| 30 | SALES |
| 40 | GUEST |

The `show vlan brief` command is used to verify VLAN status and assigned switch ports.

<img width="754" height="443" alt="02-vlan-configuration" src="https://github.com/user-attachments/assets/9d1471d5-6748-4cba-b7af-c8b439d353f1" />


*Figure 2: VLAN configuration and port assignments displayed using the Cisco IOS command.*

---

# 5. Lab 2 – Branch Office Network Design

## 5.1 Overview

The Branch Office network connects a Head Office with two remote branch offices. Each location has its own router and switches to provide local connectivity.

WAN links connect the routers and allow communication between different office networks.

## 5.2 Network Components

- Head Office router.
- Two branch office routers.
- Network switches for local connectivity.
- PCs and workstations.
- WAN links connecting different locations.

## 5.3 Branch Office Topology

The topology illustrates the communication structure between the Head Office, Branch Office 01, and Branch Office 02.

<img width="1920" height="1080" alt="03-branch-office-topology" src="https://github.com/user-attachments/assets/634593a4-1f42-4594-ba6a-7a682bdcd1f0" />


*Figure 3: Branch Office network topology showing the head office and two remote branches.*

## 5.4 IP Addressing Plan

The network uses separate IPv4 address ranges for different office locations.

| Network Segment | Network Address |
|---|---|
| Head Office LAN | 192.168.10.0/24 |
| Head Office LAN 2 | 192.168.20.0/24 |
| Branch Office 01 | 192.168.30.0/24 |
| Branch Office 02 | 192.168.40.0/24 |
| WAN Link 1 | 10.0.2.0/30 |
| WAN Link 2 | 11.0.2.0/30 |
| WAN Link 3 | 12.0.1.0/30 |

## 5.5 Static Routing Configuration

Static routing is used to identify remote networks and forward packets through the appropriate next-hop router.

The `show ip route` command displays directly connected networks and configured static routes.

<img width="1043" height="633" alt="04-static-routing-table" src="https://github.com/user-attachments/assets/0416296f-c572-4583-8242-6877fc438d4b" />


*Figure 4: Router routing table displaying connected networks and static routes.*

---

# 6. Lab 3 – Multi-Layer Enterprise Network Design

## 6.1 Overview

The Multi-Layer Enterprise topology follows a hierarchical network architecture consisting of Core, Distribution, and Access layers.

This architecture provides organized connectivity between network devices, end users, and centralized services.

## 6.2 Three-Layer Network Architecture

**1. Core Layer**

Provides high-speed backbone connectivity between different network sections.

**2. Distribution Layer**

Connects the core and access layers and manages network traffic between segments.

**3. Access Layer**

Connects end devices such as PCs, servers, and other network devices.

## 6.3 Enterprise Network Topology

The following diagram illustrates the enterprise network architecture, including its different network layers, switches, routers, and connected devices.

<img width="786" height="452" alt="05-enterprise-multilayer-topology" src="https://github.com/user-attachments/assets/9f5192d8-f528-4599-be5b-3bf187d4f3ce" />

*Figure 5: Multi-Layer Enterprise network topology showing the core, distribution, and access layers.*

## 6.4 DHCP Configuration

Dynamic Host Configuration Protocol (DHCP) automatically assigns IP addresses and other network configuration details to client devices.

The DHCP server configuration demonstrates:

- DHCP service enabled.
- Pool name: serverPool.
- Starting IP address: 192.168.0.2.
- Subnet mask: 255.255.255.0.
- Maximum number of users: 254.

<img width="958" height="492" alt="06-dhcp-server-configuration" src="https://github.com/user-attachments/assets/1f9d48b0-554d-403f-bcc0-e1dc6746ac44" />

*Figure 6: DHCP server configuration in Cisco Packet Tracer.*

---

# 7. Network Connectivity and Verification

Network connectivity and device status can be verified using Cisco IOS commands and PC command prompts.

## 7.1 Ping Test

The `ping` command verifies communication between network devices.

The provided test screenshot shows replies from the destination IP address 10.2.2.20, with four packets received and zero packet loss.

<img width="583" height="327" alt="07-successful-ping-test" src="https://github.com/user-attachments/assets/17626e13-4f9f-4032-ad2b-fa57e26a5f0a" />

*Figure 7: Successful ping test demonstrating IP connectivity.*

## 7.2 Router Interface Verification

The `show ip interface brief` command displays interface IP addresses and their operational status.

It helps identify whether router interfaces are configured and operational.

<img width="535" height="480" alt="08-router-interface-verification" src="https://github.com/user-attachments/assets/e42b1423-1fda-4410-a959-08630973f453" />

*Figure 8: Router interface verification using the show ip interface brief command.*

## 7.3 Important Verification Commands

| Command | Purpose |
|---|---|
| `show ip interface brief` | Displays router interface status |
| `show ip route` | Displays the routing table |
| `show vlan brief` | Displays VLAN information |
| `ping` | Tests network connectivity |
| `tracert` | Displays the network path to a destination |

---

# 8. Learning Outcomes

Through this project, the following networking concepts are explored:

- Understanding enterprise network topology design.
- Learning Campus LAN and Branch Office architecture.
- Understanding VLAN creation and segmentation.
- Learning IPv4 addressing and subnetting.
- Understanding static routing concepts.
- Exploring DHCP server configuration.
- Performing network connectivity testing.
- Understanding router and switch verification commands.

# 9. Conclusion

This project provides an understanding of enterprise network design using Cisco Packet Tracer. The three network scenarios demonstrate Campus LAN connectivity, Branch Office communication, and Multi-Layer Enterprise architecture.

The supporting configuration and verification screenshots illustrate important networking concepts such as VLAN segmentation, static routing, DHCP, and connectivity testing.

The project strengthens fundamental networking knowledge and provides a foundation for further learning in CCNA networking concepts.
