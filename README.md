# NTCB - Enterprise Banking Network Security Assessment

## Project Overview

This project involves the design, deployment, and security assessment of a simulated enterprise banking network environment using Oracle VirtualBox.

The objective is to evaluate enterprise network architecture, infrastructure security, network segmentation, identity management, access controls, vulnerability exposure, and security monitoring.

The environment simulates a banking organisation with distinct network zones for management, users, servers, and demilitarised infrastructure (DMZ).

## Project Objectives

- Design a segmented enterprise banking network.
- Implement firewall-based network security.
- Deploy Windows Server 2022 and Active Directory.
- Establish centralised identity and access management.
- Conduct network discovery and vulnerability assessments.
- Evaluate security controls and identify weaknesses.
- Develop risk assessment and remediation recommendations.
- Document findings against recognised cybersecurity frameworks.

## Technology Stack

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtualisation |
| pfSense | Firewall and network gateway |
| Windows Server 2022 | Server infrastructure |
| Active Directory | Identity and access management |
| Kali Linux | Security testing |
| Metasploitable 2 | Vulnerability testing target |
| Wazuh | Planned security monitoring |
| Nessus | Planned vulnerability assessment |

## Network Architecture

| Network Zone | Network Address | Gateway |
|---|---|---|
| BANK-MGMT | 192.168.99.0/24 | 192.168.99.1 |
| BANK-USER | 192.168.10.0/24 | 192.168.10.1 |
| BANK-SERVER | 192.168.20.0/24 | 192.168.20.1 |
| BANK-DMZ | 192.168.30.0/24 | 192.168.30.1 |

## Infrastructure Deployment

- pfSense firewall deployed and configured.
- Network interfaces configured for the designated security zones.
- Windows Server 2022 Standard Evaluation installed.
- Server renamed to NTCB-DC01.
- Static server IP configured: 192.168.20.10.
- Metasploitable 2 deployed for controlled security testing.

Further infrastructure and security configurations will be documented as implementation progresses.

## Security Assessment Areas

1. Network architecture and segmentation.
2. Firewall rules and access control.
3. Active Directory security.
4. Identity and privilege management.
5. Vulnerability assessment.
6. Security monitoring and event analysis.
7. Risk assessment and remediation.

## Framework Alignment

- NIST Cybersecurity Framework 2.0
- CIS Critical Security Controls v8
- ISO/IEC 27001:2022

## Project Status

Ongoing.

Implementation evidence, technical configurations, assessment findings, and remediation recommendations will be added progressively.

## Disclaimer

This is an independent cybersecurity learning and portfolio project conducted within a controlled virtual laboratory environment. It does not represent an actual security assessment of a financial institution.

All security testing is restricted to authorised laboratory systems.

## Author

**Daniel Chidera Samuelobi**

Cybersecurity Professional | CompTIA Security+ Certified | Network Security | GRC

GitHub: https://github.com/Danchidera
