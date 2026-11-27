Project Overview: Three-Tier Campus Network

A redundant core / distribution / access network built and verified in Cisco Packet Tracer. This page covers the concepts I implemented, the key configuration on each layer, and the screenshots that show it working.

Hardware: 2 × Catalyst 3650-24PS (core), 2 × Catalyst 3650-24PS (distribution), 4 × Catalyst 2960-24TT (access), 24 PCs

Concepts Learned
Concept	What I did with it
VLANs	Created VLANs 10 (Cloud), 20 (Security) and 30 (Software) across the distribution and access switches
Access ports	Ports 2-3 in VLAN 10, ports 4-5 in VLAN 20, ports 6-7 in VLAN 30 on each access switch
Trunk ports	802.1Q trunks from the distribution switches to the access switches (Gi1/0/3 and Gi1/0/4) and between the distribution switches (Gi1/0/24), allowing VLANs 1, 10, 20 and 30
SVIs	Gave each distribution switch a Layer 3 interface in every VLAN for inter-VLAN routing
HSRP	Gave each VLAN a virtual gateway shared by both distribution switches, with the active role split between them
Rapid PVST+	Ran fast-converging spanning tree on the distribution and access switches, with the distribution switches as root bridges
PortFast and BPDU guard	Protected the PC-facing access ports
OSPF	Ran single-area OSPF (area 0) on all four Layer 3 switches, with a unique router ID on each
VLSM	Split 192.168.1.0 into /28 VLAN subnets and used /30 subnets for the point-to-point links
DHCP pools	Created one pool per VLAN, with the gateway and SVI addresses excluded
Routed links	Used Layer 3 ports (no switchport) between distribution and core so OSPF load-shares over equal-cost paths
Design Notes

Design notes: trunks, access ports and concepts

Addressing
VLAN	Subnet	HSRP virtual gateway	Dist1 SVI	Dist2 SVI
10	192.168.1.0/28	192.168.1.1	192.168.1.2	192.168.1.3
20	192.168.1.16/28	192.168.1.17	192.168.1.18	192.168.1.19
30	192.168.1.32/28	192.168.1.33	192.168.1.34	192.168.1.35
Link	Subnet	Addresses
Core1 to Core2	10.0.0.0/30	.1 / .2
Core1 to Dist2	10.0.0.4/30	.5 / .6
Core1 to Dist1	10.0.0.8/30	.9 / .10
Dist1 to Core2	10.0.0.12/30	.13 / .14
Core2 to Dist2	10.0.0.16/30	.17 / .18
Device	OSPF router ID
Core1	1.1.1.1
Dist1	2.2.2.2
Core2	3.3.3.3
Dist2	4.4.4.4
Distribution Layer

Full configs: Dist1 · Dist2

VLANs and SVIs (Dist1)
vlan 10
 name Cloud
vlan 20
 name Security
vlan 30
 name Software
!
interface Vlan10
 ip address 192.168.1.2 255.255.255.240
interface Vlan20
 ip address 192.168.1.18 255.255.255.240
interface Vlan30
 ip address 192.168.1.34 255.255.255.240

Dist1 VLANs

Dist1 interface status

Routed uplinks to the cores (Dist1)
interface GigabitEthernet1/0/1
 no switchport
 ip address 10.0.0.10 255.255.255.252
interface GigabitEthernet1/0/2
 no switchport
 ip address 10.0.0.13 255.255.255.252
HSRP

Dist1 is the active gateway for VLANs 20 and 30. Dist2 is the active gateway for VLAN 10. Each switch is the standby for the other's VLANs.

! Dist1
interface Vlan10
 standby 10 ip 192.168.1.1
 standby 10 priority 100
 standby 10 preempt
interface Vlan20
 standby 20 ip 192.168.1.17
 standby 20 priority 120
 standby 20 preempt
interface Vlan30
 standby 30 ip 192.168.1.33
 standby 30 priority 120

! Dist2
interface Vlan10
 standby 10 ip 192.168.1.1
 standby 10 priority 120
 standby 10 preempt
interface Vlan20
 standby 20 ip 192.168.1.17
 standby 20 priority 100
 standby 20 preempt
interface Vlan30
 standby 30 ip 192.168.1.33
 standby 30 priority 100
 standby 30 preempt

Dist1 HSRP status

Dist2 HSRP status

Spanning tree (Rapid PVST+)
spanning-tree mode rapid-pvst

Dist2 is the root bridge for VLANs 10 and 30, and Dist1 is the root bridge for VLAN 20 (priority 4096).

Dist1 spanning tree

DHCP
ip dhcp excluded-address 192.168.1.1 192.168.1.3
ip dhcp excluded-address 192.168.1.17 192.168.1.19
ip dhcp excluded-address 192.168.1.33 192.168.1.35
!
ip dhcp pool vlan10
 network 192.168.1.0 255.255.255.240
 default-router 192.168.1.1
ip dhcp pool vlan20
 network 192.168.1.16 255.255.255.240
 default-router 192.168.1.17
ip dhcp pool vlan30
 network 192.168.1.32 255.255.255.240
 default-router 192.168.1.33

DHCP pool usage

Core Layer

Full configs: Core1 · Core2

Routed links (Core2)
interface GigabitEthernet1/0/1
 no switchport
 ip address 10.0.0.2 255.255.255.252
interface GigabitEthernet1/0/2
 no switchport
 ip address 10.0.0.14 255.255.255.252
interface GigabitEthernet1/0/3
 no switchport
 ip address 10.0.0.17 255.255.255.252
OSPF
router ospf 1
 router-id 3.3.3.3
 network 10.0.0.0 0.0.0.255 area 0

Core2 learns every VLAN subnet over two equal-cost paths, one through each distribution switch.

Core2 OSPF routes

Core2 routing table

Access Layer

Full configs: Access switches

interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 10
interface range FastEthernet0/4 - 5
 switchport mode access
 switchport access vlan 20
interface range FastEthernet0/6 - 7
 switchport mode access
 switchport access vlan 30
Verification

Every PC could reach every other PC, in the same VLAN and across VLANs, along with its gateway and the core.

Pings confirmed

Ping from Core1 to a PC

Ping from Core1 to a core link

Checks that passed:

Core to core
Core to distribution
Core to SVI gateways
PCs in the same VLAN
PCs in different VLANs
PCs to their gateway
PCs to the core
All PCs regardless of VLAN
Problems I Solved
Trunk command rejected. A port that was still a routed port (no switchport) would not accept switchport mode trunk. Running switchport first turned it back into a Layer 2 port.
Wrong interface names. The 3650 uses GigabitEthernet1/0/x ports, so I checked show ip interface brief before configuring.
Missing OSPF routes. The cores could not see the VLAN subnets because the network statements did not match every link. Using one network 10.0.0.0 0.0.0.255 area 0 statement on the cores fixed it.
Next Steps
EtherChannel between the distribution switches
Multi-area OSPF with route summarization
HSRP interface tracking
DHCP snooping and dynamic ARP inspection
