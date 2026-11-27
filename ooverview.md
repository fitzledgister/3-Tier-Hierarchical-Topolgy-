# Three-Tier Campus Network: Project Overview

A redundant core / distribution / access network built and verified in Cisco Packet Tracer, with VLANs, HSRP, Rapid PVST+, OSPF and DHCP.

**Hardware:** 2 × Catalyst 3650-24PS (core), 2 × Catalyst 3650-24PS (distribution), 4 × Catalyst 2960-24TT (access), 24 PCs

---

## Topology

![Three-tier network topology](3tier/topology)

---

## Design Notes

![Design notes](3tier/ss9.png)

---

## Concepts Implemented

- HSRP
- SVIs
- VLANs
- Rapid PVST+
- DHCP pools
- Trunk ports
- Access ports
- OSPF
- PortFast and BPDU guard
- VLSM

---

## Distribution Layer

### VLANs

![Dist1 VLANs](3tier/ss5.png)

### Interfaces

![Dist1 interface status](3tier/ss3.png)

### HSRP

![Dist1 HSRP status](3tier/ss1.png)

![Dist2 HSRP status](3tier/ss2.png)

### Spanning Tree (Rapid PVST+)

![Dist1 spanning tree](3tier/ss4.png)

### DHCP

![DHCP pools](3tier/ss6.png)

---

## Core Layer

### OSPF Routes

![Core2 OSPF routes](3tier/ss7.png)

### Routing Table

![Core2 routing table](3tier/ss10.png)

---

## Verification

![Pings confirmed](3tier/ss8.png)

![Ping from Core1](3tier/ss11.png)
