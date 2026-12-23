# Module 5 — Switch Port Security (Lesson 15)

| Lesson | Video |
| --- | --- |
| 15 | [you NEED to learn Port Security…….RIGHT NOW!! // EP 14](https://www.youtube.com/watch?v=0W4JZIWtjLQ) |

> The video frames attacks as a reason to secure ports and says it is for educational purposes only — only test networks you own or are authorized to test. The notes below focus on the **defensive configuration**.

---

## Lesson 15 — Port security (EP 14)

### The threat
- Exposed Ethernet jacks (offices, airports, lobbies) let anyone plug in a device. The video demonstrates a small drop device (a Hak5 Shark Jack) that plugs into a live port, gets an address via **DHCP**, learns the subnet mask, gateway and DNS, and then scans the network (e.g., with Nmap).
- For such a device to succeed, the port must be **up**, a **DHCP server** must be reachable, and it must be able to **reach other hosts**. Defenses remove these conditions.

### Defense 1 — Shut down unused ports
~~~text
Switch# show ip interface brief | include down
Switch# configure terminal
Switch(config)# interface fa0/1
Switch(config-if)# shutdown
~~~
- The port becomes **administratively down** and cannot come up when something is plugged in.
- Re-enable with `no shutdown`.
- On UniFi, set the unused port's profile to **Disabled**.

### Defense 2 — Black-hole VLAN for unused ports
- If unused ports must stay available, put them in a **black-hole VLAN**: a VLAN with no DHCP, no default gateway, connected to nothing.
- A **VLAN (Virtual LAN)** is like "a switch inside a switch" — a separate logical network. By default all ports are in **VLAN 1**.
~~~text
Switch# show vlan brief
Switch# configure terminal
Switch(config)# vlan 666
Switch(config-vlan)# exit
Switch(config)# interface fa0/10
Switch(config-if)# switchport access vlan 666
Switch(config-if)# interface fa0/11
Switch(config-if)# switchport access vlan 666
Switch(config-if)# interface fa0/12
Switch(config-if)# switchport access vlan 666
Switch# show vlan brief
~~~
- If switches are connected by a **trunk**, make sure the black-hole VLAN is not carried across it.
- UniFi equivalent: create a network named e.g. "black hole", set VLAN ID 666, disable DHCP, enable device isolation, assign the ports.
- Best practice from the video: **put unused ports in a black hole and shut them down** (double protection).

### Defense 3 — Port security on used ports
Problem: an attacker can unplug a legitimate device and plug in their own. **Port security** allows only specific MAC addresses on a port.

Configuration on the video's switch (interface Gi4/0/39):
~~~text
Switch(config)# interface gi4/0/39
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# switchport port-security violation shutdown
~~~

| Step | Command | Notes |
| --- | --- | --- |
| Set access mode | `switchport mode access` | Ports can be access or trunk; hard-code access for end devices |
| Enable | `switchport port-security` | Turns on port security |
| Max MACs | `switchport port-security maximum <n>` | Default 1. Use 2 when an IP phone and a PC share one port (PC plugs into the phone) |
| Allowed MAC | `switchport port-security mac-address <mac>` | Static, manually entered MAC |
| Sticky | `switchport port-security mac-address sticky` | Learns the first MAC seen and saves it as allowed |
| Violation action | `switchport port-security violation {shutdown \| restrict \| protect}` | See table below |

Violation modes:

| Mode | Port stays up? | Drops violating traffic? | SNMP message? |
| --- | --- | --- | --- |
| **shutdown** (default) | No — port goes **err-disabled** | Yes | Yes |
| **restrict** | Yes | Yes | Yes |
| **protect** | Yes | Yes | No |

### Verification
| Command | Purpose |
| --- | --- |
| `show port-security` | Ports with port security, max/current MACs, violation count, violation mode |
| `show port-security address` | Secure MAC addresses, including sticky-learned ones |
| `show port-security interface gi4/0/39` | Per-port status (look for **Secure-up**; after a violation **Secure-shutdown**) |
| `show interfaces gi4/0/39 status` | Shows **err-disabled** after a violation |
| `show running-config interface gi4/0/39` | Current interface configuration |

### Recovering an err-disabled port
After a violation in shutdown mode the port stays down even when the legitimate device is reconnected. Shut it and bring it back up:
~~~text
Switch(config)# interface gi4/0/39
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
~~~

### Other platforms and advanced options
- UniFi offers a **MAC ID filter / allow list** per port (manual MACs; no sticky option mentioned).
- More advanced enterprise options: **802.1X** (user logs in with credentials to use the port), **certificate-based** authentication, and **Cisco ISE** (profiles devices and decides access).

### Lab takeaways
- Labs referenced: Boson NetSim "Enhanced Switch Security" labs and a "Troubleshooting Port Security" lab, plus a Packet Tracer port-security lab linked with the video.

### Self-check
1. What three things does a rogue drop device typically need from an open port?
2. What does "administratively down" mean?
3. What is a black-hole VLAN?
4. Why might you set `switchport port-security maximum 2`?
5. Compare the shutdown, restrict and protect violation modes.
6. How do you recover a port that is err-disabled after a port-security violation?
