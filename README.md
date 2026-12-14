# Hybrid Security Homelab: Azure Arc + Microsoft Sentinel + Kali Linux

Onboarding on-premises **Windows Server 2025** and **Ubuntu Server** VMs to Microsoft Azure with **Azure Arc**, collecting their logs in **Log Analytics / Microsoft Sentinel**, and validating detections with controlled tests from **Kali Linux**.

> ⚠️ All tests in this guide are run only against VMs I own, inside an isolated lab. Never run them against systems you do not have permission to test.

## Overview

Many organisations run some servers on their own premises while managing security from the cloud. This homelab recreates that hybrid setup on a small scale. Two local virtual machines, one Windows and one Linux, are connected to Microsoft Azure using Azure Arc, which lets them appear in the Azure portal and be managed like Azure resources without moving them.

Once connected, each server sends its security logs to a Log Analytics workspace, where Microsoft Sentinel is used to search them, raise alerts and create incidents. A Kali Linux machine then generates controlled test activity, such as port scans and failed logins, to check whether that activity is recorded and detected. The project follows the basic workflow of a SOC analyst: collect, detect, investigate and document.

## Contents

1. [Objectives](#1-objectives)
2. [Architecture](#2-architecture)
3. [Prerequisites](#3-prerequisites)
4. [Prepare the VMs](#4-prepare-the-vms)
5. [Prepare Azure](#5-prepare-azure)
6. [Onboard Windows Server 2025](#6-onboard-windows-server-2025)
7. [Onboard Ubuntu Server](#7-onboard-ubuntu-server)
8. [Collect logs](#8-collect-logs)
9. [Test with Kali Linux](#9-test-with-kali-linux)
10. [Create alert rules](#10-create-alert-rules)
11. [Troubleshooting](#11-troubleshooting)
12. [Cleanup and cost control](#12-cleanup-and-cost-control)
13. [Results and lessons learned](#13-results-and-lessons-learned)

---

## 1. Objectives

The goal is to understand how a security event travels from a server to an analyst's screen. By the end of the lab, I aim to have the following in place.

- Build a small hybrid environment: local VMs managed from Azure
- Onboard Windows and Linux servers with Azure Arc
- Centralise security logs using the Azure Monitor Agent (AMA) and Data Collection Rules (DCR)
- Generate test activity from Kali and detect it with KQL

## 2. Architecture

All three virtual machines run in VMware Workstation on the same NAT network, so they can reach each other and the servers can also reach the internet. The design has three layers:

- **Local lab:** the Windows and Ubuntu servers act as targets, and Kali Linux acts as the tester.
- **Connection and collection:** the Azure Connected Machine agent registers each server with Azure Arc over outbound HTTPS (port 443). A Data Collection Rule then installs the Azure Monitor Agent and defines which logs to send.
- **Detection:** Windows Security events are stored in the `SecurityEvent` table and Linux logs in the `Syslog` table. Microsoft Sentinel queries these tables with KQL and turns matches into alerts and incidents.

Only the two servers are onboarded to Azure. Kali is deliberately left out because it plays the role of the attacker.

```mermaid
flowchart LR
    subgraph LAB["VMware Workstation (NAT network)"]
        K[Kali Linux<br/>Tester]
        W[Windows Server 2025<br/>Arc agent + AMA]
        U[Ubuntu Server<br/>Arc agent + AMA]
        K -->|test traffic| W
        K -->|test traffic| U
    end
    W -->|HTTPS 443| ARC[Azure Arc]
    U -->|HTTPS 443| ARC
    W -->|Security events| LAW[(Log Analytics<br/>Workspace)]
    U -->|Syslog| LAW
    LAW --> S[Microsoft Sentinel<br/>Alerts and incidents]
```

| Machine | Role | OS | RAM / Disk (suggested) | IP address |
|---|---|---|---|---|
| WIN-SRV01 | Target | Windows Server 2025 | 4 GB / 60 GB | `<WINDOWS_IP>` |
| UBU-SRV01 | Target | Ubuntu Server 24.04 LTS | 2 GB / 25 GB | `<UBUNTU_IP>` |
| KALI01 | Tester | Kali Linux | 2 GB / 30 GB | `<KALI_IP>` |

**WIN-SRV01** represents a typical company Windows server. It provides logon, account and group change events, which are used to detect password guessing and unauthorised administrator accounts.

**UBU-SRV01** represents a Linux server managed over SSH. It provides authentication and firewall logs, which are used to detect failed SSH logins and port scans.

**KALI01** is the testing machine. It runs tools such as Nmap, Hydra and NetExec against the two servers only, to confirm that the monitoring works.

![Lab VMs in VMware](images/01-lab-vms.png)

## 3. Prerequisites

- Microsoft Azure account with an active subscription
- Owner or Contributor access on the subscription
- VMware Workstation (or VirtualBox / Hyper-V)
- ISO images for Windows Server 2025, Ubuntu Server 24.04 LTS and Kali Linux
- Internet access from the server VMs (outbound HTTPS, port 443)

## 4. Prepare the VMs

Put all three VMs on the same **NAT** network. Set the hostnames and confirm the clocks are correct.

**Windows Server (PowerShell as Administrator)**

```powershell
Rename-Computer -NewName "WIN-SRV01" -Restart
# After the restart
ipconfig
# Allow ping and SMB for the lab tests
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
# Make sure logon and account events are audited
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable
```

**Ubuntu Server**

```bash
sudo hostnamectl set-hostname UBU-SRV01
sudo apt update && sudo apt upgrade -y
sudo apt install -y openssh-server rsyslog
sudo systemctl enable --now ssh rsyslog
sudo ufw allow OpenSSH
sudo ufw logging on
sudo ufw enable
ip a
```

![Windows Server IP configuration](images/02-windows-ip.png)
![Ubuntu Server IP configuration](images/03-ubuntu-ip.png)

## 5. Prepare Azure

### 5.1 Resource group

Portal → **Resource groups** → **Create** → name `rg-homelab`, choose a region near you (for example, Central India).

### 5.2 Register resource providers

Portal → **Subscriptions** → your subscription → **Resource providers**. Register:

- `Microsoft.HybridCompute`
- `Microsoft.GuestConfiguration`
- `Microsoft.HybridConnectivity`
- `Microsoft.Compute`
- `Microsoft.OperationalInsights`
- `Microsoft.SecurityInsights`
- `Microsoft.Insights`

### 5.3 Log Analytics workspace and Sentinel

1. Search **Log Analytics workspaces** → **Create** → name `law-homelab` in `rg-homelab`.
2. Search **Microsoft Sentinel** → **Create** → select `law-homelab`.
3. Sentinel can also be opened in the Microsoft Defender portal (`security.microsoft.com`). Menu names differ slightly between the two portals.

![Resource group](images/04-resource-group.png)
![Sentinel enabled on the workspace](images/05-sentinel.png)

## 6. Onboard Windows Server 2025

1. Portal → **Azure Arc** → **Machines** → **Add/Create** → **Add a machine** → **Add a single server** → **Generate script**.
2. Select `rg-homelab`, your region, **Windows**, and public endpoint connectivity.
3. Download the script, copy it to WIN-SRV01 and run it in **PowerShell as Administrator**:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\OnboardingScript.ps1
```

4. Sign in when prompted.
5. Verify:

```powershell
azcmagent show
```

The agent status should be **Connected**.

![Arc onboarding script on Windows](images/06-windows-arc-script.png)
![Windows agent connected](images/07-windows-connected.png)

## 7. Onboard Ubuntu Server

1. Repeat the portal steps above and select **Linux**.
2. Copy the generated script to UBU-SRV01 and run it:

```bash
chmod +x OnboardingScript.sh
sudo ./OnboardingScript.sh
```

3. Complete the sign-in shown in the terminal.
4. Verify:

```bash
sudo azcmagent show
```

5. In the portal, **Azure Arc → Machines** should list both servers as **Connected**.

![Ubuntu agent connected](images/08-ubuntu-connected.png)
![Both machines in Azure Arc](images/09-arc-machines.png)

## 8. Collect logs

Azure Arc only connects the machine to Azure. A **DCR** decides which logs are collected, and it deploys AMA to the selected Arc machines.

### 8.1 Windows Security events

1. Sentinel → **Content hub** → install **Windows Security Events**.
2. **Data connectors** → **Windows Security Events via AMA** → **Open connector page**.
3. **Create data collection rule** → name `dcr-windows-security`.
4. Resources: select **WIN-SRV01**. Collect: **Common**.

### 8.2 Linux Syslog

1. **Content hub** → install **Syslog**.
2. **Data connectors** → **Syslog via AMA** → **Create data collection rule** → name `dcr-linux-syslog`.
3. Resources: select **UBU-SRV01**.
4. Set `auth`, `authpriv`, `kern` and `syslog` to **LOG_INFO**.

### 8.3 Verify ingestion

Wait 5–15 minutes, then run in **Logs**:

```kusto
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer, OSType
```

```kusto
SecurityEvent
| take 10
```

```kusto
Syslog
| take 10
```

![Data collection rules](images/10-dcr.png)
![Heartbeat query result](images/11-heartbeat.png)

## 9. Test with Kali Linux

Take a VM snapshot before testing. Create a test account on each target first.

```powershell
# Windows
net user labuser * /add
```

```bash
# Ubuntu
sudo adduser labuser
```

On Kali, create a short list of deliberately wrong passwords:

```bash
printf 'Wrong1!\nWrong2!\nWrong3!\nWrong4!\nWrong5!\nWrong6!\n' > wrong.txt
```

### Test 1: Network scan

```bash
nmap -sS -sV <UBUNTU_IP> <WINDOWS_IP>   # run with sudo
```

```kusto
Syslog
| where Computer =~ "UBU-SRV01" and SyslogMessage has "UFW BLOCK"
| parse SyslogMessage with * "SRC=" SourceIP " " * "DPT=" DestPort " " *
| summarize Ports = dcount(DestPort) by SourceIP, bin(TimeGenerated, 5m)
```

> Windows does not log port scans in the Security log by default, so this detection covers Ubuntu only.

### Test 2: Failed SSH logins (Ubuntu)

```bash
hydra -l labuser -P wrong.txt -t 4 ssh://<UBUNTU_IP>
```

```kusto
Syslog
| where Computer =~ "UBU-SRV01" and SyslogMessage has "Failed password"
| project TimeGenerated, Computer, SyslogMessage
| order by TimeGenerated desc
```

### Test 3: Failed network logons (Windows)

```bash
nxc smb <WINDOWS_IP> -u labuser -p wrong.txt
```

```kusto
SecurityEvent
| where EventID == 4625
| summarize Attempts = count() by Computer, TargetAccount, IpAddress, bin(TimeGenerated, 5m)
```

### Test 4: New local administrator (Windows)

Run on WIN-SRV01 to simulate persistence:

```powershell
net user backdoor-test * /add
net localgroup administrators backdoor-test /add
```

```kusto
SecurityEvent
| where EventID in (4720, 4732)
| project TimeGenerated, Computer, EventID, Activity, SubjectAccount, TargetAccount, MemberSid
```

Remove the account afterwards: `net user backdoor-test /delete`

| Test | Evidence | MITRE ATT&CK |
|---|---|---|
| Network scan | UFW BLOCK in Syslog | T1046 |
| SSH password guessing | Failed password in Syslog | T1110.001 |
| SMB password guessing | Event ID 4625 | T1110.001 |
| New admin account | Event IDs 4720, 4732 | T1136.001, T1098 |

![Nmap scan from Kali](images/12-nmap.png)
![SSH test and query result](images/13-ssh-test.png)
![Event 4625 results](images/14-4625.png)
![New admin events](images/15-new-admin.png)

## 10. Create alert rules

1. Sentinel → **Analytics** → **Create** → **Scheduled query rule**.
2. Example: *Multiple failed Windows logons*, severity **Medium**.

```kusto
SecurityEvent
| where EventID == 4625
| summarize Attempts = count() by Computer, TargetAccount, IpAddress
| where Attempts >= 5
```

3. Run every **5 minutes**, look back **10 minutes**.
4. Map entities: Account → `TargetAccount`, Host → `Computer`, IP → `IpAddress`.
5. Enable incident creation, repeat Test 3, and check **Incidents**.

![Analytics rule](images/16-analytics-rule.png)
![Incident created](images/17-incident.png)

## 11. Troubleshooting

| Problem | What to check |
|---|---|
| Arc shows Disconnected | Internet, DNS and time sync; run `azcmagent check` |
| No Heartbeat | DCR is associated with the machine; AMA appears under the machine's **Extensions** |
| No SecurityEvent data | Used the Sentinel connector (not a generic Windows event DCR); audit policy enabled |
| No Syslog data | `rsyslog` is running; facilities are set in the DCR |
| SMB test fails to connect | Windows firewall rule; correct IP; same VM network |

## 12. Cleanup and cost control

- Arc onboarding itself has no charge for basic management, but **log ingestion, Sentinel and some add-on services are billed**.
- Set a budget alert under **Cost Management → Budgets**.
- When finished: run `azcmagent disconnect` on each server, delete the DCRs, then delete `rg-homelab`.
- Remove all test accounts.

## 13. Results and lessons learned

| Test | Detected? | Alert fired? | Notes |
|---|---|---|---|
| Network scan | | | |
| SSH password guessing | | | |
| SMB password guessing | | | |
| New admin account | | | |

**What I learned**

- _Add your notes here_

**Future improvements**

- Microsoft Defender for Endpoint / Defender for Servers
- Sysmon on Windows and auditd on Ubuntu
- Sentinel workbooks and automation rules

---

**Author:** Anilnayak Bhukya
