# VLAN-ccna-Network
Enterprise VLAN lab using Cisco Packet Tracer. Network divided into HR, Sales, Call Center, and Accounting VLANs with proper subnetting, gateways, and DNS. Router-on-a-Stick enables inter-VLAN routing. Static IPs and ping tests confirm connectivity across departments
This project demonstrates an Enterprise VLAN Network designed and simulated using Cisco Packet Tracer. The topology is divided into four departments, each isolated in its own VLAN for security and management purposes:

VLAN 10 (HR) – Network: 192.168.10.0/29

VLAN 20 (Sales) – Network: 192.168.20.0/28

VLAN 30 (Call Center) – Network: 192.168.30.0/29

VLAN 40 (Accounting) – Network: 192.168.40.0/29

Each VLAN contains PCs and printers connected to departmental switches, which are linked to a central switch. The central switch connects to Router0 using a trunk port, enabling Router-on-a-Stick inter-VLAN routing.

Key Features
Segmentation of departments using VLANs.

Static IP addressing with proper subnet masks and gateways.

Centralized routing via Router0 (interfaces configured for each VLAN).

DNS server configured at 192.168.1.1 for name resolution.

Successful connectivity tests verified using ping between devices across VLANs.

Benefits
Security: Each department is isolated in its own VLAN.

Efficiency: Reduced broadcast domains improve performance.

Manageability: Easier control of traffic between departments
