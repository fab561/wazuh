# Prompt 01b — VirusTotal Integration + Client Removal (Ubuntu)

> **Copy the block below into your AI assistant.**

---

```
I have Wazuh 4.14.x with a Ubuntu 22.04 agent enrolled. I need to integrate VirusTotal for file scanning and then fully remove the agent afterward.

TASK 1 — Get a VirusTotal API Key:
- Register at https://www.virustotal.com/gui/join-us
- Log in → Profile icon → API Key → copy key
- Free tier limits: 4 lookups/minute, 500/day

TASK 2 — Enable FIM (syscheck) on the Agent:
Edit /var/ossec/etc/ossec.conf on the Ubuntu agent and add a <syscheck> block that:
- Sets <disabled>no</disabled> and <frequency>300</frequency>
- Monitors /home, /tmp, /root with check_all='yes' and realtime='yes'
- Ignores volatile paths: /etc/mtab, /etc/hosts.deny, /etc/adjtime, .log$, .swp$ files
- Restarts wazuh-agent after saving

TASK 3 — Configure VirusTotal Integration on the Manager:
Add this block to /var/ossec/etc/ossec.conf inside <ossec_config>:
  <integration>
    <name>virustotal</name>
    <api_key>YOUR_API_KEY_HERE</api_key>
    <rule_id>554,550,553,594,597</rule_id>
    <alert_format>json</alert_format>
    <timeout>10</timeout>
    <retries>3</retries>
  </integration>
Rule IDs: 550=checksum changed, 553=deleted, 554=added, 594=modified, 597=permission change

TASK 4 — Create Custom VirusTotal Alert Rules:
Create /var/ossec/etc/rules/virustotal_rules.xml with:
- Rule 87103 (level 12): VirusTotal malicious detection (field virustotal.malicious)
- Rule 87104 (level 6): No detections found (field virustotal.positives = 0)
- Rule 87105 (level 8): VirusTotal API error (field virustotal.error)
Then restart wazuh-manager.

TASK 5 — Trigger and Verify:
- Drop EICAR test file: echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > /home/ubuntu/eicar_test.com
- Wait ~60 seconds, then: sudo tail -f /var/ossec/logs/alerts/alerts.json | python3 -m json.tool | grep -A 20 'virustotal'
- Dashboard: Modules → Threat Intelligence → VirusTotal or filter rule.id: 87103

TASK 6 — Full Agent Removal (6 Phases):
Phase 1 - On Ubuntu agent: stop service, apt-get remove --purge wazuh-agent, rm -rf /var/ossec, remove apt repo and GPG key files
Phase 2 - On Manager via API: get TOKEN from POST /security/user/authenticate, then DELETE /agents?agents_list=001&status=all
Phase 3 - Dashboard: Server Management → Endpoints Summary → find agent → Actions → Delete Agent
Phase 4 - Remove from agent groups: /var/ossec/bin/agent_groups -r -i 001
Phase 5 - Verify client.keys: sudo cat /var/ossec/etc/client.keys | grep '001' (should be empty)
Phase 6 - Restart manager and confirm with agent_control -l

Give me every config snippet, curl command, and cleanup step.
```

---

## Key Config Snippets

### VirusTotal Integration Block (Manager `ossec.conf`)
```xml
<integration>
  <name>virustotal</name>
  <api_key>YOUR_VIRUSTOTAL_API_KEY</api_key>
  <rule_id>554,550,553,594,597</rule_id>
  <alert_format>json</alert_format>
  <timeout>10</timeout>
  <retries>3</retries>
</integration>
```

### Custom Rules (`/var/ossec/etc/rules/virustotal_rules.xml`)
```xml
<group name='virustotal,'>
  <rule id='87103' level='12'>
    <if_sid>657</if_sid>
    <field name='virustotal.malicious'>\S+</field>
    <description>VirusTotal: $(virustotal.malicious) engines detected $(file) as malicious.</description>
    <group>gdpr_IV_35.7.d,pci_dss_10.6.1,</group>
  </rule>
  <rule id='87104' level='6'>
    <if_sid>657</if_sid>
    <field name='virustotal.positives'>0</field>
    <description>VirusTotal: No engines detected $(file) as malicious.</description>
  </rule>
  <rule id='87105' level='8'>
    <if_sid>657</if_sid>
    <field name='virustotal.error'>.</field>
    <description>VirusTotal: Error checking $(file): $(virustotal.error).</description>
  </rule>
</group>
```

### API Token + Agent Deletion
```bash
TOKEN=$(curl -u admin:<PASSWORD> -k -X POST \
  'https://localhost:55000/security/user/authenticate?raw=true')

# Delete agent ID 001:
curl -k -X DELETE 'https://localhost:55000/agents?agents_list=001&status=all' \
  -H "Authorization: Bearer $TOKEN"
```

### EICAR Test File
```bash
echo 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' \
  > /home/ubuntu/eicar_test.com
```
