# Prompt 03b — Atomic Red Team on Windows + Client Removal

> **Copy the block below into your AI assistant.**

---

```
I have Wazuh 4.14.x monitoring a Windows Server 2022 EC2 agent with Sysmon already installed. I want to run Atomic Red Team (ART) simulations and detect them in Wazuh, then fully remove the Windows agent.

BACKGROUND:
Atomic Red Team (by Red Canary) provides small, portable tests mapped to MITRE ATT&CK techniques. Wazuh detects the resulting events via Sysmon and Windows Event Log collection. All PowerShell commands run as Administrator.

TASK 1 — Install Atomic Red Team Prerequisites (PowerShell as Admin):
  Set-ExecutionPolicy Bypass -Scope CurrentUser -Force
  Install-PackageProvider -Name NuGet -Force
  Install-Module -Name invoke-atomicredteam,powershell-yaml -Force -Scope CurrentUser
  IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)
  Install-AtomicRedTeam -getAtomics -Force
  # Verify:
  Import-Module invoke-atomicredteam
  Invoke-AtomicTest T1003 -ShowDetailsBrief

TASK 2 — Run MITRE ATT&CK Atomic Tests:
  Import-Module invoke-atomicredteam

  # T1059.001 — PowerShell command execution
  Invoke-AtomicTest T1059.001 -TestNumbers 1 -GetPrereqs
  Invoke-AtomicTest T1059.001 -TestNumbers 1

  # T1082 — System Information Discovery
  Invoke-AtomicTest T1082

  # T1003.001 — LSASS Memory (credential dump simulation)
  Invoke-AtomicTest T1003.001 -TestNumbers 1 -GetPrereqs
  Invoke-AtomicTest T1003.001 -TestNumbers 1

  # T1486 — Data Encrypted (safe ransomware simulation)
  Invoke-AtomicTest T1486 -GetPrereqs
  Invoke-AtomicTest T1486

  # Clean up after each test:
  Invoke-AtomicTest T1059.001 -TestNumbers 1 -Cleanup

TASK 3 — Monitor Wazuh Alerts During Simulations (on Ubuntu Manager):
  sudo tail -f /var/ossec/logs/alerts/alerts.log | grep -i 'windows\|sysmon\|mimikatz\|lsass'
  sudo grep -i 'MITRE\|T1059\|T1082\|T1003' /var/ossec/logs/alerts/alerts.log | tail -30

TASK 4 — View MITRE ATT&CK Module in Dashboard:
  Wazuh Dashboard → Modules → MITRE ATT&CK
  Filter by Windows agent → see detected techniques mapped to tactics (Initial Access, Execution, Credential Access, etc.)
  Drill into an alert to see: rule.mitre.id, rule.mitre.tactic, rule.mitre.technique

TASK 5 — Create Custom MITRE-Tagged Rules on Manager:
Create /var/ossec/etc/rules/atomic_rules.xml:
  <group name='windows,atomic_red_team,'>
    <rule id='100400' level='12'>
      <if_sid>61603</if_sid>
      <field name='win.eventdata.image'>lsass.exe</field>
      <description>Possible LSASS memory dump attempt detected (T1003.001)</description>
      <mitre>
        <id>T1003.001</id>
      </mitre>
      <group>credential_access,</group>
    </rule>
    <rule id='100401' level='10'>
      <if_sid>61613</if_sid>
      <field name='win.eventdata.commandLine'>-encodedcommand|invoke-mimikatz|iex\(</field>
      <description>Suspicious PowerShell encoded command (T1059.001)</description>
      <mitre>
        <id>T1059.001</id>
      </mitre>
    </rule>
  </group>
  sudo systemctl restart wazuh-manager

TASK 6 — Full Windows Agent Removal:
Phase 1 — Stop and Uninstall on Windows (PowerShell Admin):
  NET STOP WazuhSvc
  msiexec.exe /x wazuh-agent-4.14.4-1.msi /qn
  # OR: Get-WmiObject -Class Win32_Product | Where-Object {$_.Name -like '*Wazuh*'} | ForEach-Object { $_.Uninstall() }
  .\Sysmon\Sysmon64.exe -u force
  Remove-Item -Recurse -Force 'C:\Program Files (x86)\ossec-agent'
  Remove-Item -Recurse -Force 'C:\AtomicRedTeam'

Phase 2 — Remove from Manager (Ubuntu):
  TOKEN=$(curl -u admin:<PASSWORD> -k -X POST 'https://localhost:55000/security/user/authenticate?raw=true')
  sudo /var/ossec/bin/agent_control -l   # Find Windows agent ID (e.g., 002)
  curl -k -X DELETE 'https://localhost:55000/agents?agents_list=002&status=all' -H "Authorization: Bearer $TOKEN"
  sudo rm -f /var/ossec/etc/rules/windows_hidden_rules.xml
  sudo rm -f /var/ossec/etc/rules/atomic_rules.xml
  sudo systemctl restart wazuh-manager

Phase 3 — Dashboard Cleanup:
  Wazuh Dashboard → Server Management → Endpoints Summary
  Find Windows agent → Actions → Delete Agent → Confirm
  Verify MITRE ATT&CK module shows reduced agent count

Give me all PowerShell commands, rule XML, API curl calls, and the complete cleanup procedure.
```

---

## Custom MITRE ATT&CK Rules (`atomic_rules.xml`)

```xml
<group name='windows,atomic_red_team,'>
  <rule id='100400' level='12'>
    <if_sid>61603</if_sid>
    <field name='win.eventdata.image'>lsass.exe</field>
    <description>Possible LSASS memory dump attempt detected (T1003.001)</description>
    <mitre>
      <id>T1003.001</id>
    </mitre>
    <group>credential_access,</group>
  </rule>
  <rule id='100401' level='10'>
    <if_sid>61613</if_sid>
    <field name='win.eventdata.commandLine'>-encodedcommand|invoke-mimikatz|iex\(</field>
    <description>Suspicious PowerShell encoded command (T1059.001)</description>
    <mitre>
      <id>T1059.001</id>
    </mitre>
  </rule>
</group>
```

## MITRE ATT&CK Techniques Covered

| Atomic Test | Technique ID | Tactic |
|---|---|---|
| T1059.001 | PowerShell Execution | Execution |
| T1082 | System Information Discovery | Discovery |
| T1003.001 | LSASS Memory Dump | Credential Access |
| T1486 | Data Encrypted for Impact | Impact |
