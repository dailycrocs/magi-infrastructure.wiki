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

## Decisions To Be Documented

Future entries will record decisions such as:

- Hardware roles for MELCHIOR, BALTHASAR, CASPER, DOGMA, and the Raspberry Pi
- Firewall platform selection
- Managed switch requirements
- Network segmentation and VLAN design
- Virtualization architecture
- Security monitoring architecture
- Remote administration design
- Automation strategy

Rejected alternatives and the reasons they were not selected will also be
recorded here.