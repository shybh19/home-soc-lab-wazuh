# Home SOC Lab Wazuh

A home SOC (Security Operations Center) lab built in VirtualBox, with **Wazuh SIEM** monitoring a **Windows 11 endpoint**, attacked from **Kali Linux**, used to practice log analysis and incident triage.

![Architecture diagram](architecture-diagram.png)

## Overview

| Component | Role |
|---|---|
| **Kali Linux** | Attacker machine — runs scans and attacks |
| **Windows 11 + Sysmon** | Victim endpoint — generates detailed security event logs |
| **Wazuh** | SIEM server — collects logs, applies detection rules, raises alerts |
| **Dashboard** | Where alerts are reviewed and investigated (analyst view) |

All machines run on an isolated VirtualBox NAT Network, separate from the host machine's own network.

## Tools Used

- VirtualBox
- Wazuh (SIEM)
- Sysmon (Windows event logging)
- Kali Linux
- Hydra

## What I Practiced

- Deploying a SIEM (Wazuh) from scratch and troubleshooting real startup/service issues
- Installing and managing the Wazuh agent on an endpoint
- Configuring Sysmon for detailed Windows event logging
- Running a brute-force attack in a controlled environment
- Correlating attacker-side tool output with defender-side SIEM logs, including a case where the two disagreed
- Reading alert fields (rule description, severity, MITRE mapping, source/target identifiers) to reconstruct what happened
- Distinguishing a benign false positive from a real attack using logon type, source IP, and workstation name
- Assessing true positive vs. false positive and real-world impact
- Containing an active attack (firewall-level IP block) and verifying containment from the defender side rather than trusting attacker-side tool output
- Performing eradication checks (accounts, scheduled tasks, services, registry run keys) to confirm no persistence was left behind
- Writing a structured incident report covering the full lifecycle: detection, containment, eradication, recovery, and lessons learned
- Writing a simulated SOC ticket and escalation note

## Setup Guides

- [Wazuh server setup](setup/wazuh-setup.md)
- [Windows victim setup](setup/windows-victim-setup.md)
- [Kali attacker setup](setup/kali-setup.md)
- [Sysmon configuration notes](detections/sysmon-config-notes.md)

## Incident Reports

- [01 — Hydra Brute-Force Attack Detection](incident-reports/01-hydra-bruteforce/01-hydra-bruteforce.md) (includes full incident lifecycle: detection, containment, eradication, recovery, and lessons learned)
- [02 — Local Failed Logon (Wrong Password)](incident-reports/02-wrong-password-local-logon/02-wrong-password-local-logon.md)
- [Ticket SOC-001](incident-reports/01-hydra-bruteforce/ticket-01.md) — simulated ticket for the Hydra incident

## Notes

This is a personal learning project built to prepare for SOC L1 analyst roles. All IP addresses shown are internal lab addresses (`10.0.2.x`) on an isolated virtual network.
