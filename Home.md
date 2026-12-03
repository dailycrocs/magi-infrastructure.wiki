# MAGI Infrastructure

**MAGI — Modular Automated Grid Infrastructure**

MAGI Infrastructure is a cybersecurity homelab project focused on networking,
virtualization, security monitoring, penetration testing, remote administration,
and selective infrastructure automation.

## Project Objectives

- **Monitoring** — Centralized visibility into the health and security of
  MAGI systems and network segments.
- **Automation** — Reproducible configuration and selected automated tasks
  that reduce repetitive administrative work.
- **Governance** — Documented decisions, reviewed changes, and administrator
  approval for security-sensitive actions.
- **Isolation** — Segmentation of systems and services by purpose and trust,
  including an isolated penetration-testing environment.

These objectives describe the project's focus. The MAGI acronym stands for
**Modular Automated Grid Infrastructure**.

## Research Question

How can a modular cybersecurity homelab be designed and evaluated to combine
network segmentation, virtualization, centralized security monitoring, secure
remote administration, isolated security testing, and selective automation
while remaining manageable by a single administrator?

## Current Status

**Current milestone:** Core Network & Firewall

The Scope, Research & Architecture phase is complete. OPNsense has been
selected and installed on MELCHIOR, and the administrator has installed
Proxmox VE on BALTHASAR (baseline verification pending). The project is
currently focused on documenting and verifying the SG2210P switch and
router-on-a-stick VLAN configuration, followed by firewall rules,
connectivity testing, and secure administrative access.

Configuration is tracked as completed, administrator-observed, planned, or
not yet verified. See [[Log]] and [[Design]] for details.

## Wiki

- [[Log]]
- [[Design]]
- [[Results]]
- [[Reading]]
- [[Appendix]]