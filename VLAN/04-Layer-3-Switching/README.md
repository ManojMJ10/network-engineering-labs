# Lab 04 — Layer 3 Switching (SVI)

This lab demonstrates inter-VLAN routing using a Cisco 3560 multilayer switch instead of an external router.

## Topics covered
- Layer 2 vs. Layer 3 switching
- Switched Virtual Interfaces (SVIs)
- VLAN access ports and 802.1Q trunking
- Enabling IP routing and configuring default gateways
- Routing tables, ARP and connectivity verification

## Network topology
![Network topology](01-network-topology.png)

| VLAN | Department | Default gateway |
|---|---|---|
| 10 | HR | 192.168.10.1/24 |
| 20 | FINANCE | 192.168.20.1/24 |
| 30 | IT | 192.168.30.1/24 |

## Key commands
`interface vlan`, `ip routing`, `show vlan brief`, `show interfaces trunk`, `show ip route`, `show ip arp`, `ping`.

## Result
All three VLAN networks appear in the routing table. Connectivity tests to HR, Finance and IT hosts returned zero packet loss.

[Packet Tracer project](04-Layer-3-Switching.pkt)
