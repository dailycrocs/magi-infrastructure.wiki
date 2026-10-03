# MAGI Project Log

This page records dated progress on the MAGI Infrastructure project, including
what was worked on, what happened, and decisions that were made.

### October 3, 2026

- Updated the MAGI architecture to use MELCHIOR as the firewall/router with a
  router-on-a-stick design through the TP-Link Omada SG2210P.
- Updated the hardware inventory to reflect the acquired Raspberry Pi 5 systems,
  SG2210P managed PoE+ switch, and current Raspberry Pi accessories.
- Completed Issue #7 and finalized the preliminary IP and VLAN design.
- Defined management, infrastructure, client, pentest, WAN-transit, and parking
  VLANs, with AI and IoT VLANs reserved for future use.
- Completed the initial MAGI architecture and network-planning phase.

### September 27, 2026

- Completed Issue #6 and merged the initial MAGI architecture into `main`.
- Created the initial high-level architecture diagram showing the planned path from the ISP gateway to a dedicated multi-NIC firewall appliance, managed PoE switch, and the major MAGI systems.
- Updated the architecture to use MELCHIOR as a network security / sensor node instead of the primary firewall candidate.
- Defined BALTHASAR and CASPER as the primary and secondary Proxmox virtualization systems.
- Defined DOGMA as a dedicated management and monitoring node.
- Added two planned Raspberry Pi 5 systems, ADAM and LILITH, for primary and secondary Pi-hole / DNS services.
- Added GEHIRN as a planned future GPU / AI node for local AI-assisted security and administrative tasks.
- Documented that the existing router may be reused as a wireless access point, with a dedicated PoE access point remaining a future option.
- Completed Issue #10 and updated the hardware inventory to reflect the current preliminary roles and planned hardware.
- Updated the Wiki Design page to reflect the current architecture and the decision to use a dedicated multi-NIC firewall appliance.
- The next design task is Issue #7, which will define the preliminary IP addressing, VLAN structure, network segmentation, and trust boundaries.

### September 25, 2026
- Defined the managed PoE switch requirements for MAGI.
- Identified required features including IEEE 802.1Q VLAN support, Gigabit Ethernet, managed configuration, trunking, port-based VLAN assignment, PoE capability, and room for future expansion.
- Identified preferred features including PoE+, low-noise operation, link aggregation, port mirroring, and SNMP support.
- Deferred selection of a specific switch model until the network architecture and VLAN requirements are further defined.
- Documented the switch requirements and design considerations on the Wiki Design page.

- Compared pfSense and OPNsense against MAGI firewall requirements.
- Confirmed that both platforms support the major features needed for MAGI, including VLAN segmentation, VPN connectivity, web-based administration, and IDS/IPS capabilities.
- Deferred the final firewall platform selection until the managed switch requirements and initial network architecture are defined.
- Documented the comparison and decision rationale on the Wiki Design page.

- Completed the initial MAGI hardware inventory.
- Documented MELCHIOR, BALTHASAR, CASPER, and DOGMA.
- Recorded verified hardware specifications, current operating systems, condition, and known limitations.
- Identified a BIOS/RTC warning on BALTHASAR for later follow-up.
- Confirmed DOGMA boots successfully into Proxmox VE, while its UEFI Setup Utility is password-protected.

- Assigned preliminary roles for MELCHIOR, BALTHASAR, CASPER, DOGMA, and the planned Raspberry Pi.
- Kept the role assignments intentionally flexible so they can be refined as the firewall, virtualization, monitoring, and network architecture are developed.
- Documented the role reasoning on the Wiki Design page.

### September 23, 2026

- The initial MAGI project-management structure has been established. The
repository structure, research and bibliography workflow, LaTeX paper template,
and project research question and scope have been completed and merged into
`main`.

- The working research question now defines MAGI as a modular cybersecurity
homelab that will combine network segmentation, virtualization, centralized
security monitoring, secure remote administration, isolated security testing,
and selective automation while remaining manageable by a single administrator.

- The next phase of the current milestone will document the available MAGI
hardware and begin defining preliminary system roles and architecture.