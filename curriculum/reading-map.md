# Reading map

STATUS: PROVISIONAL. Topics are listed per book, not chapter numbers, because the books are not in `docs/` yet.
Once they are, ask the tutor: "Build the real reading map from the table of contents of my books" and it will replace this file's entries with exact chapters.

Books:
- NW = Network Warrior (Donahue)
- IN = The Illustrated Network (Goralski)
- RBE = RouterOS by Example (Discher)

| Module | Primary (theory) | Hands-on (syntax) |
|---|---|---|
| 0 Orientation | IN: introductory chapters on networks and addressing | RBE: getting started, WinBox, terminal, backups |
| 1 Masks and CIDR | IN: IP addressing | NW: IP/subnetting sections; RBE: addresses |
| 2 Ethernet, MAC, ARP | IN: Ethernet, ARP | NW: Ethernet and switching basics |
| 3 Switching and STP | NW: switching, STP | RBE: bridging |
| 4 First boot, baseline | RBE: initial config, DHCP, firewall basics | MikroTik docs (non-book) for wifi-qcom |
| 5 802.1Q theory | NW: VLANs and trunking | IN: Ethernet/VLAN sections |
| 6 Bridge VLAN filtering | RBE: bridge VLAN filtering | MikroTik docs (non-book) for offload on hAP ax² |
| 7 Inter-VLAN, DHCP, firewall | NW: routing between VLANs | RBE: DHCP, firewall |
| 8 Routing, NAT, MTU | IN: IP routing, MTU; NW: routing, NAT | RBE: routing, NAT, firewall |
| 9 IPsec IKEv2 | IN: IPsec and VPN | RBE: IPsec |
| 10 AWS CHR tunnel | IN: IPsec, VPN | RBE: IPsec; AWS docs (non-book) |
| 11 WireGuard | (likely not in books) | RBE if covered; MikroTik docs (non-book) |
| 12 GRE/EoIP/VXLAN | IN: tunneling/overlay topics | RBE: tunnels; MikroTik docs (non-book) for VXLAN |

Every book appears at least once above. Anything marked non-book must be labeled as such by the tutor.
