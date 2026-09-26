# MAGI Design

This page records the reasoning behind major MAGI architecture and
implementation decisions.

## Current Design Principles

- MAGI should remain modular so systems and services can be added or replaced.
- Network segments should be separated according to purpose and trust.
- Administrative access should be centralized and secured.
- Security monitoring should collect information from multiple MAGI systems.
- Penetration testing should remain isolated from unrelated systems.
- Automation should reduce repetitive administrative work without removing
  necessary administrator control.

## Preliminary Machine Roles

The following role assignments are initial design decisions based on the
hardware inventory completed during Milestone 1. These roles are not final
and may change as the firewall platform, network architecture, and service
requirements are further defined.

### MELCHIOR

**Preliminary Role:** Network/security appliance candidate

MELCHIOR has the smallest storage capacity of the three OptiPlex systems,
which makes it a reasonable candidate for a focused infrastructure or network
security role rather than a heavier virtualization workload.

This role is still preliminary because the system currently has only one
onboard Ethernet port, so the final firewall or routing design has not yet
been determined.

### BALTHASAR

**Preliminary Role:** Primary virtualization host

BALTHASAR has 16 GB of memory and both SATA and M.2 storage available, giving
it flexibility for hosting multiple infrastructure virtual machines.

The BIOS/RTC warning identified during hardware inspection will need to be
addressed before the system is placed into regular service.

### CASPER

**Preliminary Role:** Secondary virtualization / security-services host

CASPER has similar processor, memory, and storage capabilities to BALTHASAR
and is suitable for additional virtual machines or dedicated security
services.

Its exact workload will be determined after the virtualization and monitoring
architecture are designed.

### DOGMA

**Preliminary Role:** Lightweight utility or management node

DOGMA is a 10ZiG thin client and appears better suited to a lightweight,
dedicated infrastructure function than to heavy virtualization workloads.

Its final role remains open because several internal hardware specifications
could not be verified due to the password-protected UEFI Setup Utility.

### Raspberry Pi

**Preliminary Role:** Dedicated Pi-hole / DNS filtering system

The planned Raspberry Pi will provide a small, dedicated platform for network
DNS filtering using Pi-hole.

Keeping this service on separate physical hardware reduces its dependence on
the main virtualization hosts.

## Firewall Platform Comparison

MAGI requires a firewall platform that can support network segmentation,
secure remote access, centralized administration, and future security
monitoring while remaining manageable in a small homelab environment.

### MAGI Requirements

The firewall platform should support:

- VLAN-based network segmentation
- VPN-based remote administration
- IDS/IPS capabilities
- Web-based administration
- Compatibility with managed switches
- Support for additional packages or plugins
- Operation on the available x86-64 MAGI hardware
- Documentation suitable for troubleshooting and continued learning

### pfSense

pfSense supports VLAN-based segmentation and multiple VPN technologies,
including WireGuard through its package system. It can also provide IDS/IPS
capabilities through packages such as Suricata.

pfSense is widely used as a firewall and routing platform and provides a
web-based management interface suitable for a homelab environment.

### OPNsense

OPNsense also supports VLAN-based segmentation and multiple VPN technologies,
including WireGuard. Its intrusion detection and prevention functionality is
based on Suricata.

OPNsense provides a web-based management interface and a plugin system for
adding additional functionality.

### Current Comparison

Both pfSense and OPNsense satisfy the major functional requirements currently
identified for MAGI. Both can provide VLAN segmentation, VPN connectivity,
firewall rules, and IDS/IPS capabilities.

The primary hardware concern is not processor, memory, or storage capacity.
The current OptiPlex systems have only one onboard Ethernet interface, so the
final firewall design must determine whether an additional network interface
will be installed or whether VLAN trunking will be used.

### Preliminary Decision

The final firewall platform selection is deferred until the managed switch
requirements and initial MAGI network architecture are defined.

At this stage, both pfSense and OPNsense remain viable candidates. The final
decision will consider the physical interface design, VLAN architecture,
management workflow, and the requirements identified during the next design
steps.

## Managed PoE Switch Requirements

MAGI requires a managed Ethernet switch that can support network segmentation,
future expansion, and powered network devices while remaining practical for a
small homelab environment.

### Required Features

The managed switch should support:

- IEEE 802.1Q VLAN tagging
- Managed configuration through a web interface or similar management method
- Gigabit Ethernet on access ports
- Trunk ports for carrying multiple VLANs between network devices
- Port-based VLAN assignment
- PoE capability for devices such as cameras or other powered endpoints
- Enough ports for the current MAGI systems with room for future expansion
- Port status and traffic monitoring
- Reliable operation in a small homelab environment
- Front-facing Ethernet ports for easier physical access and cable management
- Compatibility with the planned Raspberry Pi and other MAGI infrastructure

### Preferred Features

The following features are preferred but are not currently required:

- PoE+ support
- At least 8 managed Ethernet ports
- More than 8 ports if cost remains reasonable
- Fanless or low-noise operation
- Link aggregation support
- Port mirroring for future monitoring and IDS testing
- SNMP support for centralized monitoring

### Current Design Considerations

The switch will play an important role in MAGI's network segmentation design.
It will need to support VLAN trunks between the firewall, virtualization
systems, and other infrastructure devices.

PoE support is included to allow future powered devices, such as network
cameras, to be added without requiring separate power adapters.

The exact switch model has not yet been selected. Product selection will be
performed after the architecture and VLAN requirements are further defined.

## Decisions To Be Documented

Future entries will record decisions such as:

- Refining hardware roles as the architecture develops
- Firewall platform selection
- Managed switch model selection
- Network segmentation and VLAN design
- Virtualization architecture
- Security monitoring architecture
- Remote administration design
- Automation strategy

Rejected alternatives and the reasons they were not selected will also be
recorded here.