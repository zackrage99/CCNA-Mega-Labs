# Enterprise Campus Network Design

## Project Overview

This project demonstrates the design and configuration of a redundant enterprise campus network using Cisco Packet Tracer.

The network follows a three-tier architecture consisting of Access, Distribution, and Core layers. It uses Layer 3 switching, VLAN segmentation, HSRP, OSPF, centralized DHCP, and Layer 2 security mechanisms.

## Network Topology

![Network Topology](<images/Network-Topology.png>)

### Network Architecture

**1. Access Layer**

The access layer connects end devices to the network through access switches (ASW1, ASW2, and ASW3).

- ASW1 serves VLAN 20.
- ASW2 and ASW3 serve VLAN 10.
- Access ports are configured with Port Security.
- DHCP Snooping is enabled to protect against rogue DHCP servers.

**2. Distribution Layer**

DSW1 and DSW2 are multilayer switches responsible for inter-VLAN routing and gateway redundancy.

- VLAN 10: `192.168.1.0/24`
- VLAN 20: `192.168.2.0/24`
- SVIs provide Layer 3 connectivity for each VLAN.
- `ip routing` is enabled on both switches.
- HSRP provides redundant default gateways.
- OSPF advertises the connected networks.

**3. Core Layer**

The core layer provides routing between the distribution layer and the ISP.

- Core1 and Core2 use routed interfaces instead of Layer 2 switchports.
- Point-to-point links use `/30` subnets.
- OSPF provides dynamic routing between network devices.
- Default routes provide connectivity towards the ISP.

## VLAN and IP Addressing

| VLAN | Network | Default Gateway |
|---|---|---|
| VLAN 10 | `192.168.1.0/24` | `192.168.1.254` |
| VLAN 20 | `192.168.2.0/24` | `192.168.2.254` |

### Distribution Switch SVIs

| Device | VLAN 10 SVI | VLAN 20 SVI |
|---|---|---|
| DSW1 | `192.168.1.1` | `192.168.2.1` |
| DSW2 | `192.168.1.2` | `192.168.2.2` |

## Layer 2 Configuration

### VLANs and Trunking

VLANs were created to separate devices into different broadcast domains.

Trunk links were configured between the access and distribution switches to carry the required VLAN traffic.

Static trunking was configured using:

```cisco
switchport mode trunk
switchport nonegotiate
```

DTP was disabled to prevent trunk negotiation.

The connection between DSW1 and DSW2 also uses a static trunk.

### Trunk Verification

**DSW1:**

![show interfaces trunk-DSW1](<images/show interfaces trunk-DSW1.png>)

**DSW2:**

![show interfaces trunk-DSW2](<images/show interfaces trunk-DSW2.png>)

### VLAN Verification

**ASW1:**

![show vlan brief-ASW1](<images/show vlan brief-ASW1.png>)

**ASW2:**

![show vlan brief-ASW2](<images/show vlan brief-ASW2.png>)

## First Hop Redundancy – HSRP

HSRP was configured on DSW1 and DSW2 to provide redundant default gateways.

Both switches use HSRP version 2.

The virtual IP addresses are:

- VLAN 10: `192.168.1.254`
- VLAN 20: `192.168.2.254`

### HSRP Load Sharing

The active gateway is intentionally distributed between the two distribution switches.

| VLAN | DSW1 Priority | DSW2 Priority | Active Switch |
|---|---:|---:|---|
| VLAN 10 | 50 | 200 | DSW2 |
| VLAN 20 | 200 | 50 | DSW1 |

Preemption is enabled so that the switch with the higher priority can regain the Active role when it becomes available again.

This configuration distributes gateway responsibilities across both distribution switches instead of relying on one switch for all VLANs.

### HSRP Verification

**DSW1:**

![show standby brief-DSW1](<images/show standby brief-DSW1.png>)

**DSW2:**

![show standby brief-DSW2](<images/show standby brief-DSW2.png>)

## Dynamic Routing – OSPF

OSPF process 1 was configured in Area 0 across the distribution, core, and ISP-facing routers.

The purpose of OSPF is to dynamically exchange routing information and provide connectivity between different network segments.

### OSPF Configuration Design

- OSPF Area 0 is used throughout the routing domain.
- Routed point-to-point links connect the distribution and core layers.
- VLAN networks are advertised into OSPF.
- VLAN 10 and VLAN 20 interfaces are configured as passive interfaces on the distribution switches.
- Core routers advertise the default route towards the internal network using `default-information originate` where configured.

Passive interfaces allow the VLAN networks to be advertised without forming OSPF neighbor relationships with end devices.

### OSPF Neighbor Verification

**Core1:**

![show ip ospf neighbor core1](<images/show ip ospf neighbor core1.png>)

**Core2:**

![show ip ospf neighbor-CORE2](<images/show ip ospf neighbor-CORE2.png>)

## DHCP Configuration

A centralized DHCP server (Server0) provides IP addresses to clients in both VLANs.

DHCP relay was configured on the distribution switches using:

```cisco
ip helper-address 10.0.7.2
```

This allows DHCP broadcast requests from different VLANs to reach the centralized DHCP server across routed networks.

### DHCP Pools

| Pool | Network | Starting IP | Default Gateway |
|---|---|---|---|
| VLAN 10 | `192.168.1.0/24` | `192.168.1.5` | `192.168.1.254` |
| VLAN 20 | `192.168.2.0/24` | `192.168.2.25` | `192.168.2.254` |

The starting addresses were selected to avoid conflicts with infrastructure addresses such as switch SVIs and HSRP virtual IPs.

### DHCP Server Configuration

![server0-pools](<images/server0-pools.png>)

### DHCP Client Verification

PC11 was configured to obtain its IP address automatically using DHCP.

![PC11-dhcp-success](<images/PC11-dhcp-success.png>)

## Layer 2 Security

### Port Security

Port Security was configured on access ports Fa0/1 and Fa0/2 on ASW1, ASW2, and ASW3.

Configuration:

```cisco
switchport port-security
switchport port-security mac-address sticky
switchport port-security maximum 1
switchport port-security violation restrict
```

**Why these settings were used:**

- **Sticky MAC:** Dynamically learns the connected device's MAC address and adds it to the running configuration.
- **Maximum 1:** Allows only one secure MAC address per protected access port, matching the intended one-device-per-port design.
- **Violation Restrict:** Drops traffic from unauthorized MAC addresses, increments the security violation counter, and keeps the interface operational instead of placing it into the err-disabled state.

The configuration was saved using `write memory`. Saving the configuration is important because dynamically learned sticky MAC addresses need to be present in the saved configuration to persist after a reload.

### Port Security Verification

**ASW3:**

![show port security-asw3](<images/show port security-asw3.png>)

### DHCP Snooping

DHCP Snooping was enabled on the access switches to protect the network against rogue DHCP servers.

Configuration was applied according to the VLAN connected to each access switch:

- ASW1: VLAN 20
- ASW2: VLAN 10
- ASW3: VLAN 10

The uplink interfaces Fa0/3 and Fa0/4 were configured as trusted ports.

**Why trusted and untrusted ports were configured:**

- **Trusted ports:** Allow legitimate DHCP server responses to enter the access switches through the infrastructure uplinks.
- **Untrusted ports:** Client-facing ports remain untrusted by default, preventing unauthorized DHCP server messages from being accepted from end devices.

DHCP Snooping also builds a binding table containing information about DHCP-assigned IP addresses, MAC addresses, VLANs, and interfaces.

### DHCP Snooping Verification

**ASW2:**

![show ip dhcp snooping binding-asw2](<images/show ip dhcp snooping binding-asw2.png>)

## Connectivity Testing

The following tests were performed to verify connectivity between different network segments and towards the ISP.

### Inter-VLAN Connectivity

A successful ping was performed from PC9 to PC7.

![success ping from pc9 to pc7](<images/success ping from pc9 to pc7.png>)

### ISP Connectivity

A successful ping was performed from PC11 to the ISP.

![success ping from pc11 to isp](<images/success ping from pc11 to isp.png>)

## Configuration Saving

After completing the configurations, `write memory` was executed on the network devices to save the running configurations to startup configuration.

## Technologies and Concepts Demonstrated

- Three-Tier Campus Network Architecture
- VLAN Configuration and Segmentation
- 802.1Q Trunking
- DTP Disabled on Trunk Links
- Layer 3 Switching and Inter-VLAN Routing
- HSRP Version 2 and Gateway Redundancy
- HSRP Load Sharing Across VLANs
- OSPF Dynamic Routing – Area 0
- Default Route Advertisement
- Centralized DHCP and DHCP Relay
- Port Security with Sticky MAC Learning
- DHCP Snooping and Trusted Ports
- Network Connectivity Verification

## Project Files

- `3-tier.pkt` – Cisco Packet Tracer project file.
- `README.md` – Project documentation.
- `images/` – Screenshots documenting the topology, configurations, verification commands, and connectivity tests.
