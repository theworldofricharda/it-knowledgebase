<div align="center">

# 📚 Corporate IT and Security Knowledge Base

**Standard Operating Procedures (SOPs) for identity onboarding, GDPR data requests and incident containment, written the way a real service desk and SOC would use them.**

![SOPs](https://img.shields.io/badge/SOPs-3-1f6feb)
![IAM](https://img.shields.io/badge/IAM-M365%20%2F%20Entra%20ID-0078D4?logo=microsoft&logoColor=white)
![GDPR](https://img.shields.io/badge/Compliance-GDPR%20DSAR-6f42c1)
![IR](https://img.shields.io/badge/Incident%20Response-Containment-d73a49)
![MkDocs](https://img.shields.io/badge/Built%20with-MkDocs%20Material-526CFE?logo=materialformkdocs&logoColor=white)

</div>

---

## 🎯 Why I built this

In nine years of IT administration and service desk work, the tickets I handled most were account onboarding and access, firewall and Group Policy problems, and identity and GDPR requests. What separates a good team from a struggling one is usually not skill, it is whether everyone follows the same written steps when it matters.

This repository is a sample knowledge base built the way I would want one in a real organisation: every procedure has a clear purpose, a trigger, numbered steps, a verification check and an escalation path. The organisation, contacts and tools named in the documents are examples for portfolio purposes.

## 🗂️ The procedures

| ID | Procedure | Area | Target time | What it shows |
| :-: | --- | --- | --- | --- |
| **SOP-01** | [Microsoft 365 MFA Onboarding and Identity Verification](docs/onboarding/SOP-01-m365-mfa-onboarding.md) | 🔐 Identity and access | 1 business day | Verifying who the caller is before issuing a Temporary Access Pass, Authenticator enrolment, and Conditional Access checks |
| **SOP-02** | [GDPR Data Subject Access Request IT Workflow](docs/gdpr-compliance/SOP-02-dsar-it-workflow.md) | ⚖️ Compliance | 30 calendar days | Searching Microsoft 365 with Purview eDiscovery, auditing file storage, redacting third party data and transferring the result securely |
| **IR-01** | [Workstation Network Isolation](docs/incident-response/IR-01-workstation-isolation.md) | 🚨 Incident response | Under 15 minutes | EDR isolation first, physical isolation as a fallback, preserving volatile evidence, then escalation and a controlled return to service |

## 🔄 How the procedures connect

```mermaid
flowchart LR
    A["👤 New starter or<br/>MFA reset request"] --> B["SOP-01<br/>Verify identity,<br/>issue TAP, enrol MFA"]
    C["📨 Data subject<br/>access request"] --> D["SOP-02<br/>Search, collect,<br/>redact, deliver"]
    E["🚨 Suspicious activity<br/>on a workstation"] --> F["IR-01<br/>Isolate, preserve<br/>evidence, escalate"]
```

## 🧰 Skills shown

- 🔐 **Identity and access management:** Microsoft 365, Entra ID, Temporary Access Pass, Microsoft Authenticator, Conditional Access
- ⚖️ **Data protection:** GDPR subject access requests, Purview eDiscovery, redaction, secure transfer
- 🚨 **Incident response:** EDR network containment, evidence preservation, escalation and de-isolation
- 📝 **Documentation:** consistent SOP structure that a new team member can follow without asking questions

## 💻 Read it as a website

The knowledge base is set up for [MkDocs Material](https://squidfunk.github.io/mkdocs-material/), so it can be browsed as a searchable site:

```bash
pip install mkdocs-material
mkdocs serve
```

Then open `http://127.0.0.1:8000` in your browser.

## 📁 Repository structure

```text
it-knowledgebase/
├── README.md               # This page
├── mkdocs.yml              # Site settings and navigation
└── docs/
    ├── index.md            # Landing page and SOP directory
    ├── onboarding/         # Identity and access management SOPs
    ├── gdpr-compliance/    # Privacy and data request workflows
    └── incident-response/  # Containment and emergency procedures
```

## 🧾 Writing standards

- Every SOP uses the same sections: purpose and scope, prerequisites or triggers, numbered steps, verification, and escalation.
- Documents follow standard Markdown so they render the same on GitHub and in MkDocs.
- In a live team, each SOP would be reviewed every quarter by the IT and security leads.
