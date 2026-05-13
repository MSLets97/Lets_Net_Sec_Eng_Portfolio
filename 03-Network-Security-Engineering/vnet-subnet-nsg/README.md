# 🌐 Deploying a Virtual Network and Subnets

> **Pillar:** 03 — Network Security Engineering
> **Subcategory:** Network Foundations
> **Pluralsight Category:** Security · Cloud
> **Level:** Beginner | **Duration:** 1 hour

![Azure](https://img.shields.io/badge/Azure-Portal-0078D4?logo=microsoftazure)
![VNet](https://img.shields.io/badge/Network-Virtual%20Network-0078D4?logo=microsoftazure)
![NSG](https://img.shields.io/badge/Security-NSG-red)
![Subnet](https://img.shields.io/badge/Network-Subnets-blue)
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

Every Azure deployment starts with a Virtual Network. A misconfigured VNet — wrong address space, missing NSG association, flat network with no subnet segmentation — creates **lateral movement opportunities** that attackers exploit after initial compromise.

Without subnet segmentation, a compromised web-tier VM has direct network access to the database tier. Without NSGs, there is no traffic enforcement between subnets. This lab builds the foundational controls that prevent these scenarios.

**What this solves:**
- Lateral movement between application tiers
- Uncontrolled inbound/outbound traffic from the internet
- No traffic inspection between subnets

---

## 🗺️ Lab Architecture

```mermaid
flowchart TB
    subgraph VNET["☁️ vnet-1 — 10.10.0.0/16"]
        subgraph SUBNETA["subnet-a — 10.10.1.0/24\n(App Tier)"]
            VM1["🖥️ Future VM\n(App workload)"]
        end
        subgraph SUBNETB["subnet-b — 10.10.2.0/24\n(Data Tier)"]
            VM2["🖥️ Future VM\n(Data workload)"]
        end
        NSG["🔒 NSG1\n(Associated to both subnets)"]
    end

    INTERNET["🌐 Internet"] -->|"Filtered by NSG1\nInbound rules"| NSG
    NSG --> SUBNETA
    NSG --> SUBNETB
    SUBNETA <-->|"Controlled by NSG1\nInter-subnet rules"| SUBNETB

    classDef internet fill:#FADBD8,stroke:#E74C3C,color:#922b21
    classDef vnet fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef nsg fill:#FEF9E7,stroke:#F39C12,color:#7d5a00
    classDef subnet fill:#D5F5E3,stroke:#1E8449,color:#145a32
    class INTERNET internet
    class NSG nsg
    class VM1,VM2 subnet
```

---

## 🔬 Technical Implementation

### Infrastructure — Subnet Design

```
vnet-1 — 10.10.0.0/16
│
├── subnet-a   10.10.1.0/24   ← Application tier (NSG1 associated)
└── subnet-b   10.10.2.0/24   ← Data tier (NSG1 associated)
```

**Why this design?**
- `/16` address space gives room to grow — 65,534 usable addresses across all subnets
- `/24` subnets give 251 usable host addresses per tier — right-sized for lab and small production workloads
- Separate subnets per tier = separate NSG rules per tier = enforced micro-segmentation

---

### Networking

**Step 1 — Create the Virtual Network**

1. Log in to the **Azure Portal** using lab credentials
2. Note the **Location** from the Essentials pane
3. Search for **Virtual networks** → click **+ Create**
4. Configure:
   - Resource group: existing lab resource group
   - Virtual network name: `vnet-1`
   - Region: match the lab location
5. Click **Next** → **Next** (leave Security tab defaults)
6. On the **IP addresses** tab:
   - Address space: change to `10.10.0.0/16`
   - Edit the **default** subnet → rename to `subnet-a`, starting address `10.10.1.0`, size `/24`
7. Click **Review + create** → **Create**

**Step 2 — Add subnet-b**

1. Navigate to **vnet-1** → **Settings** → **Subnets**
2. Click **+ Subnet**
3. Configure:
   - Name: `subnet-b`
   - Starting address: `10.10.2.0`
   - Size: `/24`
4. Click **Add**

---

### Security — Create and Associate NSG1

**Step 3 — Create NSG1**

1. Search for **Network security groups** → **+ Create**
2. Configure:
   - Resource group: existing lab resource group
   - Name: `NSG1`
   - Region: same as vnet-1
3. Click **Review + create** → **Create**

**Step 4 — Associate NSG1 to subnet-a (via NSG blade)**

1. Open **NSG1** → **Settings** → **Subnets**
2. Click **+ Associate**
3. Select:
   - Virtual network: `vnet-1`
   - Subnet: `subnet-a`
4. Click **OK**

**Step 5 — Associate NSG1 to subnet-b (via VNet blade)**

1. Open **vnet-1** → **Settings** → **Subnets**
2. Click **subnet-b** → expand the pane
3. Under **Security** → **Network security group**: select **NSG1**
4. Click **Save**

> 💡 **Two association methods demonstrated:** NSG1 was associated to subnet-a via the NSG blade and to subnet-b via the VNet blade. Both methods achieve the same result — knowing both paths is useful when troubleshooting missing NSG associations in production.

---

## 🔍 Security Analyst Perspective

With NSG flow logs enabled, Sentinel can detect unusual traffic patterns across subnets.

**KQL — Detect traffic hitting DENY rules on NSG1:**

```kusto
AzureDiagnostics
| where Category == "NetworkSecurityGroupRuleCounter"
| where access_s == "Deny"
| summarize DeniedFlows = sum(matchedConnections_d)
    by ruleName_s, direction_s, subnetPrefix_s, bin(TimeGenerated, 5m)
| order by DeniedFlows desc
```

**KQL — Detect lateral movement attempts between subnet-a and subnet-b:**

```kusto
AzureDiagnostics
| where Category == "NetworkSecurityGroupFlowEvent"
| where tostring(properties_flows_s) contains "10.10.1." // from subnet-a
| where tostring(properties_flows_s) contains "10.10.2." // to subnet-b
| where tostring(properties_flows_s) contains "D"        // Denied
| project TimeGenerated, ruleName_s, direction_s, primaryIPv4Address_s
| order by TimeGenerated desc
```

---

## 🌐 Network Engineer Perspective

**Traffic flow with NSG1 applied to both subnets:**

```
Inbound from Internet:
  Internet → NSG1 (evaluate inbound rules) → subnet-a / subnet-b
  Default rules: DenyAllInBound (priority 65500) — all internet traffic blocked
                 AllowAzureLoadBalancerInBound (priority 65001) — health probes allowed

East-West between subnets:
  subnet-a VM → NSG1 (evaluate outbound rules on source subnet)
              → NSG1 (evaluate inbound rules on destination subnet)
              → subnet-b VM
  Default: AllowVnetInBound (priority 65000) — intra-VNet traffic allowed
```

> ⚠️ **Important:** The default NSG rules allow all intra-VNet traffic. In production, you should add explicit **Deny** rules between tiers and only **Allow** the specific ports required (e.g. app tier to DB tier on port 1433 only).

---

## 🏭 Production Translation

| Lab Approach | Production Approach |
|---|---|
| Azure Portal (manual clicks) | Terraform / Bicep IaC — version-controlled and repeatable |
| Default NSG rules (allow all intra-VNet) | Deny-all baseline + explicit allow rules per tier |
| One NSG for all subnets | Separate NSG per subnet for granular control |
| No flow logs | NSG Flow Logs v2 + Traffic Analytics enabled |
| Manual subnet association | Azure Policy to enforce NSG association on all subnets |

**Terraform equivalent (production pattern):**

```hcl
resource "azurerm_virtual_network" "main" {
  name                = "vnet-prod"
  address_space       = ["10.10.0.0/16"]
  location            = var.location
  resource_group_name = var.resource_group_name
}

resource "azurerm_subnet" "app" {
  name                 = "subnet-app"
  resource_group_name  = var.resource_group_name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.10.1.0/24"]
}

resource "azurerm_network_security_group" "app" {
  name                = "nsg-app"
  location            = var.location
  resource_group_name = var.resource_group_name

  security_rule {
    name                       = "DenyAllInbound"
    priority                   = 4096
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

resource "azurerm_subnet_network_security_group_association" "app" {
  subnet_id                 = azurerm_subnet.app.id
  network_security_group_id = azurerm_network_security_group.app.id
}
```

---

## ✅ Verification Checklist

| Check | Expected Result | Pass? |
|---|---|---|
| vnet-1 created with address space 10.10.0.0/16 | Visible in Virtual networks blade | ☐ |
| subnet-a created (10.10.1.0/24) | Listed under vnet-1 → Subnets | ☐ |
| subnet-b created (10.10.2.0/24) | Listed under vnet-1 → Subnets | ☐ |
| NSG1 created | Visible in Network security groups blade | ☐ |
| NSG1 associated to subnet-a | NSG column shows NSG1 next to subnet-a | ☐ |
| NSG1 associated to subnet-b | NSG column shows NSG1 next to subnet-b | ☐ |
| Resource group shows all 3 resources | vnet-1, NSG1 visible in resource group | ☐ |

---

## 📸 Screenshots

| # | Description |
|---|---|
| 01 | Creating virtual network — configuration page |
| 02 | Create virtual network — validation passed |
| 03 | Deployed vnet-1 — overview page |
| 04 | Adding subnet-b to vnet-1 |
| 05 | Two subnets (subnet-a and subnet-b) in vnet-1 |
| 06 | Create NSG1 — validation passed |
| 07 | Deployed NSG1 — overview page |
| 08 | Associate subnet-a to NSG1 |
| 09 | Associated subnet-a to NSG1 — confirmed |
| 10 | Associate subnet-b to NSG1 via VNet blade |
| 11 | Both subnets associated to NSG1 — confirmed |
| 12 | Resource group showing vnet-1 and NSG1 |

> 📁 Screenshots to be added to `screenshots/` folder.

---

[← Back to Pillar 03](../README.md) | [→ Next Lab: Azure VM Deployment](../azure-vm-deployment/README.md)
