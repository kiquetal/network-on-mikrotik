# Lab topology

```mermaid
graph LR
  subgraph Home
    PC[Mini PC: Linux VMs per VLAN + local CHR]
    HAP[hAP ax2]
    PC -- trunk, VLANs 10/20/30 --- HAP
    MGMT[Management laptop] -- ether5 mgmt, outside VLANs --- HAP
  end
  HAP -- ether1 WAN --> ISP[Internet]
  ISP --> CHR[AWS CHR + VPC private host]
  HAP -. IPsec IKEv2 / WireGuard .- CHR
```

## Addressing plan (adjust in Module 1)
| Segment | Subnet |
|---|---|
| Management | 192.168.88.0/24 |
| VLAN 10 | 10.10.10.0/24 |
| VLAN 20 | 10.10.20.0/24 |
| VLAN 30 | 10.10.30.0/24 |
| AWS VPC | 172.31.0.0/16 (choose a non-overlapping range) |
| Tunnel | 10.99.0.0/30 |

## Rules
- ether5 stays the management port, never a VLAN member.
- Back up before every lab: `/system backup save name=pre-<module>` and `/export file=pre-<module>`.
