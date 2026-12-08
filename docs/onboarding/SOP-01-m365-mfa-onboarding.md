# SOP-01: Microsoft 365 MFA Onboarding & Identity Verification

| Document Metadata | Details |
|:---|:---|
| **SOP ID** | SOP-01-m365 |
| **Category** | Identity & Access Management (IAM) |
| **Target Audience** | IT Helpdesk, SysAdmins, Onboarding Coordinators |
| **Compliance** | NIST SP 800-63B / CIS Control 6 |

## 1. Purpose & Scope
This SOP defines the mandatory identity verification and technical setup required to onboard new employees to Microsoft 365 Multi-Factor Authentication (MFA) using Microsoft Authenticator or FIDO2 security keys.

## 2. Identity Verification Protocol (Anti-Impersonation)
Before issuing authentication credentials or a Temporary Access Pass (TAP):
1. **Out-of-Band Verification:** Conduct a brief video call to match the employee's face against their official government photo ID or HR profile picture.
2. **Manager Confirmation:** Send a verification message to the hiring manager via internal email or Teams.

## 3. Technical Execution Steps

### Step 1: Generate a Temporary Access Pass (TAP)
1. Log into **Microsoft Entra Admin Center** (`entra.microsoft.com`).
2. Navigate to **Users** > **All Users** > Select the target employee.
3. Under **Authentication methods**, click **Add authentication method**.
4. Select **Temporary Access Pass (TAP)**:
   * **Duration:** 8 hours
   * **One-time use:** Yes
5. Copy the generated TAP securely and provide it to the user over a secure channel.

### Step 2: User Enrolls in Microsoft Authenticator
1. Direct the employee to `https://mysignins.microsoft.com/security-info`.
2. Sign in using their full UPN (`user@company.com`) and the provided TAP code.
3. Click **Add sign-in method** > **Authenticator app**.
4. Scan the QR code using the **Microsoft Authenticator** app on their mobile device.
5. Perform the number-matching test to confirm activation.

## 4. Verification & Conditional Access Enforcement
1. Add the user account to the **`SG-Enforce-MFA-Users`** security group.
2. Verify sign-in logs in Entra ID under **Monitoring** > **Sign-in logs** to confirm the MFA challenge succeeded.
3. Close the onboarding ticket once the TAP has been consumed and MFA is confirmed active.
