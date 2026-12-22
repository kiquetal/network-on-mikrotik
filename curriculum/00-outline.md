# Curriculum outline

Self-paced, about 1 hour per module. Each module follows: reading, questions, diagram, lab, checkpoint, recap.
Reading assignments come from `reading-map.md`. Replace the provisional entries with real chapter titles once your books are in `docs/`.

| # | Module | Goal | Prerequisites | Lab | Checkpoint |
|---|---|---|---|---|---|
| 0 | Orientation, binary, lab habits | Convert binary/decimal, know the lab topology and safety habits | none | Connect to the router, take a backup | Backup file exists |
| 1 | Subnet masks and CIDR | Compute network, broadcast, host range, and split subnets | 0 | Plan the lab address scheme | 10 subnetting questions |
| 2 | Ethernet, MAC, ARP, broadcast domains | Explain how a frame gets from A to B on one segment | 1 | Watch ARP with `/tool sniffer` or tcpdump | Predict ARP table contents |
| 3 | Switching and STP | Explain MAC learning, loops, and STP roles | 2 | Inspect bridge host table and STP state | Identify root bridge in a diagram |
| 4 | hAP ax² first boot and baseline | Reset, update, secure, WAN/LAN, bridge, DHCP, Wi-Fi (country Brazil), management port | 1 to 3 | Baseline config | `/ip address print`, ping 1.1.1.1 |
| 5 | 802.1Q VLAN theory | Explain tags, PVID, access vs trunk | 3, 4 | Capture a tagged frame on the mini PC | Draw a tagged frame |
| 6 | Bridge VLAN filtering lab | Configure `/interface bridge vlan`, check offload (H flag) | 5 | 2 to 3 VLANs, VM clients | Same-VLAN ping works, tags seen in tcpdump |
| 7 | Inter-VLAN routing, DHCP, firewall | Route and isolate VLANs | 6 | VLAN interfaces, DHCP per VLAN, forward rules | Cross-VLAN blocked as designed |
| 8 | Routing, NAT, MTU for VPN | Predict packet paths, bypass NAT for tunnel traffic | 7 | Static routes, traceroute, torch | Trace a packet through firewall and NAT |
| 9 | IPsec IKEv2 with local CHR | Build a site-to-site tunnel locally | 8 | hAP ax² to CHR VM on mini PC | Ping across tunnel, SA installed |
| 10 | AWS CHR tunnel | Run the tunnel to AWS safely and cheaply | 9 | CHR AMI, SG UDP 500/4500, EIP, source/dest check, VPC routes | Reach private VPC host from a VLAN |
| 11 | WireGuard site-to-site | Same tunnel with WireGuard, compare | 10 | Keys, peers, allowed-address, keepalive | Handshake and ping, comparison table |
| 12 | GRE/EoIP/VXLAN and capstone | Extend L2 over L3, then integrate everything | 11 | VXLAN VNI over the tunnel, injected fault | Same VLAN across home and AWS |

## Notes
- Verify during the labs: bridge hardware offload on hAP ax², CHR AMI licensing and cost, VXLAN support in your RouterOS version.
- Lab topology: see `labs/topology.md`.
