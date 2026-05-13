# 🖥️ Deploying a Virtual Machine Using the Azure Portal

> **Pillar:** 03 — Network Security Engineering
> **Subcategory:** Network Foundations
> **Pluralsight Category:** Security · Cloud
> **Level:** Beginner | **Duration:** 1 hour

![Azure](https://img.shields.io/badge/Azure-Portal-0078D4?logo=microsoftazure)
![Windows](https://img.shields.io/badge/OS-Windows%20Server%202022-0078D6?logo=windows)
![RDP](https://img.shields.io/badge/Protocol-RDP-blue)
![NSG](https://img.shields.io/badge/Security-NSG-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

[← Back to Pillar 03](../README.md) | [← Back to Main Portfolio](../../README.md)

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

Virtual machines are the most common compute resource in any Azure environment, and every VM deployment creates network attack surface. By default, Azure attaches a public IP and opens RDP (port 3389) — a configuration actively scanned and brute-forced by automated bots within minutes of deployment.

Understanding the VM deployment lifecycle — including how to **stop**, **deallocate**, and **delete** VMs — is also critical for cost management and reducing idle attack surface in production environments.

**What this solves:**
- Understanding the VM network footprint (public IP, NIC, NSG auto-created)
- Establishing the baseline for secure VM deployment patterns
- Learning proper VM decommission procedures to eliminate unused attack surface

---

## 🗺️ Lab Architecture

```mermaid
flowchart LR
    subgraph INTERNET["🌐 Internet"]
        USER["Admin\n(RDP Client)"]
        BOT["⚠️ Automated\nPort Scanners"]
    end

    subgraph AZURE["☁️ Azure — Resource Group"]
        PIP["🟡 Public IP\n(Auto-created)"]
        NSG["🔒 NSG\n(Auto-created)\nRDP 3389 open"]
        NIC["NIC\n(Auto-created)"]
        VM["🖥️ vm-lab\nWindows Server 2022\n(Premium SSD)"]
        VNET["VNet\n(Auto-created)"]
    end

    USER -->|"RDP port 3389\nvia Public IP"| PIP
    BOT -->|"⚠️ Scanning port 3389"| PIP
    PIP --> NSG
    NSG --> NIC
    NIC --> VM
    VM --> VNET

    classDef internet fill:#FADBD8,stroke:#E74C3C,color:#922b21
    classDef azure fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef warning fill:#FEF9E7,stroke:#F39C12,color:#7d5a00
    class USER internet
    class BOT warning
    class PIP,NSG,NIC,VM,VNET azure
```

> ⚠️ **Security Note:** The auto-created NSG opens RDP (3389) to the internet. In production, this should **never** be done. Use Azure Bastion for secure remote access instead — covered in a later lab.

---

## 🔬 Technical Implementation

### Infrastructure

**Step 1 — Deploy the Windows VM**

1. Log in to the **Azure Portal** → click ☰ → **Virtual machines**
2. Click **+ Create** → **Virtual machine**
3. Configure (leave unspecified settings at defaults):
   - Resource group: existing lab resource group
   - Virtual machine name: `vm-lab`
   - Region: default (matches resource group)
   - Image: `Windows Server 2022 Datacenter: Azure Edition - x64 Gen2`
   - Administrator username: `azureuser`
   - Password: a strong password meeting Azure requirements (note it — needed for RDP)
4. Click **Next: Disks** → verify **OS disk type: Premium SSD**
5. Click **Next: Networking** → note the auto-created VNet and public IP
6. Click **Review + create** → **Create**

> 💡 Deployment typically takes 1–4 minutes. Azure automatically creates a VNet, subnet, public IP, NIC, and NSG alongside the VM.

---

### Networking

**What Azure auto-creates with every VM deployment:**

```
vm-lab
├── vm-lab-ip          (Public IP — Standard SKU)
├── vm-lab-nsg         (NSG — RDP 3389 allowed from internet ⚠️)
├── vm-lab-nic         (Network Interface Card)
└── vm-lab-vnet        (Virtual Network — 10.0.0.0/16)
    └── default subnet (10.0.0.0/24)
```

**Step 2 — Connect via RDP**

1. On the VM Overview page → click **Connect** → **Connect**
2. Click **Download RDP file**
3. Open the downloaded `.rdp` file in your RDP client
4. Enter the password set during VM creation
5. Accept the certificate warning — Server Manager and Networks panel confirm connectivity

---

### Security — VM Decommission (Eliminating Idle Attack Surface)

**Step 3 — Stop the VM**

1. On the VM Overview → click **Stop** → confirm **Yes**
2. Wait for status to change to **Stopped (deallocated)**

> 💡 **Stopped vs Deallocated:** A *stopped* VM still holds its allocated compute — you are still billed. A *deallocated* VM releases compute resources — billing stops for compute (managed disk storage still billed). Always **deallocate**, never just stop.

**Step 4 — Delete the VM**

1. Click **Delete** on the VM Overview
2. At the Delete page — check **all boxes** under *Delete with VM* (NIC, OS disk, public IP)
3. Check the confirmation box → click **Delete**

> ⚠️ **Always delete associated resources** (NIC, disk, public IP) alongside the VM. Orphaned public IPs and disks accumulate cost and can be re-attached to other resources — a security risk in shared environments.

---

## 🔍 Security Analyst Perspective

**KQL — Detect RDP brute-force attempts against Azure VMs (Sentinel):**

```kusto
SecurityEvent
| where EventID == 4625                    // Failed logon
| where LogonType == 10                    // RemoteInteractive (RDP)
| summarize FailedAttempts = count(),
            UniqueAccounts = dcount(TargetUserName)
    by IpAddress, Computer, bin(TimeGenerated, 5m)
| where FailedAttempts > 10
| order by FailedAttempts desc
```

**KQL — Detect VM creation with public IP (Defender for Cloud / Activity Log):**

```kusto
AzureActivity
| where OperationNameValue == "Microsoft.Compute/virtualMachines/write"
| where ActivityStatusValue == "Success"
| extend vmName = tostring(parse_json(Properties).resource)
| project TimeGenerated, Caller, vmName, ResourceGroup, SubscriptionId
| order by TimeGenerated desc
```

---

## 🌐 Network Engineer Perspective

**Default traffic flow for a portal-deployed VM:**

```
Internet → Public IP (Standard SKU)
         → NSG (auto-created, RDP 3389 open to 0.0.0.0/0 ⚠️)
         → NIC (attached to default subnet)
         → VM (Windows Server 2022)

Outbound:
VM → NIC → Internet (unrestricted by default)
```

**Why the auto-created NSG is dangerous:**

Azure's default NSG for portal-deployed VMs creates an inbound rule:
- Priority: 300
- Port: 3389 (RDP)
- Source: Any (0.0.0.0/0)
- Action: Allow

This means the VM is accessible to RDP scans from the entire internet the moment it boots. Automated scanners typically find and start attempting credentials within **5 minutes** of public IP assignment.

---

## 🏭 Production Translation

| Lab Approach | Production Approach |
|---|---|
| Public IP on VM | No public IP — use Azure Bastion for remote access |
| NSG with RDP open to internet | NSG with deny-all inbound; only allow from Bastion subnet |
| Portal deployment (manual) | Terraform / Bicep IaC with security baselines enforced |
| Premium SSD (default) | Choose disk type based on IOPS requirements |
| Single VM, no availability | Availability Zones or Availability Sets for resilience |
| Delete manually | Azure Policy to auto-tag and lifecycle-manage VMs |

**Azure CLI — Deploy VM with no public IP (production pattern):**

```bash
az vm create \
  --resource-group "rg-prod" \
  --name "vm-workload" \
  --image "Win2022Datacenter" \
  --size "Standard_B2s" \
  --vnet-name "vnet-prod" \
  --subnet "subnet-app" \
  --admin-username "azureadmin" \
  --admin-password "<StrongPassword>" \
  --public-ip-address ""          # No public IP
  --nsg ""                         # Attach existing NSG instead
```

---

## ✅ Verification Checklist

| Check | Expected Result | Pass? |
|---|---|---|
| VM deployed successfully | Status: Running in portal | ☐ |
| Premium SSD selected | OS disk type shows Premium SSD | ☐ |
| Auto-created VNet visible | vm-lab-vnet listed in resource group | ☐ |
| RDP file downloaded | vm-lab.rdp file in downloads | ☐ |
| RDP connection established | Server Manager opens inside VM | ☐ |
| VM stopped and deallocated | Status: Stopped (deallocated) | ☐ |
| VM and all associated resources deleted | Resource group shows no vm-lab resources | ☐ |

---

## 📸 Screenshots

| # | Description |
|---|---|
| 01 | VM creation — configuration page |
| 02 | VM deployed — overview page showing Running status |

> 📁 Screenshots to be added to `screenshots/` folder.

---

[← Previous Lab: VNet + Subnet + NSG](../vnet-subnet-nsg/README.md) | [← Back to Pillar 03](../README.md)
