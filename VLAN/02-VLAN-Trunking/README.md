# Lab 02 — VLAN Trunking

## Objective
Extend HR (10), FINANCE (20), and IT (30) VLANs across two Cisco 2960 switches using an 802.1Q trunk.

## Verified configuration
Gi0/1 on both switches is trunking, native VLAN 1, with VLANs 10,20,30 allowed, active and forwarding. SW2 access ports Fa0/1, Fa0/2 and Fa0/3 belong to VLANs 10,20 and 30 respectively.

## Verification commands
```cisco
show vlan brief
show interfaces trunk
show mac address-table
```

## Results
Ping to 192.168.10.13 succeeded (4/4). Ping to 192.168.20.13 failed (0/4); source and fault state are not shown. Pre-trunk failure, other departmental success tests, MAC table, fault isolation and recovery evidence remain pending.

## Project files
The Packet Tracer file and six screenshots are prepared separately and pending upload. The Packet Tracer file has not been executed during documentation review.
