# 🌐 Pillar 03 — Network Security Engineering

> **Focus:** VNet Architecture, NSGs, Private Connectivity, Perimeter Security, and Secure Remote Access
> **Pluralsight Categories:** Security · Cloud · IT Ops
> ⭐ **This is the core transition pillar — Cloud Security Analyst → Network Security Engineer**

![VNet](https://img.shields.io/badge/Network-VNet%20%7C%20Subnets-0078D4?logo=microsoftazure)
![NSG](https://img.shields.io/badge/Security-NSG-red)
![PrivateLink](https://img.shields.io/badge/Connectivity-Private%20Link-blue)
![Firewall](https://img.shields.io/badge/Perimeter-Azure%20Firewall-orange)
![WAF](https://img.shields.io/badge/Web-WAF-yellow)
![Bastion](https://img.shields.io/badge/Access-Azure%20Bastion-green)
![Status](https://img.shields.io/badge/Status-Active%20Build-brightgreen)

[← Back to Main Portfolio](../README.md)

---

## 🎯 Why This Pillar Matters

Network security is the core skill that separates a Cloud Security Analyst from a Network Security Engineer. Understanding how traffic flows, where to inspect it, how to segment workloads, and how to eliminate public exposure are the foundational skills of this role.

This pillar builds from the ground up — starting with VNet fundamentals and progressing through hub-and-spoke architecture, private connectivity, and perimeter defence — mirroring the real-world responsibilities of a Network Security Engineer at an enterprise or MSP.

---

## 🗺️ Target Architecture (Full Pillar Build)

```mermaid
flowchart TB
    subgraph INTERNET["🌐 Internet"]
        USER["External User"]
        ATTACKER["⚠️ Threat Actor"]
    end

    subgraph PERIMETER["🔥 Perimeter Security"]
        WAF["Web Application Firewall\n(Azure Front Door / App Gateway)"]
        FW["Azure Firewall\n(Hub VNet)"]
    end

    subgraph HUB["☁️ Hub VNet — 10.0.0.0/16"]
        BASTION["🔐 Azure Bastion\n(Secure RDP/SSH)"]
        GW["VPN / ExpressRoute Gateway"]
    end

    subgraph SPOKE1["☁️ Spoke VNet 1 — 10.1.0.0/16\nWorkload"]
        SUBNETA["subnet-a 10.1.1.0/24\n(App Tier)"]
        SUBNETB["subnet-b 10.1.2.0/24\n(Data Tier)"]
        NSG1["NSG — subnet-a"]
        NSG2["NSG — subnet-b"]
        PE["🔒 Private Endpoint\n(Storage / SQL)"]
    end

    subgraph SPOKE2["☁️ Spoke VNet 2 — 10.2.0.0/16\nDMZ"]
        VM["🖥️ Internal VM"]
    end

    USER --> WAF
    ATTACKER -->|"Blocked by WAF/FW"| WAF
    WAF --> FW
    FW --> HUB
    HUB <-->|"VNet Peering"| SPOKE1
    HUB <-->|"VNet Peering"| SPOKE2
    BASTION -->|"Encrypted RDP/SSH\nNo public IP on VM"| VM
    SUBNETA --> NSG1
    SUBNETB --> NSG2
    SUBNETB --> PE

    classDef internet fill:#FADBD8,stroke:#E74C3C,color:#922b21
    classDef perimeter fill:#FEF9E7,stroke:#F39C12,color:#7d5a00
    classDef hub fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef spoke fill:#D5F5E3,stroke:#1E8449,color:#145a32
    class USER,ATTACKER internet
    class WAF,FW perimeter
    class BASTION,GW hub
    class SUBNETA,SUBNETB,NSG1,NSG2,PE,VM spoke
```

---

## 🚦 Lab Progress

### 🏗️ Network Foundations
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Deploying a Virtual Network & Subnets | Security · Cloud | ✅ Complete | [View →](vnet-subnet-nsg/README.md) |
| Deploying a Virtual Machine (Azure Portal) | Security · Cloud | ✅ Complete | [View →](azure-vm-deployment/README.md) |

### 🔗 Private Connectivity
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| VNet Peering — Hub-and-Spoke | Security · IT Ops | 🔜 Next Up | Coming soon |
| Private Link & Private Endpoints | Security · Cloud | 🔜 Planned | Coming soon |

### 🔥 Perimeter Security
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Azure Firewall Configuration | Security · IT Ops | 🔜 Planned | Coming soon |
| Web Application Firewall (WAF) | Security | 🔜 Planned | Coming soon |

### 🔐 Secure Remote Access
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Azure Bastion — Secure RDP/SSH | Security · Cloud | 🔜 Planned | Coming soon |

---

## 💡 Key Skills This Pillar Builds

| Skill | Enterprise Application |
|---|---|
| VNet design & address space planning | Foundation for all Azure network deployments |
| Subnet segmentation (app/data/mgmt tiers) | Limit blast radius and enable micro-segmentation |
| NSG rules (deny-all baseline + explicit allows) | Layer 4 traffic control across all subnets |
| Hub-and-spoke VNet peering | Centralise security inspection in a hub VNet |
| Private Link / Private Endpoints | Eliminate public internet exposure of PaaS services |
| Azure Firewall | Layer 7 traffic inspection and FQDN filtering |
| WAF policy | Protect web applications from OWASP Top 10 |
| Azure Bastion | Remove public IPs from all VMs — zero-trust remote access |

---

[← Pillar 02: Hybrid Infrastructure](../02-Hybrid-Infrastructure-Automation/README.md) | [→ Pillar 04: Security Operations](../04-Security-Operations-Monitoring/README.md)
