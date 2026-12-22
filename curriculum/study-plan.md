# Weekly study plan

7 weeks, about 2 modules per week (1 hour per module plus reading time).
Do not move to the next week if a checkpoint score is below 8/10.

Books:
- NW = Network Warrior, 2nd Edition (Donahue, 2011), in `docs/`
- IN = The Illustrated Network, 2nd Edition (Goralski, 2017), in `docs/`
- RBE = RouterOS by Example, 1st Edition (Discher, 2011), in `docs/`. Written for RouterOS 5 and the MTCNA syllabus. Use it for RouterOS concepts (menus, WinBox, DHCP, firewall chains, NAT, routes). Do not copy its bridge, wireless or IPsec syntax onto RouterOS 7: the hAP ax² uses bridge VLAN filtering, wifi-qcom and IKEv2, which the book predates. Check every command against MikroTik docs (non-book).

Chapter status:
- **confirmed**: chapter number and title checked against the publisher's table of contents (oreilly.com).
- **verify**: title from memory of the book's structure. Check it against your epub's table of contents and fix the number or title.

## Week 1: foundations (Modules 0 and 1)

| Module | Reading | Status |
|---|---|---|
| 0 Orientation, binary | IN ch. 1 "Protocols and Layers" | confirmed |
| | IN ch. 2 "TCP/IP Protocols and Devices" | confirmed |
| | NW ch. 1 "What Is a Network?" | confirmed |
| 1 Masks and CIDR | IN "IPv4 and IPv6 Addressing", sections "The Network/Host Boundary", "The IPv4 Address", "Subnetting and Supernetting" | title confirmed, number verify |
| | NW: IP subnetting / IP design chapter | verify |

## Week 2: Layer 2 (Modules 2 and 3)

| Module | Reading | Status |
|---|---|---|
| 2 Ethernet, MAC, ARP | IN ch. 3 "Network Link Technologies", sections "The Data Link Layer", "The Evolution of Ethernet" | confirmed |
| | IN "Address Resolution Protocol" chapter | verify |
| | NW ch. 2 "Hubs and Switches" | confirmed |
| | NW ch. 3 "Autonegotiation" (optional) | confirmed |
| 3 Switching and STP | NW ch. 8 "Spanning Tree" (Broadcast Storms, MAC Address Table Instability, How Spanning Tree Works) | confirmed |
| | IN ch. 2, section "Bridges, Routers, and Switches" | confirmed |

## Week 3: router baseline and VLAN theory (Modules 4 and 5)

| Module | Reading | Status |
|---|---|---|
| 4 First boot, baseline | IN ch. 3, section "Wireless LANs and IEEE 802.11" | confirmed |
| | IN "Dynamic Host Configuration Protocol" chapter | verify |
| | Non-book: MikroTik docs, First Time Configuration and WiFi (wifi-qcom) | non-book |
| 5 802.1Q theory | NW ch. 4 "VLANs" | confirmed |
| | NW ch. 5 "Trunking", sections "How Trunks Work", "802.1Q" | confirmed |
| | NW ch. 6 "VLAN Trunking Protocol", section "Dangers of VTP" only (Cisco-specific, optional) | confirmed |

## Week 4: VLANs on the hAP ax² (Modules 6 and 7)

| Module | Reading | Status |
|---|---|---|
| 6 Bridge VLAN filtering | NW ch. 5 "Trunking", re-read "802.1Q" | confirmed |
| | Non-book: MikroTik docs, Bridging and Switching / Bridge VLAN Table | non-book |
| 7 Inter-VLAN, DHCP, firewall | NW "Routing and Routers" chapter | verify |
| | IN "Firewalls" chapter | verify |
| | NW firewall theory chapter | verify |

## Week 5: routing, NAT, MTU (Module 8)

One module this week. It is dense and everything after it depends on it.

| Module | Reading | Status |
|---|---|---|
| 8 Routing, NAT, MTU | IN "Forwarding IP Packets" (or the routing chapter) | verify |
| | IN "IPv4 and IPv6 Headers", fragmentation and MTU parts | verify |
| | IN "Network Address Translation" chapter | verify |
| | NW "Routing and Routers" chapter, re-read | verify |

## Week 6: IPsec (Modules 9 and 10)

| Module | Reading | Status |
|---|---|---|
| 9 IPsec IKEv2, local CHR | IN "IP Security" chapter (IPsec, IKE, ESP) | verify |
| 10 AWS CHR tunnel | IN "IP Security", re-read the key exchange sections | verify |
| | IN cloud / virtualization chapter (2nd edition additions) | verify |
| | Non-book: AWS VPC docs (security groups, source/dest check, route tables) | non-book |

AWS reminder: stop or terminate the CHR instance and release unused Elastic IPs after each session.

## Week 7: WireGuard and overlays (Modules 11 and 12)

| Module | Reading | Status |
|---|---|---|
| 11 WireGuard | Not covered in your books. Non-book: MikroTik docs, WireGuard | non-book |
| 12 GRE/EoIP/VXLAN, capstone | NW "Tunnels" chapter (GRE) | verify |
| | IN data center / overlay chapter (VXLAN) | verify |
| | Non-book: MikroTik docs, VXLAN and EoIP | non-book |

## RouterOS by Example (RBE) readings per week

Chapter names are by topic. Only "First-Time Access" (ch. 1) is confirmed, and only from the 2nd edition's TOC. Fix the numbers from your epub.

| Week | Module | RBE reading | Status | RouterOS 7 caveat |
|---|---|---|---|---|
| 1 | 0 | Ch. 1 "First-Time Access" (WinBox, terminal, default config) | verify edition | WinBox 4 and v7 defaults differ |
| 1 | 0 | Backup and restore / system maintenance sections | verify | `/system backup` and `/export` still apply |
| 1 | 1 | IP addressing chapter (`/ip address`) | verify | same syntax |
| 2 | 3 | Bridging chapter (bridge, ports, STP/RSTP) | verify | concepts only. v7 bridge defaults to RSTP |
| 3 | 4 | DHCP server and client chapter | verify | same menus |
| 3 | 4 | Wireless chapter | verify | skip the syntax: the hAP ax² uses `/interface wifi`, not `/interface wireless` |
| 4 | 6 | VLAN sections | verify | the book uses VLAN interfaces on ports. v7 uses bridge VLAN filtering |
| 4 | 7 | Firewall chapter (filter chains, connection tracking, address lists) | verify | concepts and syntax mostly still apply |
| 5 | 8 | Routing chapter (static routes, distance) | verify | v7 rewrote routing (`/routing table`, new route attributes) |
| 5 | 8 | NAT section (srcnat, masquerade, dstnat) | verify | same syntax |
| 6 | 9, 10 | Tunnels / VPN chapter (IPsec part) | verify | the book predates IKEv2 profiles. Use only for policy and peer concepts |
| 7 | 12 | Tunnels chapter (EoIP, GRE) | verify | EoIP and GRE syntax still apply. VXLAN is not covered |
| 7 | 11 | WireGuard | not covered | RouterOS 7 only. MikroTik docs (non-book) |

## Next steps
- Replace every "verify" with the real chapter number from your epub table of contents (or ask the tutor once the knowledge base search works).
- RBE is in `docs/`, but the knowledge base search returns nothing yet. Once it works, replace the RBE "verify" rows with real chapter numbers.
