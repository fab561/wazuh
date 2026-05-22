# Quick Reference — Wazuh 4.14.x Lab

## Key File Paths

| Item | Path |
|---|---|
| Manager Config | `/var/ossec/etc/ossec.conf` |
| Agent Config (Linux) | `/var/ossec/etc/ossec.conf` |
| Agent Config (Windows) | `C:\Program Files (x86)\ossec-agent\ossec.conf` |
| Alert Log | `/var/ossec/logs/alerts/alerts.log` |
| Alert JSON | `/var/ossec/logs/alerts/alerts.json` |
| Active Response Log | `/var/ossec/logs/active-responses.log` |
| Manager Debug Log | `/var/ossec/logs/ossec.log` |
| Custom Rules Dir | `/var/ossec/etc/rules/` |
| Shared Group Config | `/var/ossec/etc/shared/<group>/` |
| Agent Keys | `/var/ossec/etc/client.keys` |
| YARA Rules Dir | `/var/ossec/active-response/yara/rules/` |
| YARA Script | `/var/ossec/active-response/bin/yara.sh` |

---

## Critical Service Commands

| Action | Command |
|---|---|
| Start Manager | `sudo systemctl start wazuh-manager` |
| Stop Manager | `sudo systemctl stop wazuh-manager` |
| Restart Manager | `sudo systemctl restart wazuh-manager` |
| Start Agent (Linux) | `sudo systemctl start wazuh-agent` |
| Restart Agent (Linux) | `sudo systemctl restart wazuh-agent` |
| Check Agent Status | `sudo systemctl status wazuh-agent` |
| Start Agent (Windows) | `NET START WazuhSvc` |
| Stop Agent (Windows) | `NET STOP WazuhSvc` |
| Restart Agent (Windows) | `Restart-Service WazuhSvc` |
| List Agents (CLI) | `sudo /var/ossec/bin/agent_control -l` |
| Manage Agents | `sudo /var/ossec/bin/manage_agents` |
| Test Rules | `sudo /var/ossec/bin/wazuh-logtest` |
| Validate Config | `sudo /var/ossec/bin/wazuh-control -t` |
| On-Demand FIM Scan | `sudo /var/ossec/bin/wazuh-control -t syscheck` |

---

## Wazuh Rule ID Reference

| Rule ID | Description |
|---|---|
| 550 | File checksum changed (FIM) |
| 553 | File deleted (FIM) |
| 554 | File added (FIM) |
| 594 | File modified (FIM) |
| 597 | File permission changed (FIM) |
| 657 | VirusTotal integration trigger |
| 87103 | VirusTotal: Malicious file detected (custom) |
| 87104 | VirusTotal: No detections (custom) |
| 87105 | VirusTotal: API error (custom) |
| 100300 | Hidden file/dir created on Linux (custom) |
| 100301 | Hidden file modified on Linux (custom) |
| 100302 | Hidden file in /tmp — rootkit risk (custom) |
| 100310 | Windows hidden file detected (custom) |
| 100311 | File in C:\Temp — possible malware drop (custom) |
| 100400 | LSASS dump attempt — T1003.001 (custom) |
| 100401 | PowerShell encoded command — T1059.001 (custom) |

---

## REST API Quick Reference

```bash
# Authenticate and get token
TOKEN=$(curl -u admin:<PASSWORD> -k -X POST \
  'https://localhost:55000/security/user/authenticate?raw=true')

# List all agents
curl -k -X GET 'https://localhost:55000/agents' \
  -H "Authorization: Bearer $TOKEN" | python3 -m json.tool

# Delete agent by ID
curl -k -X DELETE 'https://localhost:55000/agents?agents_list=001&status=all' \
  -H "Authorization: Bearer $TOKEN"

# Trigger FIM scan on agent 001
curl -k -X PUT 'https://localhost:55000/syscheck/001' \
  -H "Authorization: Bearer $TOKEN"

# List agents in a group
curl -k -X GET 'https://localhost:55000/groups/default/agents' \
  -H "Authorization: Bearer $TOKEN"
```

---

## Dashboard Navigation Cheat Sheet

| Goal | Path |
|---|---|
| View connected agents | Server Management → Endpoints Summary |
| Vulnerability CVEs | Threat Intelligence → Vulnerability Detection |
| VirusTotal results | Threat Intelligence → VirusTotal |
| FIM events | Modules → File Integrity Monitoring |
| All security events | Modules → Security Events |
| MITRE ATT&CK mapping | Modules → MITRE ATT&CK |
| Delete an agent | Endpoints Summary → agent row → Actions → Delete Agent |

---

## Agent Removal — 6-Phase Checklist

| Phase | Action | Location |
|---|---|---|
| 1 | `systemctl stop wazuh-agent` + `apt-get remove --purge wazuh-agent` + `rm -rf /var/ossec` | Ubuntu agent |
| 1 | `NET STOP WazuhSvc` + `msiexec /x` + remove files | Windows agent |
| 2 | `DELETE /agents?agents_list=<id>&status=all` via API | Manager |
| 3 | Endpoints Summary → Actions → Delete Agent | Dashboard |
| 4 | `/var/ossec/bin/agent_groups -r -i <id>` | Manager |
| 5 | Verify `cat /var/ossec/etc/client.keys | grep '<id>'` is empty | Manager |
| 6 | `systemctl restart wazuh-manager` + `agent_control -l` to confirm | Manager |
