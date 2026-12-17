# Hybrid SOC Home Lab — Active Directory, Azure Arc & Microsoft Sentinel

A hands-on hybrid SOC lab built with VMware Workstation and Microsoft Azure. The environment combines Windows Server 2025, Windows 11 Enterprise, Ubuntu Server and Kali Linux with Active Directory, Azure Arc, Azure Monitor Agent (AMA), Data Collection Rules (DCRs), Log Analytics and Microsoft Sentinel.

**Workflow:** Build infrastructure → collect telemetry → generate controlled security events → detect with KQL → investigate alerts/incidents → document findings.

> **Safety:** All testing is restricted to virtual machines and accounts owned by me in my isolated lab. Never scan or test systems without explicit authorization.

## Contents
1. [Project overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Lab inventory](#3-lab-inventory)
4. [Build the VMware environment](#4-build-the-vmware-environment)
5. [Configure Active Directory](#5-configure-active-directory)
6. [Prepare Ubuntu](#6-prepare-ubuntu)
7. [Prepare Azure](#7-prepare-azure)
8. [Onboard servers with Azure Arc](#8-onboard-servers-with-azure-arc)
9. [Configure AMA and DCRs](#9-configure-ama-and-dcrs)
10. [Generate test telemetry](#10-generate-test-telemetry)
11. [KQL detection and investigation](#11-kql-detection-and-investigation)
12. [SOC investigation workflow](#12-soc-investigation-workflow)
13. [Results and evidence](#13-results-and-evidence)
14. [Troubleshooting](#14-troubleshooting)
15. [Security and cost control](#15-security-and-cost-control)
16. [Skills and future improvements](#16-skills-and-future-improvements)

## 1. Project overview

This project recreates a small hybrid enterprise environment. Local virtual machines run in VMware Workstation, while Azure provides centralized monitoring and SIEM capabilities.

Windows Server 2025 provides Active Directory Domain Services (AD DS) and DNS for the `abhi.tech` lab domain. Windows 11 Enterprise represents a domain workstation. Ubuntu Server provides Linux authentication and system logs. Kali Linux is used only as an authorized testing machine.

Azure Arc connects supported non-Azure servers to Azure. AMA collects the telemetry selected by DCRs and sends it to Log Analytics. Microsoft Sentinel uses the ingested data for KQL searches, analytics rules, alerts and incident investigation.

### Objectives
- Build a virtual enterprise network and Windows domain.
- Configure AD DS, DNS and domain authentication.
- Prepare Windows and Linux systems for centralized monitoring.
- Onboard supported servers through Azure Arc.
- Configure AMA and DCR-based log collection.
- Validate Windows and Linux telemetry in Log Analytics.
- Generate controlled security events from Kali Linux.
- Develop KQL detections and practise SOC triage and investigation.

## 2. Architecture

```mermaid
flowchart LR
  subgraph LAB["VMware Workstation — NAT 192.168.78.0/24"]
    DC["Windows Server 2025<br/>DC01 / AD DS + DNS"]
    W11["Windows 11 Enterprise<br/>Domain workstation"]
    UB["Ubuntu Server<br/>abhitech"]
    K["Kali Linux<br/>Authorized tester"]
    DC <-->|"Domain services"| W11
    K -->|"Controlled test activity"| DC
    K -->|"Controlled test activity"| W11
    K -->|"Controlled test activity"| UB
  end
  DC --> ARC["Azure Arc"]
  UB --> ARC
  ARC --> AMA["Azure Monitor Agent"]
  AMA --> DCR["Data Collection Rules"]
  DCR --> LAW["Log Analytics<br/>LAW-SOC-LAB"]
  LAW --> S["Microsoft Sentinel"]
  S --> DET["KQL detections"]
  DET --> INC["Alerts / incidents"]
  INC --> SOC["SOC triage and investigation"]
```

**Service roles**
- **Azure Arc:** connects and represents eligible non-Azure servers as Azure resources.
- **AMA:** collects configured telemetry from onboarded machines.
- **DCR:** defines which data to collect and its destination.
- **Log Analytics:** stores and makes ingested telemetry queryable.
- **Microsoft Sentinel:** provides SIEM analytics, alerts and incident investigation.

Arc connectivity alone does not mean that security logs are being collected. AMA and correctly associated DCRs are also required.

## 3. Lab inventory

| Component | Name | Role / configuration |
|---|---|---|
| Hypervisor | VMware Workstation | Hosts the lab VMs |
| Windows Server | `DC01` | Windows Server 2025; Domain Controller |
| AD domain | `abhi.tech` | AD DS and DNS |
| Windows client | Windows 11 Enterprise | Domain workstation |
| Linux server | `abhitech` | Ubuntu Server; `192.168.78.150` |
| Domain Controller IP | `DC01` | `192.168.78.147` |
| Kali Linux | Kali VM | Controlled testing machine |
| Virtual network | VMware NAT | `192.168.78.0/24` |
| Azure resource group | `RG-SOC-LAB` | Region: `centralindia` |
| Log Analytics workspace | `LAW-SOC-LAB` | Sentinel-connected workspace |
| SIEM | Microsoft Sentinel | Detection and investigation |

Do not publish passwords, client secrets, access tokens, private keys, subscription credentials or onboarding scripts containing sensitive values. Replace any private or changing IP details before publishing if necessary.

## 4. Build the VMware environment

1. Create the Windows Server 2025, Windows 11 Enterprise, Ubuntu Server and Kali Linux VMs.
2. Attach the lab machines to the same VMware NAT network.
3. Confirm that each VM receives an address in `192.168.78.0/24`.
4. Record hostnames, addresses, operating systems and roles.
5. Verify network connectivity between the systems before configuring AD or running tests.

Windows network check:

```powershell
ipconfig /all
```

Linux network check:

```bash
ip addr
ip route
```

If a VM's address changes, update the lab inventory, firewall rules and test commands that refer to it.

## 5. Configure Active Directory

The Windows Server 2025 VM acts as the Domain Controller.

1. Set the server hostname to `DC01`.
2. Configure its lab network address (`192.168.78.147`).
3. Install the Active Directory Domain Services role.
4. Install/configure DNS as part of the domain deployment.
5. Promote the server to a Domain Controller for the `abhi.tech` domain.
6. Verify that AD DS and DNS services are running.
7. Create the required lab users and groups.

### Join the Windows 11 workstation

1. Configure the Windows 11 VM to use the Domain Controller for DNS.
2. Confirm that `abhi.tech` resolves correctly.
3. Join Windows 11 to the domain.
4. Restart and sign in using an authorized domain account.
5. Verify domain connectivity and authentication.

### Enable security auditing

Configure Advanced Audit Policy on the Domain Controller for the authentication and account-management activities needed by the lab. Relevant categories include logon/logoff, account logon, user account management and security group management.

Verify events locally in **Event Viewer → Windows Logs → Security** before expecting them to appear in Sentinel.

## 6. Prepare Ubuntu

The Ubuntu VM is the Linux server used for SSH and Syslog telemetry.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y openssh-server rsyslog
sudo systemctl enable --now ssh
sudo systemctl enable --now rsyslog
hostnamectl
ip addr
```

The Ubuntu server used in this lab is `abhitech` at `192.168.78.150`.

If UFW is enabled, permit only the lab access required. Example for SSH from the lab subnet:

```bash
sudo ufw allow from 192.168.78.0/24 to any port 22 proto tcp
sudo ufw logging on
sudo ufw status verbose
```

## 7. Prepare Azure

### Create the resource group
1. Open **Azure portal → Resource groups → Create**.
2. Set the name to `RG-SOC-LAB`.
3. Select `Central India` (`centralindia`).
4. Create the resource group.

### Register resource providers
Under **Subscriptions → Resource providers**, check and register the providers required for Azure Arc, Azure Monitor, Log Analytics and Microsoft Sentinel. Registration requirements can vary with the services used.

### Create Log Analytics and enable Sentinel
1. Create a Log Analytics workspace named `LAW-SOC-LAB` in `RG-SOC-LAB`.
2. Select the required region.
3. Open Microsoft Sentinel.
4. Select `LAW-SOC-LAB` and enable Sentinel for that workspace.
5. Confirm that the workspace opens in the Sentinel experience.

## 8. Onboard servers with Azure Arc

### Windows Server
1. Open **Azure Arc → Machines**.
2. Start the workflow to add a single server.
3. Select the subscription, `RG-SOC-LAB`, region and Windows.
4. Generate the onboarding script.
5. Transfer it securely to `DC01`.
6. Run it from an elevated PowerShell session and complete authentication.

Verify the agent:

```powershell
azcmagent show
```

Confirm the machine is listed as connected in Azure Arc.

### Ubuntu Server
1. Repeat the Azure Arc single-server onboarding workflow and select Linux.
2. Generate the Linux onboarding script.
3. Transfer it securely to Ubuntu.
4. Run the script with the required permissions and complete authentication.

Verify:

```bash
sudo azcmagent show
```

Confirm the Ubuntu machine appears as connected in Azure Arc.

## 9. Configure AMA and DCRs

### Windows Security Events via AMA
1. In Sentinel, locate the **Windows Security Events via AMA** data connector.
2. Open its connector configuration and create a DCR.
3. Select the connected Windows server.
4. Select the required event collection level/event set.
5. Confirm the destination workspace and create the rule.
6. Verify the DCR association and AMA deployment.

### Syslog via AMA
1. Locate the **Syslog via AMA** connector.
2. Create a DCR for the connected Ubuntu server.
3. Select the required Syslog facilities and severity levels.
4. Save the rule and verify that the DCR is associated with the machine.

### Verify ingestion

Check machine heartbeat:

```kusto
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer, OSType
| order by LastSeen desc
```

Check Windows Security data:

```kusto
SecurityEvent
| take 20
```

Check Linux Syslog data:

```kusto
Syslog
| take 20
```

If data is missing, check Arc connectivity, AMA installation, DCR association, event selection, local audit/logging configuration and query time range.

## 10. Generate test telemetry

Kali Linux is the controlled testing machine. Take VM snapshots first, use dedicated test accounts, confirm target addresses and keep tests limited to the lab.

### Network scanning
A limited scan can generate network/firewall telemetry:

```bash
nmap -sS -sV <LAB_TARGET_IP>
```

Review the relevant firewall or Syslog data. A scan is not automatically recorded in the Windows Security table; visibility depends on the configured logging source.

### Linux authentication testing
Use a dedicated Ubuntu test account and a controlled set of invalid credentials to generate failed SSH authentication events. Do not use real user passwords. Review the resulting authentication messages in `Syslog`.

### Windows authentication testing
Use a dedicated Windows lab account to generate controlled failed authentication events against the intended lab service. Verify the local Windows Security events and confirm whether they reach `SecurityEvent`.

### Account and group change testing
In the isolated Windows lab, create a temporary test account and perform the intended account/group change scenario. Confirm the relevant account-management and group-management events are audited and ingested. Remove the temporary account after testing.

Use the exact commands and target addresses from your lab notes. Check every target IP before executing a test.

## 11. KQL detection and investigation

Kusto Query Language (KQL) is used to filter, project, summarize and investigate telemetry.

### Failed Windows logons — Event ID 4625

```kusto
SecurityEvent
| where EventID == 4625
| project TimeGenerated, Computer, TargetAccount, IpAddress, Activity
| order by TimeGenerated desc
```

Summarize repeated failures:

```kusto
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count()
    by Computer, TargetAccount, IpAddress, bin(TimeGenerated, 5m)
| order by FailedAttempts desc
```

### Linux SSH failures

```kusto
Syslog
| where SyslogMessage has "Failed password"
| project TimeGenerated, Computer, HostName, ProcessName, SyslogMessage
| order by TimeGenerated desc
```

### Account and group changes

```kusto
SecurityEvent
| where EventID in (4720, 4732)
| project TimeGenerated, Computer, EventID,
          Activity, SubjectAccount, TargetAccount, MemberSid
| order by TimeGenerated desc
```

Validate event IDs and field availability against the data actually ingested in your workspace. The audit policy and DCR determine what is available.

### Create a Sentinel scheduled analytics rule

1. Open **Microsoft Sentinel → Analytics**.
2. Create a **Scheduled query rule**.
3. Add a KQL query that has been validated against the workspace data.
4. Configure the schedule, lookback period, severity and entity mappings.
5. Enable incident creation where appropriate.
6. Save the rule and repeat the controlled test.
7. Check the alert and incident separately.

A query returning rows does not, by itself, prove that an analytics rule created an alert or incident. Validate each stage.

## 12. SOC investigation workflow

1. **Telemetry validation:** confirm the relevant Windows or Linux events reached Log Analytics.
2. **Detection:** run KQL to identify suspicious activity.
3. **Alert triage:** review the alert, timestamp, host, account and source IP where available.
4. **Incident investigation:** correlate related events and determine whether the activity matches the controlled test.
5. **Evidence collection:** save relevant query results, event details and alert/incident screenshots.
6. **Conclusion:** record what the evidence proves and what remains unverified.
7. **Cleanup:** remove temporary test accounts and files and restore the lab state.

For each case, document the scenario, time range, source, target, account, evidence, query/rule, outcome and investigation conclusion.

## 13. Results and evidence

The project included three detection scenarios. Based on the evidence reviewed, **two detections were fully evidenced and one was partially evidenced**. Do not describe all scenarios as fully validated unless the corresponding event, detection and alert/incident evidence supports that claim.

| Validation area | Evidence to retain | Status |
|---|---|---|
| Windows/Linux telemetry | Heartbeat, `SecurityEvent` and `Syslog` results | Add evidence from the workspace |
| Detection scenario 1 | Test activity, ingested event and detection output | Fully evidenced |
| Detection scenario 2 | Test activity, ingested event and detection output | Fully evidenced |
| Detection scenario 3 | Available test and investigation evidence | Partially evidenced |

Add the exact scenario names and screenshots from your evidence folder before publishing. Suggested repository structure:

```text
evidence/
├── 01-vmware-lab/
├── 02-active-directory/
├── 03-azure-resources/
├── 04-azure-arc/
├── 05-ama-dcr/
├── 06-log-ingestion/
├── 07-kali-test-activity/
├── 08-kql-detections/
└── 09-alerts-incidents/
```

Ensure screenshots do not expose passwords, tokens, subscription secrets, personal information or unrelated tenant details.

## 14. Troubleshooting

| Problem | Checks |
|---|---|
| Arc machine disconnected | Internet, DNS, time sync, agent health and onboarding status |
| Arc connected but no logs | AMA deployment, DCR association, selected data sources and destination |
| No Windows Security events | Advanced Audit Policy, local Security log and Windows Security Events via AMA |
| No Linux Syslog | `rsyslog`, SSH logging, DCR facilities and severity |
| KQL returns no rows | Table, time range, hostname filter, event generation and ingestion delay |
| Query works but no incident | Analytics rule enabled state, schedule, threshold, entity mappings and incident settings |
| Test traffic cannot reach target | Correct IP, VMware network, routing and host firewall |

## 15. Security and cost control

- Use dedicated lab accounts and never test with personal or production credentials.
- Test only systems you own or are explicitly authorized to assess.
- Do not commit secrets, tokens, private keys or sensitive onboarding scripts to GitHub.
- Review Azure Cost Management: Log Analytics ingestion, Sentinel and related services can incur charges.
- Stop/deallocate resources when they are not needed, where appropriate.
- Remove temporary test accounts and test files.
- Disconnect Arc machines and remove unused DCRs/extensions/resources when permanently cleaning up the lab.

## 16. Skills and future improvements

| Area | Skills / technologies |
|---|---|
| Virtualization | VMware Workstation, VM networking |
| Windows | Windows Server 2025, Windows 11 Enterprise |
| Identity | AD DS, DNS, domain authentication, security auditing |
| Linux | Ubuntu Server, SSH, Syslog, UFW |
| Hybrid cloud | Microsoft Azure, Azure Arc |
| Monitoring | Azure Monitor Agent, Data Collection Rules |
| SIEM | Microsoft Sentinel, Log Analytics |
| Detection engineering | KQL, event filtering, aggregation, scheduled analytics |
| Security testing | Kali Linux, Nmap, controlled authentication testing |
| SOC operations | Telemetry validation, alert triage, incident investigation, evidence documentation |

### Future improvements
- Add Microsoft Defender for Endpoint telemetry where licensing and lab access permit.
- Deploy Sysmon for richer Windows endpoint telemetry.
- Explore Linux auditd collection and detections.

- 
- Create additional Sentinel analytics rules and workbooks.
- Add automation rules and Logic Apps playbooks for selected response workflows.
- Map detections to relevant MITRE ATT&CK techniques.
- Standardize incident notes and evidence capture.

---

## Project summary

This project demonstrates how an on-premises-style lab can be connected to Azure for centralized monitoring and security operations. It combines Active Directory, Windows and Linux administration, Azure Arc onboarding, AMA/DCR-based telemetry collection, KQL detection development and controlled security testing.

**Project period:** 14–17 December 2026  
**Environment:** VMware Workstation + Microsoft Azure  
**SIEM:** Microsoft Sentinel  
**Author:** Anilnayak Bhukya
