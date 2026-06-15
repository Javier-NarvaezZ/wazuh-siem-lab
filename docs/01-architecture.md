# Architecture Overview

## Network Design

The lab replicates a simplified SOC infrastructure where a centralized SIEM collects telemetry from a monitored endpoint and a dedicated attacker machine generates controlled threat scenarios. All three virtual machines operate on a bridged network adapter, placing them on the same physical LAN segment (`192.168.40.0/24`) as the host machine. This configuration allows realistic traffic patterns without NAT translation artifacts that would otherwise distort network-level detections.

The Wazuh Server is intentionally isolated on its own VM rather than co-located with the Suricata endpoint. This reflects production architecture where the SIEM manager is never deployed on the same host it monitors — doing so would allow an attacker who compromises the endpoint to tamper with the evidence before it reaches the analysis platform.

## Network Topology

```
┌─────────────────────────────────────────────────────────────┐
│              Physical Host — Windows (32 GB RAM)            │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              VirtualBox Hypervisor                   │   │
│  │                                                      │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │Wazuh Server │  │Suricata-IDS │  │ Kali Linux  │  │   │
│  │  │192.168.40.29│  │192.168.40.36│  │192.168.40.33│  │   │
│  │  │             │  │             │  │             │  │   │
│  │  │  Manager    │  │ Suricata    │  │  Nmap       │  │   │
│  │  │  Indexer    │◄─┤ Wazuh Agent │  │  Hydra      │  │   │
│  │  │  Dashboard  │  │ eve.json    │  │  hping3     │  │   │
│  │  └─────────────┘  └──────┬──────┘  └──────┬──────┘  │   │
│  │                          │                │         │   │
│  │         ┌────────────────┴────────────────┘         │   │
│  │         │     Bridged Network — 192.168.40.0/24     │   │
│  └─────────┴────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Virtual Machine Specifications

| Component | OS | vCPU | RAM | Disk | Role |
|-----------|-----|------|-----|------|------|
| **Wazuh Server** | Ubuntu 26.04 LTS | 2 | 8 GB | 25 GB | SIEM Manager + Indexer + Dashboard |
| **Suricata-IDS** | Ubuntu 26.04 LTS | 1 | 2 GB | 20 GB | IDS Engine + Monitored Endpoint |
| **Kali Linux** | Kali 2026.1 | 2 | 4 GB | 80 GB | Attack Simulation |

The Wazuh Server requires a minimum of 4 GB RAM due to the Java-based OpenSearch indexer. Allocating 8 GB ensures stable operation during peak event ingestion — particularly during brute force scenarios where hundreds of authentication events are generated per minute.

## Component Architecture

### Wazuh Server

The server deployment bundles three services managed under a single `wazuh-manager.service` systemd unit:

- **Wazuh Manager** (`wazuh-analysisd`): receives events from agents on port 1514/tcp, applies detection rules, and triggers active responses
- **Wazuh Indexer** (OpenSearch): stores and indexes all alert data; accessible on port 9200
- **Wazuh Dashboard** (OpenSearch Dashboards): web interface served over HTTPS on port 443

Communication between the manager and agents uses AES encryption. Agent registration occurs on port 1515/tcp during the initial enrollment handshake, after which all event traffic moves to port 1514/tcp.

### Wazuh Agent (Suricata-IDS Endpoint)

The agent runs five concurrent processes, each responsible for a specific monitoring function:

| Process | Function |
|---------|----------|
| `wazuh-agentd` | Manages connection to the manager and event forwarding |
| `wazuh-logcollector` | Reads log files (`auth.log`, `syslog`, `eve.json`) |
| `wazuh-syscheckd` | File integrity monitoring across configured directories |
| `wazuh-modulesd` | Hosts SCA scanner and syscollector inventory modules |
| `wazuh-execd` | Executes active response scripts upon manager instruction |

### Data Sources Monitored

```
Suricata-IDS Endpoint
│
├── /var/log/suricata/eve.json     → Network alerts (IDS)
├── /var/log/auth.log              → SSH auth, sudo, PAM events
├── /var/log/syslog                → General system events
├── /var/log/kern.log              → Kernel-level events
├── /var/log/dpkg.log              → Package install/remove activity
│
├── Filesystem (syscheck)
│   ├── /etc                       → Configuration files
│   ├── /bin, /sbin                → System binaries
│   ├── /usr/bin, /usr/sbin        → User binaries
│   └── /boot                      → Boot files
│
└── SCA Module
    └── /var/ossec/ruleset/sca/cis_ubuntu22-04.yml
```

## Network Ports Reference

| Port | Protocol | Direction | Purpose |
|------|----------|-----------|---------|
| 1514 | TCP | Agent → Manager | Event forwarding |
| 1515 | TCP | Agent → Manager | Agent registration |
| 443  | TCP | Host → Dashboard | Web UI access |
| 9200 | TCP | Internal | OpenSearch API |
| 22   | TCP | Kali → Suricata-IDS | SSH brute force target |

## Design Decisions

**Bridged networking over NAT.** NAT would assign the VMs private IPs within VirtualBox's address space, preventing direct communication between Kali and the Suricata-IDS endpoint without port forwarding rules. Bridged mode places every VM on the same subnet as the physical host, which more accurately represents a real LAN environment and simplifies the network topology for documentation purposes.

**Separate VMs for server and endpoint.** Beyond the security rationale mentioned above, this separation allows independent lifecycle management: the Wazuh Server can be stopped during non-monitoring periods without affecting Suricata's operation, and the endpoint can be snapshotted before attack scenarios to enable environment resets.

**Agent version pinning.** Wazuh enforces a constraint where the agent version cannot exceed the manager version. The manager was deployed at version 4.7.5 via the official installation script, so the agent was explicitly pinned to `wazuh-agent=4.7.5-1` during installation. Installing the latest available agent package without version specification caused registration failures.
