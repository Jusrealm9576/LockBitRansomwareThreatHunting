# LockBit Ransomware Simulation & Threat Hunting

A lab project where I run a LockBit-style ransomware intrusion end to end—RDP brute-force, credential dumping, exfiltration, and ransomware deployment—then detect every stage of it using Sysmon, Suricata, and Wazuh.

## Start here

Read [`blog.md`](blog.md) for the full write-up: the attack lifecycle, the detection dashboards, the Wazuh queries, the indicators of compromise, and what I took away from building both sides.

## Repository layout

- `blog.md` — the detailed technical write-up with figures, findings, and detection queries
- `images/` — screenshots from each stage of the attack and the Wazuh hunt
- `scripts/` — supporting notes and any data-prep utilities

## Scope and safety

This documents a controlled lab I own and operate. Don't run any of this against systems you don't own or have explicit written permission to test. The "exfiltration site" was a local VSFTPD box standing in for the remote server in the original LockBit case; it was never a real external service.

The attack was modeled on The DFIR Report's June 2020 LockBit analysis. The write-up deliberately keeps operational commands out—it's about detection, not a how-to.
