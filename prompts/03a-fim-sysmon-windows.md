# Prompt 03a — FIM + Sysmon on Windows Server 2022 AWS

> **Copy the block below into your AI assistant.**

---

```
I need to deploy a Wazuh 4.14.x agent on Windows Server 2022 EC2, install Sysmon, and configure FIM with hidden directory detection. All PowerShell commands run as Administrator.

TASK 1 — Launch Windows Server 2022 EC2:
- AMI: Windows Server 2022 Base (64-bit x86)
- Instance type: t3.medium (2 vCPU, 4 GB RAM, 30 GB gp3)
- Security Group inbound: TCP 1514, 1515 (Wazuh agent), 3389 (RDP), 5985 (WinRM)
- Key Pair: download .pem to decrypt the initial Administrator password
- Connect via RDP: EC2 console → Connect → RDP Client → Get Password

TASK 2 — Install Wazuh Agent on Windows (PowerShell as Admin):
  Invoke-WebRequest -Uri 'https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.4-1.msi' -OutFile 'wazuh-agent.msi'
  .\wazuh-agent-4.14.4-1.msi /q WAZUH_MANAGER='<MANAGER_IP>'
  NET START WazuhSvc
  Get-Service WazuhSvc  # Should show: Running

TASK 3 — Install Sysmon with SwiftOnSecurity Baseline Config:
  Invoke-WebRequest -Uri 'https://download.sysinternals.com/files/Sysmon.zip' -OutFile 'Sysmon.zip'
  Expand-Archive Sysmon.zip -DestinationPath .\Sysmon
  Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml' -OutFile 'sysmonconfig.xml'
  .\Sysmon\Sysmon64.exe -accepteula -i sysmonconfig.xml
  Get-Service Sysmon64  # Should show: Running

TASK 4 — Configure Wazuh Agent to Collect Windows Events:
Edit C:\Program Files (x86)\ossec-agent\ossec.conf. Inside <ossec_config>, add:
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
  <localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
    <query>Event/System[EventID=4624 or EventID=4625 or EventID=4688 or EventID=4720]</query>
  </localfile>
  <localfile>
    <location>System</location>
    <log_format>eventchannel</log_format>
  </localfile>
  Restart-Service WazuhSvc

TASK 5 — Configure FIM (syscheck) for Windows:
In the same ossec.conf, add or update the <syscheck> block:
  <syscheck>
    <disabled>no</disabled>
    <frequency>300</frequency>
    <directories check_all='yes' realtime='yes'>%WINDIR%\System32</directories>
    <directories check_all='yes' realtime='yes'>%WINDIR%\SysWOW64</directories>
    <directories check_all='yes' realtime='yes'>C:\Users</directories>
    <directories check_all='yes' realtime='yes'>C:\Temp</directories>
    <directories check_all='yes' realtime='yes'>C:\ProgramData</directories>
    <ignore>%WINDIR%\System32\LogFiles</ignore>
    <ignore>%WINDIR%\System32\wbem\Logs</ignore>
    <ignore type='sregex'>.log$|.tmp$|.bak$</ignore>
    <skip_nfs>yes</skip_nfs>
  </syscheck>
  Restart-Service WazuhSvc

TASK 6 — Custom Hidden File Rules on Manager (Ubuntu):
Create /var/ossec/etc/rules/windows_hidden_rules.xml:
  <group name='syscheck,windows,hidden,'>
    <rule id='100310' level='10'>
      <if_sid>554</if_sid>
      <field name='file'>\$RECYCLE.BIN|\AppData\Roaming\\.</field>
      <description>FIM: Suspicious hidden file/dir on Windows: $(file)</description>
      <group>attack,</group>
    </rule>
    <rule id='100311' level='12'>
      <if_sid>554,550</if_sid>
      <field name='file'>C:\\Temp\\.+</field>
      <description>FIM: File activity in C:\Temp - possible malware drop: $(file)</description>
    </rule>
  </group>
  sudo systemctl restart wazuh-manager

TASK 7 — Verify in Dashboard:
  Dashboard → Modules → Security Events → filter agent.name = <windows-agent>
  Sysmon events: data.win.system.providerName = Microsoft-Windows-Sysmon
  FIM events: rule.groups = syscheck
  Dashboard → Modules → File Integrity Monitoring → select Windows agent → Inventory

Give me all PowerShell commands, ossec.conf XML snippets, and Manager rule XML.
```

---

## Windows `ossec.conf` Additions

### Sysmon + Windows Event Log Collection
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
  <query>Event/System[EventID=4624 or EventID=4625 or EventID=4688 or EventID=4720]</query>
</localfile>

<localfile>
  <location>System</location>
  <log_format>eventchannel</log_format>
</localfile>
```

### Windows FIM (syscheck) Block
```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>300</frequency>
  <directories check_all='yes' realtime='yes'>%WINDIR%\System32</directories>
  <directories check_all='yes' realtime='yes'>%WINDIR%\SysWOW64</directories>
  <directories check_all='yes' realtime='yes'>C:\Users</directories>
  <directories check_all='yes' realtime='yes'>C:\Temp</directories>
  <directories check_all='yes' realtime='yes'>C:\ProgramData</directories>
  <ignore>%WINDIR%\System32\LogFiles</ignore>
  <ignore>%WINDIR%\System32\wbem\Logs</ignore>
  <ignore type='sregex'>.log$|.tmp$|.bak$</ignore>
  <skip_nfs>yes</skip_nfs>
</syscheck>
```

## Windows Hidden File Rules (`windows_hidden_rules.xml`)
```xml
<group name='syscheck,windows,hidden,'>
  <rule id='100310' level='10'>
    <if_sid>554</if_sid>
    <field name='file'>\$RECYCLE.BIN|\AppData\Roaming\\.</field>
    <description>FIM: Suspicious hidden file/dir on Windows: $(file)</description>
    <group>attack,</group>
  </rule>
  <rule id='100311' level='12'>
    <if_sid>554,550</if_sid>
    <field name='file'>C:\\Temp\\.+</field>
    <description>FIM: File activity in C:\Temp - possible malware drop: $(file)</description>
  </rule>
</group>
```
