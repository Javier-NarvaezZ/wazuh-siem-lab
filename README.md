# 🔍 Wazuh SIEM Lab - Centralized Security Monitoring & Incident Response

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: VirtualBox](https://img.shields.io/badge/Platform-VirtualBox-orange.svg)]()
[![SIEM: Wazuh 4.7.5](https://img.shields.io/badge/SIEM-Wazuh%204.7.5-blue.svg)](https://wazuh.com/)
[![IDS: Suricata 8.x](https://img.shields.io/badge/IDS-Suricata%208.x-red.svg)](https://suricata.io/)
[![CIS Score: 40%](https://img.shields.io/badge/CIS%20Score-40%25%20(AS--IS)-yellow.svg)]()

> Extension of the [Suricata IDS Lab](https://github.com/Javier-NarvaezZ/suricata-ids-lab). This project deploys Wazuh as a centralized SIEM, integrating network-level detection from Suricata with endpoint telemetry, file integrity monitoring, automated incident response, and CIS Benchmark compliance assessment.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Detection Capabilities](#detection-capabilities)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Attack Scenarios & Validation](#attack-scenarios--validation)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [Author](#author)

---

## Overview

The Suricata IDS lab established network-level threat detection. This second project addresses a gap that any IDS leaves open: visibility into what happens *inside* the endpoint once a threat reaches the system. Wazuh fills that gap by correlating OS logs, authentication events, file system changes, and network alerts from Suricata into a single analysis platform.

The lab was built on an isolated virtual environment using VirtualBox with three machines: a Wazuh Server (Ubuntu 26.04, 8GB RAM), a monitored endpoint running Suricata IDS (Ubuntu 26.04), and a Kali Linux attacker. All three machines operate on a bridged network (`192.168.40.0/24`) to replicate a realistic LAN segment.

**Key objectives:**

- Deploy Wazuh 4.7.5 as a centralized SIEM and connect Suricata as a monitored agent
- Validate multi-source event correlation: network alerts (Suricata) + OS logs + authentication events
- Demonstrate File Integrity Monitoring (FIM) detecting unauthorized file system changes
- Configure Active Response to automatically block attacker IPs upon brute force detection
- Assess endpoint security posture against CIS Ubuntu Linux 22.04 Benchmark v1.0.0

---

## Architecture

### Network Topology

```
┌─────────────────────────────────────────────────────────┐
│           Physical Network (Bridge Mode)                │
│                192.168.40.0/24                          │
└──────────┬──────────────────┬──────────────────┬────────┘
           │                  │                  │
  ┌────────▼────────┐ ┌───────▼────────┐ ┌───────▼────────┐
  │  Wazuh Server   │ │  Suricata-IDS  │ │   Kali Linux   │
  │  Ubuntu 26.04   │ │  Ubuntu 26.04  │ │  (Attacker)    │
  │ 192.168.40.29   │ │ 192.168.40.36  │ │ 192.168.40.33  │
  │                 │ │                │ │                │
  │  Wazuh Manager  │ │ Suricata 8.x   │ │  Nmap, Hydra   │
  │  Wazuh Indexer  │ │ Wazuh Agent    │ │  hping3        │
  │  Dashboard      │ │ (ID: 001)      │ │                │
  └─────────────────┘ └────────────────┘ └────────────────┘
           │                  │
           └──────────────────┘
         Events flow (port 1514/tcp)
         Agent registration (port 1515/tcp)
```

### Data Flow

```
[Kali Linux]
     │
     │ Attack traffic
     ▼
[Suricata IDS] ──── eve.json ────► [Wazuh Agent]
[OS Auth Logs] ─────────────────► [Wazuh Agent]
[File System]  ─── syscheck ────► [Wazuh Agent]
                                        │
                                        │ Port 1514/tcp
                                        ▼
                               [Wazuh Manager]
                                        │
                                        ▼
                               [Wazuh Indexer]
                                        │
                                        ▼
                               [Dashboard / Alerts]
```

### Infrastructure

| Component | OS | RAM | Role |
|-----------|-----|-----|------|
| **Wazuh Server** | Ubuntu 26.04 LTS | 8 GB | SIEM Manager + Indexer + Dashboard |
| **Suricata-IDS** | Ubuntu 26.04 LTS | 2 GB | IDS Engine + Monitored Endpoint |
| **Kali Linux** | Kali 2026.1 | 4 GB | Attack Simulation |

---

## Detection Capabilities

### Multi-Source Event Correlation

Wazuh aggregates events from four independent sources on the monitored endpoint, enabling cross-correlation that a standalone IDS cannot provide:

- **Network layer (Suricata):** `eve.json` parsed in real time, mapping alerts to Wazuh rule groups (`ids`, `suricata`)
- **Authentication layer:** `/var/log/auth.log` monitored for SSH failures, PAM events, and privilege escalation
- **File integrity layer:** `syscheck` module scanning `/etc`, `/bin`, `/sbin`, `/usr/bin`, `/usr/sbin` every 60 seconds
- **System layer:** `syslog`, `kern.log`, `dpkg.log` for OS-level activity

### Active Response

Upon detection of SSH brute force (rule 5763, ≥8 authentication failures), Wazuh triggers an automatic `firewall-drop` response on the monitored endpoint, blocking the attacker's IP for 180 seconds without manual intervention. This was validated against Kali Linux running Hydra with the rockyou.txt wordlist.

### CIS Benchmark Assessment (SCA)

Security Configuration Assessment ran against CIS Ubuntu Linux 22.04 LTS Benchmark v1.0.0, evaluating 182 controls across filesystem partitioning, network parameters, access control, and service hardening. The AS-IS score of the endpoint was **40% (73 passed / 107 failed)**, establishing a baseline for the hardening phase (Project 3 in the portfolio).

### MITRE ATT&CK Mapping

Detected techniques during the lab:

| Technique | ID | Tactic | Source |
|-----------|-----|--------|--------|
| Brute Force: Password Guessing | T1110.001 | Credential Access | auth.log |
| Remote Services: SSH | T1021.004 | Lateral Movement | sshd |
| Network Service Scanning | T1046 | Discovery | Suricata/eve.json |

---

## Prerequisites

### Software

- VirtualBox 6.1+ 
- Ubuntu Server 22.04 or 26.04 LTS ISO
- Kali Linux VirtualBox image
- Host machine with at least 16 GB RAM (lab uses ~14 GB across three VMs)

### Knowledge

- Familiarity with Linux administration and systemd service management
- Understanding of TCP/IP, SSH, and network segmentation concepts
- Completed [Suricata IDS Lab](https://github.com/Javier-NarvaezZ/suricata-ids-lab) or equivalent IDS experience

---

## Quick Start

### 1. Deploy Wazuh Server

```bash
# On the Wazuh Server VM
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash wazuh-install.sh -a -i

# Credentials are displayed at the end of installation
# Save them — they are required for Dashboard access
```

### 2. Install and Register the Wazuh Agent

```bash
# On the Suricata-IDS VM
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  sudo gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg \
  --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
  https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list

sudo apt-get update
sudo apt-get install wazuh-agent=4.7.5-1 -y
```

### 3. Configure Agent

```bash
# Point the agent to the Wazuh Manager
sudo nano /var/ossec/etc/ossec.conf
# Set: <address>192.168.40.29</address>

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### 4. Deploy Custom Configuration

```bash
sudo cp configs/ossec.conf /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-agent
```

### 5. Verify Connection

```bash
# On Wazuh Server
sudo /var/ossec/bin/agent_control -l
# Expected: ID: 001, Name: Suricata-IDS, Active
```

---

## Attack Scenarios & Validation

### Scenario 1 — Network Reconnaissance (Nmap)

```bash
# From Kali Linux
nmap -Pn -T4 --min-rate 200 192.168.40.36
```

**Expected detection:** Wazuh Security Events → `rule.groups: suricata` → alerts from Suricata `eve.json` with rule ID `86601`.

---

### Scenario 2 — SSH Brute Force + Active Response (Hydra)

```bash
# From Kali Linux
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://192.168.40.36 -t 4
```

**Expected detection:** 254 `authentication_failed` events, MITRE T1110.001 mapped, followed by automatic `firewall-drop` on the endpoint blocking `192.168.40.33` for 180 seconds.

```bash
# Monitor active response in real time (on Suricata-IDS VM)
sudo tail -f /var/ossec/logs/active-responses.log
```

---

### Scenario 3 — File Integrity Monitoring

```bash
# On Suricata-IDS VM — simulate unauthorized file creation
sudo touch /etc/cron.d/test-fim
sudo echo "cambio-$(date)" | sudo tee /etc/test-wazuh-fim
sudo chmod 777 /etc/test-wazuh-fim
```

**Expected detection:** Wazuh Dashboard → Agents → Suricata-IDS → Integrity Monitoring → `Files modified: /etc/test-wazuh-fim`, user `root`, action `modified`.

---

### Scenario 4 — CIS Benchmark Assessment

No attack required. The SCA module runs automatically on agent startup and every 12 hours thereafter. Results are visible at:

```
Dashboard → Agents → Suricata-IDS → Security Configuration Assessment → Inventory
```

---

### Validation Summary

| Scenario | Tool | Detection | Active Response |
|----------|------|-----------|----------------|
| Network scan | Nmap | 1,174+ Suricata alerts in SIEM | — |
| SSH brute force | Hydra | 254 auth failures, MITRE T1110.001 | IP blocked 180s |
| File modification | Manual | FIM alert, file + user + timestamp | — |
| CIS compliance | SCA module | 40% score, 107 failed controls | — |

---

## Project Structure

```
wazuh-siem-lab/
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── 01-architecture.md          # Network design and data flow
│   ├── 02-setup-guide.md           # Step-by-step installation with troubleshooting
│   ├── 03-detection-capabilities.md # FIM, SCA, Active Response configuration
│   ├── 04-attack-scenarios.md      # Testing methodology and commands
│   └── 05-results.md               # Metrics, findings, and analysis
│
├── configs/
│   └── ossec.conf                  # Wazuh agent configuration (sanitized)
│
├── scripts/
│   └── run-attacks.sh              # Automated attack simulation from Kali
│
└── evidence/
    └── screenshots/
        |── 00-virtualbox-topology.png
        ├── 01-virtualbox-topology.png
        ├── 02-suricata-service-active.png
        ├── 03-security-events-suricata-overview.png
        ├── 04-nmap-scan-kali.png
        ├── 05-security-events-agent001-overview.png
        ├── 06-brute-force-authentication-failed.png
        ├── 07-brute-force-top5-alerts.png
        ├── 08-active-response-firewall-drop.png
        ├── 09-active-response-ended.png
        ├── 10-fim-file-creation-command.png
        ├── 11-fim-dashboard-files-modified.png
        ├── 12-sca-score-overview.png
        ├── 13-sca-failed-checks-list.png
        ├── 14-sca-check-detail-compliance.png
        └── 15-rootcheck-trojan-detection.png      

        
```

---

## Documentation

- **[Architecture](docs/01-architecture.md)** — Network topology, VM specifications, and data flow
- **[Setup Guide](docs/02-setup-guide.md)** — Full installation walkthrough including known issues on Ubuntu 26.04
- **[Detection Capabilities](docs/03-detection-capabilities.md)** — FIM, SCA, and Active Response configuration details
- **[Attack Scenarios](docs/04-attack-scenarios.md)** — Penetration testing methodology and expected results
- **[Results & Analysis](docs/05-results.md)** — Detection metrics, CIS findings, and lessons learned

---

## Author

**Javier Andrés Narváez Hoyos**

- 🎓 Systems Engineering Student @ Universidad Simón Bolívar
- 🔐 Cybersecurity Portfolio | SOC Analyst in Training
- 📍 Barranquilla, Colombia
- 📧 javiernarvaez499@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/javier-narvaez-913ba5241/)
- 🐙 [GitHub](https://github.com/Javier-NarvaezZ)

---

> Part of a 7-project cybersecurity portfolio. Previous: [Suricata IDS Lab](https://github.com/Javier-NarvaezZ/suricata-ids-lab)

Built with 💙 for the cybersecurity community