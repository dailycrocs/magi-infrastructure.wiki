# MAGI Project Log

This page records dated progress on the MAGI Infrastructure project, including
what was worked on, what happened, and decisions that were made.

### December 2, 2026

- Completed Issue #16 and merged Pull Request #17, adding `CLAUDE.md` and
  extending `AGENTS.md` with pull-request, wiki, and Ansible conventions.
- Documented Monitoring, Automation, Governance, and Isolation as project
  objectives. The MAGI acronym remains Modular Automated Grid Infrastructure.
- Adopted GitHub pull requests with administrator review for all merges.
- Approved the BALTHASAR storage plan: Proxmox VE on the 250 GB SATA SSD
  (ext4 with LVM-thin) and the 256 GB M.2 NVMe SSD for VM and container
  storage.
- The administrator installed Proxmox VE 9.3.1 on BALTHASAR onto the 250 GB
  SATA SSD using ext4. At the physical console, the administrator observed
  hostname `balthasar`, management address `10.10.10.11/24`, `nic0` and
  `vmbr0` UP, an Ethernet connection to the SG2210P, and a successful ping to
  MELCHIOR at `10.10.10.1` (4/4 packets, 0% loss). Not yet verified: the
  LVM-thin layout, configuration of the M.2 NVMe SSD, the web interface, SSH,
  and Internet connectivity. Documentation and baseline verification are
  tracked in Issue #19.
- Closed the Scope, Research, Architecture milestone and created the
  Evaluation & Final Research milestone.
- Chose the WSL Ubuntu environment as the temporary Ansible control node and
  a dedicated, passphrase-protected SSH key for infrastructure administration.
- Reconciled the Issue #14 documentation with the actual installation. After
  administrator review and corrections, Pull Request #18 was merged into
  `main` (merge commit `74a827f`).
- The administrator reported additional MELCHIOR and SG2210P configuration
  under Issue #15. It has not yet been documented or verified in the
  repository.

### November 27–28, 2026

- Completed Issue #14. Compared pfSense and OPNsense and selected OPNsense
  Community Edition for MELCHIOR.
- The administrator verified the OPNsense 26.7 installer image checksum and
  confirmed in live mode that MELCHIOR's interface (`re0`) and PNY CS900 SSD
  were detected.
- The administrator installed OPNsense 26.7 on a single-disk ZFS stripe,
  erasing the previous Proxmox VE installation.
- The administrator confirmed that MELCHIOR boots from the SSD, serves DHCP on
  the default LAN `192.168.1.1/24`, and that the web interface login works
  from a directly connected laptop.
- BIOS settings, a configuration backup, and power-loss restart were not
  recorded. See `docs/network/melchior-opnsense-install.md`.
- Deferred the setup wizard, VLANs, and firewall policy to Issue #15.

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