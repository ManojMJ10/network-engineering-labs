# 01 — VLAN Fundamentals

## Objective
Segment a six-PC office LAN into three Layer 2 VLANs using a Cisco switch in Packet Tracer.

| VLAN | Department | Access ports |
|---|---|---|
| 10 | HR | Fa0/1–2 |
| 20 | FINANCE | Fa0/3–4 |
| 30 | IT | Fa0/5–6 |

## Verification
- `show vlan brief`: all three VLANs active with the expected ports.
- `show interfaces fa0/1 switchport` and `show interfaces fa0/2 switchport`: static access mode, VLAN 10.
- PC0 ping to 192.168.10.12: 4/4 replies.
- PC0 ping to 192.168.20.12: 0/4 replies, expected without inter-VLAN routing. This alone does not establish Layer 2 isolation.
- Simulation: traffic observed from PC0 via the switch to PC1.
- `show mac address-table`: six dynamic entries, two per VLAN.

## Configuration
```text
enable
configure terminal
hostname SW1
vlan 10
 name HR
vlan 20
 name FINANCE
vlan 30
 name IT
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
interface range fa0/5 - 6
 switchport mode access
 switchport access vlan 30
end
copy running-config startup-config
```

## Lab screenshots

### Network topology

![Network topology](./topology.png)

### VLAN membership

![VLAN membership](./vlan-brief.png)

### Fa0/1 access port

![Fa0/1 access port](./fa0-1-switchport.png)

### Fa0/2 access port

![Fa0/2 access port](./fa0-2-switchport.png)

### Successful same-VLAN ping

![Successful same-VLAN ping](./same-vlan-ping.png)

### Cross-VLAN ping without routing

![Cross-VLAN ping without routing](./cross-vlan-ping.png)

### Packet simulation

![Packet simulation](./simulation.png)

### MAC address table

![MAC address table](./mac-address-table.png)

## Assets
All eight screenshots are stored alongside this README. The original Packet Tracer file is not yet present in this project directory. Results are based on screenshots, not independent execution of the Packet Tracer file.
