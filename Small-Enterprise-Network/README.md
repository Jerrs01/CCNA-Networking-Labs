# Small Enterprise Network – Cisco Packet Tracer

## Project Overview

Designed, configured, and troubleshot a simulated small enterprise network using Cisco Packet Tracer. This project demonstrates network segmentation, dynamic routing, link aggregation, DHCP services, wireless connectivity, and secure remote network management from a dedicated NOC workstation.

## Network Topology

![Network Topology](Screenshots/Network-Topology.png)

## Network Infrastructure

- 2 Cisco 2901 routers
- 2 Cisco 2960 switches
- 4 desktop workstations
- 1 dedicated NOC workstation
- 1 wireless access point
- 1 wireless client

## Network Addressing

| Network | Purpose | Subnet |
|---|---|---|
| VLAN 10 | IT Department | 192.168.10.0/24 |
| VLAN 30 | Office Department | 192.168.30.0/24 |
| VLAN 100 | Network Management | 192.168.100.0/24 |
| Wireless LAN | Wireless Connectivity | 192.168.40.0/24 |
| OSPF Transit | Router Connectivity | 10.0.0.0/30 |

## Technologies Implemented

- VLAN Segmentation
- 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- EtherChannel
- LACP (Link Aggregation Control Protocol)
- OSPF (Open Shortest Path First)
- Wireless Networking
- SSH (Secure Shell)

## Configuration Tasks

- Created VLANs to segment IT, Office, and Management traffic.
- Configured switch access ports and 802.1Q trunk links.
- Implemented inter-VLAN routing using router subinterfaces.
- Configured DHCP pools for individual networks.
- Configured Layer 2 EtherChannel using LACP between switches.
- Established OSPF neighbor adjacencies and dynamic route exchange between routers.
- Configured wireless connectivity through an access point.
- Configured SSH for secure remote access to both switches.
- Verified end-to-end connectivity across wired and wireless networks.

## NOC Remote Network Management

Configured a dedicated NOC workstation within VLAN 100 to remotely access and verify switch configurations using SSH.

| Device | Management IP |
|---|---|
| LAB-SW1 | 192.168.100.252 |
| LAB-SW2 | 192.168.100.251 |

Successfully established SSH sessions to both switches and performed remote configuration verification using Cisco IOS commands.

## Troubleshooting and Resolution

### DHCP Address Conflicts

- Identified DHCP address conflicts involving VLAN default gateway addresses.
- Investigated existing DHCP address exclusions.
- Configured additional exclusions to prevent gateway addresses from being assigned to client devices.

### Network Connectivity

- Identified and resolved inter-VLAN connectivity issues.
- Verified VLAN assignments and trunk configurations.
- Verified OSPF neighbor adjacencies and dynamically learned routes.
- Confirmed successful wireless-to-wired network communication through repeated ping tests.

## Verification Results

- Successful SSH access to both switches.
- Operational EtherChannel using LACP.
- Both GigabitEthernet interfaces successfully bundled into Port-Channel 1.
- Active 802.1Q trunk links.
- Successful OSPF neighbor adjacency in FULL state.
- Dynamically learned OSPF routes.
- Successful DHCP address assignments.
- Wireless gateway connectivity with 0% packet loss.
- End-to-end connectivity between the wireless client and IT workstation with 0% packet loss on retest.

## Cisco IOS Verification Commands

- `show vlan brief`
- `show interfaces trunk`
- `show etherchannel summary`
- `show ip interface brief`
- `show ip ospf neighbor`
- `show ip route ospf`
- `show ip dhcp binding`
- `show ip dhcp pool`
- `show ip dhcp conflict`
- `show running-config`

## Skills Demonstrated

- Network configuration and administration
- Layer 2 and Layer 3 troubleshooting
- IP addressing and subnetting
- Network segmentation
- Dynamic routing
- Link aggregation
- DHCP troubleshooting
- Wireless connectivity
- Secure remote device management
- Cisco IOS CLI
- Network documentation

## Project Files

- [Cisco Packet Tracer Lab](VLAN-DHCP-EtherChannel.pkt)
- [Configuration and Verification Screenshots](Screenshots/)

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI

## Project Purpose

This project was developed to strengthen my practical networking and troubleshooting skills while preparing for the Cisco CCNA certification and pursuing an entry-level IT or networking position. It simulates common network configuration, verification, and remote management tasks performed in enterprise networking environments.
## Configuration and Verification Screenshots

### EtherChannel and LACP
![EtherChannel Verification](Screenshots/EtherChannel-LACP-Verification.png)

### OSPF Dynamic Routing
![OSPF Verification](Screenshots/OSPF-Routing-Verification.png)

### DHCP Address Assignment
![DHCP Verification](Screenshots/DHCP-Verification.png)

### NOC Remote Management – SW1
![SSH SW1](Screenshots/NOC-SSH-SW1-Verification.png)

### NOC Remote Management – SW2
![SSH SW2](Screenshots/NOC-SSH-Verification.png)

### Wireless and End-to-End Connectivity
![Wireless Connectivity](Screenshots/Wireless-End-to-End-Verification.png)
