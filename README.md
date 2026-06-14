\# NETI 104 – Introduction to Networking

\*\*Ivy Tech Community College | Fall 2025\*\*

Course: 5BH – Introduction to Networking (OLCP)



\---



\## Overview



This repository contains all hands-on lab assignments, Packet Tracer simulations, and capstone projects completed during NETI 104 – Introduction to Networking. The course covers foundational networking concepts including subnetting, switching, routing protocols, wireless security, network monitoring, and access control — with all practical work performed in Cisco Packet Tracer and Linux VirtualBox environments.



\---



\## Skills Demonstrated



\- IPv4 addressing, subnetting (/28, /30, VLSM), and subnet boundary testing

\- Cisco Packet Tracer network design and simulation

\- VLAN configuration and inter-VLAN routing (router-on-a-stick)

\- Routing protocols: RIP configuration and verification

\- Router hardening: passwords, service encryption, Type 5 vs Type 7 hashing

\- Wireless security: WPA2-PSK, AES, SSID management, RADIUS authentication

\- Switch security: port-security, sticky MAC, violation modes, DHCP snooping

\- Access Control Lists (ACLs): standard ACL configuration and traffic analysis

\- Network monitoring: SPAN port configuration, syslog server setup, log analysis

\- Linux/VirtualBox networking: NAT, Bridged, and Host-Only adapter modes, SSH



\---



\## Repository Structure



```

neti104-introduction-to-networking/

├── module-02/       # Ubuntu Server setup, MAC address tables

├── module-03/       # SSH, VirtualBox networking modes

├── module-04/       # Packet Tracer network build (Capstone 5-1)

├── module-05/       # Subnetting (/28, /30), subnet boundary testing

├── module-06/       # Wireless configuration, WPA2-PSK (Capstone 6-1)

├── module-07/       # VirtualBox virtual network modes, switch port security

├── module-08/       # Subnetting deep dive, VLAN configuration, capstone labs

├── module-09/       # RIP routing protocol configuration

├── module-10/       # Router password hardening, DHCP snooping

├── module-11/       # ACLs, RADIUS authentication

├── module-12/       # SPAN, syslog, network monitoring

└── README.md

```



\---



\## Lab Highlights



\### Module 2 – MAC Address Tables \& Linux CLI

\- Deployed Ubuntu Server in VirtualBox; navigated filesystem and ran `dig`

\- Traced MAC address table population on Switch0 before and after ping sequences in Packet Tracer

\- Observed switch flooding behavior prior to MAC learning



\### Module 3 – SSH \& VirtualBox Networking

\- Established SSH session from Desktop VM to Server VM

\- Compared NAT, Bridged, and Host-Only adapter behavior — documented IP assignments, ping results, and subnet relationships for each mode



\### Module 4 – Build a Packet Tracer Network (Capstone 5-1)

\- Configured Router0 with dual FastEthernet interfaces across two subnets (192.168.0.0/24 and 172.16.0.0/16)

\- Assigned IPs, default gateways, and verified end-to-end connectivity via ICMP simulation



\### Module 5 – Subnetting \& Subnet Boundary Testing (Projects 8-1 \& 8-2)

\- Subnetting 192.168.43.0 into /28 and /30 blocks; populated full subnet tables

\- Completed subnetting tables for 192.168.15.0/28 (16 subnets) and 192.168.89.0/27 (8 subnets) in Excel

\- Tested connectivity across subnet boundaries; configured Router0's second interface to enable inter-subnet routing

\- Demonstrated that switches don't stop broadcast traffic — only routers do



\### Module 6 – Wireless Network Configuration (Capstone 6-1)

\- Built and configured a SOHO wireless network in Packet Tracer (`.pkt` simulation included)

\- Configured WPA2-PSK with AES encryption on a wireless router

\- Reconnected laptop after SSID/passphrase change; explained why connections drop on security mode changes

\- Compared WEP, WPA, WPA2, and WPA2-Mixed security options



\### Module 7 – Switch Port Security \& VirtualBox Network Modes

\- Configured `switchport port-security` with sticky MAC, maximum limits, and violation modes (protect/restrict/shutdown)

\- Explored VirtualBox NAT vs. Bridged vs. Host-Only: documented IP ranges, gateway behavior, and internet/host reachability for each



\### Module 8 – VLANs \& Subnetting Capstone

\- Created VLAN 2 (Accounting) and VLAN 3 (Sales) on Switch0

\- Assigned access ports and configured trunk port to router for inter-VLAN routing

\- Completed full subnetting capstone with multi-router topology across 9 /28 subnets



\### Module 9 – RIP Routing (Capstone 9-1)

\- Configured RIP on a multi-router topology; verified routing table entries with `show ip route rip`

\- Router3 learned 7 routes via RIP; identified which devices were reachable vs. unreachable before and after RIP propagation



\### Module 10 – Router Security \& DHCP Snooping

\- Configured router hostname, user accounts, enable passwords, and `service password-encryption`

\- Compared Type 5 (MD5, irreversible) vs. Type 7 (weak, reversible) password hashing

\- Simulated rogue DHCP attack; enabled DHCP snooping and configured trusted ports to restore legitimate leases



\### Module 11 – ACLs \& RADIUS

\- Configured standard ACL on router interface to deny/permit specific source traffic

\- Tested ACL behavior: PC0 denied, PC2 permitted; verified asymmetric filtering

\- Deployed RADIUS authentication for wireless network; traced authentication flow from laptop → router → RADIUS server



\### Module 12 – SPAN, Syslog \& Log Analysis (Capstone 12-1)

\- Configured SPAN port to mirror traffic from Fa0/1–Fa0/3 to sniffer on Fa0/24

\- Set up syslog server at 192.168.10.20 on UDP/514; logged ICMP events from router

\- Analyzed `/var/log/syslog`, searched with `grep DHCP` and `grep systemd`; compared current vs. historical log files



\---



\## Tools \& Technologies



| Tool | Purpose |

|---|---|

| Cisco Packet Tracer | Network simulation (all routing, switching, wireless labs) |

| VirtualBox | Linux VM networking modes, SSH, CLI labs |

| Ubuntu Server | Linux command line, directory navigation, SSH server |

| Wireshark (SPAN) | Packet capture via mirrored switch port |



\---



\## Course Context



NETI 104 was completed as part of the \*\*Cloud Technology Technical Certificate\*\* at Ivy Tech Community College (graduation August 2026). The networking fundamentals practiced here directly support ongoing CCNA preparation and homelab work including OSPF, NAT/PAT, VLANs, and ACL troubleshooting on physical Cisco 2911 routers and Catalyst 3850 switch.



\---



\*Dominique White | domilwhit@gmail.com | \[LinkedIn](https://www.linkedin.com/in/dominiquewhite) | \[GitHub](https://github.com/Justdomi)\*

