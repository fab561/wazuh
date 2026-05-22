# Wazuh SIEM — Comprehensive Lab Prompts

**Wazuh 4.14.x · Ubuntu 22.04 LTS · Windows Server 2022 · AWS EC2**

Copy any prompt below into your AI assistant (Claude, ChatGPT, etc.) to get step-by-step guidance for each lab section. All procedures are based on the official [Wazuh documentation](https://documentation.wazuh.com/current).

---

## Table of Contents

| # | Topic | File |
|---|-------|------|
| 0 | AWS Prerequisites & Infrastructure | [prompts/00-prerequisites.md](prompts/00-prerequisites.md) |
| 1a | Ubuntu Agent — Vulnerability Assessment + Syslog | [prompts/01a-vuln-assessment-syslog.md](prompts/01a-vuln-assessment-syslog.md) |
| 1b | VirusTotal Integration + Client Removal (Ubuntu) | [prompts/01b-virustotal-client-removal.md](prompts/01b-virustotal-client-removal.md) |
| 2a | FIM + Hidden Directory Detection (Linux) | [prompts/02a-fim-hidden-linux.md](prompts/02a-fim-hidden-linux.md) |
| 2b | YARA Malware Detection + Auto-Removal (Linux) | [prompts/02b-yara-malware-linux.md](prompts/02b-yara-malware-linux.md) |
| 3a | FIM + Sysmon on Windows Server 2022 AWS | [prompts/03a-fim-sysmon-windows.md](prompts/03a-fim-sysmon-windows.md) |
| 3b | Atomic Red Team on Windows + Client Removal | [prompts/03b-atomic-red-team-windows.md](prompts/03b-atomic-red-team-windows.md) |
| REF | Quick Reference (paths, commands, rule IDs) | [prompts/reference.md](prompts/reference.md) |

---

## Quick Copy — All Prompts in One Place

Each section below contains a ready-to-copy prompt block.

---

### 0. AWS Prerequisites & Infrastructure

```
I am setting up a Wazuh 4.14.x SIEM lab on AWS EC2. Walk me through:
1. The correct EC2 instance specs: Manager node (Ubuntu 22.04 t3.large), Ubuntu Agent (t3.small), Windows Server 2022 Agent (t3.medium).
2. Security Group inbound rules for ports 22, 443, 1514, 1515, 9200, and 55000.
3. Installing Wazuh all-in-one (Manager + Indexer + Dashboard) on Ubuntu 22.04 using the official wazuh-install.sh script for version 4.14.
4. How to save the auto-generated admin credentials after installation.
5. Verifying that wazuh-manager, wazuh-indexer, and wazuh-dashboard services are active.
Show every command I need to run as root/sudo.
```

---

### 1a. Ubuntu Agent — Vulnerability Assessment + Syslog Monitoring

```
I have a Wazuh 4.14.x Manager running on Ubuntu 22.04 AWS EC2. Help me:
1. Deploy the Wazuh agent on a second Ubuntu 22.04 EC2 instance by importing the GPG key, adding the 4.x apt repository, and installing with WAZUH_MANAGER env variable.
2. Enable and start the agent with systemctl, then verify enrollment on the Manager with agent_control -l.
3. Enable the vulnerability-detection module in /var/ossec/etc/ossec.conf with feed-update-interval of 60m, then restart the Manager.
4. Confirm CVE detection in the Wazuh Dashboard under Threat Intelligence → Vulnerability Detection.
5. Configure syslog monitoring on the agent for /var/log/syslog, /var/log/auth.log, and /var/log/kern.log using localfile blocks.
6. Optionally enable remote syslog reception on the Manager on port 514/udp.
7. Generate a test sudo event and verify it appears in Security Events on the Dashboard.
Give me every config snippet and command needed.
```

---

### 1b. VirusTotal Integration + Client Removal (Ubuntu)

```
I have Wazuh 4.14.x with a Ubuntu agent enrolled. Walk me through:
1. Getting a VirusTotal API key (free tier: 4 lookups/min, 500/day).
2. Enabling FIM (syscheck) on the agent to monitor /home, /tmp, and /root in realtime.
3. Adding the VirusTotal <integration> block to ossec.conf on the Manager with rule_ids 550, 553, 554, 594, 597.
4. Creating custom VirusTotal alert rules (IDs 87103, 87104, 87105) in /var/ossec/etc/rules/virustotal_rules.xml.
5. Dropping an EICAR test file to trigger the FIM → VirusTotal scan pipeline and viewing results in the Dashboard.
6. Fully removing a Wazuh agent in 6 phases: stop+uninstall on the Ubuntu host; remove via API (DELETE /agents); remove from Dashboard Endpoints Summary; remove from agent groups; purge client.keys; verify with agent_control -l.
Provide all config snippets, curl API calls, and cleanup commands.
```

---

### 2a. FIM + Hidden Directory Detection (Linux)

```
Using Wazuh 4.14.x on Ubuntu 22.04, help me:
1. Configure syscheck in ossec.conf to monitor /etc, /usr/bin, /usr/sbin, /home, /tmp, /root, and /var/log with realtime='yes' and check_all='yes'.
2. Enable who-data (audit-based) monitoring for /etc and /home/ubuntu by installing auditd and adding whodata='yes' to the directory entries.
3. Create a custom rule file /var/ossec/etc/rules/fim_hidden_rules.xml with:
   - Rule 100300 (level 10): new hidden file/dir created (regex ^\/[\w\/]*\/\.[\w])
   - Rule 100301 (level 8): hidden file modified
   - Rule 100302 (level 12): hidden file in /tmp (attack/rootkit group)
4. Simulate detection by creating /home/ubuntu/.hidden_test/.backdoor and a test file in /etc.
5. View alerts filtered by rule IDs 100300–100302 in the FIM module of the Dashboard.
6. Trigger a manual on-demand FIM scan via wazuh-control or the REST API.
Give me every config block and command.
```

---

### 2b. YARA Malware Detection + Auto-Removal (Linux)

```
I have Wazuh 4.14.x with FIM enabled on a Ubuntu 22.04 agent. Help me integrate YARA for automatic malware detection and file removal:
1. Install YARA on the Ubuntu agent and verify with yara --version.
2. Create /var/ossec/active-response/yara/rules/ and download community rules (ransomware.yar, backdoor.yar) plus a custom EICAR test rule (test_eicar.yar) that matches 'EICAR-STANDARD-ANTIVIRUS-TEST-FILE'.
3. Write the active-response bash script /var/ossec/active-response/bin/yara.sh that: reads the JSON alert from stdin, extracts the file path, runs yara against the rules directory, logs results to active-responses.log, and deletes the file if matched.
4. Set correct permissions (chmod 750, chown root:wazuh) on the script.
5. Add a <command> block (name: yara_scan) and <active-response> block (rules_id: 554,550,553) to ossec.conf on the Manager.
6. Drop an EICAR test file in /home/ubuntu/ and watch active-responses.log for the scan, match, and removal entries.
7. Clean up: remove yara package, rules directory, script, and perform full 6-phase agent removal.
Provide the complete script, all config snippets, and cleanup commands.
```

---

### 3a. FIM + Sysmon on Windows Server 2022 AWS

```
I need to set up a Wazuh 4.14.x agent on Windows Server 2022 EC2 with Sysmon and FIM. Help me:
1. Launch a Windows Server 2022 EC2 instance (t3.medium) with Security Group ports 1514, 1515, 3389, 5985 open. Connect via RDP.
2. Download and silently install the Wazuh 4.14.4 MSI agent in PowerShell with WAZUH_MANAGER pre-set, then start WazuhSvc.
3. Download Sysmon64 from Sysinternals and install it with the SwiftOnSecurity sysmon-config baseline XML using -accepteula -i.
4. Edit C:\Program Files (x86)\ossec-agent\ossec.conf to add localfile blocks for: Microsoft-Windows-Sysmon/Operational (eventchannel), Security (EventIDs 4624/4625/4688/4720), and System.
5. Configure syscheck to monitor %WINDIR%\System32, SysWOW64, C:\Users, C:\Temp, and C:\ProgramData with realtime='yes', ignoring .log/.tmp/.bak files.
6. Add custom Manager rules for Windows hidden files (rule 100310, level 10) and C:\Temp activity (rule 100311, level 12) in windows_hidden_rules.xml.
7. Verify Sysmon events in the Dashboard filtered by data.win.system.providerName = Microsoft-Windows-Sysmon.
Give me all PowerShell commands, ossec.conf snippets, and rule XML.
```

---

### 3b. Atomic Red Team on Windows + Client Removal

```
I have Wazuh 4.14.x monitoring a Windows Server 2022 EC2 agent with Sysmon. Help me:
1. Install Invoke-AtomicRedTeam in PowerShell: set ExecutionPolicy Bypass, install NuGet provider, install invoke-atomicredteam and powershell-yaml modules, then run the install-atomicredteam.ps1 script to download all atomics.
2. Run these MITRE ATT&CK atomic tests:
   - T1059.001 (PowerShell execution) — TestNumbers 1
   - T1082 (System Information Discovery)
   - T1003.001 (LSASS Memory dump simulation) — with GetPrereqs first
   - T1486 (Data Encrypted / ransomware simulation)
   Then clean up each with -Cleanup.
3. Monitor Wazuh Manager alerts in real-time with tail -f alerts.log filtered for sysmon/lsass/mimikatz.
4. View the MITRE ATT&CK module in the Dashboard to see detected techniques mapped to tactics.
5. Create custom Manager rules in atomic_rules.xml:
   - Rule 100400 (level 12): LSASS memory dump via Sysmon event 10 (T1003.001)
   - Rule 100401 (level 10): PowerShell encoded command detection (T1059.001)
6. Fully remove the Windows agent: stop WazuhSvc, uninstall via msiexec /x, uninstall Sysmon64 -u force, delete C:\AtomicRedTeam and ossec-agent directories, then delete agent from Manager API and Dashboard.
Give me all PowerShell commands, rule XML, and API curl calls.
```

---

## Individual Prompt Files

See the [prompts/](prompts/) directory for standalone `.md` files — one per lab section — that include the full context needed to work through each topic independently.

---

## Lab Environment Summary

| Parameter | Value |
|---|---|
| Wazuh Version | 4.14.x (Latest Stable) |
| Manager OS | Ubuntu 22.04 LTS — t3.large (2 vCPU / 8 GB / 50 GB gp3) |
| Ubuntu Agent | Ubuntu 22.04 LTS — t3.small (2 vCPU / 2 GB / 20 GB gp3) |
| Windows Agent | Windows Server 2022 — t3.medium (2 vCPU / 4 GB / 30 GB gp3) |
| Reference | https://documentation.wazuh.com/current |
