# 🐧 Onboarding Linux to Azure Arc

> **Pillar:** 02 — Hybrid Infrastructure & Automation
> **Subcategory:** Hybrid Management
> **Pluralsight Category:** Cloud · IT Ops
> **Level:** Beginner | **Duration:** 1 hour

![AzureArc](https://img.shields.io/badge/Azure-Arc-0078D4?logo=microsoftazure)
![Linux](https://img.shields.io/badge/OS-Linux-FCC624?logo=linux)
![SSH](https://img.shields.io/badge/Protocol-SSH-black)
![Portal](https://img.shields.io/badge/Tool-Azure%20Portal-0078D4?logo=microsoftazure)
![CloudShell](https://img.shields.io/badge/Tool-Cloud%20Shell-0078D4?logo=microsoftazure)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

[← Back to Pillar 02](../README.md) | [← Back to Main Portfolio](../../README.md)

---

## 📋 Table of Contents

- [Business Challenge](#business-challenge)
- [Lab Architecture](#lab-architecture)
- [Technical Implementation](#technical-implementation)
- [Security Analyst Perspective](#security-analyst-perspective)
- [Network Engineer Perspective](#network-engineer-perspective)
- [Production Translation](#production-translation)
- [Verification Checklist](#verification-checklist)

---

## 🎯 Business Challenge

Enterprises running on-premises or multi-cloud Linux workloads have no native way to apply Azure security policies, monitor compliance, or deploy extensions to machines outside Azure. Without Arc, these servers are **invisible** to Microsoft Defender for Cloud and Sentinel — creating blind spots in your security posture that attackers actively exploit.

A server that cannot be seen cannot be defended.

Azure Arc solves this by projecting non-Azure machines as first-class Azure resources, enabling:
- Unified policy enforcement (Azure Policy applied to on-prem machines)
- Defender for Cloud coverage extended beyond Azure
- Sentinel log collection from any machine, anywhere
- Centralised patch management via Azure Update Manager

---

## 🗺️ Lab Architecture

```mermaid
flowchart LR
    subgraph LAB["🧪 Pluralsight Lab Environment"]
        LVM["🐧 LinuxVM1\ncloud_user@<PublicIP>"]
    end

    subgraph PORTAL["☁️ Azure Portal"]
        ARC["Azure Arc\nMachines blade"]
        SCRIPT["Onboarding Script\n(auto-generated)"]
        RG["Resource Group\n(lab-provisioned)"]
    end

    subgraph SHELL["🖥️ Azure Cloud Shell (Bash)"]
        SSH["SSH Connection\nssh cloud_user@IP"]
        PASTE["Script Execution\nazcmagent connect"]
    end

    subgraph AUTH["🔐 Microsoft Device Login"]
        CODE["One-Time Code\nmicrosoft.com/devicelogin"]
    end

    subgraph RESULT["✅ Arc-Enabled Resource"]
        ARCVM["LinuxVM1\n(Azure Arc Machine)"]
        STATUS["Agent Status: Connected"]
    end

    ARC --> SCRIPT
    SCRIPT -->|"Copy script"| SHELL
    LAB -->|"HTTPS 443 outbound"| AUTH
    SHELL --> SSH
    SSH --> PASTE
    PASTE --> CODE
    CODE -->|"Auth complete"| RESULT
    RESULT --> RG

    classDef lab fill:#FADBD8,stroke:#E74C3C,color:#922b21
    classDef portal fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef shell fill:#FEF9E7,stroke:#F39C12,color:#7d5a00
    classDef auth fill:#E8DAEF,stroke:#8E44AD,color:#4a235a
    classDef result fill:#D5F5E3,stroke:#1E8449,color:#145a32
    class LVM lab
    class ARC,SCRIPT,RG portal
    class SSH,PASTE shell
    class CODE auth
    class ARCVM,STATUS result
```

---

## 🔬 Technical Implementation

### Infrastructure

**Step 1 — Generate the Linux Onboarding Script**
1. Log in to the **Azure Portal** (incognito window using lab credentials)
2. Note the **Location** from the Essentials pane (e.g. West US)
3. Search for and open **Azure Arc** → **Machines**
4. Click **+ Add/Create** → **Add a machine**
5. Under *Add a single server*, click **Generate script**
6. Configure:
   - Subscription: existing lab subscription
   - Resource group: existing lab resource group
   - Region: match the location noted in step 2
   - Operating system: **Linux**
7. Click **Download and run script** — keep this page open

**Step 2 — Connect to LinuxVM1 via SSH**

Open **Azure Cloud Shell** (Bash) from the portal top menu:

```bash
# Connect to the Linux VM using SSH
ssh cloud_user@<PublicIP>
# When prompted: type yes to accept the host fingerprint
# Enter the LinuxVM password from the lab details
```

**Step 3 — Execute the Onboarding Script**

```bash
# Paste the copied script into the terminal and run it
# The script installs the Azure Connected Machine Agent and calls:
azcmagent connect \
  --resource-group "<lab-rg>" \
  --tenant-id "<tenant-id>" \
  --location "<region>" \
  --subscription-id "<subscription-id>"
```

> ⚠️ **Common Issue:** If the script stops before `azcmagent connect` runs, copy and paste only that final command and run it manually. This is a known lab environment timing issue.

**Step 4 — Authenticate via Device Login**

When prompted, open `https://microsoft.com/devicelogin` in the **same browser window** as Cloud Shell and enter the one-time code. Select the lab account and click **Continue**.

---

### Networking

```
LinuxVM1 → HTTPS (port 443) outbound → Azure Arc endpoints
                                      → Azure Resource Manager
                                      → Resource object created in Resource Group
```

> 💡 **No inbound firewall rules required.** The Arc agent uses outbound HTTPS only — making it deployable in environments where inbound internet access to servers is blocked, which is the correct security posture.

---

### Security

| Control | What Was Applied |
|---|---|
| Authentication | Azure Device Login (OAuth 2.0 device code flow) |
| Role used in lab | Contributor (scoped to lab resource group) |
| Recommended production role | **Azure Connected Machine Onboarding** (least privilege) |
| Communication | Outbound HTTPS 443 only — no inbound ports opened |
| Identity created | System-assigned managed identity on the Arc machine object |

---

## 🔍 Security Analyst Perspective

Once Arc-enabled, this machine appears in **Microsoft Defender for Cloud** and logs flow into **Microsoft Sentinel** via the Azure Monitor Agent (AMA).

**KQL — Detect Arc Agent Disconnections (Sentinel):**

```kusto
// Alert when an Arc-enabled machine stops sending heartbeats
Heartbeat
| where TimeGenerated > ago(1h)
| where Category == "Azure Monitor Agent"
| summarize LastHeartbeat = max(TimeGenerated) by Computer, SourceComputerId
| where LastHeartbeat < ago(15m)
| project
    Computer,
    LastHeartbeat,
    MinutesSilent = datetime_diff('minute', now(), LastHeartbeat)
| order by MinutesSilent desc
```

**KQL — Inventory all Arc-enabled machines by OS:**

```kusto
// Quick visibility across your hybrid fleet
Resources
| where type == "microsoft.hybridcompute/machines"
| project
    MachineName = name,
    ResourceGroup = resourceGroup,
    OSType = properties.osType,
    AgentStatus = properties.status,
    LastStatusChange = properties.lastStatusChange
| order by AgentStatus asc
```

---

## 🌐 Network Engineer Perspective

**Traffic flow after successful onboarding:**

```
LinuxVM1 (on-prem / other cloud)
    │
    └──► HTTPS (443) outbound
             │
             ├──► his.arc.azure.com          (heartbeat / status)
             ├──► management.azure.com       (ARM control plane)
             ├──► login.microsoftonline.com  (AAD authentication)
             └──► *.servicebus.windows.net   (extension communication)
```

> 💡 All communication is **outbound port 443 only**. In a production environment, add these endpoints to your firewall allowlist rather than opening broad internet access.

---

## 🏭 Production Translation

| Lab Approach | Production Approach |
|---|---|
| Interactive portal script generation | Service principal + scripted onboarding at scale |
| Manual SSH + paste | Ansible playbook or Azure DevOps pipeline deploying agent |
| Contributor role | **Azure Connected Machine Onboarding** role (least privilege) |
| Single machine | At-scale onboarding via Configuration Manager or Arc script |
| Manual device login auth | Service principal with certificate-based auth |

**Production onboarding command with service principal:**

```bash
azcmagent connect \
  --resource-group "rg-arc-prod" \
  --tenant-id "<tenant-id>" \
  --location "eastus" \
  --subscription-id "<subscription-id>" \
  --service-principal-id "<sp-id>" \
  --service-principal-secret "<sp-secret>"
```

---

## ✅ Verification Checklist

| Check | Expected Result | Pass? |
|---|---|---|
| Script generated in portal | Downloaded `.sh` file with `azcmagent connect` | ☐ |
| SSH connection established | Prompt shows `cloud_user@LinuxVM1` | ☐ |
| Script executed without errors | No red error output in terminal | ☐ |
| Device login completed | Browser shows "You have signed in" | ☐ |
| Arc machine visible in portal | Azure Arc → Machines → LinuxVM1 listed | ☐ |
| Agent status shows Connected | Status: **Connected** (green) | ☐ |
| Capabilities visible on Arc blade | Extensions, Policies, Insights tabs available | ☐ |

---

## 📸 Screenshots

| # | Description |
|---|---|
| 01 | Azure Arc landing page |
| 02 | Onboarding existing machines with Arc |
| 03 | Download the onboarding script — Linux server |
| 04 | Downloaded onboarding script |
| 05 | Sign in to LinuxVM to run onboarding script |
| 06 | Running onboarding script on LinuxVM — Part 1 |
| 07 | Running onboarding script on LinuxVM — Part 2 (completed) |
| 08 | azcmagent connect calling home to Azure |
| 09 | Authenticate using device login code |
| 10 | Select account to authenticate with |
| 11 | Signing in to Azure Connected Machine Agent |
| 12 | Signed in to Azure Connected Machine Agent |
| 13 | Completed script run — machine connected to Azure |
| 14 | Validate connection — Agent Status: Connected |
| 15 | LinuxVM1 added to Azure Arc |
| 16 | LinuxVM1 on Azure Arc — capabilities available |

> 📁 Screenshots to be added to `screenshots/` folder.

---

[← Back to Pillar 02](../README.md) | [→ Next Lab: Azure Arc Windows Onboarding](../azure-arc-windows-onboarding/README.md)
