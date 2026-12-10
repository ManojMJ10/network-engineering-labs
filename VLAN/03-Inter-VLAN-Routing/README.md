# Lab 03 — Inter-VLAN Routing (Router-on-a-Stick)

**Status:** Lab plan and theory documented; practical evidence pending.

## Objective
Enable communication between HR, FINANCE and IT across two Cisco 2960 switches using a Cisco 2911 router and IEEE 802.1Q subinterfaces.

## Planned addressing
| VLAN | Department | Subnet | Gateway |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | FINANCE | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |

R1 Gi0/0 connects to SW1 Gi0/2; SW1 Gi0/1 connects to SW2 Gi0/1. Both trunks allow VLANs 10,20,30.

## Planned configuration
SW1:
```cisco
configure terminal
interface gi0/2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
end
```
R1:
```cisco
configure terminal
interface gi0/0
 no shutdown
 exit
interface gi0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface gi0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 exit
interface gi0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
```
Configure each PC with its VLAN gateway.

## Packet flow
PC0 (192.168.10.11) sends traffic for PC7 (192.168.20.13) to its default gateway. ARP resolves the next-hop MAC if needed. SW1 tags the frame with VLAN 10. R1 removes the Ethernet encapsulation, selects the connected route through Gi0/0.20, decrements TTL and builds a new frame tagged VLAN 20 using the destination host MAC. SW1 and SW2 forward it to PC7, untagged on the access link. Source and destination IPs remain unchanged during normal routing. ICMP tests reachability; TCP/UDP carry typical application traffic.

## Verification plan
- SW1: `show interfaces trunk`
- R1: `show ip interface brief`, `show ip route`, `show ip arp`
- PC0: `ping 192.168.20.13`, `ping 192.168.30.13`, `tracert 192.168.20.13`
- Simulation: inspect inbound and outbound ICMP PDU details at R1.

## Troubleshooting plan
Shut down Gi0/0.20, test HR-to-Finance failure and same-VLAN Finance connectivity, then restore with `no shutdown` and retest. HR-to-IT should remain operational.

## Evidence
Packet Tracer file, screenshots and actual test results are pending. No successful execution is claimed.
