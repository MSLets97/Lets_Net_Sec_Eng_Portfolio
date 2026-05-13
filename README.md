# 🛡️ Lets Net Sec Eng Portfolio — Securing the Hybrid Enterprise

> **Status: 🟢 Active Build** — Last updated: 2026
> This is a live, ongoing portfolio lab. New labs, fixes, and findings are added continuously.

![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?logo=microsoftazure)
![Sentinel](https://img.shields.io/badge/SIEM-Microsoft%20Sentinel-blue?logo=microsoftazure)
![Arc](https://img.shields.io/badge/Hybrid-Azure%20Arc-0078D4?logo=microsoftazure)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform)
![KQL](https://img.shields.io/badge/Query-KQL-orange)
![NSG](https://img.shields.io/badge/Network-NSG%20%7C%20WAF-red)
![Status](https://img.shields.io/badge/Status-Active%20Build-brightgreen)
![Pluralsight](https://img.shields.io/badge/Training-Pluralsight-F15B2A?logo=pluralsight)

---

## 🎯 About This Portfolio

This repository documents my hands-on engineering journey from **Cloud Security Analyst (T1)** toward **Network Security Engineer** and ultimately **Security Architect**.

Every lab in this portfolio is sourced from **Pluralsight hands-on labs** and documented to enterprise standard — including the business challenge it solves, full technical implementation, KQL monitoring queries, and a production translation showing how each lab concept scales to real-world environments.

**Core Theme:** *Securing the Hybrid Enterprise: A Defense-in-Depth Implementation*

**Career Context:**
```
Cloud Security Analyst T1  →  Network Security Engineer  →  Security Architect
        (Now)                        (Target)                  (Long-term)
```

---

## 🗺️ Portfolio Architecture

```mermaid
flowchart TD
    subgraph PILLARS["🏛️ Four Defence-in-Depth Pillars"]
        P1["🔐 01 — Identity & Governance\nEntra ID · RBAC · Azure Policy · Key Vault"]
        P2["⚙️ 02 — Hybrid Infrastructure\nAzure Arc · Terraform · Bicep · IaC"]
        P3["🌐 03 — Network Security Engineering\nVNet · NSG · Private Link · WAF · Bastion"]
        P4["📊 04 — Security Operations\nSentinel · KQL · Defender · Logic Apps"]
    end

    subgraph GOAL["🎯 Career Objective"]
        A["Cloud Security Analyst T1"]
        B["Network Security Engineer"]
        C["Security Architect"]
        A -->|"Active Build"| B
        B -->|"Long-term"| C
    end

    P1 & P2 & P3 & P4 --> B

    classDef pillar fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef goal fill:#D5F5E3,stroke:#1E8449,color:#145a32
    class P1,P2,P3,P4 pillar
    class A,B,C goal
```

---

## 🔬 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Cloud Platform | Microsoft Azure | Primary cloud environment |
| Hybrid Management | Azure Arc | Extend Azure management to on-prem/multi-cloud |
| Identity & Access | Microsoft Entra ID | Identity governance and RBAC |
| Network Security | NSG · Azure Firewall · WAF · Bastion | Defence-in-depth network controls |
| Private Connectivity | Private Link · Private Endpoints | Eliminate public exposure of PaaS services |
| SIEM | Microsoft Sentinel | Log aggregation, KQL analytics, alerting |
| Cloud Security Posture | Microsoft Defender for Cloud | Continuous compliance and threat detection |
| IaC | Terraform · Bicep · ARM | Reproducible infrastructure deployments |
| Query Language | Kusto (KQL) | Threat hunting and security analytics |
| Training Platform | Pluralsight (Full Plan) | Hands-on lab environment |

---

## 📁 Repository Structure

```
Lets_Net_Sec_Eng_Portfolio/
├── README.md                                      ← You are here
│
├── 01-Identity-Governance/
│   ├── README.md
│   ├── entra-id-user-management/
│   ├── rbac-custom-roles/
│   ├── azure-policy-governance/
│   └── key-vault-secrets-management/
│
├── 02-Hybrid-Infrastructure-Automation/
│   ├── README.md
│   ├── azure-arc-linux-onboarding/               ✅ Complete
│   ├── azure-arc-windows-onboarding/             🔄 In Progress
│   ├── terraform-azure-basics/
│   └── bicep-arm-templates/
│
├── 03-Network-Security-Engineering/
│   ├── README.md
│   ├── vnet-subnet-nsg/                          ✅ Complete
│   ├── azure-vm-deployment/                      ✅ Complete
│   ├── vnet-peering-hub-spoke/
│   ├── private-link-endpoints/
│   ├── azure-firewall/
│   ├── web-application-firewall/
│   └── azure-bastion/
│
└── 04-Security-Operations-Monitoring/
    ├── README.md
    ├── microsoft-sentinel-setup/
    ├── kql-threat-hunting/
    ├── logic-app-playbooks/
    └── defender-for-cloud/
```

---

## 🚦 Lab Progress Dashboard

### 📁 01 — Identity & Governance
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Entra ID User & Group Management | Security · Cloud | 🔜 Next Up | Coming soon |
| Configuring Azure RBAC | Security · Cloud | 🔜 Planned | Coming soon |
| Implementing Azure Policy | Security · Cloud | 🔜 Planned | Coming soon |
| Key Vault Secrets Management | Security · Cloud | 🔜 Planned | Coming soon |

### 📁 02 — Hybrid Infrastructure Automation
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Onboard Linux to Azure Arc | Cloud · IT Ops | ✅ Complete | [View →](02-Hybrid-Infrastructure-Automation/azure-arc-linux-onboarding/README.md) |
| Onboard Windows Server to Azure Arc | Cloud · IT Ops | 🔄 In Progress | [View →](02-Hybrid-Infrastructure-Automation/azure-arc-windows-onboarding/README.md) |
| Terraform: Deploy Azure Resources | Cloud · IT Ops | 🔜 Planned | Coming soon |
| Bicep / ARM Templates | Cloud · IT Ops | 🔜 Planned | Coming soon |

### 📁 03 — Network Security Engineering ⭐ Core Focus
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Deploying a Virtual Network & Subnets | Security · Cloud | ✅ Complete | [View →](03-Network-Security-Engineering/vnet-subnet-nsg/README.md) |
| Deploying a Virtual Machine (Azure Portal) | Security · Cloud | ✅ Complete | [View →](03-Network-Security-Engineering/azure-vm-deployment/README.md) |
| VNet Peering — Hub-and-Spoke | Security · IT Ops | 🔜 Next Up | Coming soon |
| Private Link & Private Endpoints | Security · Cloud | 🔜 Planned | Coming soon |
| Azure Firewall Configuration | Security · IT Ops | 🔜 Planned | Coming soon |
| Web Application Firewall (WAF) | Security | 🔜 Planned | Coming soon |
| Azure Bastion — Secure Remote Access | Security · Cloud | 🔜 Planned | Coming soon |

### 📁 04 — Security Operations & Monitoring
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Microsoft Sentinel: Create & Configure | Security | 🔜 Next Up | Coming soon |
| KQL for Threat Hunting | Security | 🔜 Planned | Coming soon |
| Logic App Playbooks (SOAR) | Security · IT Ops | 🔜 Planned | Coming soon |
| Defender for Cloud | Security · Cloud | 🔜 Planned | Coming soon |

---

## 💡 Key Skills Demonstrated

| Skill | Where Applied |
|---|---|
| VNet design & subnet segmentation | Pillar 03 — VNet + NSG lab |
| Network Security Group configuration | Pillar 03 — VNet + NSG lab |
| Azure VM lifecycle management | Pillar 03 — VM deployment lab |
| Hybrid machine onboarding (Azure Arc) | Pillar 02 — Arc Linux lab |
| SSH & device-code authentication flows | Pillar 02 — Arc Linux lab |
| KQL threat hunting queries | All Pillar 04 labs |
| Infrastructure as Code (Terraform/Bicep) | Pillar 02 — IaC labs |
| Identity governance (Entra ID / RBAC) | Pillar 01 labs |
| SIEM log pipeline (Sentinel) | Pillar 04 labs |

---

## 📊 Overall Progress

```
Pillar 01 — Identity & Governance          ░░░░░░░░░░  0%   (0/4 labs)
Pillar 02 — Hybrid Infrastructure          ███░░░░░░░  30%  (1/3 complete, 1 in progress)
Pillar 03 — Network Security Engineering   ████░░░░░░  29%  (2/7 labs)
Pillar 04 — Security Operations            ░░░░░░░░░░  0%   (0/4 labs)
```

---

*Built by Matome Samson Letsoalo — Cloud Security Analyst → Network Security Engineer → Security Architect*
*All labs are hands-on Pluralsight labs documented to enterprise standard.*
