# Module 1: Subnet masks and CIDR

Goal: given any IPv4 address and prefix, find the network, broadcast, host range and host count, and split a block into subnets.

## 1. Reading (from your books)
Ask the tutor for the exact chapters. Provisional: The Illustrated Network (IP addressing), Network Warrior (subnetting sections), RouterOS by Example (addresses).

## 2. Worked example
192.168.10.77/26
- Mask: /26 = 255.255.255.192. Block size = 256 - 192 = 64.
- Network: 192.168.10.64. Broadcast: 192.168.10.127.
- Hosts: .65 to .126 (62 usable = 2^6 - 2).

```mermaid
graph LR
  A["192.168.10.0/24"] --> B["/26 .0-.63"]
  A --> C["/26 .64-.127"]
  A --> D["/26 .128-.191"]
  A --> E["/26 .192-.255"]
```

## 3. Practice (answers are in `answers/01-subnetting-answers.md`; try first)
1. Write 255.255.255.224 as a prefix length.
2. How many usable hosts are in a /27?
3. Network and broadcast of 10.1.5.200/25.
4. Network and broadcast of 172.16.34.9/20.
5. Are 192.168.1.130/26 and 192.168.1.190/26 in the same subnet?
6. Split 10.10.0.0/24 into four equal subnets. List them.
7. Smallest prefix that fits 50 hosts.
8. Smallest prefix that fits 500 hosts.
9. What is the valid host range of 192.168.50.0/30, and what is it typically used for?
10. Does 10.10.10.0/24 overlap with 10.10.10.128/25? Why does that matter for a site-to-site VPN?

## 4. Lab (no router changes)
Fill in the address plan in `labs/topology.md`. Check that the home and AWS ranges do not overlap, and that VLAN subnets are distinct.

## 5. Checkpoint
Score out of 10, record it in `progress.md`. 8 or more: continue to Module 2.
