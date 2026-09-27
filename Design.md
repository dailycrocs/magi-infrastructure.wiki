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

The following role assignments are based on the hardware inventory and the
initial MAGI architecture developed during Milestone 1. These roles remain
preliminary and may continue to evolve as implementation and testing begin.

### MELCHIOR

**Preliminary Role:** Network security / sensor node

MELCHIOR has the smallest storage capacity of the three OptiPlex systems and
is planned for a focused network security role rather than general
virtualization.

The initial design considered MELCHIOR as a possible firewall system. However,
each OptiPlex has only one onboard Ethernet interface. The current architecture
instead uses a dedicated multi-NIC firewall appliance, which allows MELCHIOR
to remain available for security monitoring, packet capture, traffic analysis,
and other network-security functions.

### BALTHASAR

**Preliminary Role:** Primary Proxmox virtualization host

BALTHASAR has 16 GB of memory and both SATA and M.2 storage available, giving
it flexibility for hosting multiple infrastructure virtual machines.

The BIOS/RTC warning identified during hardware inspection will need to be
addressed before the system is placed into regular service.

### CASPER

**Preliminary Role:** Secondary Proxmox virtualization / security-services host

CASPER has similar processor, memory, and storage capabilities to BALTHASAR
and is planned to provide additional virtualization capacity and support
security-related services.

Its exact workloads will be determined as the infrastructure and monitoring
architecture are implemented.

### DOGMA

**Preliminary Role:** Dedicated management and monitoring node

DOGMA is a 10ZiG thin client and is planned for lightweight administrative
and monitoring functions rather than heavy virtualization.

Possible responsibilities include secure administrative access, lightweight
dashboards, SNMP monitoring, health checks, and small administrative or
automation scripts.

Several internal hardware specifications remain unverified because the UEFI
Setup Utility is password-protected.

### ADAM

**Preliminary Role:** Primary Pi-hole / DNS node

ADAM is a planned Raspberry Pi 5 that will provide primary Pi-hole and DNS
services for the MAGI environment.

Keeping DNS filtering on dedicated physical hardware reduces dependence on
the main virtualization hosts.

### LILITH

**Preliminary Role:** Secondary Pi-hole / DNS node

LILITH is a second planned Raspberry Pi 5 that will provide redundant Pi-hole
and DNS services.

The secondary system is intended to maintain DNS availability if ADAM is
offline for maintenance or becomes unavailable.

### GEHIRN

**Preliminary Role:** Future GPU / AI node

GEHIRN is a planned GPU workstation that will reuse an NVIDIA RTX 3080 Ti.

The node is intended to support local AI-assisted security and administrative
tasks such as alert summarization, log analysis, reporting, and investigation
assistance.

AI functionality will initially remain advisory, with significant security or
infrastructure changes requiring administrator approval.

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

The initial design considered using one of the Dell OptiPlex systems as the
firewall. However, each OptiPlex currently has only one onboard Ethernet
interface. A single-interface VLAN trunk design would be possible, but it
would make the firewall more dependent on switch configuration and would place
WAN and LAN traffic on the same physical interface.

The current architecture therefore uses a dedicated multi-NIC firewall
appliance with separate physical WAN and LAN interfaces.

### Preliminary Decision

MAGI will use a dedicated multi-NIC firewall appliance rather than assigning
one of the existing OptiPlex systems to the firewall role.

The firewall platform itself has not yet been selected. Both pfSense and
OPNsense remain viable candidates, and the final platform decision will be
made when the firewall hardware is selected and implementation begins.

## Initial MAGI Architecture

The initial architecture was completed during Milestone 1.

The planned physical flow is:

Internet → ISP Gateway → Dedicated Firewall Appliance → Managed PoE Switch

The ISP gateway will use bridge or IP passthrough mode where supported so that
the MAGI firewall can perform the primary routing and firewall functions.

The managed PoE switch will act as the central connection point for:

- MELCHIOR — Network security / sensor node
- BALTHASAR — Primary Proxmox virtualization host
- CASPER — Secondary Proxmox / security-services host
- DOGMA — Management and monitoring node
- ADAM — Primary Pi-hole / DNS
- LILITH — Secondary Pi-hole / DNS
- Wi-Fi access point
- GEHIRN — Future GPU / AI node

The current third-party router may be reused as a wireless access point by
placing it into AP mode. A dedicated PoE wireless access point may be added
later.

Detailed VLAN assignments, IP addressing, and trust boundaries are intentionally
deferred to the next design task.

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

- Preliminary IP addressing and VLAN design
- Firewall platform and appliance selection
- Managed switch model selection
- Virtualization architecture
- Infrastructure service placement
- Security monitoring architecture
- Remote administration design
- Adversary simulation and detection-testing strategy
- Automation strategy
- Local AI integration

Existing hardware roles and architectural decisions may also be refined as
implementation and testing provide additional information.

Rejected alternatives and the reasons they were not selected will also be recorded here.
