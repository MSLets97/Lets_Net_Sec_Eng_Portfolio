# ⚙️ Pillar 02 — Hybrid Infrastructure & Automation

> **Focus:** Azure Arc, Terraform, Bicep, and IaC pipelines
> **Pluralsight Categories:** Cloud · IT Ops

![AzureArc](https://img.shields.io/badge/Hybrid-Azure%20Arc-0078D4?logo=microsoftazure)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform)
![Bicep](https://img.shields.io/badge/IaC-Bicep-0078D4?logo=microsoftazure)
![Linux](https://img.shields.io/badge/OS-Linux-FCC624?logo=linux)
![Windows](https://img.shields.io/badge/OS-Windows%20Server-0078D6?logo=windows)
![Status](https://img.shields.io/badge/Status-Active%20Build-brightgreen)

[← Back to Main Portfolio](../README.md)

---

## 🎯 Why This Pillar Matters

Hybrid infrastructure is the reality of every enterprise. Servers live on-premises, in Azure, in AWS, and in co-location facilities — and every one of them is a potential attack surface. Azure Arc solves the visibility gap by projecting non-Azure machines as first-class Azure resources, enabling unified policy enforcement, monitoring, and patch management regardless of where the machine lives.

Infrastructure as Code (Terraform/Bicep) ensures that every security control — NSG rules, RBAC assignments, Private Endpoints — is version-controlled, peer-reviewed, and reproducible. Manual portal clicks are the enemy of consistency.

---

## 🗺️ Pillar Architecture

```mermaid
flowchart TB
    subgraph ONPREM["🏠 On-Premises / Other Cloud"]
        LVM["🐧 Linux VM"]
        WVM["🖥️ Windows Server"]
    end

    subgraph ARC["☁️ Azure Arc Control Plane"]
        AGENT["Azure Connected Machine Agent\n(azcmagent)"]
        ARCR["Arc-enabled Server Resource\n(Azure Resource Manager)"]
    end

    subgraph AZURE["☁️ Azure Management Plane"]
        POLICY["Azure Policy"]
        DEFENDER["Defender for Cloud"]
        MONITOR["Azure Monitor / Sentinel"]
        IAC["Terraform / Bicep\nIaC Pipelines"]
    end

    LVM -->|"HTTPS 443\nOutbound only"| AGENT
    WVM -->|"HTTPS 443\nOutbound only"| AGENT
    AGENT --> ARCR
    ARCR --> POLICY
    ARCR --> DEFENDER
    ARCR --> MONITOR
    IAC -->|"Deploy & manage"| ARCR

    classDef onprem fill:#FADBD8,stroke:#E74C3C,color:#922b21
    classDef arc fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef azure fill:#D5F5E3,stroke:#1E8449,color:#145a32
    class LVM,WVM onprem
    class AGENT,ARCR arc
    class POLICY,DEFENDER,MONITOR,IAC azure
```

---

## 🚦 Lab Progress

| Lab | Subcategory | Pluralsight Category | Status | README |
|---|---|---|---|---|
| Onboard Linux to Azure Arc | Hybrid Management | Cloud · IT Ops | ✅ Complete | [View →](azure-arc-linux-onboarding/README.md) |
| Onboard Windows Server to Azure Arc | Hybrid Management | Cloud · IT Ops | 🔄 In Progress | [View →](azure-arc-windows-onboarding/README.md) |
| Terraform: Deploy Azure Resources | Infrastructure as Code | Cloud · IT Ops | 🔜 Planned | Coming soon |
| Bicep / ARM Templates | Infrastructure as Code | Cloud · IT Ops | 🔜 Planned | Coming soon |

---

## 💡 Key Skills This Pillar Builds

| Skill | Why It Matters for Network Security Engineering |
|---|---|
| Azure Arc Linux onboarding | Extend Azure NSG/Policy governance to on-prem Linux servers |
| Azure Arc Windows onboarding | Unified patch management for hybrid Windows Server fleets |
| Terraform | Deploy VNets, NSGs, and Private Endpoints as reproducible code |
| Bicep | Native Azure IaC for network security resource deployments |

---

[← Pillar 01: Identity & Governance](../01-Identity-Governance/README.md) | [→ Pillar 03: Network Security Engineering](../03-Network-Security-Engineering/README.md)
