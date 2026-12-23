# Module 2 — The OSI and TCP/IP Models (Lessons 4–6)

| Lesson | Video |
| --- | --- |
| 4 | [what is TCP/IP and OSI? // EP 3](https://www.youtube.com/watch?v=CRdL1PcherM) |
| 5 | [REAL LIFE example!! (TCP/IP and OSI layers) // EP 4](https://www.youtube.com/watch?v=3kfO61Mensg) |
| 6 | [how the OSI model works on YouTube (Application and Transport Layers) // EP 5](https://www.youtube.com/watch?v=oIRkXulqJA4) |

---

## Lesson 4 — What is TCP/IP and OSI? (EP 3)

### Why models exist
- In the 1960s computers from different makers could not talk to each other. **ARPANET** (1969, US Department of Defense) was the first network and introduced **packet switching**.
- Vendors such as IBM then built **proprietary** networks that only worked with their own equipment — different "languages" and even different connectors.
- The industry eventually agreed on common **networking models/standards**, so a Microsoft PC can send a photo to an Apple device.

### Two models
- **TCP/IP** — the model actually implemented by computers (the "TCP/IP stack"). Its functions are split into **layers**, each defining protocols/standards (physical: Ethernet cables; network: IP addresses and routers; transport: TCP/UDP and ports; application: e.g., web protocols).
- For CCNA 200-301 you may see the physical layer of TCP/IP split so that layers 1–3 match OSI (physical, data link, network).
- **OSI (Open Systems Interconnect)** shares layers 1–4 but adds **session (5)** and **presentation (6)** above transport, making the application layer **7**. It was expected to win, so engineers kept using OSI layer numbers even after TCP/IP won. Engineers always call the application layer "Layer 7", and refer to problems as "a Layer 1/2/3 issue".

| # | OSI layer | TCP/IP (Cisco view) | Typical concern |
| --- | --- | --- | --- |
| 7 | Application | Application | Application protocols (HTTP, …) |
| 6 | Presentation | Application | Data format, encryption |
| 5 | Session | Application | Starting/maintaining conversations |
| 4 | Transport | Transport | TCP/UDP, port numbers |
| 3 | Network | Network | IP addresses, routers |
| 2 | Data link | Data link | MAC addresses, switches |
| 1 | Physical | Physical | Cables, signals, hubs, repeaters |

### Mnemonics
- Top to bottom: **"All People Seem To Need Data Processing"** (Application, Presentation, Session, Transport, Network, Data link, Physical).
- Bottom to top: **"Please Do Not Throw Sausage Pizza Away"**.

### Practice questions from the video
1. **Which operates primarily at Layer 2?** **Switch.** Router = Layer 3; hub = Layer 1; a WAP works at Layers 1 and 2 but the switch is the Layer 2 answer.
2. **Which operate primarily at the physical layer? (choose two)** **Repeaters and hubs.** Switches and bridges are Layer 2; routers are Layer 3.

### Self-check
1. Why were networking models needed?
2. Which model is actually implemented, and which model's layer numbers do engineers use?
3. Which two OSI layers are folded into the TCP/IP application layer?
4. Recite the OSI layers top-down and bottom-up with a mnemonic.

---

## Lesson 5 — Real-life example: following a packet through the layers (EP 4)

Scenario: Johnny opens `https://networkchuck.coffee` in Packet Tracer (simulation mode, filtered to HTTP/HTTPS so ARP and DNS are hidden).

### Encapsulation, top to bottom (sender)

| Step | Layer | What is added | Resulting unit |
| --- | --- | --- | --- |
| 1 | 7 Application | HTTPS request ("HTTP client sends an HTTP request to the server") | data |
| 2 | (6/5 skipped; usually part of application) | — | — |
| 3 | 4 Transport | TCP, destination port **443** (HTTPS; 80 = HTTP) | **segment** |
| 4 | 3 Network | Source IP 10.1.1.3, destination IP 23.227.38.65 | **packet** |
| 5 | 2 Data link | Source MAC = Johnny, destination MAC = **router**; plus a trailer | **frame** |
| 6 | 1 Physical | Frame sent as signals on the Ethernet cable | bits |

- **Encapsulation** = wrapping data in each layer's header (the "letter inside envelopes" analogy). The receiving side does the reverse, **de-encapsulation**.
- TCP is **reliable** (lost data can be resent); UDP is **faster** but not reliable.

### Along the path
1. **Switch**: sees only Layers 1–2, looks up the destination MAC in its CAM table, forwards out the router's port (Fa0/6 in the demo).
2. **Router**: checks the frame is for its MAC, de-encapsulates to Layer 3, looks up the destination IP in its routing table, learns the server's MAC with **ARP**, and re-encapsulates with a **new Layer 2 header** (source = router MAC, destination = server MAC).
3. **Second switch**: forwards the frame to the server's port (Fa0/1).
4. **Server**: de-encapsulates Layer 2, then 3, then 4 (TCP, port 443), up to the application layer, processes the request, and encapsulates the response back to Johnny.

### Practice questions from the video
1. **Application-layer functions of the OSI model (choose three):** answers were A, C and E. Eliminate "managing logical and physical addressing" (Layer 2) and "ensuring error-free data delivery" (transport/TCP). The odd option left out belonged to the **presentation layer** in OSI, though in TCP/IP layers 5–7 are combined.
2. **Which relies on a three-way handshake for connection-oriented reliable transfer?** **TCP.** (ARP maps IP to MAC; DNS maps names to IPs; RARP is reverse ARP; UDP is not reliable.)

### Self-check
1. Name the data unit at Layers 4, 3 and 2.
2. What is encapsulation?
3. Which header does a router rewrite when forwarding: Layer 2 or Layer 3?
4. What port does HTTPS use?

---

## Lesson 6 — Upper layers: Application, Presentation, Session, Transport (EP 5)

Scenario: Johnny watches a YouTube video; traffic is captured with **Wireshark**.

### Upper layers

| Layer | Role | Examples from the video |
| --- | --- | --- |
| 7 Application | Portal/interface between a program that needs the network (browser, online game) and the network; e.g., an HTTP GET request | Web browser |
| 6 Presentation | Makes data "presentable": **data format** (HTML, XML, JPG, PDF) and **encryption** (SSL) | — |
| 5 Session | Opens, maintains and tears down the conversation between applications; handles authentication; manages multiple sessions | L2TP (VPNs), RTCP, H.245 (video calls), SOCKS proxies |

### Transport layer: TCP vs UDP

| | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| --- | --- | --- |
| Reliability | Reliable — acknowledgements; resends if no confirmation | Unreliable — just sends |
| Connection | Connection-oriented; **three-way handshake**: SYN, SYN-ACK, ACK | Connectionless |
| Speed | Slower overhead | Faster |
| Use | Web pages, files, most non-real-time traffic | Real-time: video streaming, live streams, online gaming |

- YouTube uses **both**: TCP for the web page (HTML, menus, thumbnails), then UDP for the video stream. For real-time media, retransmitting a missed piece is useless because it arrives too late.

### Ports
- **Ports** let one server run many services. Destination port **443** = HTTPS.
- Ports mentioned: **21** FTP, **22** SSH, **23** Telnet, **25** SMTP, **80** HTTP, **443** HTTPS, **3389** RDP.
- Ports range from **0 to 65,535**; **0–1023** are the well-known ports.
- The client picks a temporary **ephemeral** source port (e.g., 57095) so returning traffic reaches the right application when many are open.

### Application protocols and their transport (Boson drag-and-drop)

| Protocol | Transport |
| --- | --- |
| DNS | TCP **and** UDP |
| DHCP | UDP |
| FTP | TCP |
| HTTP | TCP |
| SMTP | TCP |
| SNMP | UDP |
| TFTP | UDP (port **69**) |

### Self-check
1. Which layer handles data formats and encryption in OSI?
2. List the three steps of the TCP three-way handshake.
3. Why does streaming video prefer UDP over TCP?
4. What is an ephemeral port?
5. Which port does TFTP use, and over which transport protocol?
