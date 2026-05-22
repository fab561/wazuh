# Prompt 01a — Ubuntu Agent: Vulnerability Assessment + Syslog Monitoring

> **Copy the block below into your AI assistant.**

---

```
I have a Wazuh 4.14.x Manager already running on an Ubuntu 22.04 AWS EC2 instance.
I need to deploy an agent on a second Ubuntu 22.04 EC2 instance and configure Vulnerability Assessment and Syslog monitoring.

TASK 1 — Deploy the Wazuh Agent on Ubuntu EC2:
- Import the Wazuh GPG key to /usr/share/keyrings/wazuh.gpg
- Add the Wazuh 4.x apt repository to /etc/apt/sources.list.d/wazuh.list
- Install wazuh-agent with WAZUH_MANAGER env variable pointing to <MANAGER_IP>
- Enable and start with systemctl, then verify with systemctl status wazuh-agent

TASK 2 — Verify Agent Enrollment on the Manager:
- Run: sudo /var/ossec/bin/agent_control -l
- Expected: ID: 001, Name: ubuntu-agent, IP: 10.x.x.x, Status: Active

TASK 3 — Enable Vulnerability Detection on the Manager:
- Edit /var/ossec/etc/ossec.conf and add or update the <vulnerability-detection> block:
  <vulnerability-detection>
    <enabled>yes</enabled>
    <index-status>yes</index-status>
    <feed-update-interval>60m</feed-update-interval>
  </vulnerability-detection>
- Restart wazuh-manager
- Tail the log: sudo tail -f /var/ossec/logs/ossec.log | grep -i 'vulner'
- In Dashboard: Threat Intelligence → Vulnerability Detection → filter by agent name

TASK 4 — Configure Syslog Monitoring on the Agent:
- Edit /var/ossec/etc/ossec.conf and add localfile blocks for:
  /var/log/syslog (format: syslog)
  /var/log/auth.log (format: syslog)
  /var/log/kern.log (format: syslog)
- Optionally add a <remote> block on the Manager for UDP syslog on port 514
- Restart both agent and manager

TASK 5 — Test and Verify:
- Run: sudo ls /root  (triggers a sudo event in auth.log)
- On Manager: sudo tail -f /var/ossec/logs/alerts/alerts.log | grep -i 'syslog\|sudo'
- In Dashboard: Modules → Security Events → filter by agent name

Give me every config snippet and command for each task.
```

---

## Key Config Snippets

### GPG Key Import
```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | \
  gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
chmod 644 /usr/share/keyrings/wazuh.gpg
```

### Add Repository
```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
  https://packages.wazuh.com/4.x/apt/ stable main" | \
  sudo tee /etc/apt/sources.list.d/wazuh.list
```

### Install Agent
```bash
sudo apt-get update
sudo WAZUH_MANAGER='<MANAGER_IP>' apt-get install -y wazuh-agent
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

### Vulnerability Detection Block (`/var/ossec/etc/ossec.conf` on Manager)
```xml
<vulnerability-detection>
  <enabled>yes</enabled>
  <index-status>yes</index-status>
  <feed-update-interval>60m</feed-update-interval>
</vulnerability-detection>
```

### Syslog Localfile Blocks (Agent `ossec.conf`)
```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/syslog</location>
</localfile>

<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>

<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/kern.log</location>
</localfile>
```

### Optional Remote Syslog on Manager
```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>0.0.0.0/0</allowed-ips>
</remote>
```
