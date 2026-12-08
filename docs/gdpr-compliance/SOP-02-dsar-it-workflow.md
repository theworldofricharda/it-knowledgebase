# SOP-02: GDPR Data Subject Access Request (DSAR) IT Workflow

| Document Metadata | Details |
|:---|:---|
| **SOP ID** | SOP-02-GDPR |
| **Category** | Data Privacy & Legal Compliance |
| **SLA Mandate** | Statutory 30 Calendar Days |
| **Target Audience** | IT Compliance, Exchange/M365 Admins, Legal Ops |

## 1. Purpose & Scope
Outlines technical steps for IT engineers to identify, collect, sanitize, and export Personally Identifiable Information (PII) across company data repositories following a formal request under GDPR Article 15.

## 2. Prerequisites
* Formal approval from the Data Protection Officer (DPO) or Legal Department attached to the ticket.
* Assigned **eDiscovery Administrator** role in Purview Compliance Portal.

## 3. Technical Search & Collection Protocol

### Phase 1: M365 & Exchange Search (Purview eDiscovery)
1. Log into **Microsoft Purview** (`compliance.microsoft.com`).
2. Navigate to **eDiscovery** > **Standard** > Create Case: `DSAR-[RequestorName]-[TicketID]`.
3. Create a new search definition:
   * **Locations:** Exchange Mailboxes, OneDrive, SharePoint Sites, Teams Chats
   * **Keywords:** Requestor's full name, personal email address, employee ID, known aliases
4. Execute search and review estimated result counts.

### Phase 2: On-Premises & Cloud Storage Audit
1. Query local file servers and backup archives using PowerShell:
```powershell
Get-ChildItem -Path "\\Fileserver\Shared\" -Recurse | Select-String -Pattern $RequestorName,$RequestorEmail | Select-Object Path,LineNumber
```
2. Export database records from enterprise ERP/CRM using approved read-only SQL scripts.

## 4. Sanitization & Redaction
Before delivering data to the DPO/Legal Team:
* **Third-Party PII Redaction:** Remove or redact email threads that contain personal details of other employees or external clients.
* **Proprietary Code:** Strip internal trade secrets or proprietary code that does not constitute the requester's personal data.

## 5. Secure Transfer Protocol
1. Compress all sanitized exports into an encrypted ZIP file.
   * **Encryption Standard:** AES-256 via 7-Zip or WinZip.
2. Upload file to a secure, password-protected OneDrive folder with a 7-day expiration limit.
3. Transmit the decryption passphrase to the DPO via a separate channel (e.g., Signal or encrypted messaging).
