# 🔐 Pillar 01 — Identity & Governance

> **Focus:** Microsoft Entra ID, RBAC, Azure Policy, and Key Vault
> **Pluralsight Categories:** Security · Cloud

![Azure](https://img.shields.io/badge/Azure-Entra%20ID-0078D4?logo=microsoftazure)
![RBAC](https://img.shields.io/badge/Access-RBAC-blue)
![Policy](https://img.shields.io/badge/Governance-Azure%20Policy-orange)
![KeyVault](https://img.shields.io/badge/Secrets-Key%20Vault-yellow)
![Status](https://img.shields.io/badge/Status-Planned-lightgrey)

[← Back to Main Portfolio](../README.md)

---

## 🎯 Why This Pillar Matters

Identity is the new perimeter. In a hybrid enterprise, every security control — network rules, encryption keys, resource access — ultimately traces back to an identity. A misconfigured RBAC role or an overly permissive policy creates blast radius that no firewall can contain.

This pillar covers the **foundational controls** that every Network Security Engineer and Security Architect must command: who can do what, where, and under what conditions.

---

## 🗺️ Pillar Architecture

```mermaid
flowchart LR
    subgraph ENTRA["🔐 Microsoft Entra ID"]
        USERS["Users & Groups"]
        ROLES["RBAC Roles"]
        CA["Conditional Access"]
    end
    subgraph GOV["📋 Governance"]
        POLICY["Azure Policy"]
        MGMT["Management Groups"]
    end
    subgraph SECRETS["🔑 Secrets Management"]
        KV["Key Vault"]
        CERT["Certificates & Keys"]
    end

    USERS --> ROLES
    ROLES --> POLICY
    POLICY --> KV

    classDef entra fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef gov fill:#FEF9E7,stroke:#F39C12,color:#7d5a00
    classDef secrets fill:#D5F5E3,stroke:#1E8449,color:#145a32
    class USERS,ROLES,CA entra
    class POLICY,MGMT gov
    class KV,CERT secrets
```

---

## 🚦 Lab Progress

| Lab | Subcategory | Pluralsight Category | Status | README |
|---|---|---|---|---|
| Entra ID User & Group Management | Identity Management | Security · Cloud | 🔜 Next Up | Coming soon |
| Configuring Azure RBAC | Access Control | Security · Cloud | 🔜 Planned | Coming soon |
| Implementing Azure Policy | Governance & Compliance | Security · Cloud | 🔜 Planned | Coming soon |
| Key Vault Secrets Management | Secrets Management | Security · Cloud | 🔜 Planned | Coming soon |

---

## 💡 Key Skills This Pillar Builds

| Skill | Why It Matters for Network Security Engineering |
|---|---|
| Entra ID bulk user operations | Managing service identities for network automation at scale |
| Custom RBAC roles | Granting least-privilege access to network resources |
| Azure Policy | Enforcing NSG and VNet compliance across subscriptions |
| Key Vault | Storing VPN pre-shared keys, certificates, and secrets securely |

---

[← Back to Main Portfolio](../README.md) | [→ Pillar 02: Hybrid Infrastructure](../02-Hybrid-Infrastructure-Automation/README.md)
