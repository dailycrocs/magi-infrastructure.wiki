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

**Role:** MAGI firewall / router

MELCHIOR provides the primary firewall and routing functions for the MAGI
environment.

The system was selected for this role because it has the smallest storage
capacity of the three OptiPlex systems, allowing BALTHASAR and CASPER to retain
their larger storage configurations for virtualization workloads.

MELCHIOR has only one onboard Ethernet interface. Because an additional
physical network adapter is not currently planned, the firewall will use a
router-on-a-stick design with the managed switch.

In the planned design, the Ethernet connection between MELCHIOR and the
managed switch operates as a VLAN trunk. The trunk carries the WAN-side
network and the internal MAGI VLANs as separate logical interfaces. The
managed switch keeps those networks logically separated, while the firewall
controls routing and traffic between them.

**Completed:** OPNsense was selected as the firewall platform and installed on
MELCHIOR (OPNsense 26.7 on ZFS) under Issue #14. The single onboard interface
is detected as `re0`.

**Storage limitation:** MELCHIOR uses a single-disk ZFS stripe. It provides
ZFS filesystem integrity features, such as checksums and copy-on-write, but no
disk redundancy or protection against physical SSD failure. Recovery from SSD
failure depends on reinstalling OPNsense and restoring a configuration backup
stored outside MELCHIOR. See `docs/network/melchior-opnsense-install.md` in the
main repository.

**Not yet verified:** the router-on-a-stick trunk, VLAN interfaces, and
switch configuration. The administrator has reported additional
configuration under Issue #15, which has not yet been documented or verified
in the repository.

### BALTHASAR

**Role:** Primary Proxmox virtualization host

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

ADAM is an acquired Raspberry Pi 5 with 16 GB of memory and an Active Cooler.

The system is planned to provide primary Pi-hole and DNS services for MAGI.

A combined PoE+ / NVMe HAT is planned so that ADAM can receive network
connectivity and power through the managed PoE+ switch while retaining the
option to add NVMe storage later.

ADAM can initially operate using microSD storage without an NVMe drive.

### LILITH

**Preliminary Role:** Secondary Pi-hole / DNS node

LILITH is an acquired Raspberry Pi 5 with 16 GB of memory and an Active Cooler.

The system is planned to provide redundant Pi-hole and DNS services so that
DNS remains available when ADAM is offline or undergoing maintenance.

Like ADAM, LILITH is planned to use a combined PoE+ / NVMe HAT for power over
Ethernet and optional future NVMe storage.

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

The original architecture considered using a dedicated multi-NIC firewall
appliance so that WAN and LAN traffic could use separate physical interfaces.

The current hardware plan instead assigns MELCHIOR to the firewall role.
Because MELCHIOR has only one onboard Ethernet interface, MAGI will use a
router-on-a-stick architecture.

A managed-switch port connected to MELCHIOR will operate as a VLAN trunk.
Separate VLANs will carry the WAN-side connection and internal MAGI networks
over the same physical Ethernet interface.

This design reduces the need for additional hardware but makes correct VLAN
configuration and switch security especially important.

### Decision

MELCHIOR serves as the MAGI firewall/router using its onboard Ethernet
interface and VLAN trunking through the managed switch.

**OPNsense Community Edition** was selected as the firewall platform
(Issue #14). Reasons:

- Its built-in API supports MAGI's long-term automation and reporting goals.
- Major upgrades are free and online on MELCHIOR's third-party hardware,
  reducing maintenance for a single administrator.
- WireGuard and Suricata are included without additional packages.
- Its open-source licensing model has been stable.

**Rejected alternative: pfSense.** pfSense met the functional requirements
and has a larger body of third-party guides. It was not selected because its
edition and upgrade model was changing at the time of the decision. On
third-party amd64 hardware such as MELCHIOR, pfSense major upgrades after
release 26.10 require a reinstall with configuration restore unless a
subscription is purchased. Netgate appliances include online upgrades, but
that exception does not apply to MAGI's hardware.

Trade-off accepted: fewer third-party guides than pfSense. The official
OPNsense documentation is the primary reference.

The full comparison is in `docs/network/firewall-platform.md` and the
installation record is in `docs/network/melchior-opnsense-install.md` in the
main repository. VLAN IDs, addressing, and trust boundaries are defined in
`docs/network/ip-vlan-plan.md`.

## Initial MAGI Architecture

The initial MAGI architecture has been revised to reflect the finalized
hardware plan.

The primary physical network components are:

- ISP gateway
- TP-Link Omada SG2210P managed PoE+ switch
- MELCHIOR acting as the firewall/router
- BALTHASAR and CASPER as Proxmox virtualization hosts
- DOGMA as the management and monitoring node
- ADAM and LILITH as redundant Pi-hole / DNS systems
- GEHIRN as a future GPU / AI node

Because MELCHIOR has only one physical Ethernet interface, the network will use
a router-on-a-stick design.

The ISP gateway will connect to a switch port assigned to a dedicated WAN-side
network. MELCHIOR will connect to the SG2210P through a VLAN trunk carrying the
WAN-side network and the internal MAGI VLANs.

Traffic between the Internet-facing network and MAGI's internal networks must
therefore pass through the firewall's logical interfaces even though the
networks share the same physical switch.

The SG2210P will also provide physical connectivity for the remaining MAGI
systems and PoE+ power for compatible devices.

Exact VLAN IDs, private IPv4 subnets, gateway addresses, device assignments,
and trust boundaries are intentionally deferred to the preliminary IP and VLAN
design.

## Managed PoE Switch

### Selected Switch

The managed switch selected for MAGI is the TP-Link Omada SG2210P.

The switch has been acquired and will act as the central physical network
connection point for the environment.

It will support the VLAN trunk used by MELCHIOR, VLAN assignment for MAGI
systems, PoE+ power for compatible devices such as ADAM and LILITH, network
monitoring, and future port-mirroring or security-monitoring requirements.

Exact port assignments and VLAN configuration will be documented during the
network design and implementation phases.

### MAGI Switch Requirements

The selected managed switch needs to support:

- IEEE 802.1Q VLAN tagging
- Managed configuration through a web interface or centralized controller
- Gigabit Ethernet access ports
- VLAN trunks carrying multiple networks
- Port-based VLAN assignment
- PoE+ for compatible powered devices
- Port status and traffic monitoring
- Port mirroring for security monitoring and IDS testing
- SNMP or similar monitoring capabilities
- Enough ports for the current MAGI environment with room for expansion

The SG2210P satisfies the primary switching requirements identified for the
current MAGI design.

### Role in the MAGI Network

The SG2210P will perform more than basic physical Ethernet switching.

It will provide the VLAN infrastructure required to separate MAGI systems
according to their purpose and trust level.

The switch will also provide the trunk used by MELCHIOR's router-on-a-stick
configuration.

Individual switch ports can later be assigned to the appropriate MAGI VLANs
based on the device connected to each port.

Virtualization hosts may require trunk connections so that virtual machines
belonging to different VLANs can use the same physical Proxmox Ethernet
interface.

The exact switch-port design will be developed after the preliminary IP and
VLAN structure is finalized.

## Raspberry Pi Power and Storage Design

ADAM and LILITH are planned to use combined PoE+ / NVMe HATs.

PoE+ will allow each Raspberry Pi to receive electrical power through its
Ethernet connection to the SG2210P, reducing the number of separate power
cables required in the rack.

The combined HATs will also provide the option to add NVMe storage.

NVMe storage is not required for the initial Pi-hole and DNS deployment.
ADAM and LILITH can initially boot from microSD cards, while NVMe drives can
be added later if their responsibilities expand to include additional
services, logs, containers, backups, or monitoring data.

Two separate Raspberry Pi M.2 HAT+ boards were acquired earlier but are no
longer planned for the final ADAM and LILITH configuration. They will be
retained as spare hardware or for possible future Raspberry Pi expansion.

## Virtualization Design Direction

BALTHASAR and CASPER will provide the primary virtualization capacity for
MAGI using Proxmox VE.

BALTHASAR is currently planned as the primary virtualization host, while
CASPER will provide additional capacity and support security-related
infrastructure.

Virtual machines hosted on these systems may include infrastructure,
directory, monitoring, logging, security, testing, or administrative services.

The Proxmox hosts will use virtual network bridges to connect virtual machines
to the physical MAGI network.

As VLANs are introduced, selected Proxmox connections may operate as VLAN
trunks so virtual machines can be assigned to different logical network
segments without requiring a separate physical Ethernet interface for every
network.

Exact virtual machine placement and Proxmox network configuration will be
documented during the virtualization and infrastructure implementation phase.

### BALTHASAR Proxmox Installation and Storage

**Completed (administrator-observed):** the administrator installed Proxmox
VE 9.3.1 on BALTHASAR and observed the following at the physical console:

- Proxmox VE installed onto the 250 GB SATA SSD using ext4.
- Hostname `balthasar`, management address `10.10.10.11/24`.
- Physical interface `nic0` and Linux bridge `vmbr0` both UP.
- Ethernet connected to the SG2210P.
- MELCHIOR (`10.10.10.1`) reachable by ping: 4 packets transmitted,
  4 received, 0% packet loss.

These results were observed by the administrator. They have not been
verified by an agent.

**Planned storage design (approved):**

- Proxmox VE on the 250 GB SATA SSD using ext4 with LVM-thin.
- The 256 GB M.2 NVMe SSD reserved for virtual machine and container storage.

**Not yet verified:**

- The LVM-thin layout on the SATA SSD.
- Configuration of the 256 GB M.2 NVMe SSD as VM and container storage.
- The Proxmox web interface, SSH access, and Internet connectivity.

Documentation and baseline verification are tracked in Issue #19.

BALTHASAR is the first virtualization host to be deployed. CASPER will be
integrated when its power adapter becomes available; initial deployment does
not depend on it.

## Management and Monitoring Design Direction

DOGMA will provide a lightweight centralized point for management and
monitoring.

Potential responsibilities include:

- Secure administrative access
- SSH administration
- Network and system health checks
- SNMP monitoring
- Lightweight dashboards
- Small administrative scripts
- Automation support

DOGMA is not currently intended to host resource-intensive security platforms.

Larger monitoring or SIEM workloads will instead be placed on systems with
greater CPU, memory, and storage capacity, such as virtual machines hosted on
BALTHASAR or CASPER.

## Security Monitoring Direction

MAGI is intended to centralize security information from multiple systems.

Future monitoring may include:

- Firewall events
- Authentication events
- Windows security events
- Linux system logs
- Proxmox events
- Network monitoring information
- IDS/IPS alerts
- DNS activity
- Security-testing activity

A SIEM platform such as Wazuh or another suitable monitoring platform may be
deployed within the virtualized infrastructure.

Port mirroring on the managed switch may also be used later to provide network
traffic visibility to a dedicated monitoring or sensor system.

The exact monitoring architecture will be determined after the core network
and virtualization environment are operational.

## Remote Administration Direction

MAGI will require secure remote administrative access.

Remote management should avoid exposing internal management interfaces
directly to the public Internet.

A VPN-based design is currently preferred so that administrators can
authenticate to the MAGI firewall before accessing internal management
systems.

The final remote-access design will be developed after the firewall platform
and VLAN structure are finalized.

## Adversary Simulation and Testing

MAGI will include an isolated environment for controlled security testing and
adversary simulation.

Testing systems should remain separated from management and unrelated
infrastructure networks.

The purpose of these simulations will be to generate controlled suspicious or
malicious activity so that MAGI's monitoring, logging, and detection systems
can be evaluated.

The testing environment may later include penetration-testing virtual machines,
intentionally vulnerable targets, or other controlled systems.

Firewall rules and VLAN boundaries will be used to limit the testing
environment's access to the rest of MAGI.

## Automation Direction

Automation will be introduced gradually after the core infrastructure is
stable.

Potential automation technologies include:

- Python
- Bash
- PowerShell
- APIs provided by MAGI services

Automation may be used for tasks such as:

- Health checks
- Configuration validation
- Log collection
- Report generation
- Backup tasks
- Service checks
- Administrative maintenance
- Security monitoring support

Automation should reduce repetitive work without removing necessary
administrator review or control.

### Ansible

Ansible is the preferred method for reproducible MAGI configuration.

- Ansible content will live in a top-level `ansible/` directory in the main
  repository.
- The administrator's WSL Ubuntu environment will act as the temporary
  Ansible control node. DOGMA may take over this role after its hardware
  assessment.
- Playbooks are run in check mode with diffs first. Check mode does not
  replace configuration backups, rollback procedures, or administrator
  approval.
- Secrets are kept in `ansible-vault` or outside the repository, and diff and
  log output is suppressed for secret-bearing tasks.
- Automatic upgrades are not configured on Proxmox hosts.

### Agent-Assisted Work

AI coding agents assist with implementation under the rules in `AGENTS.md`
and `CLAUDE.md`. Every change goes through an issue, a branch, and a
pull request that the administrator reviews and merges. Infrastructure
changes, destructive operations, and security-sensitive actions require
explicit administrator approval. Configuration is tracked as Documented,
Planned, or Verified live, and only verified results are recorded as
complete.

## Local AI Direction

GEHIRN is planned as a future local GPU and AI node.

The system is expected to reuse an NVIDIA RTX 3080 Ti and may provide local AI
services for MAGI.

Possible uses include:

- Security alert summarization
- Log analysis
- Event correlation assistance
- Investigation recommendations
- Incident-report drafting
- Administrative assistance
- Analysis of monitoring data

Initial AI integration will remain advisory.

AI systems will not initially be given unrestricted authority to automatically
change firewall rules, block systems, modify critical infrastructure, or
perform destructive actions.

Human approval will remain required for significant security and
infrastructure changes.

## Decisions To Be Documented

Future entries will record decisions such as:

- Router-on-a-stick VLAN and switch-port configuration (as built)
- Proxmox network configuration
- Virtual machine and infrastructure service placement
- Security monitoring and SIEM architecture
- Remote administration design
- Adversary simulation and detection-testing strategy
- Automation strategy
- Local AI integration

Existing hardware roles and architectural decisions may continue to be refined
as implementation and testing provide additional information.

Rejected alternatives and the reasons they were not selected will also be
recorded here.
