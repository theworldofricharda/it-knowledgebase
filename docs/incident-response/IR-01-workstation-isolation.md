# SOP-IR-01: Workstation Network Isolation

| Document Metadata | Details |
|:---|:---|
| **SOP ID** | SOP-IR-01 |
| **Category** | Incident Response |
| **Target Audience** | Tier 1/2 SOC Analysts, Helpdesk Techs, Incident Responders |
| **Severity Level** | High / Critical |
| **Version** | 1.0 |

## 1. Purpose & Scope
Outlines the step-by-step process for containing an active threat by isolating an endpoint from the network without powering off the host, preserving volatile RAM evidence.
**Goal:** Stop lateral movement, data exfiltration, or Command & Control (C2) activity.

## 2. Trigger Conditions
Isolate a device immediately upon discovering any of the following:
- [ ] Active ransomware / encryptor behavior detected.
- [ ] EDR / antivirus generates a high-confidence alert for C2 activity or credential theft.
- [ ] Unauthorized remote access tool (e.g., AnyDesk, TeamViewer) active during an incident window.
- [ ] Direct request from Lead Incident Responder or SOC Manager.

## 3. Execution Steps

### Phase 1: Software/EDR Isolation (Preferred)
*Execute isolation via EDR agent to maintain a secure management tunnel for evidence collection.*
1. Log into the EDR Portal (CrowdStrike / Defender for Endpoint).
2. Search for the device by **Hostname**, **IP Address**, or **User Account**.
3. Select **Contain Host** / **Isolate Device**.
4. Select **Allow Selective Communication** if configured for Remote PowerShell access.
5. Verify status changes to `Isolated` or `Contained`.

### Phase 2: Hardware / Network Isolation (Fallback)
*Use this method if the EDR agent is unresponsive or unavailable.*

**Option A: Remote Switch Port Shutdown (Ethernet)**
1. Identify the port via Network Management Console / ARP table.
2. SSH into the network switch and disable the interface:
```bash
interface GigabitEthernet1/0/X
shutdown
```

**Option B: Physical Disconnection**
1. **Wired:** Unplug the Ethernet (RJ45) cable from the workstation.
2. **Wireless:** Toggle the physical Wi-Fi switch OR disable Wi-Fi via OS settings/MDM.
3. **DO NOT power off or reboot the computer** unless directed by the Incident Lead.

### Phase 3: Preserving Volatile Evidence
1. Launch a live response / CLI session via EDR or local terminal.
2. Capture volatile memory (RAM) using an approved tool:
```dos
winpmem.exe -o C:\ProgramData\Incident_RAM_Capture.raw
```
3. Take a screenshot of active connections and running processes before ending local triage:
```powershell
Get-NetTCPConnection | Where-Object {$_.State -eq 'Established'} | Out-File C:\ProgramData\net_connections.txt
Get-Process | Out-File C:\ProgramData\process_list.txt
```

## 4. Post-Isolation Actions & Escalation
1. **Notify Stakeholders:** Alert the SOC Lead and the impacted user's direct manager.
2. **Log Incident Ticket:** Document Hostname, IP, MAC Address, Isolated Time, and Triggering Alert in Ticket ID: #____.
3. **Notify User:** Inform the user via phone/Teams on a secondary device that their endpoint is undergoing security maintenance.

## 5. De-Isolation Procedure
Do **NOT** un-isolate the device until the following criteria are met:
- [ ] Root cause identified and remediated.
- [ ] Full malware/AV scan completed with zero threats remaining.
- [ ] Written approval from the Incident Response Lead or CISO.

**To Reconnect:**
1. In the EDR Portal, select **Release Host / Remove Isolation**.
2. Verify normal network traffic resumes and active security agents report healthy status.
