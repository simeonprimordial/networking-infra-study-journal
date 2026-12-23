# Module 3 — Network Architecture and Design (Lessons 7–11)

| Lesson | Video |
| --- | --- |
| 7 | [DO NOT design your network like this!! // EP 6](https://www.youtube.com/watch?v=wwwAXlE4OtU) |
| 8 | [Data Center NETWORKS // EP 7](https://www.youtube.com/watch?v=6-66D9J5PkY) |
| 9 | [WAN....it's not the internet!! (sometimes) // EP 8](https://www.youtube.com/watch?v=xPi4uZu4uF0) |
| 10 | [let's hack your home network // EP 9](https://www.youtube.com/watch?v=80vIin4xGp8) |
| 11 | [you need to learn Hybrid-Cloud RIGHT NOW!! // EP 10](https://www.youtube.com/watch?v=37tyxaQbtN4) |

---

## Lesson 7 — Campus network design: two-tier and three-tier (EP 6)

### Bad design: daisy-chained switches
- A small business grows and adds switches by **daisy-chaining** (switch to switch to switch). It works — until one cable is cut or one switch fails, and everything behind it goes down.
- That is a **single point of failure**: one failure takes down much of the network. Good design aims for **redundancy**.
- Adding a second cable helps a little but a failed switch is still a problem. Connecting every switch to one router helps internet traffic, but devices on the same network mostly talk to each other.

### Multilayer (Layer 3) switches
- A **multilayer / Layer 3 switch** handles both **MAC addresses (Layer 2)** and **IP addresses (Layer 3)** and is very fast.

### Two-tier (collapsed core) architecture
~~~text
        [ Router(s) ]
             |
   [ Distribution / L3 switch ]      <- tier 2: distribution (aggregation) layer
      /        |        \
 [Access]   [Access]   [Access]      <- tier 1: access layer (PCs, phones, APs, servers)
~~~
- **Access layer**: gives end devices access to the network.
- **Distribution layer** (also called **aggregation**): distributes traffic; typical roles listed from the courseware: route filtering, inter-VLAN routing, ACLs, IPS/security policies, routing, summarization, next-hop redundancy. Needs a powerful switch (e.g., Catalyst 3850 at ~480 Gbps backplane; Catalyst 6500 up to ~11.4 Tbps).
- Called **collapsed core** because the core's functions are folded into the distribution layer. The video says collapsed core is the design most commonly seen in practice.

### Adding redundancy
- Two distribution switches, two links from each access switch, distribution switches linked to each other, and **two routers** — highly redundant but expensive.

### Three-tier architecture
~~~text
                 [ Routers ]
                  /      \
          [ Core ]------[ Core ]        <- tier 3: core layer (backbone)
           /   \          /   \
     [Dist]   [Dist]  [Dist]  [Dist]    <- tier 2: distribution
      |  \     /  |    |  \    /  |
   [Acc] [Acc][Acc][Acc] ...            <- tier 1: access
~~~
- Used when a campus has **many buildings**; without a core, distribution switches get fully meshed — messy and not scalable.
- **Core layer**: the network backbone — fast, low latency, highly reliable, expensive (e.g., modular Catalyst 9600, ~25.6 Tbps). One core serves the whole campus; distribution switches connect up to the core, not to each other.
- A **campus** is a group of buildings that need high-speed connections as if they were one building.
- Homework from the video: find out whether your workplace uses a two-tier, three-tier or other design.

### Self-check
1. What is a single point of failure?
2. What is a multilayer switch?
3. Name the layers of the three-tier model and the main job of each.
4. Why is the two-tier model called "collapsed core"?
5. When does a three-tier design make sense?

---

## Lesson 8 — Data center networks and spine-leaf (EP 7)

### What is a data center?
Almost any resource accessed over the internet or a network lives in a data center. Options for hosting:
1. **Own data center** — from a single rack/closet to huge facilities.
2. **Colocation** — rent rack space; the facility provides power, cooling and connectivity.
3. **Cloud** — someone else's data center and servers as a service (AWS, Google Cloud, Azure).
4. **Hybrid cloud** — a mix (see Lesson 11).

### Traditional three-tier data center
- **Top-of-rack (ToR)** switches = access layer for servers in each rack; ToR switches connect redundantly to **distribution/aggregation** switches, which connect to **core** switches.

### Why three-tier failed for data centers
- **North-south traffic**: client/internet to server and back — what old designs optimized for.
- **East-west traffic**: server-to-server traffic inside the data center, which grew with **virtualization**; the video says it became ~70–80% of data center traffic.
- In three-tier, east-west traffic climbs ToR, distribution, core and back down — too many hops.
- **Spanning Tree** blocks redundant Layer 2 links to prevent switching loops, wasting bandwidth.

### Spine-leaf design
~~~text
   [ Spine 1 ]   [ Spine 2 ]   [ Spine 3 ]      <- spines do NOT connect to each other
     |  \  \  \  /  /  |  ...
   [Leaf A]  [Leaf B]  [Leaf C]  [Leaf D]        <- leaves do NOT connect to each other
     |          |          |          |
  servers    servers    servers    servers
~~~
- **Leaf** = the former ToR/access switch for the servers in a rack. **Spine** = backbone switches.
- **Every leaf connects to every spine** (full mesh between tiers); spines never connect to spines; leaves never connect to leaves.
- Any server-to-server path is **at most two hops** (leaf, spine, leaf) — predictable and reliable.
- Traffic is load-balanced across spines.
- Leaf-to-spine links are usually **Layer 3** (routed), so Spanning Tree does not block links and all links can be used.
- Downside: lots of cabling (fiber).
- Also called a **Clos** design. Spine-leaf is the **underlay**; an **overlay** (e.g., Cisco ACI, automation) runs on top.

### Cisco hardware
- **Catalyst** = campus switches; **Nexus** = data center switches (e.g., a 2RU Nexus with ~12.84 Tbps; 9332C 1RU ~6.4 Tbps; Nexus 9300 can be leaf or spine).

### Practice questions from the video (Boson, Cisco ACI)
1. **Which device cannot be connected to leaf nodes?** **Leaf nodes** (leaves do not connect to leaves).
2. **Which are true? (choose two)** **Each spine must connect to every leaf node** and **each leaf node must connect to every spine node**.

### Self-check
1. What is the difference between north-south and east-west traffic?
2. Why did Spanning Tree make three-tier designs inefficient in data centers?
3. What is the maximum number of hops between two servers in spine-leaf?
4. Why are leaf-spine links typically Layer 3?

---

## Lesson 9 — WAN technologies (EP 8)

### Why WANs exist
- The **LAN** is inside a site (corporate office, data center, home). The **WAN** connects geographically separate sites: corporate to data center, branch offices/coffee shops back to corporate or the data center.
- Services are often **centralized** in the data center: phone systems (e.g., Cisco CUCM), email, databases, payroll, point-of-sale — branches need reliable links to them.

### WAN options

| Technology | Era | Key points |
| --- | --- | --- |
| **Leased line** | Old, still seen | Dedicated line you "lease"; T1 ≈ 1.54 Mbps, T3 ≈ 43 Mbps (E1/E3 in Europe). Guaranteed performance but expensive; meshing many sites gets messy. |
| **Frame Relay / ATM** | Old | Alternatives to leased lines; no longer configured on the CCNA. |
| **MPLS** (Multiprotocol Label Switching) | Modern-ish | Provider connects all sites; each site needs only **one** connection into the provider cloud. Private via **labels / virtual circuits** (often called "MPLS VPN" though not necessarily encrypted). Operates at "Layer 2.5". Site connection is Layer 3. **CE** = customer edge router; **PE** = provider edge router. Supports QoS. |
| **Metro Ethernet** | Modern | High-speed (often fiber) link, typically 1 or 10 Gbps, often redundant pairs; usually Layer 2. Types: **E-Line** (point-to-point, "Ethernet Private Line"), **E-Tree** (hub-and-spoke, "Ethernet Virtual Private Line"), **E-LAN** (multipoint, "Ethernet Private LAN", a "switch in the sky"). Circuit often called an **EVC**. Typically used for data center to corporate or data center to data center, not small branches (cost). |
| **Internet + site-to-site VPN** | Modern | Cheap public internet at branches; traffic encrypted in a VPN tunnel between sites. Less reliable; harder to prioritize traffic. |
| **SD-WAN** | Current | Uses standard internet connections and fixes many site-to-site VPN problems; competitor/replacement for MPLS, and better suited as traffic shifts to public cloud. |

- **QoS (Quality of Service)** marks important traffic (e.g., voice) so it gets priority.
- Branch offices sometimes reach the internet only through the headquarters' internet connection across the private WAN; giving each branch **dedicated internet access (DIA)** plus VPN can cut WAN costs.

### Practice questions from the video
1. To cut costs for a hub-and-spoke WAN with centralized internet and new VoIP: answers included a **converged network with QoS**, **internet connectivity at each office (DIA)**, and an **internet VPN** for inter-office connectivity. Old leased lines/ATM are expensive.
2. **True statements about VPNs (choose two):** VPNs typically **cost less** than a traditional WAN, and workstations **do not typically need client software** for a **site-to-site** VPN (routers/firewalls handle it).

### Self-check
1. Why do branch offices need WAN connections to the data center?
2. What is the difference between a CE and a PE router?
3. Name the three Metro Ethernet service types and their topologies.
4. How does a site-to-site VPN protect traffic over the internet?
5. What does QoS do?

---

## Lesson 10 — Securing the SOHO / home network (EP 9)

> Educational/defensive content from the video: testing **your own** network and hardening it.

### SOHO and weak areas
- **SOHO** = Small Office / Home Office: one all-in-one device acting as router, WAP, switch, firewall.
- Four weak areas: (1) attacks from the internet, (2) devices on your network (especially IoT), (3) wireless, (4) the connection to your employer.

### Testing exposure from outside
- Your ISP gives your router a **public IP**; don't share it (it can reveal approximate location).
- Browser scan: pentest-tools.com "scan your network" checks for open ports (e.g., 3389 RDP should never be open).
- From a Linux cloud server (the video uses a small Linode instance):

| Command | Purpose |
| --- | --- |
| `apt install nmap -y` | Install Nmap (Debian/Ubuntu) |
| `nmap -sT <public-ip>` | TCP connect scan for open ports |
| `nmap --script vuln <public-ip>` | Run vulnerability scripts |
| `nmap -sT -p 32400 <public-ip>` | Check a specific port (e.g., Plex 32400) |
| `nmap -sT 192.168.1.0/24` | Scan your internal subnet |
| `nmap -O 192.168.1.0/24` | OS detection |

### Hardening checklist for a home router
1. **Enable the firewall.**
2. **Remove port forwards** (every forward is a hole).
3. **Disable remote management** (e.g., exposed on 443).
4. **Change default admin username/password.**
5. **Update firmware** (updates often patch vulnerabilities).
6. **Secure Wi-Fi**: WPA2 at minimum (WPA3 when available), strong long password, non-default SSID (defaults reveal the router model to wardrivers); use a **guest network**.
7. Bonus: **disable ping responses** from the router, especially on the WAN side.

### IoT risk and segmentation
- Internal devices can reach the internet, and replies are allowed back; a compromised IoT device (light bulb, smart TV, assistant) can be on your network without you knowing.
- The video's home design: trusted devices on the main Wi-Fi; IoT on a separate **VLAN** with **client/device isolation**; untrusted cheap IoT on another isolated VLAN. The firewall blocks IoT from reaching the trusted network.
- **VLAN** = virtual LAN, a separate logical network.
- Options for more features: **DD-WRT** custom firmware, used Cisco gear, **Ubiquiti UniFi** (controller-based; UDM Pro provides firewall/router plus **IDS/IPS** — IDS detects, IPS detects and blocks — and endpoint scans).

### Remote work connections
- **Remote-access VPN**: software on the laptop (e.g., OpenVPN, Cisco AnyConnect) builds an encrypted tunnel to the company.
- **Site-to-site** via appliance: the company provides a firewall (e.g., Cisco ASA 5506) at home that keeps a permanent secure tunnel to the corporate office.
- To reach home services (files, Plex) remotely, enable the router's **VPN server** rather than port forwarding.

### Self-check
1. What does SOHO stand for?
2. List at least five router hardening steps.
3. Why are IoT devices a risk even when nothing is exposed to the internet?
4. What is the difference between IDS and IPS?
5. What is the difference between remote-access and site-to-site VPN?

---

## Lesson 11 — Hybrid cloud (EP 10)

### On-prem vs. public cloud

| | On-premises | Public cloud |
| --- | --- | --- |
| Ownership | You buy and run servers, routers, storage | Rent provider resources (AWS, Azure, GCP) |
| Cost model | **CapEx** (large upfront cost) | **OpEx** (pay as you go, e.g., per hour) |
| Scaling | Buy and install more hardware (weeks/months) | Elastic — add/remove capacity in clicks |
| Features | Traditional VMs | Cloud-native: microservices, containers, Kubernetes |

- Reasons to keep workloads on-prem: compliance/security rules (e.g., GDPR), huge storage costs, low-latency needs near users.
- **Hybrid cloud** = put apps in the cloud when it makes sense, keep others on-prem. **Multi-cloud** = using several cloud providers (the video says companies use about five on average).

### Two problems raised
1. On-prem lacks cloud-native features.
2. Management burden: separate portals and skills for on-prem and each cloud.

### Solution shown (sponsored segment)
- **Dell Technologies Cloud** with **VMware Cloud Foundation**: manage VMware in AWS, Azure and Google Cloud with the same on-prem tools (**vCenter**, **vRealize**); **vMotion** VMs between on-prem and cloud.
- **VMware Cloud Foundation** = software-defined data center (SDDC) focused on automation; **Tanzu** brings Kubernetes/containers on-prem.
- **Dell EMC VxRail** = hyper-converged infrastructure with VMware Cloud Foundation integrated.
- **ESXi** = VMware's type-1 hypervisor used on-prem to run VMs.

### Self-check
1. What is the difference between CapEx and OpEx in this context?
2. Give two reasons a workload might stay on-prem.
3. What is the difference between hybrid cloud and multi-cloud?
4. What is a type-1 hypervisor?
