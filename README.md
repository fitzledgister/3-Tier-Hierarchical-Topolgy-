# Three-Tier Campus Network (Cisco Packet Tracer)

Three-Tier Campus Network: Redundant Design with HSRP, Rapid PVST+ and OSPF

Three-tier network topology

A fully redundant core / distribution / access enterprise network designed, configured and verified in Cisco Packet Tracer. Every layer has a backup path, user VLANs have a shared virtual gateway, and all Layer 3 switches exchange routes dynamically over OSPF.

View the full overview: configs, screenshots and verification

What This Project Demonstrates
Area	What I built
Hierarchical design	Core, distribution and access layers with redundant uplinks at every tier
Segmentation	VLANs 10 (Cloud), 20 (Security) and 30 (Software), with 802.1Q trunks and access ports
Inter-VLAN routing	SVIs on both distribution switches
Gateway redundancy	HSRP virtual gateways, with the active role split across the two distribution switches
Loop prevention	Rapid PVST+, plus PortFast and BPDU guard on access ports
Dynamic routing	Single-area OSPF (area 0) across all four Layer 3 switches, with unique router IDs
IP design	VLSM: /28 subnets for VLANs and /30 subnets for the point-to-point links
Address assignment	DHCP pools per VLAN, with gateway and SVI addresses excluded
Network at a Glance
Core: 2 × Catalyst 3650-24PS, fully meshed with the distribution layer over routed links
Distribution: 2 × Catalyst 3650-24PS, connected to each other by a trunk, running HSRP and the SVIs
Access: 4 × Catalyst 2960-24TT, each dual-homed to both distribution switches
End devices: 24 PCs, 2 per VLAN on each access switch
Design Highlights
No single point of failure. Each access switch connects to both distribution switches, each distribution switch connects to both cores, and the cores are linked to each other.
Equal-cost routing. Core switches learn every VLAN subnet over two equal-cost OSPF paths, one through each distribution switch.
Shared gateways. Hosts use the HSRP virtual IP as their default gateway, so a distribution switch can fail without clients changing settings.
Routed core links. Distribution-to-core and core-to-core links are Layer 3, so spanning tree never blocks them.
Verification

Connectivity was tested and confirmed between:

Core to core, and core to distribution
Core to the SVI gateways
PCs in the same VLAN and in different VLANs
PCs to their gateway and to the core
All PCs regardless of VLAN

HSRP roles, spanning-tree roots, OSPF routes, interface status and DHCP pool usage are documented with screenshots in the overview.

Skills

Network design · VLANs and trunking · Inter-VLAN routing · HSRP · Rapid PVST+ · OSPF · VLSM subnetting · DHCP · Troubleshooting with show commands, ping and traceroute
![Three-tier network topology]

[View the full project overview: (OVERVIEW.md)
<img width="1085" height="765" alt="Screenshot 2026-11-27 133120" src="https://github.com/user-attachments/assets/acf9ead4-665b-4e63-b4ab-71faafa8826b" />
