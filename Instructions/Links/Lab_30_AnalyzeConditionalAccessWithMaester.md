---
lab:
  title: 30 - Analyze Conditional Access with Maester
  learning path: '02'
  module: Module 02 - Implement an Authentication and Access Management Solution
  description: Use Maester to assess Microsoft Entra Conditional Access and interpret the results.
  duration: 30 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Entra
    - Microsoft Entra ID
---

# Lab 30 - Analyze Conditional Access with Maester

### Login type: Microsoft 365 admin

## Lab scenario

Your organization wants to review its Microsoft Entra Conditional Access configuration against security recommendations. You will use Maester to run Conditional Access tests, analyze the report, and identify possible improvements.

Maester is an open-source PowerShell framework for testing Microsoft 365 security configurations. In this lab, the tests read tenant configuration; they do not create or change Conditional Access policies. Installing the module changes your local PowerShell environment, and granting administrator consent changes the permissions granted in the tenant.

#### Estimated time: 30 minutes

### Prerequisites

- An approved Microsoft 365 lab tenant with Microsoft Entra ID P1 or P2 licensing for Conditional Access. The available tests and results depend on tenant configuration and licensing.
- A lab account with the **Global Reader** role or another role that provides the required read access. An administrator may need to grant consent to the requested Microsoft Graph permissions.
- [PowerShell 7.4 or later](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows), internet access to PowerShell Gallery and permission to install modules for the current user.
- Ideally, one or more existing Conditional Access policies, for example from Lab 13. Do not create or enable a policy solely to obtain a particular test result.

> **Important:** Use an authorized lab tenant. The report can contain sensitive tenant configuration and identity information. Store it securely and do not publish or commit it to a repository.

### Exercise 1 - Prepare Maester

#### Task 1 - Install and load Maester

1. Open **PowerShell 7**. Check the version:

   ```powershell
   $PSVersionTable.PSVersion
   # 5      1      22621  4391
   # > https://github.com/PowerShell/PowerShell/releases/download/v7.6.6/PowerShell-7.6.6-win-x64.msi
   # > winget install --id Microsoft.PowerShell --source winget
   ```

1. Confirm that the version is at least **7.4**. Windows PowerShell 5.1 is not supported.

1. Install the stable Maester version used in this lab for the current user:

   ```powershell
   Install-Module -Name Maester -RequiredVersion 3.0.0 -Scope CurrentUser
   Import-Module -Name Maester -RequiredVersion 3.0.0
   Get-Module -Name Maester
   ```

1. Verify that version **3.0.0** is loaded. If another version is already loaded, start a new PowerShell 7 session and import version 3.0.0 again. Follow your organization's software installation policy if PowerShell Gallery or a dependency is not trusted.

1. Create a new working folder and change to it:

   ```powershell
   New-Item -Path (Join-Path $HOME 'Maester-Lab30') -ItemType Directory
   Set-Location -Path (Join-Path $HOME 'Maester-Lab30')
   ```

   If the folder already exists, choose another empty folder rather than overwriting existing files.

#### Task 2 - Connect to the lab tenant

1. Connect to Microsoft Graph:

   ```powershell
   Connect-Maester
   Get-MgContext | Select-Object Account, TenantId, Scopes
   ```

1. Sign in with your lab account. Verify the account and tenant ID match your lab tenant before continuing.

1. If an **Approval required** prompt appears, ask the lab administrator to review and grant the requested permissions according to the lab's consent policy. Do not grant tenant-wide consent without authorization. Retry the connection after approval.

> **Note:** Maester requests read permissions by default. Some tests may still be skipped because of permissions, licensing, or missing services. For this lab, a Microsoft Graph connection is sufficient; do not connect other services unless needed.

### Exercise 2 - Run Conditional Access tests

#### Task 1 - Run the assessment

1. In the same PowerShell session and working folder, run:

   ```powershell
   Invoke-Maester -Feature conditional-access
   ```

1. Wait until the run finishes. Maester writes the report files to the **test-results** folder under the working folder and normally opens the HTML report in a browser. If it does not open, open the HTML file in that folder manually.

1. Confirm that the report contains Conditional Access test results. Results depend on the tenant; there is no required pass percentage. Preview and long-running tests are excluded by default.

#### Task 2 - Analyze the report

1. Review the report summary and the Conditional Access results. Distinguish:

   | Result | Meaning |
   | :--- | :--- |
   | **Passed** | The tested configuration met the test's criteria. |
   | **Failed** | The tested configuration did not meet the criteria; review the details. |
   | **Investigate** | The result requires human review. |
   | **Skipped** or **Not run** | The test was not performed; review the reason. It is not a pass. |
   | **Error** | The test could not finish; investigate the reported error. |

1. Open a relevant **Failed** or **Investigate** result. Record its test ID, description, affected objects if shown, and recommended action. If none are available, use a **Passed** result and explain what it checks.

1. Review results concerning MFA, legacy authentication, or emergency access where available. Select **MT.1005** if present and review its check for emergency access exclusions. A passing result is not proof that an emergency account can actually sign in.

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **Entra ID** > **Conditional Access** > **Policies**. Compare a relevant policy with the report, including its state (**On**, **Off**, or **Report-only**), assignments, exclusions, target resources, and grant controls.

1. Explain whether the finding is applicable to your lab and identify a proposed action. Consider user impact, emergency access, and organizational requirements. A failed test is a recommendation to investigate, not an instruction to apply a change automatically.

> **Lab Tip:** Report-only policies evaluate sign-ins but do not enforce their controls. Maester evaluates configuration; use Conditional Access **What If** and sign-in logs to investigate applicability and actual sign-in behavior.

### Exercise 3 - Review emergency access and document findings

#### Task 1 - Review emergency access

1. Identify the lab tenant's designated emergency access accounts or group with your instructor. Do not assume that the account used to run Maester is an emergency account.

1. Maester can attempt to detect emergency access accounts automatically. If your instructor has confirmed the designated accounts, you can explicitly configure them for more targeted checks.

1. In the working folder, create a file named **maester-config.json** using an editor. Replace the placeholder with the actual user principal name of a confirmed emergency access account; do not enter a password or other credential:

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

1. Compare the new **MT.1005** result and details with the first report. The result may not change. If no designated emergency access account is available, skip this configuration and document that limitation instead. See [Emergency Access Accounts](https://maester.dev/docs/configuration/emergency-access-accounts) for multiple accounts and group configuration.

#### Task 2 - Document and finish

1. Record at least one finding using the following structure:

   | Item | Your observation |
   | :--- | :--- |
   | Test ID and result | ID and status from the report |
   | Evidence | Relevant policy, state and settings |
   | Risk or limitation | Why the finding matters, or why it needs further investigation |
   | Proposed action | A proportionate change or additional validation |
   | Validation | How you would verify the outcome after an approved change |

1. Review any skipped or error results and note whether missing permissions, licensing, or other prerequisites prevented a conclusive assessment.

1. Disconnect the Maester session:

   ```powershell
   Disconnect-Maester
   ```

1. Retain or securely delete the local report and configuration according to your lab's data retention policy. The Maester module remains installed for the current user.

### Exercise summary

In this lab, you connected Maester to Microsoft Graph, assessed Conditional Access, interpreted test results, and documented an improvement or investigation. No Conditional Access policies were modified.

### Additional resources

- [Maester](https://maester.dev/)
- [Maester installation](https://maester.dev/docs/installation)
- [Running Invoke-Maester](https://maester.dev/docs/configuration/invoke-maester)
- [Maester test MT.1005](https://maester.dev/docs/tests/MT.1005)
- [Manage emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
