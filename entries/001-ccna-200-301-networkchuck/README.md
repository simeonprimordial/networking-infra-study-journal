# Entry 001 — NetworkChuck FREE CCNA 200-301 Complete Course

[← Back to Study Journal](../../README.md)

| Field | Value |
| --- | --- |
| Entry | `#001` |
| Date | `2026-12-23` |
| Depth | `Deep dive` |
| Source | [YouTube Playlist](https://www.youtube.com/playlist?list=PLIhvC56v63IJVXv0GJcl9vO5Z6znCVb1P) |

---

## CCNA 200-301 Study Notes — NetworkChuck FREE CCNA Course

Personal study notes and cheat sheets for **NetworkChuck's "FREE CCNA 200-301 // Complete Course // NetworkChuck 2025"** YouTube playlist.

- **Playlist:** [FREE CCNA 200-301 // Complete Course // NetworkChuck 2025](https://www.youtube.com/playlist?list=PLIhvC56v63IJVXv0GJcl9vO5Z6znCVb1P)
- **Creator:** NetworkChuck (course sponsored by Boson Software)
- **Videos covered:** 24 (about 7.5 hours)

> **Attribution:** All course content, explanations, labs and examples belong to NetworkChuck. These notes are an independent study summary written from the course videos for personal learning and review. They are not affiliated with or endorsed by NetworkChuck or Cisco. Watch the original videos for the full lessons and demos.

## Course overview

The playlist starts with networking fundamentals (what a network, switch and router are), moves through the OSI/TCP-IP models, enterprise and data center design, WAN technologies, home-network security and hybrid cloud, then covers physical media (Ethernet cabling, PoE, fiber) and switch port security. The final nine videos are NetworkChuck's **"You SUCK at Subnetting"** series, from "What is an IP address?" to VLSM.

**Scope note:** the playlist as published on YouTube contains these 24 videos. It does not include later CCNA topics that the videos mention as "coming later" (for example VLANs in depth, trunking, Spanning Tree, routing protocols, IPv6 configuration, NAT configuration). Use the official CCNA 200-301 exam topics to check for gaps.

## Syllabus

| # | Title | Duration | Video | Study notes | Key topics |
| --- | --- | --- | --- | --- | --- |
| 1 | FREE CCNA // What is a Network? // Day 0 | 10:30 | [Watch](https://www.youtube.com/watch?v=S7MNX_UD7vY) | [Notes](notes/01-networking-fundamentals.md) | LAN/WAN, switch, router, firewall, WAP, home vs enterprise |
| 2 | What is a SWITCH? // FREE CCNA // Day 1 | 23:22 | [Watch](https://www.youtube.com/watch?v=9eH16Fxeb9o) | [Notes](notes/01-networking-fundamentals.md) | Hub vs switch, CAM table, MAC address, L1–L3, wireless as hub, show mac address-table |
| 3 | What is a ROUTER? // FREE CCNA // EP 2 | 21:51 | [Watch](https://www.youtube.com/watch?v=p9ScLm9S3B4) | [Notes](notes/01-networking-fundamentals.md) | Routers connect networks, ARP, default gateway, DNS, show ip route |
| 4 | what is TCP/IP and OSI? // FREE CCNA // EP 3 | 12:04 | [Watch](https://www.youtube.com/watch?v=CRdL1PcherM) | [Notes](notes/02-osi-and-tcp-ip.md) | History, TCP/IP vs OSI layers, mnemonics, device layers |
| 5 | REAL LIFE example!! (TCP/IP and OSI layers) // FREE CCNA // EP 4 | 16:50 | [Watch](https://www.youtube.com/watch?v=3kfO61Mensg) | [Notes](notes/02-osi-and-tcp-ip.md) | Encapsulation/de-encapsulation, segment/packet/frame, TCP vs UDP, port 443 |
| 6 | how the OSI model works on YouTube (Application and Transport Layers) // FREE CCNA // EP 5 | 21:56 | [Watch](https://www.youtube.com/watch?v=oIRkXulqJA4) | [Notes](notes/02-osi-and-tcp-ip.md) | Application/presentation/session layers, TCP handshake, UDP, ports, ephemeral ports |
| 7 | DO NOT design your network like this!! // FREE CCNA // EP 6 | 19:36 | [Watch](https://www.youtube.com/watch?v=wwwAXlE4OtU) | [Notes](notes/03-network-architecture-and-design.md) | Single points of failure, redundancy, L3 switches, two-tier/collapsed core, three-tier |
| 8 | Data Center NETWORKS (what do they look like??) // FREE CCNA // EP 7 | 20:17 | [Watch](https://www.youtube.com/watch?v=6-66D9J5PkY) | [Notes](notes/03-network-architecture-and-design.md) | Data center options, ToR, north-south vs east-west, spine-leaf/Clos, Nexus |
| 9 | WAN....it's not the internet!! (sometimes) // FREE CCNA // EP 8 | 26:05 | [Watch](https://www.youtube.com/watch?v=xPi4uZu4uF0) | [Notes](notes/03-network-architecture-and-design.md) | Leased lines, MPLS, Metro Ethernet (E-Line/E-Tree/E-LAN), site-to-site VPN, SD-WAN, QoS |
| 10 | let's hack your home network // FREE CCNA // EP 9 | 30:16 | [Watch](https://www.youtube.com/watch?v=80vIin4xGp8) | [Notes](notes/03-network-architecture-and-design.md) | SOHO security, Nmap scanning own network, router hardening, IoT VLANs, IDS/IPS, VPNs |
| 11 | you need to learn Hybrid-Cloud RIGHT NOW!! // FREE CCNA // EP 10 | 16:19 | [Watch](https://www.youtube.com/watch?v=37tyxaQbtN4) | [Notes](notes/03-network-architecture-and-design.md) | On-prem vs cloud, CapEx/OpEx, hybrid & multi-cloud, VMware Cloud Foundation |
| 12 | forcing my kids to make Ethernet cables // FREE CCNA // EP 11 | 43:37 | [Watch](https://www.youtube.com/watch?v=y8h5qY3zwic) | [Notes](notes/04-cabling-poe-and-fiber.md) | UTP/STP, twisted pairs, Ethernet standards, T568B, straight-through vs crossover, Auto MDI-X, 100 m |
| 13 | why Power over Ethernet (PoE) is amazing!! // FREE CCNA // EP 12 | 19:39 | [Watch](https://www.youtube.com/watch?v=MLxgmkRzgIQ) | [Notes](notes/04-cabling-poe-and-fiber.md) | PSE/PD, 802.3af/at/bt, active vs passive, CDP/LLDP, show power inline |
| 14 | fiber optic cables (what you NEED to know) // FREE CCNA // EP 13 | 19:08 | [Watch](https://www.youtube.com/watch?v=E3DEJ7odWq0) | [Notes](notes/04-cabling-poe-and-fiber.md) | Light pulses, attenuation, multimode vs single-mode, LC/SC/ST, SFP |
| 15 | you NEED to learn Port Security…….RIGHT NOW!! // FREE CCNA // EP 14 | 23:23 | [Watch](https://www.youtube.com/watch?v=0W4JZIWtjLQ) | [Notes](notes/05-switching-and-port-security.md) | Shutdown unused ports, black-hole VLAN, port security, sticky MAC, violation modes, err-disabled |
| 16 | what is an IP Address? // You SUCK at Subnetting // EP 1 | 18:45 | [Watch](https://www.youtube.com/watch?v=5WfiTHiU4x8) | [Notes](notes/06-ip-addressing-and-subnetting.md) | IPv4, octets, subnet mask, network vs host portion, default gateway, network/broadcast |
| 17 | we ran OUT of IP Addresses!! | 16:49 | [Watch](https://www.youtube.com/watch?v=tcae4TSSMo8) | [Notes](notes/06-ip-addressing-and-subnetting.md) | Address classes A–E, loopback 127/8, classful vs classless |
| 18 | we’re out of IP Addresses….but this saved us (Private IP Addresses) | 15:02 | [Watch](https://www.youtube.com/watch?v=8bhvn9tQk8o) | [Notes](notes/06-ip-addressing-and-subnetting.md) | RFC 1918 private addresses, NAT, IPv6 intro |
| 19 | i bet you can't do this (because you still suck at subnetting) | 18:46 | [Watch](https://www.youtube.com/watch?v=2-i5x8KCfII) | [Notes](notes/06-ip-addressing-and-subnetting.md) | Bits/bytes, powers-of-two chart, binary ↔ decimal |
| 20 | What is a Subnet Mask??? (you NEED to know it!!) | 12:59 | [Watch](https://www.youtube.com/watch?v=oZGZRtaGyG8) | [Notes](notes/06-ip-addressing-and-subnetting.md) | Binary mask, network vs host bits, 2^h − 2 hosts |
| 21 | let’s subnet your home network // You SUCK at subnetting // EP 6 | 9:40 | [Watch](https://www.youtube.com/watch?v=mJ_5qeqGOaI) | [Notes](notes/06-ip-addressing-and-subnetting.md) | Subnet by network count, borrowing bits, increment, /26 |
| 22 | subnetting my coffee shop | 14:31 | [Watch](https://www.youtube.com/watch?v=B1vqKQIPxr0) | [Notes](notes/06-ip-addressing-and-subnetting.md) | Subnet by host requirement, /26 and /27 examples |
| 23 | Subnetting…..but in reverse | 8:26 | [Watch](https://www.youtube.com/watch?v=6zopTcQFhqM) | [Notes](notes/06-ip-addressing-and-subnetting.md) | Reverse subnetting, /20 ranges, gateway mismatch troubleshooting |
| 24 | Do you STILL suck at subnetting?? (THE FINAL TEST) // EP 9 | 7:51 | [Watch](https://www.youtube.com/watch?v=OD2vG5st4zI) | [Notes](notes/06-ip-addressing-and-subnetting.md) | VLSM, largest-to-smallest allocation |

## Study notes by module

| Module | Lessons | File |
| --- | --- | --- |
| 1 — Networking Fundamentals | 1–3 | [notes/01-networking-fundamentals.md](notes/01-networking-fundamentals.md) |
| 2 — OSI and TCP/IP Models | 4–6 | [notes/02-osi-and-tcp-ip.md](notes/02-osi-and-tcp-ip.md) |
| 3 — Network Architecture and Design | 7–11 | [notes/03-network-architecture-and-design.md](notes/03-network-architecture-and-design.md) |
| 4 — Cabling, PoE and Fiber | 12–14 | [notes/04-cabling-poe-and-fiber.md](notes/04-cabling-poe-and-fiber.md) |
| 5 — Switch Port Security | 15 | [notes/05-switching-and-port-security.md](notes/05-switching-and-port-security.md) |
| 6 — IP Addressing and Subnetting | 16–24 | [notes/06-ip-addressing-and-subnetting.md](notes/06-ip-addressing-and-subnetting.md) |

## Cheat sheets

- [cheatsheets/cisco-ios-cli.md](cheatsheets/cisco-ios-cli.md) — IOS modes, show commands, interface, VLAN, port-security and PoE commands, host commands, Packet Tracer tips.
- [cheatsheets/subnetting-and-osi.md](cheatsheets/subnetting-and-osi.md) — binary conversion, CIDR table, NetworkChuck's subnetting steps, address classes, OSI vs TCP/IP, ports, Ethernet/PoE/fiber standards.

## CCNA 200-301 exam domains touched by this playlist

Mapped from the topics actually covered in the videos (approximate; lessons often touch several domains).

| Domain (CCNA 200-301) | Lessons |
| --- | --- |
| 1.0 Network Fundamentals (components, topologies, cabling, TCP/UDP, IPv4 addressing & subnetting, private addressing, wireless principles) | 1–9, 12–14, 16–24 |
| 2.0 Network Access (VLANs introduced via black-hole VLAN, access ports) | 15 |
| 3.0 IP Connectivity (router role, routing table, default gateway) | 3, 5 |
| 4.0 IP Services (NAT concept, DHCP concept, QoS concept) | 3, 9, 16, 18 |
| 5.0 Security Fundamentals (device hardening, port security, VPNs, segmentation) | 10, 15 |
| 6.0 Automation and Programmability (cloud concepts, virtualization, spine-leaf underlay) | 8, 11 |

## Entry layout

~~~text
entries/001-ccna-200-301-networkchuck/
├── README.md
├── notes/
│   ├── 01-networking-fundamentals.md
│   ├── 02-osi-and-tcp-ip.md
│   ├── 03-network-architecture-and-design.md
│   ├── 04-cabling-poe-and-fiber.md
│   ├── 05-switching-and-port-security.md
│   └── 06-ip-addressing-and-subnetting.md
└── cheatsheets/
    ├── cisco-ios-cli.md
    └── subnetting-and-osi.md
~~~

## How to use this entry

1. **Watch, then read.** Watch a lesson, then read its section in the module notes.
2. **Lab along.** Several lessons provide Packet Tracer / Boson NetSim labs (switches, routers, PoE, port security). Type the commands in the [CLI cheat sheet](cheatsheets/cisco-ios-cli.md) yourself.
3. **Self-check.** Each lesson ends with review questions; answer them from memory before re-reading.
4. **Subnetting drills.** Practise Lessons 19–24 repeatedly with the [subnetting cheat sheet](cheatsheets/subnetting-and-osi.md); subnetting is a skill that fades without practice.
5. **Track progress.** Tick lessons off in the syllabus table as you complete them.

## License

Notes, cheat sheets and journal structure: [MIT](../../LICENSE) © 2026 Simeon Siaka. Original video content remains the property of NetworkChuck.
