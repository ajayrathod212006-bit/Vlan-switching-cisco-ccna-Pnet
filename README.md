# Vlan-switching-cisco-ccna-Pnet
Basic Pnet VLAN lab topology with a Cisco C3725 router, an IOL Layer 2 switch, and three VPCS hosts for practicing VLAN creation and port assignment.

Nodes (5): 1 Router (VLAN : 192.168.10.1), 1 L2 Switch (R2), 3 VPCS (VLAN : 192.168.10.2, .3, .4)

Connections:
VLAN : 192.168.10.1 (fa0/0) ↔ R2 (e0/3)
R2 (e0/0) ↔ VLAN : 192.168.10.2 (eth0)
R2 (e0/1) ↔ VLAN : 192.168.10.3 (eth0)
R2 (e0/2) ↔ VLAN : 192.168.10.4 (eth0)

IP Labels / Naming: Gateway 192.168.10.1, hosts 192.168.10.2–.4
