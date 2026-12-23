# Cisco IOS CLI Cheat Sheet

Commands shown or used in NetworkChuck's FREE CCNA 200-301 course, grouped by device and mode. Square brackets show the prompt for each mode.

## CLI modes

| Mode | Prompt | How to enter | How to leave |
| --- | --- | --- | --- |
| User EXEC | `Switch>` | Log in / press Enter | — |
| Privileged EXEC | `Switch#` | `enable` | `disable` |
| Global configuration | `Switch(config)#` | `configure terminal` (shortcut `conf t` / `comp t`) | `exit` / `end` |
| Interface configuration | `Switch(config-if)#` | `interface <type><number>` (e.g., `interface fa0/1`, `interface gi4/0/39`) | `exit` |
| VLAN configuration | `Switch(config-vlan)#` | `vlan <id>` | `exit` |

## Verification (show) commands

| Command | Device | Lesson | Purpose |
| --- | --- | --- | --- |
| `show mac address-table` | Switch | 2 | CAM table: learned MAC addresses and their ports |
| `show ip route` | Router | 3 | Routing table (directly connected networks marked) |
| `show bgp ipv4 unicast` | Router | 3 | BGP table on an internet router (demo of internet scale) |
| `show power inline` | Switch | 13 | PoE budget: available / used / remaining watts; per-port power, class, max |
| `show ip interface brief` | Switch/Router | 15 | Interface status summary (up/down, administratively down) |
| `show ip interface brief \| include down` | Switch | 15 | Filter to interfaces that are down |
| `show vlan brief` | Switch | 15 | VLANs and the ports assigned to them |
| `show running-config interface <if>` | Switch | 15 | Running configuration of one interface |
| `show interfaces <if> status` | Switch | 15 | Port status (e.g., connected, err-disabled) |
| `show port-security` | Switch | 15 | Port-security summary per secured port |
| `show port-security address` | Switch | 15 | Secure MAC addresses (static or sticky) |
| `show port-security interface <if>` | Switch | 15 | Per-port security status (Secure-up / Secure-shutdown) |

## Interface basics

| Command | Purpose |
| --- | --- |
| `shutdown` (or `shut`) | Administratively disable an interface |
| `no shutdown` (or `no shut`) | Enable an interface |
| `switchport mode access` | Force a port to access mode (vs trunk) |
| `switchport access vlan <id>` | Assign an access port to a VLAN |

## VLANs and black-hole VLAN (Lesson 15)

~~~text
Switch# show vlan brief
Switch# configure terminal
Switch(config)# vlan 666
Switch(config-vlan)# exit
Switch(config)# interface fa0/10
Switch(config-if)# switchport access vlan 666
Switch(config-if)# shutdown
~~~

## Port security (Lesson 15)

~~~text
Switch(config)# interface gi4/0/39
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# switchport port-security violation shutdown
~~~

| Option | Meaning |
| --- | --- |
| `mac-address <mac>` | Statically allow a specific MAC |
| `mac-address sticky` | Learn and keep the first MAC(s) seen |
| `maximum <n>` | Allowed MAC count (default 1; 2 for IP phone + PC) |
| `violation shutdown` | Default: err-disable the port, send SNMP message |
| `violation restrict` | Keep port up, drop violating traffic, send SNMP message |
| `violation protect` | Keep port up, drop violating traffic, no SNMP message |

Recover an err-disabled port: `shutdown` then `no shutdown` on the interface.

## Power over Ethernet (Lesson 13)

| Command | Mode | Purpose |
| --- | --- | --- |
| `show power inline` | Privileged EXEC | PoE usage and per-port details |
| `power inline police` | Interface configuration | Shut (err-disable) the port and log a message if the PD draws more than allocated |

## Host / endpoint commands

| Command | OS | Purpose |
| --- | --- | --- |
| `ping <ip>` | Windows / macOS / Linux / Packet Tracer PC | Test reachability |
| `ping 127.0.0.1` | Any | Test the local TCP/IP stack (loopback) |
| `ipconfig` | Windows | Show IP address, subnet mask, default gateway |
| `ifconfig` | Linux / macOS | Show interface IP configuration |
| `ssh <user>@<switch-ip>` | Any | Log in to a switch remotely (Lesson 15) |
| `nmap -sT <ip>` | Linux | TCP connect port scan of your own network (Lesson 10) |
| `nmap --script vuln <ip>` | Linux | Vulnerability script scan of your own network (Lesson 10) |

## Packet Tracer tips
- **Simulation mode** steps through frames/packets; **Real Time** runs normally.
- Click a PDU (envelope) to view Layer 2/3/4 headers.
- PC: Desktop → Command Prompt for ping; Desktop → Web Browser for HTTP(S); Config tab for default gateway and DNS.
- Switch/router: CLI tab for IOS commands.
