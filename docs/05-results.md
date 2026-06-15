# Results & Analysis

## Detection Metrics Summary

The following metrics were collected over a single lab session on June 10, 2026. All events originated from the Suricata-IDS agent (ID: 001) unless noted.

| Metric | Value |
|--------|-------|
| Total events collected (session window) | 9,887 |
| Suricata network alerts forwarded to SIEM | 1,174 |
| SSH authentication failures detected | 254 |
| FIM events (file modifications) | 2 |
| Active Response triggers | 1 |
| Attacker IP blocked automatically | 192.168.40.33 |
| Block duration | 180 seconds |
| CIS Benchmark score (AS-IS) | 40% |
| CIS controls passed | 73 / 182 |
| CIS controls failed | 107 / 182 |

## Scenario Analysis

### Network Reconnaissance

The Nmap scan generated over 1,174 events in the SIEM, all correctly attributed to agent 001 and classified under rule groups `ids` and `suricata`. The dominant alert was rule 86601 (`SURICATA Ethertype unknown`), which fires on broadcast and ARP traffic — expected noise during any active scan. High-fidelity scan signatures from the Emerging Threats ruleset would appear in the same pipeline, confirming that the integration between Suricata and Wazuh is functioning correctly across the full event chain: packet capture → Suricata analysis → `eve.json` → Wazuh agent → manager → indexer → Dashboard.

### SSH Brute Force and Active Response

The brute force scenario produced the most operationally significant result of the lab. 254 authentication failure events were generated and correctly classified across five rule groups (`authentication_failed`, `syslog`, `pam`, `sshd`, `access_control`), all within a 30-minute window. This concentration pattern — a sharp spike in a narrow time range — is exactly what a SOC analyst's triage queue is designed to surface.

The Active Response mechanism performed as configured: upon rule 5763 firing at the 8-failure threshold, the manager dispatched a `firewall-drop` instruction to the agent, which applied an `iptables` DROP rule against `192.168.40.33` in under one second. Hydra's connection attempts stopped immediately, as confirmed by the attacker terminal output. The block expired after 180 seconds, at which point the endpoint returned to its normal state without manual intervention.

This demonstrates a detection-to-containment cycle that requires zero analyst action — a capability relevant to any organization that cannot staff 24/7 SOC coverage.

### File Integrity Monitoring

Both monitored files (`/etc/cron.d/test-fim` and `/etc/test-wazuh-fim`) were detected within a single 60-second scan cycle. The Dashboard attributed both events to `root`, recorded the modification timestamp, and classified the action type as `modified`. No false negatives were observed for the files under `/etc`.

The FIM result highlights a detection gap that Suricata alone cannot address: a network IDS sees packets, not file system changes. An attacker who already has a foothold on the system and modifies `/etc/cron.d/` to establish persistence would generate no network traffic — Suricata would see nothing. Wazuh's syscheck module closes this gap.

### CIS Benchmark Assessment

The 40% AS-IS score is consistent with what a default Ubuntu Server installation would score — no hardening has been applied beyond the basic configuration required to run Suricata and the Wazuh agent. The 107 failed controls fall into three main categories:

**Filesystem partitioning (largest cluster):** CIS requires `/tmp`, `/var`, `/var/log`, and `/var/log/audit` to be separate mount points with `noexec`, `nosuid`, and `nodev` options. These are pre-installation requirements that cannot be applied to a running system without a full reinstall or logical volume restructuring. In a real deployment, these would be addressed at provisioning time using a hardened OS image or an infrastructure-as-code template.

**Network parameter hardening:** Controls covering `net.ipv4.conf.all.send_redirects`, `net.ipv4.conf.all.accept_source_route`, and related kernel parameters fail by default. These are remediable via `/etc/sysctl.conf` modifications and will be addressed in Project 3.

**Access control gaps:** Missing password aging policies (`PASS_MAX_DAYS`, `PASS_MIN_DAYS`), absent login banners (`/etc/motd`, `/etc/issue`), and permissive default `umask` settings represent the most straightforward remediations — configuration file changes that take effect immediately without a reboot.

The compliance mapping embedded in each failed check is particularly relevant for client-facing reporting: check 28500 (`/tmp` partition) maps simultaneously to CIS 1.1.2.1, NIST SP 800-53 AC-5 and AC-6, PCI DSS 7.1 and 7.1.1, HIPAA 164.308(a)(3), and SOC 2 CC5.2. A single technical finding becomes evidence of non-conformity across multiple frameworks — a dynamic that security auditors encounter daily.

## Key Observations

**On SIEM vs. IDS.** Suricata and Wazuh answer different questions. Suricata answers: *what network traffic is suspicious?* Wazuh answers: *what is happening on the system?* The brute force scenario illustrates why both are necessary: the network layer shows repeated TCP SYN packets to port 22; the OS layer shows which user account is being targeted, how many times the credential check failed, and whether the PAM stack processed the event — context that changes the analyst's response entirely.

**On Active Response tuning.** The 180-second block timeout is a starting point, not a production value. In a real environment, the timeout would be calibrated based on the threat actor's expected retry behavior. A more aggressive configuration would feed confirmed IPs into a persistent blocklist rather than a timed rule. The rule threshold (8 failures) would also be adjusted based on the organization's false positive tolerance — legitimate users occasionally mistype passwords, but rarely 8 times in rapid succession.

**On SCA as a continuous tool.** Running the CIS assessment once provides a baseline; running it continuously provides a drift detection mechanism. If a configuration that passes today fails next week, something changed — either a system update modified a setting, or someone altered the configuration manually. In the context of ISO 27001 control A.8.8 (Management of technical vulnerabilities), continuous SCA output serves as documented evidence of ongoing compliance monitoring.

## Comparison with Suricata Lab

| Capability | Suricata Lab | Wazuh SIEM Lab |
|------------|-------------|----------------|
| Network threat detection | ✅ | ✅ (via integration) |
| OS-level event monitoring | ❌ | ✅ |
| File integrity monitoring | ❌ | ✅ |
| Authentication event analysis | ❌ | ✅ |
| Automated incident response | ❌ | ✅ |
| Compliance assessment | ❌ | ✅ |
| MITRE ATT&CK mapping | Partial | ✅ |
| Centralized log management | ❌ | ✅ |

## Next Steps — Project 3

The CIS Benchmark results define the scope for the next project. The 107 failed controls will be prioritized by remediation effort and security impact. Network parameter controls and access management settings will be addressed first, as they require only configuration file changes. Filesystem partitioning controls will be documented as accepted risks for the lab environment, with a note explaining the production remediation approach (hardened OS image at provisioning time).

The expected outcome after hardening is a CIS score above 70%, with before/after screenshots and a control-by-control remediation log serving as the primary deliverable.
