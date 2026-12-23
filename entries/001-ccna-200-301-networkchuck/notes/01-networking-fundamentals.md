# Module 1 — Networking Fundamentals (Lessons 1–3)

Covers the first three videos of NetworkChuck's FREE CCNA 200-301 course: what a network is, how switches work, and how routers connect networks.

| Lesson | Video |
| --- | --- |
| 1 | [What is a Network? // Day 0](https://www.youtube.com/watch?v=S7MNX_UD7vY) |
| 2 | [What is a SWITCH? // Day 1](https://www.youtube.com/watch?v=9eH16Fxeb9o) |
| 3 | [What is a ROUTER? // EP 2](https://www.youtube.com/watch?v=p9ScLm9S3B4) |

---

## Lesson 1 — What is a Network? (Day 0)

### The big idea
Networking exists for one goal: **let one computer share data with another computer**. The video traces a "bullet" fired in an online game from the player's PC, out through the home network, across the internet, to the game servers, and on to another player's console.

~~~text
PC --Ethernet--> wall jack --> switch --> router/firewall --> modem --> INTERNET
                                                                         |
                     (the internet = many routers owned by others, hopping across distance)
                                                                         v
                                  game server --> internet --> other player's modem --> router --> switch --> console
~~~

### Key devices and terms

| Device / term | What it does (as explained in the video) |
| --- | --- |
| **Switch** | Connects many devices (computers, printers, …) into one network. Two computers can be linked directly with a crossover cable, but a switch lets more than two devices talk. |
| **Router** | Connects **different networks** to each other — needed when a device on one network wants to reach a device on another network. |
| **Firewall** | Protects the network: blocks traffic that should not come in or go out and only allows the good traffic. |
| **Wireless access point (WAP)** | Broadcasts the network over radio waves so wireless devices can connect. |
| **Server** | Provides a service (e.g., the game server that relays the "bullet"). |
| **LAN** | Local Area Network — your own network (e.g., your home). |
| **WAN** | Wide Area Network — networks outside your local network; the internet is "just someone else's routers". |

### Home vs. enterprise
- Many home "routers" combine **modem + firewall + router + switch + access point** in one box.
- Companies usually use **separate, bigger devices** (bigger switches, firewalls and routers, more access points) because they have more users and need more features.
- CCNA = **Cisco Certified Network Associate**, described as a main IT certification on the path to becoming a network engineer (someone who designs networks and keeps them running).

### Lab takeaways
- The course uses **Cisco Packet Tracer** to demonstrate networks and **Boson NetSim** for labs, with practice questions from Boson exams.

### Self-check
1. What is the fundamental purpose of a network?
2. Which device connects devices within one network, and which connects different networks?
3. What is the job of a firewall?
4. Why do businesses usually not use a single all-in-one device like a home router?

---

## Lesson 2 — What is a Switch? (Day 1)

### Hubs vs. switches
- **Hub** (the switch's predecessor): "dumb". It repeats any electrical signal it receives out **every other port**. In the Packet Tracer demo, Harry pinged Ron through a hub and the message went to **everyone**; replies were flooded too. This is insecure (anyone can see everyone else's traffic) and causes collisions.
- **Switch**: "smart". It forwards a message **only to the intended destination port**. Johnny pinged Mark and only Mark received it; the reply went only to Johnny.

### How a switch knows where devices are
- A switch keeps a **CAM table** (**Content Addressable Memory**) mapping **MAC addresses to switch ports**.
- A **MAC address** is the **Layer 2 address**, often called the **burned-in address** because it normally never changes.
- A switch is a **Layer 2 device**: it does not see or use IP (Layer 3) addresses.
- The switch **learns** from the **source MAC address** of frames entering a port, and **forwards** based on the **destination MAC address**.

### Layers introduced

| Layer | Name | Concern | Data unit |
| --- | --- | --- | --- |
| 1 | Physical | Cables, electrical signals, ports | bits |
| 2 | Data link | MAC addresses, switches | **frame** |
| 3 | Network | IP addresses, routers | **packet** |

> People casually call frames "packets" too, but technically a Layer 2 message is a frame and a Layer 3 message is a packet.

### Wireless access points behave like hubs
- An AP connects to the switch by Ethernet and to clients over radio.
- In the demo, a frame sent toward a wireless tablet was **sent by the AP to every wireless device**, like a hub. Wireless is also prone to collisions; newer Wi-Fi (e.g., Wi-Fi 6) helps. Prefer wired Ethernet when you can.

### Cisco IOS CLI — your first command

| Command | Mode | Purpose |
| --- | --- | --- |
| `enable` | User EXEC (`>`) to Privileged EXEC (`#`) | Enter privileged EXEC mode |
| `show mac address-table` | Privileged EXEC | Show the CAM table: MAC address to port assignments |

### Practice questions from the video (Boson)
1. **Which address does a switch use to populate the CAM table?** **Source MAC address.** (IP addresses are irrelevant to a switch; it learns from the source MAC of incoming frames.)
2. **Which address does a switch use to make forwarding decisions?** **Destination MAC address.**

### Lab takeaways (Packet Tracer)
- Download Packet Tracer via a free NetAcad account; open the lab file linked with the video.
- Use **Simulation mode** to step through frames one event at a time; **Real Time** runs at normal speed.
- Ping from a PC: Desktop, Command Prompt, `ping <ip>`.
- Open the switch, CLI tab, then `enable` and `show mac address-table`.

### Self-check
1. Why is a hub considered "dumb"?
2. What does CAM stand for and what does the CAM table store?
3. Is a switch a Layer 2 or Layer 3 device? What address does it use?
4. Which address does a switch learn from, and which does it forward on?
5. Why is wireless compared to a hub?

---

## Lesson 3 — What is a Router? (EP 2)

### Why routers exist
- Johnny (on the 10.1.1.x network) wants to reach networkchuck.coffee, whose server is on a **different network** (23.227.38.x).
- Connecting the two switches directly just makes one big Layer 2 network; it does **not** join different IP networks. Networks are defined by **groups of IP addresses**.
- A **router's job is to connect networks**; it is a **Layer 3** device. The course uses a virtual Cisco **2911** router.

### ARP — finding a MAC address for an IP
- To send a frame on the local network, a host must know the destination's **MAC address**, so it uses **ARP (Address Resolution Protocol)**.
- An ARP request is sent to the Layer 2 **broadcast** address `FFFF.FFFF.FFFF`; only the owner of the requested IP replies.

### Same network vs. different network
- **Same network** (Johnny to Mark, 10.1.1.2): Johnny ARPs for **Mark's** IP, learns Mark's MAC, and sends directly.
- **Different network** (Johnny to 23.227.38.65): Johnny knows the destination is outside 10.1.1.0–10.1.1.255, so he ARPs for his **default gateway** (the router), **10.1.1.1**, instead.
- **Gateway** is another word for the router.

### Packet flow through a router
~~~text
Johnny (10.1.1.3) --switch--> Router G0/0 (10.1.1.1) | Router G0/1 --> switch --> coffee server (23.227.38.65)
~~~
1. Johnny's frame: Layer 2 destination = **router's MAC**, Layer 3 destination = **server's IP**. Layer 3 tells the router where the packet should go; Layer 2 tells the switch the next hop.
2. The router receives it on G0/0, looks at Layer 3, and checks its routing table.
3. If it does not know the server's MAC, it ARPs for it on the outgoing network.
4. The router builds a **new frame**: Layer 2 source = router's MAC, Layer 2 destination = server's MAC. **MAC addresses change hop by hop; the IP source and destination stay the same end to end.**
5. The server replies and the process reverses.

### DNS and the web request (preview)
- Typing `networkchuck.coffee` requires **DNS (Domain Name System)** to translate the name into an IP address. Johnny's DNS server was **10.1.1.50**.
- Johnny ARPs for the DNS server, sends the DNS query, receives the IP, then sends an HTTP request through the router.
- ARP results are **cached**, so the host or router does not repeat ARP every time (entries eventually expire).

### Cisco IOS CLI — routing table

| Command | Purpose |
| --- | --- |
| `enable` | Enter privileged EXEC mode |
| `show ip route` | Show the router's routing table ("map" of networks) |
| `show bgp ipv4 unicast` | Shown on an internet router: the huge BGP table of internet routes (routing protocols come later) |

From the video: `10.1.1.0/24` (`/24` is shorthand for 10.1.1.0–10.1.1.255) is **directly connected** via GigabitEthernet0/0, and the coffee network is directly connected via GigabitEthernet0/1.

### Lab takeaways
- In Packet Tracer simulation mode, click a message to inspect Layer 2/Layer 3 headers and see ARP requests and replies.
- Check a PC's **Default Gateway** and **DNS Server** on the Config tab.
- Routers usually need configuration before they route; switches mostly work out of the box.

### Self-check
1. What does ARP do, and to what MAC address is an ARP request sent?
2. When a host wants to reach an IP on a different network, whose MAC address does it ARP for?
3. Which addresses change at each router hop: IP addresses or MAC addresses?
4. What does DNS do?
5. Which command shows a router's routing table?
