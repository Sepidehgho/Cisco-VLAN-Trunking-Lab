# Cisco-VLAN-Trunking-Lab
VLAN segmentation and 802.1Q trunk configuration using Cisco Packet Tracer
# VLAN Configuration and Trunking – Cisco Packet Tracer

## Project Overview

This project demonstrates VLAN segmentation and trunk configuration between two Cisco switches using Cisco Packet Tracer.

The main objective is to establish communication between devices belonging to the same VLAN across different switches while maintaining isolation between different VLANs.

## Network Topology

- 2 Cisco switches (SW1 and SW2)
- 12 end devices
- 3 VLANs
- Access ports for end devices
- 802.1Q trunk link between switches

## VLAN and IP Addressing

| VLAN ID | Network | SW1 Hosts | SW2 Hosts |
|---|---|---|---|
| VLAN 10 | 192.168.10.0/24 | .10, .11 | .12, .13 |
| VLAN 20 | 192.168.20.0/24 | .10, .11 | .12, .13 |
| VLAN 30 | 192.168.30.0/24 | .10, .11 | .12, .13 |

Subnet Mask: 255.255.255.0

## Configuration

### 1. VLAN Creation

```bash
enable
configure terminal
vlan 10
exit
vlan 20
exit
vlan 30
exit
```

### 2. Access Port Configuration

Example for VLAN 10:

```bash
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit
```

### 3. Trunk Port Configuration

```bash
interface gigabitEthernet 0/1
switchport mode trunk
exit
```

### 4. Verification Commands

```bash
show vlan brief
show interfaces trunk
show interfaces switchport
```

## Expected Results

- Devices within the same VLAN can communicate across both switches.
- Devices in different VLANs cannot communicate without Inter-VLAN Routing.
- The trunk link carries traffic from multiple VLANs using IEEE 802.1Q.
- Each VLAN represents a separate broadcast domain.

## Skills Demonstrated

- Network segmentation
- VLAN configuration
- Access and trunk port configuration
- IEEE 802.1Q VLAN tagging
- IPv4 addressing and subnetting
- Network connectivity testing
- Cisco IOS CLI
- Cisco Packet Tracer

## Tools Used

- Cisco Packet Tracer
- Cisco IOS

## Conclusion

This lab demonstrates how VLANs improve network segmentation, security, and traffic management while allowing multiple VLANs to communicate across a shared physical trunk link without removing VLAN isolation.
