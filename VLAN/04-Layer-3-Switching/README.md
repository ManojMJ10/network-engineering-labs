# Lab 04 — Layer 3 Switching (SVI)

**Status:** Core routing verified from screenshots; binary assets and remaining tests pending.

## Topology
Cisco 3560 MLS1 and Cisco 2960 SW2, nine PCs, no external router. Gi0/1 trunk uses 802.1Q, native VLAN 1, VLANs 10,20,30 allowed and forwarding.

| VLAN | Department | MLS1 access ports | Gateway |
|---|---|---|---|
| 10 | HR | Fa0/1–2 | 192.168.10.1/24 |
| 20 | FINANCE | Fa0/3–4 | 192.168.20.1/24 |
| 30 | IT | Fa0/5–6 | 192.168.30.1/24 |

## Configuration reference (not a captured full running configuration)
```cisco
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
```

## Verified results
Three connected /24 routes via Vlan10, Vlan20 and Vlan30. ARP entries for all three gateways and hosts 192.168.10.11, 192.168.20.13 and 192.168.30.13. Fa0/1–6 up/up. Pings to 192.168.10.13, 192.168.20.13 and 192.168.30.13 each received 4/4 replies, zero loss, TTL 128,127,127 respectively. Source PC not visible. TTL difference consistent with one routing hop assuming initial TTL 128.

## Evidence pending
Explicit SVI running configuration and up/up display, ip routing command, before-routing failure, traceroute and troubleshooting failure/recovery. Packet Tracer file supplied but not independently executed.

## Screenshot manifest (upload pending)
- `screenshots/01-network-topology.png`
- `screenshots/02-vlan-configuration.png`
- `screenshots/03-trunk-verification.png`
- `screenshots/04-access-port-configuration.png`
- `screenshots/05-same-vlan-successful-ping.png`
- `screenshots/06-finance-successful-ping.png`
- `screenshots/07-physical-interface-status.png`
- `screenshots/08-routing-table.png`
- `screenshots/09-arp-table.png`
- `screenshots/10-it-successful-ping.png`

Packet Tracer file: `04-Layer-3-Switching.pkt` (upload pending).
