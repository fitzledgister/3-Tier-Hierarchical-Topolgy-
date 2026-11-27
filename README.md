# Three-Tier Campus Network (Cisco Packet Tracer)

# Three-Tier Campus Network | Cisco Packet Tracer

Designed, configured and verified a fully redundant core / distribution / access network with 24 PCs across three VLANs. Every layer has a backup path, and hosts keep their default gateway if a distribution switch fails.

**Built:** VLANs and 802.1Q trunking · SVI inter-VLAN routing · HSRP gateway redundancy · Rapid PVST+ with PortFast and BPDU guard · single-area OSPF · VLSM subnetting (/28 and /30) · DHCP pools

**Hardware:** 4 × Catalyst 3650-24PS (core and distribution), 4 × Catalyst 2960-24TT (access)

**Verified:** end-to-end connectivity across all VLANs, OSPF equal-cost paths, HSRP active/standby roles, and spanning-tree root placement

[Configs, screenshots and verification](ooverview.md)

[View the full project overview: (OVERVIEW.md)
<img width="1085" height="765" alt="Screenshot 2026-11-27 133120" src="https://github.com/user-attachments/assets/acf9ead4-665b-4e63-b4ab-71faafa8826b" />
