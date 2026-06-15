# Detection Capabilities

## File Integrity Monitoring (FIM)

The `syscheck` module runs on the Wazuh agent and performs hash-based integrity checks on configured directories. On the first execution after agent startup, it builds a baseline database of all files — recording their MD5/SHA1/SHA256 hashes, permissions, ownership, and modification timestamps. On every subsequent scan, it compares the current state against that baseline and forwards any delta to the manager as a syscheck alert.

The scan frequency was reduced from the default 43200 seconds (12 hours) to 60 seconds for lab purposes. This makes FIM events observable in real time during attack simulations:

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>60</frequency>
  <scan_on_start>yes</scan_on_start>
  <directories>/etc,/usr/bin,/usr/sbin</directories>
  <directories>/bin,/sbin,/boot</directories>
</syscheck>
```

During the lab, two file system modifications were detected: creation of `/etc/cron.d/test-fim` and modification of `/etc/test-wazuh-fim`. Both events were attributed to `root` and appeared in the Dashboard under `Integrity Monitoring → Files modified` within one scan cycle.

In a production environment, FIM alerts on `/etc/cron.d/` would trigger an immediate investigation — that directory is a known persistence mechanism used by attackers to survive reboots.

## Active Response

Active Response allows Wazuh to execute scripts on the monitored endpoint automatically when specific rules fire. The configuration in `ossec.conf` on the manager links rule 5763 (SSH brute force) to the built-in `firewall-drop` script:

```xml
<!-- Configured on Wazuh Manager -->
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

Rule 5763 fires when Wazuh detects 8 or more SSH authentication failures from the same source IP within a short time window. Upon triggering, the manager sends an instruction to the agent's `wazuh-execd` process, which executes `firewall-drop` locally. The script adds an `iptables` DROP rule for the attacker's IP and removes it after 180 seconds.

The response was validated by running Hydra from Kali Linux (`192.168.40.33`) against the Suricata-IDS endpoint. The `active-responses.log` on the endpoint confirmed the block:

```
2026/06/10 21:46:35 active-response/bin/firewall-drop: Starting
{"command":"add","parameters":{"extra_args":[],"alert":{...
"description":"sshd: brute force trying to get access to the system"...
{"command":"add","parameters":{"keys":["192.168.40.33"]}}
2026/06/10 21:46:35 active-response/bin/firewall-drop: Ended
```

## Security Configuration Assessment (SCA)

The SCA module evaluates the endpoint against the CIS Ubuntu Linux 22.04 LTS Benchmark v1.0.0, a set of 182 prescriptive security controls covering filesystem configuration, software updates, network parameters, logging, access control, and service hardening.

Each check has four possible outcomes: `Passed`, `Failed`, `Not applicable`, or `Error`. The score is calculated as `passed / (passed + failed) × 100`.

**AS-IS Assessment Results (baseline scan — no hardening applied):**

| Metric | Value |
|--------|-------|
| Score | 40% |
| Passed | 73 |
| Failed | 107 |
| Not applicable | 2 |
| Scan completed | Jun 10, 2026 @ 17:55:02 |

The 107 failed controls fall into three main categories. Filesystem partitioning accounts for the largest block of failures — CIS requires `/tmp`, `/var`, `/var/log`, and `/var/log/audit` to be mounted as separate partitions with specific mount options (`noexec`, `nosuid`, `nodev`). A default Ubuntu installation uses a single root partition, failing all of these checks. Network parameter hardening represents a second cluster of failures, primarily around IPv4/IPv6 forwarding and ICMP redirect acceptance settings. Access control failures cover items such as password aging policies and the absence of a login banner.

These findings serve as the input scope for Project 3 (System Hardening under CIS Benchmark), where each failed control will be remediated and the score improvement documented.

Each failed check includes a `Rationale`, `Remediation` steps, and a compliance mapping covering CIS, MITRE ATT&CK, NIST SP 800-53, PCI DSS, HIPAA, and SOC 2. The detail view for check 28500 (`Ensure /tmp is a separate partition`) maps to MITRE tactic TA0005 (Defense Evasion) and technique T1499, illustrating how a misconfiguration at the filesystem level translates into a concrete attack surface.

## Multi-Source Event Correlation

The primary value of a SIEM over a standalone IDS is the ability to correlate events from independent sources. The brute force scenario demonstrates this: Suricata generates network-level alerts as Hydra's TCP SYN packets hit the SSH port; simultaneously, the OS authentication layer writes failed password entries to `auth.log`; PAM logs the credential check failures; and `syslog` records the service-level events. Wazuh collects all four streams and presents them under a unified timeline.

The Dashboard view for `rule.groups:authentication_failed` on agent 001 showed 254 events across five rule groups (`authentication_failed`, `syslog`, `pam`, `sshd`, `access_control`) concentrated in a 30-minute window — a pattern that would immediately stand out in any SOC analyst's queue and that no single log source would reveal in isolation.
