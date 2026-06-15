# Setup Guide

## Prerequisites

Before starting, ensure the Suricata-IDS VM from the previous project is operational and reachable on the local network. The Wazuh agent will be installed on that same machine, so its IP address (`192.168.40.36`) must be stable — configure a static IP via Netplan if DHCP assigns different addresses across reboots.

## 1. Wazuh Server Deployment

Create a new Ubuntu 26.04 VM with the specifications listed in `01-architecture.md`, configure the network adapter as **Bridged**, and boot from the Ubuntu Server ISO. During installation, select **Install OpenSSH server** to enable remote management.

Once the system is up, run the official Wazuh installation script. The `-i` flag is required on Ubuntu 26.04 since Wazuh 4.7 officially supports up to Ubuntu 22.04 — the flag skips the OS version check without affecting functionality:

```bash
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash wazuh-install.sh -a -i
```

Installation takes between 10 and 20 minutes. At completion, the script outputs the admin credentials and the Dashboard URL:

```
INFO: --- Summary ---
INFO: You can access the web interface https://<WAZUH_IP>
    User: admin
    Password: <generated_password>
```

Save these credentials — they are only displayed once. If lost, they can be recovered from the installation archive:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

Verify all internal services started correctly:

```bash
sudo systemctl status wazuh-manager
# All processes should appear: wazuh-db, wazuh-analysisd, wazuh-remoted,
# wazuh-syscheckd, wazuh-logcollector, wazuh-modulesd
```

## 2. Wazuh Agent Installation on Suricata-IDS

Connect to the Suricata-IDS VM via SSH from the host machine. Before installing any packages, synchronize the system clock — a time drift of more than a few minutes will cause the Wazuh package repository to reject connections with a certificate validity error:

```bash
sudo apt-get install chrony -y
sudo chronyd -q
date  # Verify the date matches real time
```

Add the Wazuh GPG key and repository:

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  sudo gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg \
  --import && sudo chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
  https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list
```

Install the agent pinned to the same version as the manager. Installing a newer agent version causes registration to fail with `Agent version must be lower or equal to manager version`:

```bash
sudo apt-get update
sudo apt-get install wazuh-agent=4.7.5-1 -y
```

## 3. Agent Configuration

Point the agent to the Wazuh Manager by editing `ossec.conf` directly. The `dpkg-reconfigure` method does not work correctly with Wazuh and will throw a `gen_ossec.sh: not found` error:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Locate the `<client>` block and set the manager address:

```xml
<client>
  <server>
    <address>192.168.40.29</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

Deploy the full custom configuration from this repository, which includes Suricata log integration, FIM configuration, and active response settings:

```bash
sudo cp configs/ossec.conf /var/ossec/etc/ossec.conf
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

## 4. Verify Agent Registration

On the Wazuh Server, confirm the agent registered and connected successfully:

```bash
sudo /var/ossec/bin/agent_control -l
# Expected output:
# ID: 000, Name: Wazuh (server), IP: 127.0.0.1, Active/Local
# ID: 001, Name: Suricata-IDS, IP: any, Active
```

If the agent appears as `Never connected`, the most common cause is a version mismatch. Verify both versions match:

```bash
# On Wazuh Server
sudo /var/ossec/bin/wazuh-control info | grep version

# On Suricata-IDS
/var/ossec/bin/wazuh-agentd --version
```

## 5. Suricata Integration

The agent is configured to read Suricata's `eve.json` output and forward it to the manager. Confirm Suricata is writing events to the expected path:

```bash
sudo tail -5 /var/log/suricata/eve.json
```

The `stats` event type must be excluded from `eve.json` output. Suricata's statistics records contain several hundred fields, which exceeds Wazuh's JSON decoder limit and generates continuous `Too many fields for JSON decoder` errors on the manager. Remove the stats type from the Suricata configuration:

```bash
sudo sed -i '/- stats/d' /etc/suricata/suricata.yaml
sudo systemctl restart suricata
```

Verify the Suricata service is listening on the correct network interface (`enp0s3`, not `enp0s8`):

```bash
sudo systemctl status suricata | grep "enp0s"
# Expected: -i enp0s3
```

## 6. SCA Policy Compatibility Fix

The CIS Ubuntu 22.04 benchmark policy includes a version check that prevents it from running on Ubuntu 26.04. The check compares the content of `/etc/os-release` against the string `Ubuntu 22.04`. Remove the version pin to allow the policy to run on any Ubuntu release:

```bash
sudo sed -i 's/f:\/etc\/os-release -> r:Ubuntu 22.04/f:\/etc\/os-release -> r:Ubuntu/' \
  /var/ossec/ruleset/sca/cis_ubuntu22-04.yml

sudo systemctl restart wazuh-agent
# Wait ~60 seconds for the first SCA scan to complete
```

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Too many fields for JSON decoder` | Suricata `stats` events in `eve.json` | Remove `- stats` from suricata.yaml eve-log types |
| `Agent version must be lower or equal` | Agent newer than manager | Install `wazuh-agent=4.7.5-1` explicitly |
| `gen_ossec.sh: not found` | Using `dpkg-reconfigure` for agent config | Edit `/var/ossec/etc/ossec.conf` directly |
| `Release file is not valid yet` | VM clock out of sync | Run `sudo date -s "YYYY-MM-DD HH:MM:SS"` |
| Suricata not detecting traffic | Wrong interface in `suricata.yaml` | Set `af-packet: interface: enp0s3` in override.conf |
| SCA shows `No scans available` | Version check failing on Ubuntu 26.04 | Apply SCA policy compatibility fix above |
