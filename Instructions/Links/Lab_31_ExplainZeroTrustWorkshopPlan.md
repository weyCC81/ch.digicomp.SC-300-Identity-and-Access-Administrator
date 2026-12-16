---
lab:
  title: 31 - Explain the Zero Trust Workshop Plan
  learning path: '04'
  module: Module 04 - Plan and Implement and Identity Governance Strategy
  description: Run the Microsoft Zero Trust Assessment directly and with Maester, then compare the results with the Workshop Plan.
  duration: 90 minutes or more
  level: 300
  islab: true
  primarytopics:
    - Microsoft Entra
    - Microsoft Entra ID
    - Zero Trust
---

# Lab 31 - Explain the Zero Trust Workshop Plan

### Login type: Microsoft 365 admin

## Lab scenario

Review the Zero Trust Workshop Identity roadmap. Run the assessment directly and through Maester, then compare the reports.

<!-- The [SC-300 FAQ](./faq.md) covers the concepts used in this lab, including Conditional Access, passwordless authentication, emergency access, Privileged Identity Management (PIM), access reviews, and identity lifecycle management. -->

#### Estimated time: 90+ minutes, depending on assessment runtime

### Prerequisites

- A Windows lab computer with internet access, [PowerShell 7.6 or later](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows), and the [Microsoft Visual C++ Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version).
- A Microsoft 365 lab tenant and an account with the required assessment and Maester read permissions. Global Reader is a starting point. An administrator may need to grant Microsoft Graph consent. See [assessment permissions](https://learn.microsoft.com/en-us/security/zero-trust/assessment/permissions).
- Permission to install PowerShell modules for the current user and a protected location for reports and exports.
<!-- - The [SC-300 FAQ](./faq.md) and, optionally, the report from [Lab 30](./Lab_30_AnalyzeConditionalAccessWithMaester.md). -->
- Optional: the report from [Lab 30](./Lab_30_AnalyzeConditionalAccessWithMaester.md).

> **Important:** Demo data does not represent your tenant. Tenant reports and exports can contain sensitive data. Store them securely. Do not commit them to a repository or upload them to unapproved services.

### Exercise 1 - Explore the workshop plan

#### Task 1 - Understand the tools

| Tool | Purpose | Evidence |
| :--- | :--- | :--- |
| **Zero Trust Workshop** | Plan tasks and priorities. | Participant-entered status and notes. |
| **Zero Trust Assessment** | Assess services and recommend improvements. | Automated checks against available tenant data. |
| **Maester** | Run checks and report results. The ZTA pack adds Microsoft assessment results. | Maester checks and, when selected, assessment results. |

The workshop covers Identity, Devices, Data, Network, Infrastructure, Security Operations, AI, and DevSecOps. The assessment covers seven pillars, excluding DevSecOps. Coverage depends on connected services, permissions, licenses, and data.

#### Task 2 - Review the Identity roadmap

1. Open [Zero Trust Workshop](https://zerotrust.microsoft.com/) and select **Identity**.

1. Review the functional areas and **First**, **Then**, and **Next** columns. Check task dependencies and your environment before setting priorities.

    ![alt text](image-2.png)

1. Select **Design Conditional Access Posture**. Record its phase, effort, user impact, license, and status. Select **View details** to read the [workshop guidance](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/identity/RMI_001).

1. Read [Build Conditional Access policies](https://learn.microsoft.com/en-gb/entra/identity/conditional-access/concept-conditional-access-policies). Identify the assignments, conditions, and access controls used to make an access decision.

1. Explain how a consistent Conditional Access posture supports Zero Trust. Use the policies for device code flow or legacy authentication from Lab 30 as examples. Consider emergency access exclusions and report-only testing.

### Exercise 2 - Create and explain a workshop report

#### Task 1 - Record workshop decisions

1. In the **Identity** roadmap, open **Design Conditional Access Posture**. Select a status based on your evidence. Use **Not Reviewed** if you have not checked the tenant.

1. In **Notes**, summarize the evidence and source, such as the date and test IDs from Lab 30. Label public demo findings **Demo only**, not as lab tenant results.

1. Select **Save**. Do not mark the task **Completed** without verifying its full scope.

1. Select **Actions** > **Export** to save workshop progress as JSON. Use a protected location. Do not overwrite an existing workshop export.

#### Task 2 - Explain the report

1. Select **Actions** > **Report**. Review the workshop report in the new tab.

1. Review progress and remaining tasks by pillar and phase. Find **Design Conditional Access Posture** and review its status and notes.

1. Explain the following:

   | Report element | Interpretation |
   | :--- | :--- |
   | Pillar and functional area | The security domain and workstream. |
   | First, Then, Next | Suggested order of work, not proof of implementation. |
   | Task status | Participant-recorded progress, not an automated result. |
   | Effort, user impact, license, dependencies | Inputs for prioritization and planning. |
   | Notes | Context or evidence. Validate its source and date. |

1. Explain why **Not Reviewed**, **Completed**, or no remaining tasks do not prove the tenant is secure.

### Exercise 3 - Run the Zero Trust Assessment

Both runs use Microsoft Graph and assess Identity. Other services are not connected, so checks may be skipped. Both runs read tenant data and write local files without changing policies.

#### Task 1 - Run the assessment without Maester

1. Start a new PowerShell 7 session without a profile:

   ```powershell
   pwsh -NoProfile
   ```

1. Confirm `$PSVersionTable.PSVersion` is at least **7.6**. Install and import the assessment module:

   ```powershell
   Install-Module ZeroTrustAssessment -RequiredVersion 3.1.0 -Scope CurrentUser
   Import-Module ZeroTrustAssessment -RequiredVersion 3.1.0
   ```

1. Replace the placeholder with your lab tenant's verified domain or ID. Connect to Microsoft Graph:

   ```powershell
   Connect-ZtAssessment -Tenant '<lab-tenant-id-or-domain>' -Service Graph
   # Connect-ZtAssessment -Tenant contoso.onmicrosoft.com
   Get-MgContext | Select-Object Account, TenantId, Scopes
   ```
    
    ![alt text](image-1.png)

1. Sign in and verify the permissions, account, and tenant ID. If consent is required, ask a tenant administrator. Stop if Graph did not connect or the tenant is incorrect.

1. Run the Identity assessment using a new output folder:

   ```powershell
   $reportPath = Join-Path $HOME 'ZTA-Lab31-Direct'
   if (Test-Path -LiteralPath $reportPath) {
       Write-Error "Choose a new output path. This path already exists: $reportPath"
   } else {
       Invoke-ZtAssessment -Path $reportPath -Pillar Identity -DisableTelemetry
   }
   ```

    ![alt text](image.png)

   The assessment can prompt to delete an existing output folder's contents. Do not reuse a folder containing files. The command disables assessment telemetry for this run.

1. Review progress and warnings. Open **ZeroTrustAssessmentReport.html** in the output folder if it does not open automatically. If the run fails or the report is missing, review the error and [troubleshooting guide](https://learn.microsoft.com/en-us/security/zero-trust/assessment/troubleshooting).

1. Record the report date, tenant, Identity results, and skipped checks. Run `Disconnect-ZtAssessment` and close this PowerShell session.

#### Task 2 - Run the assessment with Maester

1. Start a new PowerShell 7 session with `pwsh -NoProfile` to avoid dependency conflicts.

1. Install and import Maester. Its ZTA pack requires the assessment module from Task 1.

   ```powershell
   Install-Module Maester -RequiredVersion 3.0.0 -Scope CurrentUser
   Import-Module Maester -RequiredVersion 3.0.0
   ```

1. Create a working folder and change to it:

   ```powershell
   New-Item -Path (Join-Path $HOME 'Maester-Lab31') -ItemType Directory
   Set-Location -Path (Join-Path $HOME 'Maester-Lab31')
   ```

   If the folder exists, choose another empty folder and use its name in both commands.

1. In the working folder, create **maester-config.json**:

   ```json
   {
     "GlobalSettings": {
       "ZeroTrustAssessment.Pillar": "Identity",
       "ZeroTrustAssessment.Connect": { "Service": ["Graph"] },
       "ZeroTrustAssessment.DisableTelemetry": true
     }
   }
   ```

   These settings assess Identity using Graph and disable assessment telemetry. Do not add `ZeroTrustAssessment.ReportPath`. This task starts a fresh assessment.

1. Connect Maester and verify the account and tenant:

   ```powershell
   Connect-Maester
   Get-MgContext | Select-Object Account, TenantId, Scopes
   ```

1. Confirm Maester is connected to the same lab tenant as Task 1. Run the pack and Maester's built-in checks:

   ```powershell
   Invoke-Maester -Pack ZTA
   ```

1. Sign in again when prompted. Maester starts the assessment in a separate process. Review progress, warnings, errors, and skipped checks.

1. Open the Maester HTML report in **test-results**. Select **Microsoft Zero Trust Assessment** > **Assessment report** for the embedded report. Select **Zero Trust plan** > **Identity** for mapped tasks and checks.

1. Run `Disconnect-Maester`. The assessment report and export are temporary unless an output path is configured. The Maester report remains in **test-results**.

> **Note:** Results may differ if the tenant or data changes between runs. Both runs disable assessment telemetry. Review other tool and service telemetry separately.

### Exercise 4 - Compare the assessment and Maester reports

#### Task 1 - Review an assessment finding

1. Open the standalone **ZeroTrustAssessmentReport.html** from Exercise 3.

1. Review **Overview**, then select **Identity** and a Conditional Access finding. Record its test ID, status, risk, user impact, implementation cost, evidence, and recommendation.

1. Review any skipped checks or errors. Missing permissions, services, licenses, or data limit coverage. A skipped check is not a pass.

1. Compare the finding with **Design Conditional Access Posture** in the workshop. Explain how it supports or challenges the notes. One check does not prove the task is complete.

#### Task 2 - Compare with Maester

1. Open the report from [Lab 30](./Lab_30_AnalyzeConditionalAccessWithMaester.md), if available. Find **CIS.M365.5.2.2.12** for device code flow and **CIS.M365.5.2.2.3** for legacy authentication. Record their status and report date.

1. In the Maester report from Exercise 3, open **Microsoft Zero Trust Assessment** > **Zero Trust plan** > **Identity**. Select a task to review its mapped checks and guidance. The pack may show:

   | Microsoft assessment result | Related Maester check from Lab 30 |
   | :--- | :--- |
   | **ZTA.21808** - Restrict device code flow | **CIS.M365.5.2.2.12** |
   | **ZTA.21796** - Block legacy authentication policy is configured | **CIS.M365.5.2.2.3** |

   Each pair addresses the same setting, not independent gaps. Criteria and risk ratings can differ. Read each result before comparing statuses.

1. Compare the standalone assessment finding with its **ZTA.** result in Maester. Review its evidence, status, risk, and recommendation in both reports.

1. Compare reports for the same tenant, scope, and period. Dates, services, permissions, versions, and criteria can affect results. Demo reports cannot validate your tenant.

#### Task 3 - Plan follow-up

1. Record a follow-up action for **Design Conditional Access Posture**:

   | Task | Evidence and source | Priority | Owner | Target date | Validation |
   | :--- | :--- | :--- | :--- | :--- | :--- |
   | Conditional Access | Workshop notes and relevant test IDs | Your decision | Your choice | Your choice | Review scope and rerun checks |

1. Review dependencies, user impact, emergency access, and licensing before implementing changes. Reassess after changes to track progress.

> **Note:** The workshop report describes planning decisions. The assessment and Maester reports describe checks at a point in time. Neither replaces a review of scope, exclusions, or actual sign-in behavior.

### Exercise summary

You reviewed an Identity roadmap, ran the Zero Trust Assessment directly and with Maester, and compared the reports with workshop decisions.

### Additional resources

- [SC-300 FAQ](./faq.md)
- [Zero Trust Workshop guide](https://microsoft.github.io/zerotrustassessment/guide)
- [Get started with the Zero Trust Assessment](https://learn.microsoft.com/en-us/security/zero-trust/assessment/get-started)
- [Review assessment results](https://learn.microsoft.com/en-us/security/zero-trust/assessment/review-results)
- [Maester Zero Trust Assessment pack](https://maester.dev/docs/packs/zero-trust-assessment)
- [Device code flow: ZTA.21808](https://maester.dev/docs/tests/ZTA.21808)
- [Legacy authentication: ZTA.21796](https://maester.dev/docs/tests/ZTA.21796)
