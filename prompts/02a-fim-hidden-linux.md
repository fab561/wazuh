# Prompt 02a — FIM + Hidden Directory Detection (Linux)

> **Copy the block below into your AI assistant.**

---

```
I am using Wazuh 4.14.x with a Ubuntu 22.04 agent. I need to configure File Integrity Monitoring (FIM) with real-time hidden directory detection.

BACKGROUND:
Wazuh's FIM module (syscheck) monitors files for creation, modification, deletion, permission changes, and ownership changes. In Wazuh 4.12+, eBPF-based real-time monitoring is supported on Linux. Linux hidden directories start with a dot (e.g., .hidden_dir) and are monitored automatically when the parent directory is included.

TASK 1 — Configure syscheck on the Ubuntu Agent:
Edit /var/ossec/etc/ossec.conf. Replace or update the <syscheck> block to:
- <disabled>no</disabled>
- <frequency>300</frequency> (5-minute scan cycle)
- Monitor with realtime='yes' and check_all='yes':
  /etc, /usr/bin, /usr/sbin
  /home, /tmp, /root, /var/log
  /home/ubuntu with report_changes='yes'
- Ignore volatile paths: /etc/mtab, /etc/mnttab, /etc/hosts.deny, /etc/mail/statistics, /etc/random-seed, /etc/adjtime
- Ignore by regex: .log$|.swp$ files
- <nodiff>/etc/ssl/private.key</nodiff>
- <skip_nfs>yes</skip_nfs>

TASK 2 — Enable who-data (Audit-Based) Monitoring:
- Install auditd: sudo apt-get install -y auditd && sudo systemctl enable auditd && sudo systemctl start auditd
- Update ossec.conf directory entries to add whodata='yes' for /etc, /usr/bin, and /home/ubuntu
- Restart wazuh-agent

TASK 3 — Custom Hidden Directory Rules on Manager:
Create /var/ossec/etc/rules/fim_hidden_rules.xml with:
- Rule 100300 (level 10, if_sid 554): new hidden file/dir — regex ^\/[\w\/]*\/\.[\w]
  group: gdpr_IV_35.7.d, pci_dss_11.5
- Rule 100301 (level 8, if_sid 550): hidden file modified — same regex
- Rule 100302 (level 12, if_sid 554): hidden file in /tmp — regex ^\/tmp\/\.[\w]
  group: attack, rootkit
Then: sudo systemctl restart wazuh-manager

TASK 4 — Simulate Detection Events:
On the Ubuntu agent:
  mkdir /home/ubuntu/.hidden_test
  echo 'suspicious payload' > /home/ubuntu/.hidden_test/.backdoor
  sudo touch /etc/cron_test_fim
Wait ~5 seconds (realtime mode), then:
  sudo grep -A 5 'hidden' /var/ossec/logs/alerts/alerts.log | head -40

TASK 5 — Dashboard Verification:
- Wazuh Dashboard → Modules → File Integrity Monitoring
- Select the agent → view Inventory, Events, Changes tabs
- Filter by rule.id 100300, 100301, or 100302

TASK 6 — On-Demand FIM Scan:
  sudo /var/ossec/bin/wazuh-control -t syscheck
  OR via API: curl -k -X PUT 'https://localhost:55000/syscheck/001' -H "Authorization: Bearer $TOKEN"

Give me the complete syscheck config block, rule XML, and all commands.
```

---

## Complete syscheck Config Block

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>300</frequency>

  <directories check_all='yes' realtime='yes'>/etc,/usr/bin,/usr/sbin</directories>
  <directories check_all='yes' realtime='yes'>/home,/tmp,/root,/var/log</directories>
  <directories check_all='yes' realtime='yes' report_changes='yes'>/home/ubuntu</directories>

  <!-- who-data (audit) for sensitive paths -->
  <directories check_all='yes' realtime='yes' whodata='yes'>/etc,/usr/bin</directories>
  <directories check_all='yes' realtime='yes' whodata='yes'>/home/ubuntu</directories>

  <ignore>/etc/mtab</ignore>
  <ignore>/etc/mnttab</ignore>
  <ignore>/etc/hosts.deny</ignore>
  <ignore>/etc/mail/statistics</ignore>
  <ignore>/etc/random-seed</ignore>
  <ignore>/etc/adjtime</ignore>
  <ignore type='sregex'>.log$|.swp$</ignore>

  <nodiff>/etc/ssl/private.key</nodiff>
  <skip_nfs>yes</skip_nfs>
</syscheck>
```

## Custom Hidden Directory Rules

```xml
<group name='syscheck,hidden_directory,'>
  <rule id='100300' level='10'>
    <if_sid>554</if_sid>
    <field name='file'>^\/[\w\/]*\/\.[\w]</field>
    <description>FIM: New hidden file or directory created: $(file)</description>
    <group>gdpr_IV_35.7.d,pci_dss_11.5,</group>
  </rule>
  <rule id='100301' level='8'>
    <if_sid>550</if_sid>
    <field name='file'>^\/[\w\/]*\/\.[\w]</field>
    <description>FIM: Hidden file or directory modified: $(file)</description>
  </rule>
  <rule id='100302' level='12'>
    <if_sid>554</if_sid>
    <field name='file'>^\/tmp\/\.[\w]</field>
    <description>FIM: Suspicious hidden file created in /tmp: $(file)</description>
    <group>attack,rootkit,</group>
  </rule>
</group>
```
