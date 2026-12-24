# My CCNA Journey

I'm a self-taught networking student working toward the Cisco CCNA (200-301). This page tracks how I started, what I've built and broken along the way, and where I'm going next.

**Status, December 2026:** around Day 47 of 63 in Jeremy's IT Lab, aiming to sit the exam at the end of January 2027.

## How I started

My earliest notes are from February 2026, on Ethernet cable standards. From there I worked through the OSI and TCP/IP models, IPv4 headers, subnetting and switching.

My main resources:

- **[Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab)** for the course videos and labs
- **[Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer)** for building and breaking networks
- **[Anki](https://apps.ankiweb.net)** for daily flashcards
- **Notion** for my notes, some of them written up with help from Claude
- **A physical home lab** for the problems a simulator doesn't give you

## How I study

- Keep videos, flashcards and labs in separate sessions
- Lab each topic, and don't move on until it works
- Rebuild older labs from memory to check that I really know them
- Write down what broke, why, and how I found it

## Topics covered so far

| Area | Topics |
| --- | --- |
| Fundamentals | OSI and TCP/IP, Ethernet cabling, IPv4, IPv6, subnetting, Wireshark captures |
| Switching | VLANs, 802.1Q trunking, STP and Rapid PVST+, EtherChannel, voice VLANs, PoE |
| Routing | Static routes, RIP, EIGRP, OSPF, router-on-a-stick, first hop redundancy |
| Services | DHCP, NAT/PAT, NTP, Syslog, SNMP, FTP/TFTP, SSH, QoS |
| Security | Standard and extended ACLs, port security |

## The labs

### TechCore Inc.: a multi-site network in Packet Tracer

My biggest lab is a fictional company with a headquarters, a branch office and an ISP connection. It brings VLANs, trunking, router-on-a-stick, STP, EtherChannel, OSPF, DHCP and PAT together in one network.

Most of what I learned came from fixing it:

| What broke | What it turned out to be |
| --- | --- |
| **NAT table stayed empty** | Three problems in a row: no default route, `default-information originate` under the wrong OSPF process, and interfaces not marked inside or outside |
| **EtherChannel wouldn't bundle** | Allowed VLAN lists and native VLANs didn't match, and one port was missing its `channel-group` command |
| **The wrong switch became STP root** | I set the secondary root before the primary, so its lower priority won the election |
| **A switch uplink shut itself down** | I put BPDU Guard on a trunk port. It did its job, on the wrong port |
| **A PC got a 169.254.x.x address** | It was plugged into a trunk port, so its DHCP requests landed in the native VLAN, which had no pool |

### Other Packet Tracer labs

- **OSPF troubleshooting:** a five-router topology with mismatched hello and dead timers, missing network statements and a missing default route
- **IOS upgrade:** moving images to routers over TFTP and FTP, changing the boot image and checking the result
- **Voice VLAN:** phones and PCs sharing switch ports, with a router-on-a-stick routing between VLANs
- **Syslog and SNMP:** sending logs to a server, and querying a router from a MIB browser

### Home lab

- **Cisco Catalyst 2960-C** switch, managed over SSH
- **TP-Link Archer A7** running OpenWrt, routing between VLANs over an 802.1Q trunk
- **Lenovo ThinkCentre M600** running OpenMediaVault as a NAS, on its own server VLAN
- **Ubuntu Server VM** running Samba, Cockpit and Docker

Real hardware taught me things Packet Tracer didn't. An older switch needs legacy SSH options before a modern client will connect, and a bad cable can hold a gigabit port at 100 Mbps.

## What I've learned about troubleshooting

1. **Check which port a device is really on.** `show cdp neighbors` and `show interfaces status` have saved me from fixing the wrong thing.
2. **A successful ping only proves ICMP works.** NTP still failed on a switch that could ping its server.
3. **Work through the layers in order.** With NAT, I had to fix routing before I could see the real NAT problem.
4. **Check the routing table early.** A missing default route has caught me more than once.

## Where I'm going

- [ ] Finish the course: security, wireless, network architectures and automation
- [ ] Take three full-length practice exams
- [ ] Rebuild the core labs from memory
- [ ] Pass the CCNA
- [ ] Start work as an entry-level network engineer or network administrator

I'll keep updating this page as I go.
