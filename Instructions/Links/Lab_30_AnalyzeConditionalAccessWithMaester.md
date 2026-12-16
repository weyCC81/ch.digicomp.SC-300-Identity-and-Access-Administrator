---
lab:
  title: 30 - Analyze Conditional Access with Maester
  learning path: '02'
  module: Module 02 - Implement an Authentication and Access Management Solution
  description: Use Maester to assess Microsoft Entra Conditional Access and improve policies for device code flow and legacy authentication.
  duration: 45 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Entra
    - Microsoft Entra ID
---

# Lab 30 - Analyze Conditional Access with Maester

### Login type: Microsoft 365 admin

## Lab scenario

Use Maester to assess Conditional Access and improve protection against device code phishing and legacy authentication.

Maester is an open-source PowerShell framework for testing Microsoft 365 security configurations. Its tests read tenant settings. You will create and enable policies in the Microsoft Entra admin center. Installing Maester changes your local PowerShell environment. Administrator consent grants permissions in the tenant.

#### Estimated time: 45 minutes

### Prerequisites

- A Microsoft 365 lab tenant with Microsoft Entra ID P1 or P2 licensing for Conditional Access. The available tests and results depend on tenant configuration and licensing.
- A lab account with the **Global Reader** role or another role that provides the required read access. An administrator may need to grant consent to the requested Microsoft Graph permissions.
- A lab account with at least the **Conditional Access Administrator** role to create and enable policies.
- [PowerShell 7.4 or later](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows), internet access to PowerShell Gallery and permission to install modules for the current user.
- Confirmed emergency access accounts in the lab tenant. Review existing policies to avoid creating duplicates.

> **Important:** Use a lab tenant, not a production tenant. Blocking device code flow or legacy authentication can disrupt users, devices, scripts, and applications. Reports can contain sensitive configuration and identity information. Store them securely and do not publish or commit them to a repository.

### Exercise 1 - Prepare Maester

#### Task 1 - Install and load Maester

1. Open **PowerShell 7**. Check the version:

   ```powershell
   $PSVersionTable.PSVersion
   # 5      1      22621  4391
   # > https://github.com/PowerShell/PowerShell/releases/download/v7.6.6/PowerShell-7.6.6-win-x64.msi
   ```

   <!--
    winget install --id Microsoft.PowerShell --source winget 
    winget install --id Microsoft.PowerShell --version 7.4.6
   -->

1. Confirm the version is at least **7.4**. Windows PowerShell 5.1 is not supported.

1. Install the lab's Maester version for the current user:

   ```powershell
   Install-Module -Name Maester -RequiredVersion 3.0.0 -Scope CurrentUser
   Import-Module -Name Maester -RequiredVersion 3.0.0
   Get-Module -Name Maester
   ```

1. Verify that version **3.0.0** is loaded. If another version is loaded, start a new PowerShell 7 session and import version 3.0.0. Follow your organization's installation policy if PowerShell Gallery or a dependency is not trusted.

1. Create a new working folder and change to it:

   ```powershell
   New-Item -Path (Join-Path $HOME 'Maester-Lab30') -ItemType Directory
   Set-Location -Path (Join-Path $HOME 'Maester-Lab30')
   ```

   If the folder exists, choose another empty folder.

#### Task 2 - Connect to the lab tenant

1. Connect to Microsoft Graph:

   ```powershell
   Connect-Maester
   Get-MgContext | Select-Object Account, TenantId, Scopes
   ```

1. Sign in with your lab account. Verify the account and tenant ID.

1. If an **Approval required** prompt appears, ask the lab administrator to review and grant the permissions under the lab's consent policy. Do not grant tenant-wide consent without authorization. Retry after approval.

> **Note:** Maester requests read permissions by default. Tests may be skipped because of permissions, licensing, or missing services. This lab needs a Microsoft Graph connection only.

### Exercise 2 - Run Conditional Access tests

#### Task 1 - Run the assessment

1. In the same PowerShell session and working folder, run:

   ```powershell
   Invoke-Maester -Feature conditional-access
   ```

1. Wait for the run to finish. Maester saves reports in the working folder's **test-results** folder and normally opens the HTML report. If not, open it manually.

1. Confirm the report contains Conditional Access results. Results depend on the tenant. There is no required pass percentage. Preview and long-running tests are excluded by default.

#### Task 2 - Analyze the report

1. Review the report summary and Conditional Access results:

   | Result | Meaning |
   | :--- | :--- |
   | **Passed** | The tested configuration met the test's criteria. |
   | **Failed** | The configuration did not meet the criteria. Review the details. |
   | **Investigate** | The result requires human review. |
   | **Skipped** or **Not run** | The test did not run. Review the reason. This is not a pass. |
   | **Error** | The test could not finish. Investigate the error. |

1. Open a **Failed** or **Investigate** result. Record its test ID, description, affected objects if shown, and recommended action. If none exist, use a **Passed** result and explain what it checks.

1. Review available results for MFA, legacy authentication, or emergency access. If present, select **MT.1005** and review its check for emergency access exclusions. A pass does not prove that an emergency account can sign in.

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **Entra ID** > **Conditional Access** > **Policies**. Compare a relevant policy with the report, including its state (**On**, **Off**, or **Report-only**), assignments, exclusions, target resources, and grant controls.

1. Explain whether the finding applies to your lab and propose an action. Consider user impact, emergency access, and organizational requirements. Investigate failed tests before making changes.

> **Lab Tip:** Report-only policies evaluate sign-ins without enforcing controls. Maester evaluates configuration. Use **What If** and sign-in logs to investigate policy applicability and sign-in behavior.

### Exercise 3 - Improve Conditional Access policies

Address these findings from the first report:

| Maester test | Objective |
| :--- | :--- |
| **CIS.M365.5.2.2.12** | Block device code flow with an enabled Conditional Access policy. |
| **CIS.M365.5.2.2.3** | Block legacy authentication with an enabled Conditional Access policy. |

#### Task 1 - Review impact and existing policies

1. In the first Maester report, find both test IDs and record their status and details. If either test already passes, inspect the existing policy and do not create a duplicate.

1. Identify the lab tenant's emergency access accounts and verify they work. Decide which accounts to exclude before creating policies.

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), review **Entra ID** > **Monitoring & health** > **Sign-in logs** for affected clients. Filter **Client app** for legacy protocols on both interactive and non-interactive user sign-ins. Review device code flow usage and dependencies. A lack of recent sign-ins does not prove that no dependency exists.

1. If a necessary dependency would be blocked, document it. Resolve it or define an appropriate exception before enabling the policy.

#### Task 2 - Block legacy authentication using a Microsoft template

1. Sign in to the Microsoft Entra admin center with the account authorized to manage Conditional Access.

1. Browse to **Entra ID** > **Conditional Access** > **Create new policy from templates**. Under **Secure foundation**, select **Block legacy authentication**. Select **Show more** if necessary.

1. Review the template and create the policy in **Report-only** mode. Open the created policy under **Conditional Access** > **Policies** and verify these settings:

   | Setting | Value |
   | :--- | :--- |
   | Users | Include **All users**. Exclude the confirmed emergency access accounts or group. |
   | Target resources | **All resources (formerly All cloud apps)** |
   | Conditions > Client apps | **Exchange ActiveSync clients** and **Other clients** only |
   | Access controls > Grant | **Block access** |
   | Enable policy | **Report-only** |

1. Review exclusions. Templates may exclude the policy creator, but not the designated emergency accounts. Review the impact of other exclusions before removing them. Save your changes.

1. Check policy impact using **What If** and the **Report-only** tab of relevant sign-in logs. When you understand the impact, change **Enable policy** to **On** and select **Save**.

#### Task 3 - Block device code flow using Microsoft's recommended policy

Microsoft's published template list does not include a dedicated device code flow template. Use its [policy guidance](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-block-authentication-flows) to create a custom policy.

1. Under **Entra ID** > **Conditional Access** > **Policies**, select **New policy** and name it **Lab 30 - Block device code flow**.

1. Configure the following settings:

   | Setting | Value |
   | :--- | :--- |
   | Users | Include **All users**. Exclude the confirmed emergency access accounts or group. |
   | Target resources | **All resources (formerly All cloud apps)** |
   | Conditions > Authentication flows | Set **Configure** to **Yes** and select **Device code flow**. |
   | Access controls > Grant | **Block access** |
   | Enable policy | **Report-only** |

1. Select **Create**. Review the policy impact and sign-in logs. Command-line tools or devices may require device code flow. Use an alternative sign-in method if needed.

1. When you understand the impact, open the policy, change **Enable policy** to **On**, and select **Save**.

#### Task 4 - Verify both findings

1. In the same PowerShell 7 session, run both tests again:

   ```powershell
   Invoke-Maester -TestId 'CIS.M365.5.2.2.12', 'CIS.M365.5.2.2.3'
   ```

1. Open the new HTML report in **test-results** and compare both results with the first report. Each test should pass when an enabled policy meets its criteria. **Report-only** policies do not satisfy these checks.

1. If a test fails, inspect the policy and failed checks. Verify that one enabled policy covers all users and resources, has the relevant condition, blocks access, and has no additional narrowing conditions. For skipped tests or errors, investigate permissions, licensing, or the reported error. If a policy remains in report-only mode, record the failure and reason.

1. Review and document exclusions. These tests do not evaluate user or group exclusions and may not evaluate app exclusions when all apps are targeted. A pass does not prove that every user or app is protected.

> **Lab Tip:** At the end of the lab, remove or disable the policies you created if they are no longer needed. Do not disable or delete policies that existed before this lab.

### Exercise 4 - Review emergency access and document findings

#### Task 1 - Review emergency access

1. Identify the lab tenant's designated emergency access accounts or group. Do not assume that the account used to run Maester is an emergency account.

1. Maester can detect emergency access accounts automatically. Configure confirmed accounts for more targeted checks.

1. In the working folder, create **maester-config.json**. Replace the placeholder with the user principal name of a confirmed emergency access account. Do not enter credentials:

   ```json
   {
     "GlobalSettings": {
       "EmergencyAccessAccounts": [
         {
           "Type": "User",
           "UserPrincipalName": "<emergency-account-upn>"
         }
       ]
     }
   }
   ```

1. Save the file, then rerun the assessment:

   ```powershell
   Invoke-Maester -Path (Get-Location).Path -Feature conditional-access
   ```

1. Compare **MT.1005** with the first report. The result may not change. If no designated account is available, skip this configuration and document the limitation. See [Emergency Access Accounts](https://maester.dev/docs/configuration/emergency-access-accounts) for multiple accounts and groups.

#### Task 2 - Document and finish

1. Record at least one finding using the following structure:

   | Item | Your observation |
   | :--- | :--- |
   | Test ID and result | ID and status from the report |
   | Evidence | Relevant policy, state and settings |
   | Risk or limitation | Why the finding matters, or why it needs further investigation |
   | Proposed action | A proportionate change or additional validation |
   | Validation | How you would verify the outcome after a change |

1. Review skipped tests and errors. Note whether missing permissions, licensing, or other prerequisites prevented a conclusive assessment.

1. Disconnect the Maester session:

   ```powershell
   Disconnect-Maester
   ```

1. Retain or securely delete the local report and configuration according to your lab's data retention policy. The Maester module remains installed for the current user.

### Exercise summary

In this lab, you assessed Conditional Access with Maester, used a Microsoft template and policy guidance to improve protection, and reran the relevant tests.

### Additional resources

- [Maester](https://maester.dev/)
- [Maester installation](https://maester.dev/docs/installation)
- [Running Invoke-Maester](https://maester.dev/docs/configuration/invoke-maester)
- [Maester test MT.1005](https://maester.dev/docs/tests/MT.1005)
- [Maester test CIS.M365.5.2.2.12](https://maester.dev/docs/tests/CIS.M365.5.2.2.12)
- [Maester test CIS.M365.5.2.2.3](https://maester.dev/docs/tests/CIS.M365.5.2.2.3)
- [Microsoft Conditional Access templates](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policy-common)
- [Block legacy authentication](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-block-legacy-authentication)
- [Block authentication flows](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-block-authentication-flows)
- [Manage emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
