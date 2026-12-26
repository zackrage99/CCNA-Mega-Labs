# Campus LAN Mega Lab

## Overview

This lab builds a complete campus-style LAN in Cisco Packet Tracer. It uses two Layer 3 distribution switches (DSW1 and DSW2), access switches (ASW), five VLANs, a centralized DHCP server and an ISP router that provides the default route.

The distribution switches are connected by an LACP EtherChannel and exchange routes using OSPF over a dedicated transit VLAN. Security features are applied across the design: DTP is disabled, sticky MAC port security protects the user-facing ports, a standard ACL controls access to the ISP, and passive interfaces limit OSPF to the links that need it.

## Network Topology

Each PC connects to a small switch, each small switch connects to an access switch (ASW), and each ASW connects up to a distribution switch (DSW). The red links in the topology are fiber links.

![Mega Lab Topology](images/topology.png)

### VLANs and Networks

| VLAN | Network | Distribution Switch |
|---|---|---|
| 10 | 192.168.1.0/24 | DSW2 |
| 20 | 192.168.2.0/24 | DSW2 |
| 30 | 192.168.3.0/24 | DSW2 |
| 40 | 192.168.4.0/24 | DSW1 |
| 50 | 192.168.5.0/24 | DSW1 |
| 99 | 10.0.1.0/30 | Transit between DSW1 and DSW2 |

### IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| DSW2 | VLAN 99 | 10.0.1.1/30 |
| DSW1 | VLAN 99 | 10.0.1.2/30 |
| DSW2 | GigabitEthernet1/0/1 | 10.0.2.1/30 |
| DHCP Server | FastEthernet0 | 10.0.2.2/30 |
| DSW1 | GigabitEthernet1/0/1 | 10.0.3.1/30 |
| ISP Router | GigabitEthernet0/0 | 10.0.3.2/30 |

The DHCP server uses 10.0.2.1 as its default gateway.

## 1. Trunking and DTP

All links that must carry multiple VLANs are configured as trunks manually. DTP negotiation is disabled on them so a rogue device cannot negotiate a trunk.

```cisco
interface <trunk-port>
switchport mode trunk
switchport nonegotiate
```

## 2. EtherChannel (LACP)

The two links between DSW1 and DSW2 are bundled into Port-Channel 1 using LACP (`mode active`). This increases the bandwidth between the distribution switches and keeps the connection up if one link fails. The red links in the topology show these high-speed links.

```cisco
interface range <member-ports>
channel-group 1 mode active

interface port-channel 1
switchport mode trunk
switchport nonegotiate
```

Verify with `show etherchannel summary`. The port-channel should show `SU` and the member ports `P`.

![EtherChannel Summary on DSW1](images/etherchannel-summary.png)

## 3. VLAN 99 Transit Network

Port-Channel 1 is kept as a Layer 2 trunk so it can carry the VLANs between the switches. To run OSPF between DSW1 and DSW2, VLAN 99 is created on both switches and used as a dedicated transit network with an SVI on each side.

### Why VLAN 99?

OSPF neighbors need IP addresses to communicate. Because the EtherChannel is a trunk, the IP addresses are placed on VLAN 99 SVIs. The trunk carries VLAN 99, so the two switches behave as if they were connected by a direct point-to-point link.

DSW2:

```cisco
ip routing
vlan 99

interface vlan 99
ip address 10.0.1.1 255.255.255.252
no shutdown
```

DSW1:

```cisco
ip routing
vlan 99

interface vlan 99
ip address 10.0.1.2 255.255.255.252
no shutdown
```

## 4. OSPF Routing

OSPF is enabled on both distribution switches. DSW2 advertises VLANs 10, 20 and 30. DSW1 advertises VLANs 40 and 50. Both advertise the VLAN 99 transit network and the links they own.

DSW2:

```cisco
router ospf 1
network 10.0.1.0 0.0.0.3 area 0
network 10.0.2.0 0.0.0.3 area 0
network 192.168.1.0 0.0.0.255 area 0
network 192.168.2.0 0.0.0.255 area 0
network 192.168.3.0 0.0.0.255 area 0
```

DSW1:

```cisco
router ospf 1
network 10.0.1.0 0.0.0.3 area 0
network 192.168.4.0 0.0.0.255 area 0
network 192.168.5.0 0.0.0.255 area 0
```

### Passive Interfaces

No OSPF neighbors exist behind the user VLANs, so their SVIs are set to passive. The networks are still advertised, but OSPF hello packets are not sent to end devices.

```cisco
router ospf 1
passive-interface vlan 10
passive-interface vlan 20
passive-interface vlan 30
passive-interface vlan 40
passive-interface vlan 50
```

VLAN 99 is intentionally not passive, otherwise the OSPF neighbor relationship between the distribution switches would drop.

Verify with `show ip ospf neighbor` (state `FULL`) and `show ip route ospf`. Remote VLANs appear with the `O` code.

![OSPF Neighbor on DSW1](images/ospf-neighbor.png)

## 5. ISP Router and Default Route

The ISP router connects to DSW1 through a /30 link. DSW1 uses a static default route toward the router and advertises it into OSPF so every other device learns the default route.

```cisco
interface gigabitEthernet1/0/1
no switchport
ip address 10.0.3.1 255.255.255.252

ip route 0.0.0.0 0.0.0.0 10.0.3.2

router ospf 1
default-information originate
```

On DSW2 the default route appears as `O*E2` in `show ip route`.

![IP Route on DSW2](images/ip-route-dsw2.png)

## 6. DHCP Server and Relay

A single DHCP server at 10.0.2.2 serves all five VLANs. The server is on a different network from the clients, so each client SVI relays DHCP broadcasts to it.

```cisco
interface vlan <vlan-id>
ip helper-address 10.0.2.2
```

This is applied to VLANs 10, 20 and 30 on DSW2 and VLANs 40 and 50 on DSW1. The server has one DHCP pool per VLAN, each with its own default gateway (the SVI address) and start IP address.

![DHCP Verification on PC4](images/dhcp-ipconfig-pc4.png)

DSW2 connects to the server through a routed port:

```cisco
interface gigabitEthernet1/0/1
no switchport
ip address 10.0.2.1 255.255.255.252
```

## 7. Access Control List

Only VLAN 50 is allowed to reach the ISP router. A standard ACL is applied outbound on the DSW1 port facing the router.

```cisco
access-list 1 permit 192.168.5.0 0.0.0.255

interface gigabitEthernet1/0/1
ip access-group 1 out
```

Every other network is blocked by the implicit `deny any` at the end of the ACL. Because the ACL is applied only on the router-facing port, traffic between internal VLANs is not affected.

Test: a ping from a VLAN 50 PC to the router succeeds, while a ping from any other VLAN fails.

![Access List on DSW1](images/access-list-dsw1.png)

![Ping from PC4 Blocked by the ACL](images/ping-pc4-failed.png)

![Ping from PC6 Successful](images/ping-pc6-success.png)

## 8. Port Security

Sticky MAC port security is configured on every switch port that connects to a PC. The first MAC address learned on a port is saved to the running configuration, so replacing the device with another one is blocked.

```cisco
interface range <pc-ports>
switchport mode access
switchport port-security
switchport port-security mac-address sticky
switchport port-security violation restrict
```

The violation mode is `restrict`. Traffic from an unknown MAC address is dropped, the violation counter increases and a log message is generated, but the port stays up.

Port security is not applied to the trunk links between the access and distribution layers. Many MAC addresses pass through a trunk, so the default limit of one address would cause violations.

Verify with `show port-security` and `show port-security interface <port>`.

![Port Security on Switch 4](images/port-security.png)

## 9. Spanning Tree

STP is left enabled. The topology has redundant links between switches, and without STP they would create Layer 2 loops and broadcast storms.

## 10. Saving the Configuration

The configuration is saved on every switch and router with `write memory`, so it survives a reload.

## Verification Commands

```cisco
show etherchannel summary
show interfaces trunk
show ip ospf neighbor
show ip route
show access-lists
show port-security
show ip interface brief
```

## Key Concepts Demonstrated

- Hierarchical LAN design with access and distribution layers.
- Trunking with DTP disabled.
- LACP EtherChannel between distribution switches.
- Layer 3 switching with SVIs and `ip routing`.
- OSPF with a transit VLAN and passive inter...
