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

Review the Microsoft Zero Trust Workshop Identity roadmap. Run the Zero Trust Assessment directly and through Maester, then compare the reports with the workshop plan.

The [SC-300 FAQ](./faq.md) covers the concepts used in this lab, including Conditional Access, passwordless authentication, emergency access, Privileged Identity Management (PIM), access reviews, and identity lifecycle management.

#### Estimated time: 90 minutes or more, depending on assessment runtime

### Prerequisites

- A Windows lab computer with internet access, [PowerShell 7.6 or later](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows), and the [Microsoft Visual C++ Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version).
- A Microsoft 365 lab tenant and an account with the required assessment and Maester read permissions. Global Reader is a starting point. An administrator may need to grant Microsoft Graph consent. See [assessment permissions](https://learn.microsoft.com/en-us/security/zero-trust/assessment/permissions).
- Permission to install PowerShell modules for the current user and a protected location for reports and exports.
<!-- - The [SC-300 FAQ](./faq.md) and, optionally, the report from [Lab 30](./Lab_30_AnalyzeConditionalAccessWithMaester.md). -->
- Optional: the report from [Lab 30](./Lab_30_AnalyzeConditionalAccessWithMaester.md).

> **Important:** The public demo contains sample data, not your tenant's results. Reports and exports from a real tenant can contain sensitive configuration and identity data. Store them securely and do not commit them to a repository or upload them to unapproved services.

### Exercise 1 - Explore the workshop plan

#### Task 1 - Understand the tools

| Tool | Purpose | Evidence |
| :--- | :--- | :--- |
| **Zero Trust Workshop** | Plan and document Zero Trust tasks and priorities. | Status and notes entered by participants. |
| **Zero Trust Assessment** | Assess supported services and produce findings and recommendations. | Automated checks against available tenant data. |
| **Maester** | Run security checks and display results in a report. Its optional ZTA pack includes Microsoft assessment results. | Maester checks and, when selected, assessment results. |

The workshop covers Identity, Devices, Data, Network, Infrastructure, Security Operations, AI, and DevSecOps. The assessment covers seven pillars and does not currently assess DevSecOps. Coverage also depends on connected services, permissions, licenses, and available data.

#### Task 2 - Review the Identity roadmap

1. Open [Zero Trust Workshop](https://zerotrust.microsoft.com/) and select **Identity**.

1. Review the functional areas and the **First**, **Then**, and **Next** columns. These suggest a sequence for planning. Check task dependencies and your environment before setting priorities.

1. Select **Design Conditional Access Posture**. Review the task's effort, user impact, license, status, and details. Select **View details** for guidance.

1. Choose two other Identity tasks connected to topics in the [FAQ](./faq.md), such as:

   - Passwordless authentication.
   - Emergency access accounts.
   - PIM and just-in-time privileged access.
   - Access reviews or the join, move, leave lifecycle.

1. For each task, record the area, suggested phase, effort, user impact, and any dependencies or licensing requirements. Explain how it supports least privilege or stronger authentication.

### Exercise 2 - Create and explain a workshop report

#### Task 1 - Record workshop decisions

1. In the **Identity** roadmap, open **Design Conditional Access Posture**. Select a status that reflects the evidence available. Use **Not Reviewed** if you have not checked the tenant.

1. In **Notes**, summarize the evidence and its source. For example, reference the date and test IDs from your Lab 30 report. If using the public demo, label the notes **Demo only** and do not describe them as lab tenant results.

1. Select **Save**. Repeat for one other Identity task. Do not mark a task **Completed** without verifying its full scope.

1. Select **Actions** > **Export** to save workshop progress as JSON. Use a protected location. Do not overwrite an existing workshop export.

#### Task 2 - Explain the report

1. Select **Actions** > **Report**. Review the workshop report in the new tab.

1. Examine the progress and remaining tasks by pillar and implementation phase. Find your Identity tasks and review their status and notes where shown.

1. Explain the following:

   | Report element | Interpretation |
   | :--- | :--- |
   | Pillar and functional area | The security domain and workstream being planned. |
   | First, Then, Next | The suggested order of work, not a guarantee of implementation. |
   | Task status | A participant's recorded assessment of progress, not an automated test result. |
   | Effort, user impact, license, dependencies | Inputs for prioritization and deployment planning. |
   | Notes | Context or evidence entered for a task. Validate its source and date. |

1. Explain why **Not Reviewed**, **Completed**, and a lack of remaining tasks do not by themselves prove that the tenant is secure.

### Exercise 3 - Run the Zero Trust Assessment

The two runs use Microsoft Graph and focus on Identity. Other services are not connected, so some checks may be skipped. Both assessments read tenant data and write local files. They do not change tenant policies.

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

1. Replace the placeholder with your lab tenant's verified domain or tenant ID. Connect to Microsoft Graph:

   ```powershell
   Connect-ZtAssessment -Tenant '<lab-tenant-id-or-domain>' -Service Graph
   Get-MgContext | Select-Object Account, TenantId, Scopes
   ```

1. Sign in, review the requested permissions, and verify the account and tenant ID. If consent is required, ask a tenant administrator to grant it. Do not continue if Graph did not connect or the tenant is incorrect.

1. Run the Identity assessment using a new output folder:

   ```powershell
   $reportPath = Join-Path $HOME 'ZTA-Lab31-Direct'
   if (Test-Path -LiteralPath $reportPath) {
       Write-Error "Choose a new output path. This path already exists: $reportPath"
   } else {
       Invoke-ZtAssessment -Path $reportPath -Pillar Identity -DisableTelemetry
   }
   ```

   The assessment can prompt to delete the contents of an existing output folder. Do not select or reuse a folder containing existing files. The command above disables the assessment telemetry event for this run.

1. Follow the progress and review warnings. When complete, open **ZeroTrustAssessmentReport.html** in the output folder if it does not open automatically. If the run fails or the report is missing, review the error and [troubleshooting guidance](https://learn.microsoft.com/en-us/security/zero-trust/assessment/troubleshooting).

1. Record the report date, tenant, Identity results, and skipped checks. Run `Disconnect-ZtAssessment` and close this PowerShell session.

#### Task 2 - Run the assessment with Maester

1. Start another PowerShell 7 session with `pwsh -NoProfile`. A new process avoids conflicts between the assessment and Maester dependencies.

1. Install and import Maester. The ZTA pack ships with Maester. The assessment module installed in Task 1 is also required.

   ```powershell
   Install-Module Maester -RequiredVersion 3.0.0 -Scope CurrentUser
   Import-Module Maester -RequiredVersion 3.0.0
   ```

1. Create a new empty folder for this run. In that folder, create **maester-config.json** with the following content:

   ```json
   {
     "GlobalSettings": {
       "ZeroTrustAssessment.Pillar": "Identity",
       "ZeroTrustAssessment.Connect": { "Service": ["Graph"] },
       "ZeroTrustAssessment.DisableTelemetry": true
     }
   }
   ```

   These settings limit the assessment to Identity and the Graph connection. They disable the assessment telemetry event. Do not add a `ZeroTrustAssessment.ReportPath` setting, because this task starts a fresh assessment.

1. Change to the new folder, connect Maester, and verify the account and tenant:

   ```powershell
   Set-Location '<path-to-your-new-maester-folder>'
   Connect-Maester
   Get-MgContext | Select-Object Account, TenantId, Scopes
   ```

1. Confirm that Maester is connected to the same lab tenant as Task 1. Run the pack and Maester's built-in checks:

   ```powershell
   Invoke-Maester -Pack ZTA
   ```

1. Sign in again when the assessment requests it. Maester starts the assessment in a separate PowerShell process. Watch the progress and review warnings, errors, and skipped checks.

1. Open the Maester HTML report in the folder's **test-results** directory. In the report, select **Microsoft Zero Trust Assessment** > **Assessment report** to view the embedded assessment. Select **Zero Trust plan** > **Identity** to view mapped tasks and checks.

1. Run `Disconnect-Maester` when finished. The assessment's own report and export are temporary in this run unless an output path is configured. The Maester report remains in **test-results**.

> **Note:** These are separate runs, so the results may differ if the tenant or available data changes. Both commands disable the assessment telemetry event. Review other tool and service telemetry separately.

### Exercise 4 - Compare the assessment and Maester reports

#### Task 1 - Review an assessment finding

1. Open the standalone **ZeroTrustAssessmentReport.html** from Exercise 3.

1. Review **Overview**, then select **Identity**. Filter or select a relevant Conditional Access finding. Record its test ID, status, risk, user impact, implementation cost, evidence, and recommended action.

1. Review any skipped checks or errors. Missing permissions, services, licenses, or data limit coverage. A skipped check is not a pass.

1. Compare the finding with **Design Conditional Access Posture** in the workshop. Explain how the finding supports or challenges the workshop notes. A single check does not prove that the whole workshop task is complete.

#### Task 2 - Compare with Maester

1. Open the report from [Lab 30](./Lab_30_AnalyzeConditionalAccessWithMaester.md), if available. Find **CIS.M365.5.2.2.12** for device code flow and **CIS.M365.5.2.2.3** for legacy authentication. Record their status and report date.

1. In the Maester report from Exercise 3, open **Microsoft Zero Trust Assessment** > **Zero Trust plan** > **Identity**. Select a task to review its mapped checks and guidance. The pack may show:

   | Microsoft assessment result | Related Maester check from Lab 30 |
   | :--- | :--- |
   | **ZTA.21808** - Restrict device code flow | **CIS.M365.5.2.2.12** |
   | **ZTA.21796** - Block legacy authentication policy is configured | **CIS.M365.5.2.2.3** |

   These pairs address the same settings. They are not independent security gaps. Test criteria and risk ratings can differ, so read each result before comparing statuses.

1. Compare the standalone assessment finding with its **ZTA.** result in Maester. Review its evidence, status, risk, and recommendation in both reports.

1. Compare results only when the reports cover the same tenant, scope, and period. Different dates, services, permissions, versions, and criteria can explain different results. A demo report cannot validate your lab tenant.

#### Task 3 - Plan follow-up

1. Record two actions from the Identity roadmap:

   | Task | Evidence and source | Priority | Owner | Target date | Validation |
   | :--- | :--- | :--- | :--- | :--- | :--- |
   | Conditional Access | Workshop notes and relevant test IDs | Your decision | Your choice | Your choice | Review scope and rerun checks |
   | Your second task | FAQ topic and available evidence | Your decision | Your choice | Your choice | How you will verify it |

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
