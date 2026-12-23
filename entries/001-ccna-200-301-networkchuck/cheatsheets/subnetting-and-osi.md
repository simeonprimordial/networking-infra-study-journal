# Subnetting, OSI and Cabling Cheat Sheet

## 1. Binary conversion

| Bit value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

- **Binary → decimal:** add the values where the bit is 1. Example: `11000000` = 128 + 64 = 192.
- **Decimal → binary:** from the left, write 1 and subtract if the value fits, else write 0. Example: 172 → `10101100`.
- Common mask octets:

| Decimal | Binary |
| --- | --- |
| 255 | 11111111 |
| 254 | 11111110 |
| 252 | 11111100 |
| 248 | 11111000 |
| 240 | 11110000 |
| 224 | 11100000 |
| 192 | 11000000 |
| 128 | 10000000 |
| 0 | 00000000 |

- IPv4 = 32 bits = 4 octets; IPv6 = 128 bits.

## 2. Subnetting quick-reference table

| CIDR | Mask | Block size (increment) | Total addresses | Usable hosts |
| --- | --- | --- | --- | --- |
| /8 | 255.0.0.0 | 256 (in 2nd octet) | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 256 (in 3rd octet) | 65,536 | 65,534 |
| /20 | 255.255.240.0 | 16 (in 3rd octet) | 4,096 | 4,094 |
| /21 | 255.255.248.0 | 8 (in 3rd octet) | 2,048 | 2,046 |
| /24 | 255.255.255.0 | 256 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 4 | 2 |

Formulas: total addresses = 2^(host bits); usable hosts = 2^(host bits) − 2; subnets created = 2^(borrowed bits).

## 3. NetworkChuck's subnetting steps (Lessons 21–24)

**By number of networks (Lesson 21)**
1. Find bits to borrow: smallest 2^n ≥ required networks.
2. Borrow n host bits **from the left**.
3. Increment = value of the **last network bit** (block size).
4. List subnets, stepping by the increment.

**By host requirement (Lesson 22)**
1. Find host bits needed: smallest 2^h ≥ required hosts + 2.
2. **Reserve** h host bits **from the right** ("upside down"); remaining bits become network bits.
3. Increment = value of the last network bit.
4. List subnets.

**Reverse subnetting (Lesson 23)** — mask is known: convert mask to binary → find increment (and which octet it applies to) → build ranges → check whether the host's IP and default gateway are in the same subnet.

**VLSM (Lesson 24)** — sort requirements largest → smallest; subnet each by host requirement; start the next subnet where the previous ended.

### Worked example: 192.168.1.0/24 → 4 subnets
- 4 networks → 2 borrowed bits → /26, mask 255.255.255.192, increment 64.
- 192.168.1.0–63, .64–127, .128–191, .192–255 (62 usable hosts each).

### Worked example: VLSM on 172.21.42.0/24

| Need | Prefix | Range |
| --- | --- | --- |
| 117 hosts | /25 | 172.21.42.0 – 127 |
| 57 hosts | /26 | 172.21.42.128 – 191 |
| 26 hosts | /27 | 172.21.42.192 – 223 |
| smallest | /28 | 172.21.42.224 – 239 |

## 4. Address classes, private ranges and special addresses

| Class | First octet | Default mask |
| --- | --- | --- |
| A | 1–126 | 255.0.0.0 |
| B | 128–191 | 255.255.0.0 |
| C | 192–223 | 255.255.255.0 |
| D | 224–239 | multicast |
| E | 240–255 | experimental |

- Loopback: 127.0.0.0/8 (test with `ping 127.0.0.1`).
- Private (RFC 1918): ranges carved from the Class A, B and C space; home networks commonly use 192.168.x.x. NAT lets private hosts share a public IP.
- Every subnet: first address = network address; last = broadcast address.

## 5. OSI vs TCP/IP

| # | OSI | TCP/IP | Address / unit | Devices / examples |
| --- | --- | --- | --- | --- |
| 7 | Application | Application | data | HTTP(S), DNS, FTP, SMTP |
| 6 | Presentation | Application | data | Formats (HTML, JPG), encryption (SSL) |
| 5 | Session | Application | data | L2TP, RTCP, H.245, SOCKS |
| 4 | Transport | Transport | **segment** | TCP, UDP, ports |
| 3 | Network | Network | **packet** | IP, routers, Layer 3 switches |
| 2 | Data link | Data link | **frame** | MAC, switches, bridges, WAPs |
| 1 | Physical | Physical | bits | Cables, hubs, repeaters |

- Mnemonics: top-down "All People Seem To Need Data Processing"; bottom-up "Please Do Not Throw Sausage Pizza Away".

### Common ports

| Port | Protocol | Transport |
| --- | --- | --- |
| 20/21 | FTP | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | TCP and UDP |
| 67/68 | DHCP | UDP |
| 69 | TFTP | UDP |
| 80 | HTTP | TCP |
| 123 | NTP | UDP |
| 161 | SNMP | UDP |
| 443 | HTTPS | TCP |
| 3389 | RDP | TCP |

Well-known ports: 0–1023. Ephemeral client ports are chosen from the high range up to 65,535.

TCP three-way handshake: **SYN → SYN-ACK → ACK**.

## 6. Ethernet, PoE and fiber standards

### Copper Ethernet

| Standard | Name | Speed | Cable | Max distance |
| --- | --- | --- | --- | --- |
| 10BASE-T | Ethernet | 10 Mbps | Cat3 | 100 m |
| 100BASE-TX | Fast Ethernet | 100 Mbps | Cat5 | 100 m |
| 1000BASE-T | Gigabit Ethernet | 1 Gbps | Cat5e | 100 m |
| 10GBASE-T | 10 Gigabit | 10 Gbps | Cat6a | 100 m |
| 40GBASE-T | 40 Gigabit | 40 Gbps | Cat8 | — |

T568B order: White-Orange, Orange, White-Green, Blue, White-Blue, Green, White-Brown, Brown. Straight-through = T568B both ends; crossover = T568B one end, T568A the other. Auto MDI-X removes the need for crossover cables on modern gear.

### PoE

| Standard | Type | Power per port |
| --- | --- | --- |
| 802.3af | Type 1 (PoE) | 15.4 W |
| 802.3at | Type 2 (PoE+) | 30 W |
| 802.3bt | Type 3 (PoE++) | 60 W |
| 802.3bt | Type 4 | 90 W |

PSE = power sourcing equipment; PD = powered device. Active PoE negotiates via CDP/LLDP; passive PoE is always on.

### Fiber

| | Multimode | Single-mode |
| --- | --- | --- |
| Core | 50–62.5 µm | 5–9 µm |
| Distance | hundreds of meters | up to ~100 km |
| Use | Within buildings/data centers | Between buildings, campuses, long-haul |
| Jacket | Aqua/orange | Yellow |

Connectors: LC, SC, ST. SFP = Small Form-factor Pluggable module slot.
