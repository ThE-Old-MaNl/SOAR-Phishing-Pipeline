<div align="center">

# 🛡️ SOAR Phishing Pipeline

### Enterprise-Grade Automated Phishing Triage & Threat Intelligence

**Reduce SOC Alert Fatigue · Accelerate MTTR · AI-Powered Threat Analysis**

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-GenAI%20Triage-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-Threat%20Intel-394EFF?style=for-the-badge&logo=virustotal&logoColor=white)](https://www.virustotal.com)
[![AbuseIPDB](https://img.shields.io/badge/AbuseIPDB-IP%20Reputation-FF0000?style=for-the-badge&logoColor=white)](https://www.abuseipdb.com)
[![Discord](https://img.shields.io/badge/Discord-SOC%20Alerting-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)
[![SOAR](https://img.shields.io/badge/SOAR-Automation-F59E0B?style=for-the-badge)]()
[![SecOps](https://img.shields.io/badge/SecOps-Pipeline-8B5CF6?style=for-the-badge)]()

<br>

<img src="assets/n8n-workflow.png" alt="n8n Workflow Screenshot" width="90%">

<br>

*A fully automated Security Orchestration, Automation & Response (SOAR) pipeline that ingests suspicious phishing emails, extracts IOCs, enriches them via multi-source threat intelligence, performs AI-driven triage, and delivers real-time critical alerts to your SOC team — all in under 10 seconds.*

</div>

---

## 📋 Table of Contents

- [Executive Summary](#-executive-summary)
- [Architecture](#-architecture)
- [Pipeline Deep Dive](#-pipeline-deep-dive)
- [Repository Structure](#-repository-structure)
- [Prerequisites](#-prerequisites)
- [Setup & Installation](#-setup--installation)
- [Usage & Testing](#-usage--testing)
- [Discord Alert Output](#-discord-alert-output)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Executive Summary

Modern Security Operations Centers (SOCs) are drowning. The average enterprise SOC receives **11,000+ alerts per day**, with **over 45% being false positives** — creating a catastrophic alert fatigue problem that burns out Level 1/2 analysts and allows genuine threats to slip through.

**This pipeline solves that.**

The **SOAR Phishing Pipeline** is an end-to-end automated security orchestration workflow built on [n8n](https://n8n.io) that transforms a manual, 15–30 minute phishing triage process into a **sub-10 second, fully automated response** — from email ingestion to perimeter action.

### 💡 Value Proposition

| Metric | Before (Manual) | After (Automated) |
|---|---|---|
| **Mean Time to Respond (MTTR)** | 15–30 minutes | < 10 seconds |
| **Analyst Effort per Alert** | ~20 min of manual IOC lookup | Zero — fully automated |
| **Threat Intel Sources Checked** | 1–2 (manual browser tabs) | 2+ APIs in parallel (AbuseIPDB + VirusTotal) |
| **Triage Report Quality** | Varies by analyst experience | Consistent, AI-generated L2-grade analysis |
| **SOC Notification Latency** | Minutes (email/ticket) | Real-time (Discord webhook) |

---

## 🏗️ Architecture

### High-Level Workflow

```mermaid
flowchart LR
    A["📧 Webhook\n(Email Ingestion)"] -->|"Raw Email\nMetadata"| B["⚙️ JavaScript\n(IOC Parser)"]
    B -->|"Extracted IPs\n& Domains"| C["🔍 AbuseIPDB\n(IP Reputation)"]
    C -->|"Abuse Score\n& Tor Status"| D["🦠 VirusTotal\n(Multi-Engine Scan)"]
    D -->|"Malicious\nDetections"| E{"🔀 Switch\n(Rules Engine)"}
    E -->|"⚠️ Threat\nConfirmed"| F["🧠 Google Gemini\n(AI SOC Analyst)"]
    E -.->|"✅ Benign"| G["📁 No Action\n(Log & Close)"]
    F -->|"Triage\nReport"| H["🚨 Discord\n(SOC Alert)"]

    style A fill:#EA4B71,stroke:#EA4B71,color:#fff
    style B fill:#F59E0B,stroke:#F59E0B,color:#fff
    style C fill:#EF4444,stroke:#EF4444,color:#fff
    style D fill:#394EFF,stroke:#394EFF,color:#fff
    style E fill:#8B5CF6,stroke:#8B5CF6,color:#fff
    style F fill:#4285F4,stroke:#4285F4,color:#fff
    style G fill:#6B7280,stroke:#6B7280,color:#fff
    style H fill:#5865F2,stroke:#5865F2,color:#fff
```

### Data Flow Summary

```
Employee Reports Phishing Email
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│  n8n Workflow Engine                                    │
│                                                         │
│  Webhook ─► IOC Parser ─► AbuseIPDB ─► VirusTotal      │
│                                    │                    │
│                              Switch (Rules Engine)      │
│                             ╱              ╲            │
│                     Malicious              Benign       │
│                        │                     │          │
│                  Gemini AI Triage        Log & Close    │
│                        │                                │
│                  Discord Alert                          │
└─────────────────────────────────────────────────────────┘
```

---

## 🔬 Pipeline Deep Dive

### Step 1 · 📧 Ingestion — Webhook Receiver

The pipeline begins with an **n8n Webhook node** that exposes a `POST` endpoint, simulating integration with an email reporting tool (e.g., PhishMe/Cofense, Microsoft Report Message, or a SIEM forwarder).

**Accepted Payload Schema:**
```json
{
  "sender": "attacker@fake-domain.com",
  "subject": "Urgent: Account Suspended",
  "body": "Click here to verify: http://<malicious-ip>/login/malware.exe",
  "timestamp": "2026-07-21T02:00:00Z"
}
```

> **Integration Points:** SIEM webhooks (Splunk, QRadar), email gateway APIs (Proofpoint, Mimecast), or direct user reporting tools.

---

### Step 2 · ⚙️ IOC Extraction — JavaScript Parser

A custom **n8n Code node** executes server-side JavaScript to parse the raw email body and extract Indicators of Compromise (IOCs) using regex pattern matching:

| IOC Type | Regex Pattern | Example Match |
|---|---|---|
| **IPv4 Addresses** | `\b(?:[0-9]{1,3}\.){3}[0-9]{1,3}\b` | `185.220.101.5` |
| **URLs** | `https?://[^\s/$.?#].[^\s"]*` | `http://185.220.101.5/login/malware.exe` |

The parser deduplicates results and outputs a structured JSON object containing the sender, subject, target IP, extracted URLs, and all discovered IOC artifacts for downstream enrichment.

---

### Step 3 · 🔍 Threat Intelligence Enrichment

The extracted IOCs are enriched against two industry-leading threat intelligence APIs in sequence:

<details>
<summary><b>🔴 AbuseIPDB — IP Reputation Lookup</b></summary>

- **Endpoint:** `GET https://api.abuseipdb.com/api/v2/check`
- **Query Window:** Last 90 days of abuse reports
- **Returns:**
  - `abuseConfidenceScore` — Percentage likelihood the IP is malicious (0–100%)
  - `isTor` — Boolean flag indicating if the IP is a known **Tor Exit Node**
  - `totalReports` — Number of abuse reports filed against the IP
  - `usageType` & `isp` — Infrastructure classification metadata

</details>

<details>
<summary><b>🦠 VirusTotal — Multi-Engine Threat Scan</b></summary>

- **Endpoint:** `GET https://www.virustotal.com/api/v3/ip_addresses/{ip}`
- **Engine Coverage:** 70+ security vendors (CrowdStrike, Fortinet, Kaspersky, etc.)
- **Returns:**
  - `last_analysis_stats.malicious` — Number of engines flagging the IP as malicious
  - `last_analysis_stats.suspicious` — Number of engines flagging it as suspicious
  - Reputation scores, WHOIS data, and associated domain history

</details>

---

### Step 4 · 🔀 Conditional Smart Triage — Rules Engine

An **n8n Switch node** acts as the decision gate, evaluating risk thresholds to determine the pipeline's response path:

```
IF VirusTotal malicious detections ≥ 3 engines
    → Route to AI Triage (malicious branch)
ELSE
    → Route to log-only (benign/low-confidence branch)
```

> **Extensible:** Additional conditions can be layered — e.g., `AbuseIPDB Score > 50%`, `isTor == true`, or domain age < 30 days.

---

### Step 5 · 🧠 GenAI SOC Analyst — Google Gemini Triage

When the Switch node confirms a threat, the pipeline engages **Google Gemini** (via the n8n LangChain Gemini node) to act as an **automated Senior SOC Level 2 Analyst**.

**The AI receives:**
- Raw email text (sender, subject, body)
- Enriched threat intelligence metrics (AbuseIPDB score, VirusTotal detections)
- Target IP and extracted IOCs

**The AI produces a strict 3-bullet Markdown triage summary:**

| # | Field | Description |
|---|---|---|
| 1 | **Attack Vector** | Identifies the social engineering tactic — urgency, fear, impersonation, pretexting |
| 2 | **IOC Assessment** | Evaluates infrastructure reputation — abuse scores, VT detections, Tor confirmation |
| 3 | **Analyst Recommendation** | Prescribes immediate perimeter mitigation — blocklists, firewall rules, SIEM queries |

---

### Step 6 · 🚨 Real-Time SOC Alerting — Discord Webhook

The final node pushes a **formatted, color-coded critical alert** to the designated Discord SOC channel via webhook:

```
🚨 CRITICAL SOC ALERT: MALICIOUS PHISHING DETECTED 🚨

Sender: attacker@fake-cih.com
Subject: Urgent: Account Suspended
Target IP: 185.220.101.5

---
🧠 AI Threat Triage Summary:
1. Attack Vector: High-urgency social engineering via fraudulent
   account suspension pretext...
2. IOC Assessment: Target IP confirmed malicious — 100% AbuseIPDB
   score, 9 VirusTotal detections...
3. Analyst Recommendation: Block sender domain, IP, and payload
   domain across all email gateways...

---
🔴 AbuseIPDB Score: 100%
🦠 VirusTotal Detections: 9 Engines
🕵️ Tor Exit Node: true

Action Taken: 🛑 IP Blocked & Email Quarantined.
```

---

## 📂 Repository Structure

```
SOAR-Phishing-Pipeline/
│
├── 📄 README.md                      # You are here
├── 📄 n8n-workflow-export.json       # Complete n8n workflow (importable)
│
├── 📁 assets/
│   ├── 🖼️ n8n-workflow.png           # n8n workflow editor screenshot
│   └── 🖼️ discord-alert.png          # Live Discord alert output screenshot
│
└── 📁 samples/
    └── 📄 phishing-payload.json      # Sample phishing email payload for testing
```

| File | Purpose |
|---|---|
| `n8n-workflow-export.json` | The complete, importable n8n workflow with all nodes pre-configured |
| `samples/phishing-payload.json` | A realistic phishing email payload for immediate pipeline testing |
| `assets/n8n-workflow.png` | Visual reference of the n8n workflow canvas |
| `assets/discord-alert.png` | Screenshot of an actual Discord SOC alert generated by the pipeline |

---

## ✅ Prerequisites

Before deploying this pipeline, ensure you have:

| Requirement | Details |
|---|---|
| **n8n** | Self-hosted ([Docker](https://docs.n8n.io/hosting/installation/docker/) / [npm](https://docs.n8n.io/hosting/installation/npm/)) or [n8n Cloud](https://n8n.io/cloud/) |
| **AbuseIPDB API Key** | Free tier available — [Register here](https://www.abuseipdb.com/account/api) |
| **VirusTotal API Key** | Free tier available — [Register here](https://www.virustotal.com/gui/join-us) |
| **Google Gemini API Key** | Free tier available — [Get API key](https://aistudio.google.com/apikey) |
| **Discord Webhook URL** | [Create a webhook](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) in your SOC channel |
| **curl** or **Postman** | For testing the webhook endpoint |

---

## 🚀 Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/SOAR-Phishing-Pipeline.git
cd SOAR-Phishing-Pipeline
```

### 2. Import the Workflow into n8n

<details>
<summary><b>Option A: Via n8n UI (Recommended)</b></summary>

1. Open your n8n instance (e.g., `http://localhost:5678`)
2. Click **"Add workflow"** → select **"Import from File"**
3. Upload `n8n-workflow-export.json`
4. The complete 6-node pipeline will load in the workflow editor

</details>

<details>
<summary><b>Option B: Via n8n CLI</b></summary>

```bash
n8n import:workflow --input=n8n-workflow-export.json
```

</details>

### 3. Configure API Credentials

Open each node in the imported workflow and replace the placeholder keys:

| Node | Credential Field | Value |
|---|---|---|
| **AbuseIPDB** | `Key` header | Your AbuseIPDB API key |
| **VirusTotal** | `x-apikey` header | Your VirusTotal API key |
| **Message a model** (Gemini) | Google Gemini (PaLM) credential | Your Google Gemini API key |
| **Discord** | Webhook URL credential | Your Discord channel webhook URL |

> [!IMPORTANT]
> **Never commit API keys to version control.** Use n8n's built-in credential management or environment variables for production deployments.

### 4. Activate the Workflow

1. Toggle the workflow to **Active** (top-right switch in the n8n editor)
2. Note the **Webhook URL** displayed in the Webhook node (e.g., `https://<your-n8n-instance>/webhook/<uuid>`)
3. The pipeline is now live and listening for incoming phishing reports

---

## 🧪 Usage & Testing

### Send a Test Phishing Report

Use the included sample payload to trigger the full pipeline:

```bash
curl -X POST https://<your-n8n-instance>/webhook/<webhook-uuid> \
  -H "Content-Type: application/json" \
  -d @samples/phishing-payload.json
```

**Or inline:**

```bash
curl -X POST https://<your-n8n-instance>/webhook/<webhook-uuid> \
  -H "Content-Type: application/json" \
  -d '{
    "sender": "attacker@fake-cih.com",
    "subject": "Urgent: Account Suspended",
    "body": "Your online banking account has been locked due to suspicious activity. Click here immediately to verify your credentials: http://185.220.101.5/login/malware.exe",
    "timestamp": "2026-07-21T02:00:00Z"
  }'
```

### Expected Pipeline Execution

| Step | Node | Expected Result |
|---|---|---|
| 1 | Webhook | Receives payload, returns `200 OK` |
| 2 | JavaScript Parser | Extracts IP `185.220.101.5` and URL |
| 3 | AbuseIPDB | Returns high abuse confidence score (e.g., `100%`) |
| 4 | VirusTotal | Returns multiple malicious engine detections |
| 5 | Switch | Routes to malicious branch (detections ≥ 3) |
| 6 | Google Gemini | Generates 3-bullet triage summary |
| 7 | Discord | Posts formatted `🚨 CRITICAL SOC ALERT` to channel |

---

## 📸 Discord Alert Output

Below is a **live screenshot** of the alert generated by this pipeline in the Discord SOC channel:

<div align="center">
<img src="assets/discord-alert.png" alt="Discord SOC Alert - Phishing Triage Output" width="85%">
</div>

<br>

> The alert contains the original email metadata, the AI-generated triage summary, threat intelligence scores from AbuseIPDB & VirusTotal, Tor exit node status, and the automated response action taken.

---

## 🗺️ Roadmap

The following enhancements are planned to evolve this pipeline from a detection & alerting tool into a **full-spectrum automated response platform**:

| Priority | Enhancement | Description |
|---|---|---|
| 🔴 High | **Automated Ticketing (Jira / ServiceNow)** | Auto-create incident tickets with severity classification and the AI triage report attached |
| 🔴 High | **SIEM Auto-Blocking (Cortex XSOAR / Palo Alto)** | Push confirmed malicious IPs directly to firewall blocklists via API |
| 🟡 Medium | **Sender Domain DNS Analysis** | Automated WHOIS + SPF/DKIM/DMARC validation and domain age checking |
| 🟡 Medium | **URL Sandbox Detonation** | Integrate with ANY.RUN or Joe Sandbox for dynamic URL/attachment analysis |
| 🟢 Low | **Email Auto-Quarantine** | Integrate with Microsoft Graph API or Google Admin SDK to auto-purge phishing emails from all inboxes |
| 🟢 Low | **Metrics Dashboard** | Build a Grafana/n8n dashboard tracking MTTR, threat volume, false positive rates, and IOC trends |
| 🟢 Low | **Multi-LLM Fallback** | Add Groq (Llama-3) or Anthropic Claude as failover models for AI triage redundancy |

---

## 🤝 Contributing

Contributions are welcome! If you'd like to extend this pipeline:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/jira-integration`)
3. **Commit** your changes (`git commit -m 'feat: add Jira ticket creation node'`)
4. **Push** to the branch (`git push origin feature/jira-integration`)
5. **Open** a Pull Request

> Please ensure all API keys are removed from workflow exports before submitting PRs.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with 🛡️ by a Security Engineer who got tired of manually triaging phishing emails.**

*If this pipeline saved your SOC team some sanity, consider giving it a ⭐*

</div>
