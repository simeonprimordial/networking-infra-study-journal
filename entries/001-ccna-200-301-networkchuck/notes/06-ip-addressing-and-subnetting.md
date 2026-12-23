# Module 6 — IP Addressing and Subnetting (Lessons 16–24)

NetworkChuck's "You SUCK at Subnetting" series, included in the CCNA playlist.

| Lesson | Video |
| --- | --- |
| 16 | [what is an IP Address? // EP 1](https://www.youtube.com/watch?v=5WfiTHiU4x8) |
| 17 | [we ran OUT of IP Addresses!!](https://www.youtube.com/watch?v=tcae4TSSMo8) |
| 18 | [we're out of IP Addresses….but this saved us (Private IP Addresses)](https://www.youtube.com/watch?v=8bhvn9tQk8o) |
| 19 | [i bet you can't do this (because you still suck at subnetting)](https://www.youtube.com/watch?v=2-i5x8KCfII) |
| 20 | [What is a Subnet Mask???](https://www.youtube.com/watch?v=oZGZRtaGyG8) |
| 21 | [let's subnet your home network // EP 6](https://www.youtube.com/watch?v=mJ_5qeqGOaI) |
| 22 | [subnetting my coffee shop](https://www.youtube.com/watch?v=B1vqKQIPxr0) |
| 23 | [Subnetting…..but in reverse](https://www.youtube.com/watch?v=6zopTcQFhqM) |
| 24 | [Do you STILL suck at subnetting?? (THE FINAL TEST) // EP 9](https://www.youtube.com/watch?v=OD2vG5st4zI) |

---

## Lesson 16 — What is an IP address? (Subnetting EP 1)

- An **IP (Internet Protocol) address** is like a phone number for a device; without one a device cannot communicate on an IP network or the internet.
- Find yours: Windows `ipconfig`; Linux `ifconfig` (macOS terminal too); phones: Wi-Fi settings.
- Output shows the **IPv4 address**, the **subnet mask** (netmask), and the **default gateway** (default router).
- Devices usually get an address automatically from the router via **DHCP**.
- An IPv4 address is four numbers separated by dots; each number is an **octet** with a value from **0 to 255**.
- **Subnet mask hack:** where the mask has **255**, the matching IP octet stays the same across the network (**network portion**); where it has **0**, the octet can vary (**host portion** — hosts are the devices on the network).
  - Example: 192.168.1.x with mask 255.255.255.0 → every device starts with 192.168.1.
- **Street analogy:** network portion = street name; host portion = house number. Same street → deliver directly; different street → hand it to the **default gateway** (the router), which forwards it.
- **Reserved addresses** in every network: the **first** address = **network address**; the **last** = **broadcast address**. The router/default gateway also uses one address.
- Challenge: 192.168.1.0/24 → 256 total addresses → minus network and broadcast → 254 usable (the video also subtracts the gateway when counting addresses free for hosts, giving 253).

### Self-check
1. What do the 255s and 0s in a subnet mask tell you?
2. Which address does a host use to reach a different network?
3. Which two addresses in a subnet cannot be assigned to hosts?

---

## Lesson 17 — We ran out of IP addresses (address classes)

- IPv4 has 2^32 = **4,294,967,296** (~4.3 billion) addresses. The internet's official birthday is given as **January 1, 1983**.
- Early allocation used **classes**, which wasted space by giving out huge blocks.

| Class | First octet range | Default mask | Hosts per network | Notes |
| --- | --- | --- | --- | --- |
| A | 1–126 | 255.0.0.0 | 16,777,214 | Only 126 networks; e.g., GE 3.x, IBM 9.x, AT&T 12.x, Xerox 13.x, HP 15.x |
| B | 128–191 | 255.255.0.0 | 65,534 | 16,382 networks |
| C | 192–223 | 255.255.255.0 | 254 | 2,097,150 networks |
| D | 224–239 | — | — | Multicast |
| E | 240–255 | — | — | Experimental/reserved |

- **127.x.x.x** is missing between A and B: **loopback** addresses for testing the local network stack. Test with `ping 127.0.0.1`.
- **IANA** (Internet Assigned Numbers Authority) allocates addresses.
- A big classful block can be divided into smaller networks with a longer mask — a first look at **subnetting**.
- **Classful** = uses the default class mask. **Classless** = uses a mask different from the class default (e.g., 10.7.1.0 with 255.255.255.0). Modern networking is classless.

### Self-check
1. What is the default mask of a Class B network?
2. What is 127.0.0.1 used for?
3. What is the difference between classful and classless addressing?

---

## Lesson 18 — Private IP addresses and NAT

- **RFC 1918** introduced **private IP addresses**, taking chunks from the Class A, B and C ranges for internal use.
- **Public** addresses are unique and routable on the internet; **private** addresses are not routable on the internet and can be reused in many networks.
- The most common home range is **192.168.x.x** (from the Class C private block).
- **NAT (Network Address Translation)**, performed by the router, translates private addresses to the single public address the ISP assigns, so many devices share one public IP. Return traffic is translated back to the correct internal device.
- Check: `ipconfig` shows your private IP; "what is my IP" in Google shows your public IP.
- Even with NAT, IPv4 ran out; **IPv6** (128 bits, vs 32 for IPv4, written in hexadecimal groups separated by colons) provides 2^128 addresses. Many mobile carriers use IPv6, but IPv4 remains widespread.

### Self-check
1. What is the difference between public and private IP addresses?
2. What does NAT do, and which device performs it at home?
3. How many bits are in an IPv4 address and in an IPv6 address?

---

## Lesson 19 — Binary: decimal ↔ binary conversion

- Computers see IP addresses in **binary** (1 = on, 0 = off).
- IPv4 = **32 bits** = 4 octets × 8 bits = 4 bytes.

### The bit-value chart (powers of two)

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- |

### Binary to decimal
Write the octet under the chart and add the values where the bit is 1.
- `11000000` = 128 + 64 = **192**
- `10101000` = 128 + 32 + 8 = **168**
- `00000001` = **1**
- `00010101` = 16 + 4 + 1 = **21**
- So the address is **192.168.1.21**.

### Decimal to binary
Go left to right; if the value fits, write 1 and subtract; otherwise write 0.
- **172** → 128 fits (44 left), 64 no, 32 fits (12), 16 no, 8 fits (4), 4 fits (0) → `10101100`
- **16** → `00010000`
- **34** → 32 + 2 → `00100010`
- **3** → 2 + 1 → `00000011`
- So **172.16.34.3** = `10101100.00010000.00100010.00000011`.

### Self-check
1. Convert 255, 240 and 192 to binary.
2. Convert `11111100` and `10101100` to decimal.
3. How many bits are in one octet?

---

## Lesson 20 — What is a subnet mask?

- 255 in binary = `11111111`; 0 = `00000000`. So 255.255.255.0 = 24 ones followed by 8 zeros.
- In the binary mask, **1s = network bits** (the part of the IP that identifies the network and does not change); **0s = host bits** (assignable to hosts).
- **Hosts formula:** total addresses = 2^(host bits); **usable hosts = 2^(host bits) − 2**.
  - 8 host bits → 256 total → 254 usable.
  - Borrow 1 bit → 9 host bits → 512 total → **510 usable**; mask becomes 255.255.**254**.0.
- Subnetting = **changing the subnet mask to suit our needs**.
- Mask bits are **contiguous**: all 1s in a row, then all 0s.

### Self-check
1. What do the 1s and 0s in a binary subnet mask represent?
2. How many usable hosts does a network with 6 host bits have?
3. What does "contiguous" mean for a subnet mask?

---

## Lesson 21 — Subnetting by number of networks (home network into 4)

Goal: split 192.168.1.0/24 into **4** smaller networks (Wireless, IoT, DMZ, User).

### Four-step method (network requirement)
1. **Find how many bits to borrow** using the "doubled" chart of subnet counts: 2, 4, 8, 16, 32, 64, 128, 256 → subnets = 2^(borrowed bits). 4 networks → **2 bits**. (For 17 networks, 16 is not enough → 32 → **5 bits**.)
2. **Borrow from the left** of the host bits: turn the first 2 host bits into network bits. /24 → **/26**.
3. **Find the increment** = value of the **last network bit** = **64**.
4. **List the subnets**, stepping by the increment.

| Subnet | Network address | Range | Broadcast |
| --- | --- | --- | --- |
| 1 | 192.168.1.0 | 192.168.1.0 – 192.168.1.63 | 192.168.1.63 |
| 2 | 192.168.1.64 | 192.168.1.64 – 192.168.1.127 | 192.168.1.127 |
| 3 | 192.168.1.128 | 192.168.1.128 – 192.168.1.191 | 192.168.1.191 |
| 4 | 192.168.1.192 | 192.168.1.192 – 192.168.1.255 | 192.168.1.255 |

- New mask: 255.255.255.**192** = **/26** (count the 1s: 8 + 8 + 8 + 2).
- Hosts: 6 host bits → 2^6 = 64 addresses → **62 usable** per subnet.
- CIDR notation = count of network bits.
- Homework: split the same /24 into **5** networks → 3 bits → /27, mask 255.255.255.224, increment 32.

### Self-check
1. How many bits must you borrow to create at least 10 subnets?
2. What is the increment for a /27?
3. List the four /26 subnets of 192.168.1.0/24.

---

## Lesson 22 — Subnetting by host requirement (coffee shops)

Scenario: 10.1.1.0/24 for three coffee shops, each needing about **40 hosts** (5 employees, 1 server, 2 Raspberry Pis, 2 WAPs, up to 20 guests, plus growth).

### Method (host requirement) — same steps, "upside down" step 2
1. Find the smallest block that fits the hosts: 32 is too small for 40 → **64** → **6 host bits** (block size includes network and broadcast).
2. **Reserve** those 6 host bits **from the right**; the remaining host bits become network bits → /26.
3. Increment = last network bit = **64**.
4. Build subnets.

| Coffee shop | Subnet |
| --- | --- |
| 1 | **10.1.1.0/26** (10.1.1.0 – 10.1.1.63) |
| 2 | **10.1.1.64/26** (10.1.1.64 – 10.1.1.127) |
| 3 | **10.1.1.128/26** (10.1.1.128 – 10.1.1.191) |

- Mask 255.255.255.192; 62 usable hosts per shop.

### Practice: ISP with a Class B block
- 142.0.0.0/16 (as read from the captions), 5 customers needing at least **20** public IPs each.
- 20 hosts → 32-address block → **5 host bits** reserved → **/27**, mask 255.255.255.224, increment **32**.
- First subnet: 142.0.0.0 – 142.0.0.31, then 142.0.0.32/27, …; 30 usable addresses each.

### Self-check
1. How does step 2 differ between subnetting for networks and for hosts?
2. How many host bits are needed for 50 hosts?
3. What mask and prefix does a 32-address block use?

---

## Lesson 23 — Reverse subnetting (troubleshooting)

Scenario: a host ("Beatrice") cannot reach anything; use its IP configuration to find the network, broadcast and range.

- Given mask **255.255.240.0** → binary …11110000 in the third octet → 8 + 8 + 4 = **/20**.
- Increment = last network bit in the third octet = **16**, and the increment applies to the **third octet**.
- Subnets of 172.17.0.0/20:
  - 172.17.**0**.0 – 172.17.**15**.255
  - 172.17.**16**.0 – 172.17.**31**.255
  - 172.17.**32**.0 – … (then 48.0, 64.0, …)
- Beatrice's address is in the **second** subnet (third octet 16). An address ending in **255** (or 0) can still be a **valid host address** in a large subnet — the broadcast is the last address of the subnet (172.17.31.255 here).
- Bernard's host (third octet 12) is in the **first** subnet, and Beatrice's **default gateway 172.17.0.1** is also in the first subnet — **outside her own subnet**, so she cannot reach anything. That is the fault.
- Reverse-subnetting shortcut: skip steps 1–2 (the mask is known), convert the mask to binary, find the increment, build ranges.

### Practice question teaser (from Lesson 22)
- "Given a host IP 48.5.4.71/21, what is the broadcast address?" — /21 → mask 255.255.248.0, increment 8 in the third octet; 4 falls in 0–7 → broadcast **48.5.7.255**.

### Self-check
1. What prefix length is 255.255.240.0?
2. Can 10.1.5.255 be a valid host address? When?
3. Why would a host fail if its default gateway is in a different subnet?

---

## Lesson 24 — VLSM: the final test

Scenario: 172.21.42.0/24 must serve four networks with **different** host needs. **VLSM (Variable Length Subnet Mask)** lets subnets have different sizes.

### VLSM rules
1. Sort requirements **largest to smallest**.
2. Subnet each by **host requirement**.
3. Start each next subnet **where the previous one ended**.

| Network | Hosts needed | Prefix | Mask | Increment | Range |
| --- | --- | --- | --- | --- | --- |
| Workers | 117 | /25 | 255.255.255.128 | 128 | 172.21.42.**0 – 127** |
| Robots | 57 | /26 | 255.255.255.192 | 64 | 172.21.42.**128 – 191** |
| Servers | 26 | /27 | 255.255.255.224 | 32 | 172.21.42.**192 – 223** |
| Guest | (smallest) | /28 | 255.255.255.240 | 16 | 172.21.42.**224 – 239** |

- The video totals the requirements at roughly 210+ hosts (under the 254 usable in a /24), and calls out that the /24 was carved into /25, /26, /27 and /28 pieces.

### Self-check
1. What does VLSM allow that fixed-length subnetting does not?
2. In what order do you allocate VLSM subnets?
3. Which prefix gives at least 26 usable hosts?
