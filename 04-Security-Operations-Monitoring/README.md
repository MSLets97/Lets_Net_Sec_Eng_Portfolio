# 📊 Pillar 04 — Security Operations & Monitoring

> **Focus:** Microsoft Sentinel, KQL, Defender for Cloud, and Logic App Playbooks
> **Pluralsight Categories:** Security · Cloud · IT Ops

![Sentinel](https://img.shields.io/badge/SIEM-Microsoft%20Sentinel-blue?logo=microsoftazure)
![KQL](https://img.shields.io/badge/Query-KQL-orange)
![Defender](https://img.shields.io/badge/CSPM-Defender%20for%20Cloud-red?logo=microsoftazure)
![LogicApps](https://img.shields.io/badge/SOAR-Logic%20Apps-purple?logo=microsoftazure)
![Status](https://img.shields.io/badge/Status-Planned-lightgrey)

[← Back to Main Portfolio](../README.md)

---

## 🎯 Why This Pillar Matters

Deploying network controls is only half the job. A Network Security Engineer must also be able to **detect when those controls are bypassed or misconfigured** — and respond automatically. This pillar bridges the gap between my current role (T1 Cloud Security Analyst using Sentinel and KQL daily) and the detection engineering skills required at the Network Security Engineer level.

This pillar directly leverages existing day-to-day experience with **Microsoft Sentinel**, **Defender for Cloud**, and **KQL** — and extends it into automated response via Logic App playbooks.

---

## 🗺️ Pillar Architecture

```mermaid
flowchart LR
    subgraph SOURCES["📡 Data Sources"]
        NSG["NSG Flow Logs"]
        ARC["Azure Arc Machines\n(Heartbeat)"]
        VM["VM Security Events\n(Windows / Linux)"]
        CLOUD["Defender for Cloud\nAlerts"]
    end

    subgraph PIPELINE["⚙️ Ingestion Pipeline"]
        AMA["Azure Monitor Agent\n(AMA)"]
        LAW["Log Analytics Workspace"]
    end

    subgraph SENTINEL["🛡️ Microsoft Sentinel"]
        KQL["KQL Analytics Rules\n(Threat Detection)"]
        WB["Workbooks\n(Dashboards)"]
        INC["Incidents"]
    end

    subgraph RESPONSE["⚡ Automated Response (SOAR)"]
        LA["Logic App Playbook"]
        EMAIL["📧 Alert Email"]
        TICKET["🎫 TopDesk Ticket"]
        ISOLATE["🔒 Isolate VM"]
    end

    NSG & ARC & VM & CLOUD --> AMA
    AMA --> LAW
    LAW --> KQL
    KQL --> INC
    INC --> LA
    LA --> EMAIL
    LA --> TICKET
    LA --> ISOLATE

    classDef sources fill:#FADBD8,stroke:#E74C3C,color:#922b21
    classDef pipeline fill:#FEF9E7,stroke:#F39C12,color:#7d5a00
    classDef sentinel fill:#D6EAF8,stroke:#2E86C1,color:#1a5276
    classDef response fill:#D5F5E3,stroke:#1E8449,color:#145a32
    class NSG,ARC,VM,CLOUD sources
    class AMA,LAW pipeline
    class KQL,WB,INC sentinel
    class LA,EMAIL,TICKET,ISOLATE response
```

---

## 🚦 Lab Progress

### 🔎 SIEM & Threat Detection
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Microsoft Sentinel: Create & Configure | Security | 🔜 Next Up | Coming soon |
| KQL for Threat Hunting | Security | 🔜 Planned | Coming soon |

### ⚡ SOAR & Automation
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Logic App Playbooks (Automated Response) | Security · IT Ops | 🔜 Planned | Coming soon |

### 🛡️ Cloud Security Posture
| Lab | Pluralsight Category | Status | README |
|---|---|---|---|
| Defender for Cloud: Configuration & Alerts | Security · Cloud | 🔜 Planned | Coming soon |

---

## 💡 Key Skills This Pillar Builds

| Skill | Current Experience | Portfolio Target |
|---|---|---|
| Microsoft Sentinel | Used daily in T1 role | Configure from scratch, build analytics rules |
| KQL queries | Used daily for investigations | Write detection-grade threat hunting queries |
| Logic App Playbooks | Aware of concept | Build automated incident response workflows |
| Defender for Cloud | Used for alert review | Configure policies, secure score, and remediation |

---

[← Pillar 03: Network Security Engineering](../03-Network-Security-Engineering/README.md) | [← Back to Main Portfolio](../README.md)
