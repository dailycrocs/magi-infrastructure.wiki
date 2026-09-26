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

## Decisions To Be Documented

Future entries will record decisions such as:

- Refining hardware roles as the architecture develops
- Firewall platform selection
- Managed switch requirements
- Network segmentation and VLAN design
- Virtualization architecture
- Security monitoring architecture
- Remote administration design
- Automation strategy

Rejected alternatives and the reasons they were not selected will also be
recorded here.