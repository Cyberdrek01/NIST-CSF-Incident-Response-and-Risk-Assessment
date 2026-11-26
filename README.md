# Network Incident Analysis & Security Risk Assessment (NIST CSF)

## Overview
This repository contains two structured cybersecurity analysis deliverables completed as part of hands-on defensive security training:
1. **Incident Report Analysis (NIST CSF):** Root-cause analysis, containment, and recovery planning for a two-hour volumetric ICMP flood Denial-of-Service (DoS) outage.
2. **Security Risk Assessment Report:** Post-breach vulnerability analysis and network hardening recommendations covering credential security, multifactor authentication (MFA), and perimeter firewall filtering.

---

## Repository Contents

| Directory | Deliverable | Key Frameworks & Controls |
| :--- | :--- | :--- |
| `incident-report-analysis/` | ICMP Flood DoS Incident Report | NIST CSF (Identify, Protect, Detect, Respond, Recover), ICMP Rate Limiting, Ingress Anti-Spoofing, IDS/IPS |
| `security-risk-assessment/` | Post-Breach Network Risk Assessment | NIST Password Guidelines (Salting & Hashing), Multifactor Authentication (MFA), Firewall Maintenance & Port Filtering |

---

## 1. Incident Report Analysis Summary
* **Incident Type:** Volumetric Denial-of-Service (ICMP Ping Flood) exploiting an unconfigured perimeter firewall.
* **Impact:** Two-hour internal network disruption affecting web design, graphic design, and marketing operations.
* **Key Mitigations Mapped to NIST CSF:**
  * **Identify:** Audited perimeter firewall configurations, network infrastructure, and access controls to isolate the misconfigured firewall rule.
  * **Protect:** Configured ICMP rate limiting, source IP address verification (anti-spoofing), and IDS/IPS packet filtering.
  * **Detect:** Deployed continuous network traffic monitoring with baseline alerting and IDS signature inspection.
  * **Respond:** Blocked external ICMP traffic at the perimeter, isolated non-critical services to preserve bandwidth, and documented containment runbooks.
  * **Recover:** Restored critical internal services first, followed by non-critical services, after verifying traffic stability.

---

## 2. Security Risk Assessment Summary
* **Vulnerabilities Identified:**
  1. Shared employee passwords across accounts.
  2. Default administrator password left active on the customer database.
  3. Unconfigured firewalls lacking inbound/outbound traffic filtering rules.
  4. Absence of Multifactor Authentication (MFA).
* **Recommended Hardening Controls:**
  * **Password Policies:** Eliminate shared and default credentials; enforce unique passwords stored with cryptographic salting and hashing per NIST guidelines.
  * **Multifactor Authentication (MFA):** Enforce two-factor verification across employee accounts, VPNs, and database admin interfaces.
  * **Firewall Maintenance & Port Filtering:** Implement explicit allow/deny rules, close unused ports, and schedule regular firewall rule audits.

---

## AI Assistance Disclosure
AI assistance was used for editorial formatting and structuring of the Markdown documentation; all scenario analyses, NIST CSF mappings, and technical remediation controls were authored and verified by the repository owner.
