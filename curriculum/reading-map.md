# Reading map (tutor reference)

**Learner: you don't need this file. Follow `study-plan.md`.** It has the same chapters, in weekly order.

This file is the per-module lookup the tutor uses. When a chapter number changes, update both files.

Books (all in `docs/`):
- NW = Network Warrior, 2nd Edition (Donahue, 2011)
- IN = The Illustrated Network, 2nd Edition (Goralski, 2017)
- RBE = RouterOS by Example, 1st Edition (Discher, 2011, RouterOS 5)

Status:
- **C** = confirmed: chapter number and title checked against the publisher's table of contents.
- **V** = verify: title from memory or by topic. Check the number against your epub's table of contents and fix it here.
- **NB** = non-book source. The tutor labels it as such.

| Module | NW | IN | RBE | Non-book |
|---|---|---|---|---|
| 0 Orientation, binary | ch. 1 "What Is a Network?" (C) | ch. 1 "Protocols and Layers" (C); ch. 2 "TCP/IP Protocols and Devices" (C) | ch. 1 "First-Time Access" (V, 1st ed.); backup / system maintenance sections (V) | |
| 1 Masks and CIDR | IP subnetting / IP design chapter (V) | "IPv4 and IPv6 Addressing": "The Network/Host Boundary", "The IPv4 Address", "Subnetting and Supernetting" (title C, number V) | IP addressing chapter, `/ip address` (V) | |
| 2 Ethernet, MAC, ARP | ch. 2 "Hubs and Switches" (C); ch. 3 "Autonegotiation", optional (C) | ch. 3 "Network Link Technologies": "The Data Link Layer", "The Evolution of Ethernet" (C); "Address Resolution Protocol" chapter (V) | | |
| 3 Switching and STP | ch. 8 "Spanning Tree": "Broadcast Storms", "MAC Address Table Instability", "How Spanning Tree Works" (C) | ch. 2, section "Bridges, Routers, and Switches" (C) | Bridging chapter: bridge, ports, STP/RSTP (V, concepts only) | |
| 4 First boot, baseline | | ch. 3, section "Wireless LANs and IEEE 802.11" (C); "Dynamic Host Configuration Protocol" chapter (V) | DHCP server and client chapter (V); Wireless chapter (V, concepts only, no `/interface wireless` syntax) | MikroTik docs: First Time Configuration, WiFi (wifi-qcom) |
| 5 802.1Q theory | ch. 4 "VLANs" (C); ch. 5 "Trunking": "How Trunks Work", "802.1Q" (C); ch. 6 "VLAN Trunking Protocol": "Dangers of VTP", optional (C) | | | |
| 6 Bridge VLAN filtering | ch. 5 "Trunking", re-read "802.1Q" (C) | | VLAN sections (V, old VLAN-interface model, not bridge VLAN filtering) | MikroTik docs: Bridging and Switching, Bridge VLAN Table |
| 7 Inter-VLAN, DHCP, firewall | "Routing and Routers" chapter (V); firewall theory chapter (V) | "Firewalls" chapter (V) | Firewall chapter: filter chains, connection tracking, address lists (V) | |
| 8 Routing, NAT, MTU | "Routing and Routers" chapter, re-read (V) | "Forwarding IP Packets" / routing chapter (V); "IPv4 and IPv6 Headers", fragmentation and MTU (V); "Network Address Translation" chapter (V) | Routing chapter: static routes, distance (V, v7 rewrote routing); NAT section: srcnat, masquerade, dstnat (V) | |
| 9 IPsec IKEv2, local CHR | | "IP Security" chapter: IPsec, IKE, ESP (V) | Tunnels / VPN chapter, IPsec part (V, predates IKEv2 profiles) | MikroTik docs: IPsec (IKEv2) |
| 10 AWS CHR tunnel | | "IP Security", re-read key exchange (V); cloud / virtualization chapter (V) | Tunnels / VPN chapter, IPsec part, re-read (V) | AWS VPC docs: security groups, source/dest check, route tables |
| 11 WireGuard | not covered | not covered | not covered | MikroTik docs: WireGuard |
| 12 GRE/EoIP/VXLAN | "Tunnels" chapter, GRE (V) | data center / overlay chapter, VXLAN (V) | Tunnels chapter: EoIP, GRE (V, VXLAN not covered) | MikroTik docs: VXLAN, EoIP |

## Fixing the "V" entries
The knowledge base search returns nothing yet, so the tutor can't read the epubs. To fix the numbers, open each epub's table of contents (or paste it to the tutor) and replace each V with the chapter number, then change V to C.
