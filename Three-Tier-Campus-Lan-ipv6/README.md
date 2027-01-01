# Three-Tier Campus LAN

An IPv6 campus network with access, distribution and core layers, built in Cisco Packet Tracer.

**Features:** VLANs, 802.1Q trunks, LACP EtherChannel, PVST+, HSRPv2 for IPv6, OSPFv3, IPv6 ACLs, Port Security, DNS and HTTP.

![Topology](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/topology%20without%20port%20numbers.png)

<details>
<summary>Topology with port numbers</summary>



![Topology with port numbers](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/topology_with%20port%20numbers.png)

</details>

## Overview

This lab simulates a company campus network with five departments (VLANs 10 to 50), a shared web/DNS server and a connection to an ISP. The goals are:

- **Hierarchy:** access, distribution and core layers, each with a clear role.
- **Redundancy:** every access switch connects to two distribution switches, and every distribution switch connects to both cores.
- **Load sharing:** HSRP active and STP root roles are split between the switches of a pair.
- **Security:** Port Security and BPDU Guard at the edge, IPv6 ACLs at the gateways, and local console login.

### Design roles

| Layer | Role |
|-------|------|
| Access | Connects the PCs, assigns VLANs, protects edge ports. Layer 2 only. |
| Distribution | Default gateway (SVIs with HSRP), inter-VLAN routing, ACLs, OSPFv3. |
| Core | Routed links that join the distribution pairs, the ISP and the server. |

## Devices

| Layer | Devices |
|-------|---------|
| Access | ASW1 - ASW6 |
| Distribution | DSW1 - DSW6 (three pairs) |
| Core | CORE1, CORE2 |
| Edge / services | ISP router, Server0 |
| Hosts | PC1 - PC12 (static IPv6) |

## VLANs and HSRP

| VLAN | Prefix | Hosts | Access | Distribution | HSRP group | HSRP active |
|------|--------|-------|--------|--------------|------------|-------------|
| 10 | FD45:8530:ABCD:678F::/64 | PC1-PC2 | ASW1 | DSW1 / DSW2 | 1 | DSW1 |
| 20 | FD45:8530:ABCD:578F::/64 | PC3-PC4 | ASW2 | DSW1 / DSW2 | 2 | DSW2 |
| 30 | FD45:8530:ABCD:478F::/64 | PC5-PC8 | ASW3, ASW4 | DSW3 / DSW4 | 1 | DSW3 |
| 40 | FD45:8530:ABCD:378F::/64 | PC9-PC10 | ASW5 | DSW5 / DSW6 | 1 | DSW5 |
| 50 | FD45:8530:ABCD:278F::/64 | PC11-PC12 | ASW6 | DSW5 / DSW6 | 2 | DSW6 |

In each /64, the first distribution switch of the pair uses `::1` and the second uses `::2`.

## Routed links (2001:DB8:12::/48)

| Subnet | Side A | Side B |
|--------|--------|--------|
| :1::/64 | DSW1 G1/0/3 | CORE1 G1/0/1 |
| :2::/64 | DSW1 G1/0/4 | CORE2 G1/0/1 |
| :3::/64 | DSW2 G1/0/3 | CORE1 G1/0/2 |
| :4::/64 | DSW2 G1/0/4 | CORE2 G1/0/2 |
| :5::/64 | DSW3 G1/0/3 | CORE1 G1/0/3 |
| :6::/64 | DSW3 G1/0/4 | CORE2 G1/0/3 |
| :7::/64 | DSW4 G1/0/3 | CORE1 G1/0/4 |
| :8::/64 | DSW4 G1/0/4 | CORE2 G1/0/4 |
| :9::/64 | DSW5 G1/0/3 | CORE1 G1/0/5 |
| :11::/64 | DSW5 G1/0/4 | CORE2 G1/0/5 |
| :12::/64 | DSW6 G1/0/4 | CORE1 G1/0/6 |
| :13::/64 | DSW6 G1/0/3 | CORE2 G1/0/6 |
| :16::/64 | CORE1 G1/0/7 | ISP G0/0 |
| :17::/64 | CORE2 G1/0/7 | Server0 |

## Layer 2

- Access uplinks (Fa0/3, Fa0/4) are trunks with DTP disabled.
- Each distribution pair is joined by an LACP EtherChannel (Po1: G1/0/5, G1/0/6).
- VLAN 30 runs HSRP without load balancing (DSW3 is active).
- STP root priority follows the HSRP active switch for VLANs 10, 20, 40 and 50.
- PC ports (Fa0/1, Fa0/2): PortFast, BPDU Guard, sticky Port Security with `violation restrict`.

### Traffic path example (PC1 to PC12)

1. PC1 sends the packet to its HSRP virtual gateway on DSW1 (VLAN 10 active).
2. The distribution layer routes it through a core switch using OSPFv3.
3. A VLAN 50 distribution switch delivers it through ASW6 to PC12.

## Routing

OSPFv3 process 1, area 0, runs between distribution and core, and between CORE1 (G1/0/7) and the ISP router (G0/0). The ISP learns the internal prefixes through it.

| Device | DSW1 | DSW2 | DSW3 | DSW4 | DSW5 | DSW6 | CORE1 | CORE2 | ISP |
|--------|------|------|------|------|------|------|-------|-------|-----|
| Router ID | 1.1.1.1 | 2.2.2.2 | 3.3.3.3 | 4.4.4.4 | 5.5.5.5 | 6.6.6.6 | 7.7.7.7 | 8.8.8.8 | 9.9.9.9 |

CORE1 has a static default route to the ISP (`ipv6 route ::/0 2001:DB8:12:16::2`) and advertises it with `default-information originate`.

OSPFv3 is also enabled on the VLAN interfaces, so the VLAN prefixes are advertised to the rest of the network.

Redundant paths:

- If one distribution switch fails, HSRP moves the gateway to its partner.
- If one EtherChannel member fails, the other link keeps carrying traffic.
- If one core switch fails, the distribution switches still have a path through the other core. The ISP connects only to CORE1 and the server only to CORE2, so those two links are single points of failure.

## Services (Server0, 2001:DB8:12:17::2)

- **HTTP and HTTPS:** enabled. The company web page is at `company.com/company.html`.
- **DNS:** AAAA records for `company.com`, the ISP router and every PC, so hosts can be pinged by name (`ping pc2`).

| Name | IPv6 address |
|------|--------------|
| company.com | 2001:DB8:12:17::2 |
| isp | 2001:DB8:12:16::2 |
| pc1 | FD45:8530:ABCD:678F::7 |
| pc2 | FD45:8530:ABCD:678F::4 |
| pc3 | FD45:8530:ABCD:578F::6 |
| pc4 | FD45:8530:ABCD:578F::5 |
| pc5 | FD45:8530:ABCD:478F::8 |
| pc6 | FD45:8530:ABCD:478F::9 |
| pc7 | FD45:8530:ABCD:478F::11 |
| pc8 | FD45:8530:ABCD:478F::12 |
| pc9 | FD45:8530:ABCD:378F::8 |
| pc10 | FD45:8530:ABCD:378F::9 |
| pc11 | FD45:8530:ABCD:278F::8 |
| pc12 | FD45:8530:ABCD:278F::12 |

## Security policy (IPv6 ACLs, applied inbound on the SVIs)

| ACL | Applied on | Effect |
|-----|------------|--------|
| `no_vlan40` | DSW1, DSW2 (VLAN 10) | VLAN 10 cannot reach VLAN 40 |
| `web_filter` | DSW3, DSW4 (VLAN 30) | VLAN 30 cannot use HTTP/HTTPS to the server |
| `no_isp` | DSW5, DSW6 (VLAN 50) | VLAN 50 cannot reach the ISP router |

## Configuration examples

### Access port (ASW)

```
interface FastEthernet0/1
 switchport access vlan 50
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
 spanning-tree bpduguard enable
```

### EtherChannel and STP (DSW1)

```
spanning-tree vlan 10 priority 24576
spanning-tree vlan 20 priority 28672
!
interface range GigabitEthernet1/0/5-6
 switchport mode trunk
 channel-group 1 mode active
```

### Gateway with HSRP and ACL (DSW3)

```
interface Vlan30
 ipv6 address FD45:8530:ABCD:478F::1/64
 ipv6 traffic-filter web_filter in
 ipv6 ospf 1 area 0
 standby version 2
 standby 1 ipv6 autoconfig
 standby 1 priority 200
 standby 1 preempt
!
ipv6 access-list web_filter
 deny tcp FD45:8530:ABCD:478F::/64 host 2001:DB8:12:17::2 eq www
 deny tcp FD45:8530:ABCD:478F::/64 host 2001:DB8:12:17::2 eq 443
 permit ipv6 any any
```

### Routed uplink and OSPFv3 (DSW1)

```
ip routing
ipv6 unicast-routing
!
interface GigabitEthernet1/0/3
 no switchport
 ipv6 address 2001:DB8:12:1::1/64
 ipv6 ospf 1 area 0
!
ipv6 router ospf 1
 router-id 1.1.1.1
```

## How to use this lab

1. Download or clone the repository.
2. Open `THREE-TIER-CAMPUS-LAN.pkt` in Cisco Packet Tracer.
3. Wait for STP, HSRP and OSPF to converge.
4. Log in to any device with the credentials below, then run the verification commands.

## Console access (lab credentials)

Console login uses a local user (`login local`). Username: `user`.

| Devices | Password |
|---------|----------|
| ASW1 - ASW6 | CCNA1 |
| DSW1 - DSW6 | CCNA2 |
| CORE1, CORE2 | CCN3 |
| ISP router | CCNA4 |

## Verification

```
show standby brief
show etherchannel summary
show ipv6 ospf neighbor
show ipv6 route
show ipv6 access-list
show port-security
```

## Screenshots

### HSRP

**DSW1: show standby brief**

![DSW1: show standby brief](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/show%20stanbdy%20brief%20dsw1.png)

**DSW2: show standby brief**

![DSW2: show standby brief](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/show%20standby%20brief%20dsw2.png)

### EtherChannel, OSPFv3 and Port Security

**DSW3: show etherchannel summary**

![DSW3: show etherchannel summary](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/show%20etherchannel%20summary%20dsw3.png)

**CORE1: OSPFv3 neighbors**

![CORE1: OSPFv3 neighbors](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/show%20ipv6%20ospf%20neghibors%20core%201.png)

**ASW2: show port-security**

![ASW2: show port-security](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/show%20port%20security%20asw2.png)

### Connectivity and web server

**PC1 pings PC12**

![PC1 pings PC12](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/ping%20pc1%20to%20pc12%20success.png)

**PC12 (VLAN 50) opens the web page**

![PC12 (VLAN 50) opens the web page](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/vlan50%20allowed%20webserver.png)

### ACL tests

**VLAN 10 cannot reach VLAN 40**

![VLAN 10 cannot reach VLAN 40](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/pc1%20cannot%20access%20pc9%20ping.png)

**VLAN 30 cannot open the web server**

![VLAN 30 cannot open the web server](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/vlan30%20cannot%20access%20webserver.png)

**VLAN 50 cannot reach the ISP**

![VLAN 50 cannot reach the ISP](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/pc11%20cannot%20access%20isp%20ping.png)

**DSW6: IPv6 access list matches**

![DSW6: IPv6 access list matches](https://github.com/zackrage99/CCNA-Mega-Labs/blob/main/Three-Tier-Campus-Lan-ipv6/images/dsw6%20show%20access%20list.png)
