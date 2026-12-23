# Module 4 — Cabling, Power over Ethernet and Fiber (Lessons 12–14)

| Lesson | Video |
| --- | --- |
| 12 | [forcing my kids to make Ethernet cables // EP 11](https://www.youtube.com/watch?v=y8h5qY3zwic) |
| 13 | [why Power over Ethernet (PoE) is amazing!! // EP 12](https://www.youtube.com/watch?v=MLxgmkRzgIQ) |
| 14 | [fiber optic cables (what you NEED to know) // EP 13](https://www.youtube.com/watch?v=E3DEJ7odWq0) |

---

## Lesson 12 — Ethernet cables (EP 11)

The video says it covers CCNA exam objective **1.3**.

### Why make your own cables
- Pre-made cables come in fixed lengths; custom lengths for in-wall runs are cheaper to make yourself, and damaged connectors can be replaced.

### Supplies
- Ethernet cable — **Cat5e UTP** recommended (minimum Cat5e)
- Crimper (cuts and crimps)
- **RJ45** connectors
- Cable tester (optional but saves headaches)

### Inside the cable
- 8 copper wires = **4 twisted pairs**: orange/white-orange, green/white-green, blue/white-blue, brown/white-brown.
- Data is carried by **changing voltages** on the wires (simplified: e.g., +2.5 V = 1, −2.5 V = 0).
- **Twisting** the pairs reduces **EMI (electromagnetic interference)** and **crosstalk**.
- **UTP** = Unshielded Twisted Pair (jacket only). **STP** = Shielded Twisted Pair (extra shielding) for high-EMI places like factories.
- **Plenum** cable has a jacket rated for air-handling spaces; ordinary jackets can release toxic chemicals if burned.

### Ethernet standards

| Standard | Common name | Speed | Notes |
| --- | --- | --- | --- |
| 10BASE-T (1990) | Ethernet | 10 Mbps | Cat3, 2 pairs used |
| 100BASE-TX (1995) | Fast Ethernet | 100 Mbps | Cat5, 2 pairs used |
| 1000BASE-T | Gigabit Ethernet | 1 Gbps | Cat5e, all 4 pairs; each pair can send and receive simultaneously |
| 10GBASE-T | 10 Gigabit | 10 Gbps | Cat6a |
| 40GBASE-T | 40 Gigabit | 40 Gbps | Cat8 |

- Naming: the number = speed, **T** = twisted pair (copper); notations like LX/SX mean fiber.

### Pinouts: straight-through vs crossover
- An end device (PC, Raspberry Pi) NIC **transmits on pins 1 & 2** and **receives on pins 3 & 6**. A switch does the opposite: receives on 1 & 2, transmits on 3 & 6.

**T568B (straight-through, both ends the same):**

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Color | White-Orange | Orange | White-Green | Blue | White-Blue | Green | White-Brown | Brown |

- **Straight-through** cable: same pinout (T568B) on both ends — used between unlike devices (PC to switch).
- **Crossover** cable: one end T568B, the other **T568A** — crosses 1↔3 and 2↔6. Needed on older standards to connect like devices (PC–PC, switch–switch).
- **Auto MDI-X**: devices detect and swap transmit/receive pins automatically; required by the 1000BASE-T standard, so crossover cables are effectively unnecessary today. **On exams**, if asked which cable connects two switches, the expected answer is still **crossover**.
- Gigabit uses all four pairs; pins 1–2 and 3–6 keep their roles on older standards.

### Distance limit
- Twisted-pair Ethernet is limited to **100 meters**; beyond that the signal degrades and **late collisions** can occur. Use fiber for longer runs.

### Build steps (from the video)
1. Cut the cable cleanly; strip about ½–1 inch of jacket (score lightly, bend to break — don't nick the wires). Remove the plastic rip cord ("grandma hair").
2. Untwist and straighten the wires; arrange in T568B order.
3. Trim to about ½ inch, keeping wires straight.
4. Insert into the RJ45 with the **clip facing down**, white-orange on the left; check colors through the connector; make sure some jacket enters the connector.
5. Crimp firmly so the wires and jacket are clamped.
6. Repeat on the other end with the same order (straight-through).
7. Test: on a cable tester, lights 1–8 should match on both ends (1↔1 … 8↔8).

### Practice question from the video
- **What can cause late collisions on an Ethernet LAN? (choose two)** **Long cable segments** and **duplex mismatch**.

### Self-check
1. Why are the pairs in an Ethernet cable twisted?
2. Write the T568B color order.
3. Which pins does a PC transmit on, and which does it receive on?
4. What is Auto MDI-X?
5. What is the maximum length of a copper Ethernet run?

---

## Lesson 13 — Power over Ethernet (EP 12)

### What and why
- **PoE** delivers **power and data over one Ethernet cable** — used for IP phones, wireless access points, security cameras, other switches, and increasingly small computers, lighting and HVAC.
- Saves running separate power and hiring electricians; devices are easy to move.

### Terms
- **PSE** = Power Sourcing Equipment (e.g., the PoE switch).
- **PD** = Powered Device (phone, AP, camera).

### History and standards

| Standard | Name / type | Power per port | Year | Notes |
| --- | --- | --- | --- | --- |
| Cisco inline power | Cisco proprietary | ~4–6 W | 2000 | Cisco invented it for IP phones; used spare pairs |
| 802.3af | PoE, **Type 1** | 15.4 W | 2003 | First IEEE standard |
| 802.3at | PoE+, **Type 2** | 30 W | 2009 | Most common |
| Cisco UPOE | Cisco proprietary | 60 W | ~2011 | Uses all four pairs |
| 802.3bt | PoE++ / 4PPoE, **Type 3** | 60 W | — | Uses four pairs; can power other switches |
| 802.3bt | **Type 4** | 90 W | ~2018 | Can power laptops (USB-C), lighting, etc. |

- Newer standards are backward compatible with older ones.
- Power is lost over the cable, so the device receives slightly less than the port supplies.

### Active vs passive PoE
- **Active PoE**: PSE and PD **negotiate** power needs using **CDP** (Cisco Discovery Protocol) for Cisco devices or **LLDP** (Link Layer Discovery Protocol) for others.
- **Passive PoE**: always on (often "24 V PoE"); can damage devices not designed for it.

### Power classes and policing
- PDs are grouped into power **classes** (0–4) by how much they draw; e.g., **class 3** draws about 6.49–12.95 W.
- If a PD draws **more power than the port is configured to provide**, a syslog message is issued and the port is **shut down (err-disabled)**.
- The switch has a total **power budget**; if it runs out, devices on some ports won't power up — check `show power inline`.

### Cisco IOS CLI

| Command | Mode | Purpose |
| --- | --- | --- |
| `enable` | User EXEC | Enter privileged EXEC |
| `show power inline` | Privileged EXEC | Show total available, used and remaining PoE watts, and per-port status, power, class and max |
| `power inline police` | Interface configuration | Police power draw; exceeding allocation err-disables the port and logs a message |

Demo output: a switch with **780 W** available, 40 W used by phones drawing ~10 W each (class 3), ports capable of 30 W.

### Practice question from the video
- **`power inline police` configured; PD draws more than allocated. What happens?** **The port enters err-disabled state and a log message appears on the console.**

### Self-check
1. What do PSE and PD stand for?
2. Match 802.3af, 802.3at and 802.3bt to their power levels.
3. Which protocols negotiate PoE power?
4. Why is passive PoE risky?
5. Which command shows PoE usage on a Cisco switch?

---

## Lesson 14 — Fiber optic cables (EP 13)

### Why fiber
- Fiber carries data as **pulses of light** instead of electrical signals.
- **Fast**: light speed (about **31% slower** in glass/plastic than in a vacuum due to refraction); very high bandwidth.
- **Far**: **single-mode** fiber can run up to about **100 km (~60 miles)** with low **attenuation** (signal loss over distance). Copper Ethernet is limited to ~100 m.
- **No EMI**: light produces no electromagnetic field.
- Lightweight.

### Construction
- **Core** — carries the light. **Cladding** (~125 microns) keeps light in the core. Strength members and jacket protect it.
- Light stays in the core by **total internal reflection** at the critical angle.
- **Never bend or kink fiber sharply** — it can break and is hard to repair.

### Multimode vs single-mode

| | Multimode (MMF) | Single-mode (SMF) |
| --- | --- | --- |
| Core size | 50–62.5 microns | 5–9 microns |
| Light path | Bounces/reflects along the core | Travels straight, no bouncing |
| Distance | Shorter (e.g., the video's OM3 cable rated 300 m) | Up to ~100 km |
| Bandwidth | Lower | Higher |
| Core material | Usually plastic (sometimes glass) | Often glass |
| Cost | Cheaper | More expensive |
| Typical use | Inside buildings: floor to floor, switch to switch, IDF to server room, servers to storage | Between buildings/campuses, ISP fiber to homes, long-haul and undersea cables |
| Jacket color (typical) | Aqua or orange | Yellow |

- Multimode grades: **OM1–OM5** (e.g., OM3 = 10 Gbps; OM4 = 40–100 Gbps at reasonable distances, ideally under ~100 m).
- Undersea cables use repeaters powered by copper alongside the fiber.

### Why copper still exists
- Cheaper, easier to manage, nearly everything has RJ45 ports, easy to make cables. Fiber needs specialized splicing skills and equipment, and fiber does not carry PoE.

### Connectors and SFP
- Connectors: **LC** (most common on newer fiber), **SC**, **ST**. Match connectors to the ports; buy pre-made cables with the right ends.
- **Duplex** fiber cable = two strands, one transmit and one receive.
- **SFP (Small Form-factor Pluggable)** = modular port that accepts copper (RJ45) or fiber modules, or direct SFP-to-SFP cables.

### Self-check
1. Give three advantages of fiber over copper.
2. Compare core sizes of multimode and single-mode fiber.
3. Which fiber type is used between buildings over long distances?
4. Name three fiber connector types.
5. What is an SFP port?
