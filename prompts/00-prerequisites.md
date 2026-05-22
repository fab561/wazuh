# Prompt 00 — AWS Prerequisites & Wazuh Infrastructure Setup

> **Copy the block below into your AI assistant.**

---

```
I am setting up a Wazuh 4.14.x SIEM lab on AWS EC2. Walk me through the full infrastructure setup:

ENVIRONMENT:
- Wazuh Manager: Ubuntu 22.04 LTS, t3.large (2 vCPU, 8 GB RAM, 50 GB gp3 SSD)
- Ubuntu Agent:  Ubuntu 22.04 LTS, t3.small (2 vCPU, 2 GB RAM, 20 GB gp3 SSD)
- Windows Agent: Windows Server 2022, t3.medium (2 vCPU, 4 GB RAM, 30 GB gp3 SSD)

TASKS:
1. Security Group inbound rules I need:
   - Port 22/TCP    → my IP only (SSH)
   - Port 443/TCP   → 0.0.0.0/0 (Dashboard HTTPS)
   - Port 1514/TCP+UDP → 0.0.0.0/0 (agent events)
   - Port 1515/TCP  → 0.0.0.0/0 (agent enrollment)
   - Port 55000/TCP → 0.0.0.0/0 (Wazuh REST API)
   - Port 9200/TCP  → 10.0.0.0/8 (Indexer — internal only)
   - Port 3389/TCP  → my IP only (RDP for Windows agent)

2. Install Wazuh all-in-one (Manager + Indexer + Dashboard) on the Ubuntu Manager node:
   - Download wazuh-install.sh and config.yml from https://packages.wazuh.com/4.14/
   - Edit config.yml to set the Manager node name and its public IP
   - Run: sudo bash wazuh-install.sh -a
   - Save the auto-generated admin credentials printed at the end

3. Verify all three services are running:
   sudo systemctl status wazuh-manager
   sudo systemctl status wazuh-indexer
   sudo systemctl status wazuh-dashboard

4. Access the Wazuh Dashboard at https://<MANAGER_PUBLIC_IP> with the saved admin credentials.

Show me every command, config snippet, and what to watch for in the output.
```

---

## Key Facts from the Lab Guide

| Resource | Detail |
|---|---|
| Wazuh install script | `https://packages.wazuh.com/4.14/wazuh-install.sh` |
| Config template | `https://packages.wazuh.com/4.14/config.yml` |
| Install flag | `-a` (all-in-one: manager + indexer + dashboard) |
| Dashboard URL | `https://<MANAGER_PUBLIC_IP>` |
| Default admin user | `admin` (password auto-generated during install) |

## Critical Security Group Ports

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH — restrict to your IP |
| 443 | TCP | Wazuh Dashboard (HTTPS) |
| 1514 | TCP + UDP | Agent ↔ Manager event forwarding |
| 1515 | TCP | Agent enrollment (ossec-authd) |
| 55000 | TCP | Wazuh REST API |
| 9200 | TCP | Wazuh Indexer (internal VPC only) |
| 3389 | TCP | RDP for Windows agent |
