# Enterprise Network Design – Three-Tier Architecture

## Project Overview

This project demonstrates the design and implementation of an enterprise network using a Three-Tier Hierarchical Architecture.

The network is designed to provide scalability, redundancy, efficient traffic forwarding, and Layer 2 security.

The implementation includes VLAN segmentation, trunk links, Layer 3 switching, inter-VLAN routing, HSRP gateway redundancy, OSPF dynamic routing, centralized DHCP services, DHCP relay, DHCP Snooping, and Port Security.

The main goal was to build an enterprise network where multiple technologies work together to provide reliable connectivity and protect the network from common Layer 2 threats.

---

## Network Architecture

The network consists of three main layers:

### 1. Access Layer

The access layer consists of three access switches connecting end devices to the network.

| Switch | Configured VLAN |
|---|---|
| ASW1 | VLAN 20 |
| ASW2 | VLAN 10 |
| ASW3 | VLAN 10 |

Each access switch is configured with its assigned VLAN to separate devices into different broadcast domains.

All uplinks between the access switches and distribution switches are configured as static trunk links.

```cisco
switchport mode trunk
switchport nonegotiate
```

**Why these settings were used:**

- `switchport mode trunk` allows multiple VLANs to travel through a single physical link.
- `switchport nonegotiate` disables DTP negotiation because the trunk links are manually configured.

This provides predictable trunk behavior and avoids unnecessary trunk negotiation.

### 2. Distribution Layer

The distribution layer consists of two multilayer switches: DSW1 and DSW2.

These switches provide:

- Inter-VLAN routing.
- HSRP gateway redundancy.
- OSPF dynamic routing.
- DHCP relay.
- Layer 3 connectivity toward the core layer.

Both switches are configured with SVIs for VLAN 10 and VLAN 20.

**DSW1:**

| Interface | IP Address |
|---|---|
| VLAN 10 | 192.168.1.1/24 |
| VLAN 20 | 192.168.2.1/24 |

**DSW2:**

| Interface | IP Address |
|---|---|
| VLAN 10 | 192.168.1.2/24 |
| VLAN 20 | 192.168.2.2/24 |

IP routing is enabled on both distribution switches:

```cisco
ip routing
```

**Why:**

Multilayer switches can perform both Layer 2 switching and Layer 3 routing. Enabling IP routing allows them to route traffic between VLANs and toward other routed networks.

DSW1 and DSW2 are connected through a single fiber trunk link.

The connection is configured as a static trunk with DTP disabled.

This link carries the required VLAN traffic between the distribution switches.

---

### 3. Core Layer

The core layer provides Layer 3 connectivity between the distribution layer and the ISP router.

The connections between the distribution switches and core devices are configured as routed interfaces rather than Layer 2 switchports.

Example configuration:

```cisco
interface gigabitEthernet 1/0/1
no switchport
ip address 10.0.7.1 255.255.255.252
```

**Why `no switchport` was used:**

By default, switch interfaces operate at Layer 2. The `no switchport` command converts the interface into a routed Layer 3 interface, allowing it to have an IP address and participate in routing protocols.

Separate /30 networks are used for the routed point-to-point connections to conserve IP addresses.

IP routing is enabled on the core Layer 3 devices.

---

## HSRP – Gateway Redundancy and Load Sharing

HSRP Version 2 is configured on DSW1 and DSW2 to provide redundant default gateways for both VLANs.

The virtual gateway addresses are:

| VLAN | Virtual IP |
|---|---|
| VLAN 10 | 192.168.1.254 |
| VLAN 20 | 192.168.2.254 |

### HSRP Priority Configuration

| VLAN | DSW1 Priority | DSW2 Priority | Active Switch |
|---|---:|---:|---|
| VLAN 10 | 50 | 200 | DSW2 |
| VLAN 20 | 200 | 50 | DSW1 |

Both switches are configured with HSRP version 2 and preemption.

Example configuration on DSW1:

```cisco
interface vlan 20
standby version 2
standby 20 ip 192.168.2.254
standby 20 priority 200
standby 20 preempt

interface vlan 10
standby version 2
standby 10 ip 192.168.1.254
standby 10 priority 50
standby 10 preempt
```

**Why these settings were used:**

- **Virtual IP:** Provides a shared default gateway address that end devices use regardless of which distribution switch is active.
- **Priority 200:** Makes the switch preferred for the active gateway role.
- **Priority 50:** Makes the other switch the standby gateway under normal conditions.
- **Preemption:** Allows the higher-priority switch to reclaim the active role after recovering from a failure.
- **Version 2:** Enables HSRP version 2 functionality.

**Why different active switches were selected:**

Instead of making DSW1 active for both VLANs, the active gateway roles are distributed:

- DSW1 handles VLAN 20.
- DSW2 handles VLAN 10.

This provides gateway load sharing and avoids relying on one distribution switch for both VLANs.

If an active switch fails, its standby peer can take over the corresponding virtual gateway.

---

## OSPF – Dynamic Routing

OSPF Process 1 is configured across the distribution switches, core devices, and ISP router.

All OSPF networks are advertised in Area 0.

The purpose of OSPF is to allow routers and Layer 3 switches to dynamically exchange routing information instead of relying entirely on manually configured routes.

### Distribution Switches

**DSW1:**

```cisco
router ospf 1
network 10.0.1.0 0.0.0.3 area 0
network 10.0.2.0 0.0.0.3 area 0
network 192.168.1.0 0.0.0.255 area 0
network 192.168.2.0 0.0.0.255 area 0
passive-interface vlan 10
passive-interface vlan 20
```

**DSW2:**

```cisco
router ospf 1
network 10.0.3.0 0.0.0.3 area 0
network 10.0.4.0 0.0.0.3 area 0
network 192.168.1.0 0.0.0.255 area 0
network 192.168.2.0 0.0.0.255 area 0
passive-interface vlan 10
passive-interface vlan 20
```

**Why passive interfaces were used:**

The VLAN interfaces are configured as passive because they connect to end-device networks.

The networks are still advertised through OSPF, but the switches do not attempt to establish OSPF neighbor relationships through those VLAN interfaces.

### Core Devices

**Core 1:**

```cisco
router ospf 1
network 10.0.1.0 0.0.0.3 area 0
network 10.0.3.0 0.0.0.3 area 0
network 10.0.5.0 0.0.0.3 area 0
```

A static default route is configured toward the ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.5.2
```

The default route is advertised through OSPF:

```cisco
router ospf 1
default-information originate
```

**Core 2:**

```cisco
router ospf 1
network 10.0.2.0 0.0.0.3 area 0
network 10.0.4.0 0.0.0.3 area 0
network 10.0.6.0 0.0.0.3 area 0
```

A default route is configured toward the ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 10.0.6.2
```

### ISP Router

The ISP router participates in OSPF through its connections to both core devices.

```cisco
router ospf 1
network 10.0.5.0 0.0.0.3 area 0
network 10.0.6.0 0.0.0.3 area 0
default-information originate
```

This allows routing information to be exchanged across the enterprise network.

---

## DHCP Server and DHCP Relay

Server0 is configured as the centralized DHCP server for both VLANs.

The server is connected through a routed interface in the `10.0.7.0/30` network.

The server's IP address is `10.0.7.2`.

### DHCP Pools

Two DHCP pools are configured on Server0.

| Setting | VLAN 10 | VLAN 20 |
|---|---|---|
| Network | 192.168.1.0/24 | 192.168.2.0/24 |
| Starting IP | 192.168.1.5 | 192.168.2.25 |
| Default Gateway | 192.168.1.254 | 192.168.2.254 |

**Why the DHCP starting addresses were selected:**

The DHCP pools start from addresses that avoid infrastructure IP addresses already assigned to the distribution switches.

For example, VLAN 10 uses:

- DSW1 SVI: `192.168.1.1`
- DSW2 SVI: `192.168.1.2`
- HSRP virtual gateway: `192.168.1.254`

Starting DHCP allocation from `192.168.1.5` helps avoid assigning these infrastructure addresses to clients.

The same principle is applied to VLAN 20.

### DHCP Relay Configuration

Since Server0 is located on a different subnet from the clients, DHCP relay is configured on both distribution switches.

```cisco
interface vlan 10
ip helper-address 10.0.7.2

interface vlan 20
ip helper-address 10.0.7.2
```

**Why `ip helper-address` was used:**

DHCP clients initially send broadcast requests. Routers do not normally forward these broadcasts between different networks.

The `ip helper-address` command allows the distribution switches to forward DHCP requests to the remote DHCP server.

This makes it possible to use one centralized DHCP server for multiple VLANs.

---

## Port Security – Preventing Unauthorized Devices

Port Security is configured on the access ports of ASW1, ASW2, and ASW3.

The configuration uses sticky MAC address learning.

```cisco
interface range fa0/1-2
switchport port-security
switchport port-security mac-address sticky
switchport port-security maximum 1
switchport port-security violation restrict
```

### Why These Settings Were Used

**Sticky MAC Learning**

Instead of manually entering the MAC address of each connected device, the switch learns the address automatically and adds it to the running configuration.

**Maximum 1**

Each protected access port is intended to connect to one end device.

Limiting the number of secure MAC addresses to one prevents additional devices from using the same port.

**Violation Restrict**

When an unauthorized MAC address attempts to communicate through the port:

- Traffic from the unauthorized MAC address is dropped.
- The security violation counter increases.
- The interface remains operational instead of entering the err-disabled state.

**Security Benefit**

These settings provide basic Layer 2 access control and help prevent unauthorized devices from connecting through the access ports.

---

## DHCP Snooping – Protecting Against Rogue DHCP Servers

DHCP Snooping is enabled on all three access switches.

Its purpose is to prevent unauthorized DHCP servers from distributing incorrect network configurations to clients.

### Configuration

**ASW1:**

```cisco
ip dhcp snooping
ip dhcp snooping vlan 20

interface range fa0/3-4
ip dhcp snooping trust
```

**ASW2 and ASW3:**

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10

interface range fa0/3-4
ip dhcp snooping trust
```

### Why Were Uplink Ports Configured as Trusted?

DHCP Snooping classifies interfaces into two categories:

**Trusted Ports**

Trusted ports are allowed to receive DHCP server messages such as DHCPOFFER and DHCPACK.

The uplink interfaces connecting the access switches to the distribution layer are configured as trusted because legitimate DHCP server responses arrive through the network infrastructure.

**Untrusted Ports**

End-device-facing interfaces remain untrusted by default.

These ports are not allowed to introduce unauthorized DHCP server responses into the network.

### Security Benefit

Without DHCP Snooping, an unauthorized device could act as a rogue DHCP server and distribute incorrect IP addresses, gateways, or DNS settings.

DHCP Snooping helps prevent this by filtering DHCP server messages received through untrusted interfaces.

It also builds a DHCP Snooping binding table containing information about DHCP clients.

---

## Connectivity Testing

After completing the configurations, connectivity was tested to verify that the main network services were functioning.

The tests included:

- Obtaining IP addresses dynamically from Server0.
- Verifying communication between devices in different VLANs.
- Verifying connectivity from an end device toward the ISP.

These tests help confirm that DHCP, inter-VLAN routing, gateway redundancy, and routing toward the ISP are functioning.

---

## Screenshots

The following screenshots document the configurations and successful tests performed during the lab.

### Network Topology

**`Network-Topology`**

Displays the complete enterprise network topology, including the access, distribution, and core layers, along with the ISP connection and IP addressing.

### DHCP Configuration and Verification

**`PC11-dhcp-success`**

Shows PC11 obtaining its IP configuration dynamically after selecting DHCP instead of Static in Packet Tracer.

This demonstrates that the DHCP client successfully received an address from the configured DHCP service.

**`server0-pools`**

Shows the DHCP pools configured on Server0 for VLAN 10 and VLAN 20, including their starting IP addresses and default gateways.

### Trunk Configuration

**`show interfaces trunk-DSW1`**

Shows the trunk interfaces configured on DSW1.

**`show interfaces trunk-DSW2`**

Shows the trunk interfaces configured on DSW2.

These screenshots demonstrate the trunk configuration used to carry VLAN traffic between switches.

### DHCP Snooping

**`show ip dhcp snooping binding-asw2`**

Shows the DHCP Snooping binding table on ASW2, demonstrating the learned DHCP client bindings.

### OSPF Neighbor Verification

**`show ip ospf neighbor core1`**

Shows the OSPF neighbor relationships established on Core1.

**`show ip ospf neighbor-CORE2`**

Shows the OSPF neighbor relationships established on Core2.

These screenshots demonstrate OSPF adjacency formation between the routing devices.

### Port Security

**`show port security-asw3`**

Shows the Port Security status on ASW3, including the security configuration and violation mode.

### HSRP Verification

**`show standby brief-DSW1`**

Shows the HSRP status on DSW1, including its active and standby gateway roles.

**`show standby brief-DSW2`**

Shows the HSRP status on DSW2, demonstrating the complementary gateway roles for VLAN 10 and VLAN 20.

### VLAN Verification

**`show vlan brief-ASW1`**

Shows the VLAN configuration on ASW1.

**`show vlan brief-ASW2`**

Shows the VLAN configuration on ASW2.

### Connectivity Tests

**`success ping from pc9 to pc7`**

Demonstrates successful communication between PC9 and PC7, verifying connectivity between end devices.

**`success ping from pc11 to isp`**

Demonstrates successful connectivity from PC11 toward the ISP network.

---


## Saving Configurations

After completing the configurations on each switch and router, the running configurations were saved using:

```cisco
write memory
```

This ensures that the configurations are preserved after device restarts.
