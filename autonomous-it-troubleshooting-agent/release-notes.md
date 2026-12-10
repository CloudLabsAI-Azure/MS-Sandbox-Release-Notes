# Autonomous IT Troubleshooting Agent

Welcome to the **Autonomous IT Troubleshooting Agent** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

## Overview
This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team.`

`Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes
<details>
  <summary>2026-12-10</summary>

## Release Date: 2026-12-10

### Summary of Changes

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. Both the high-level and the full versions were updated. The main themes are the model change to **GPT-6 Luna**, the rename to **Microsoft Copilot harness**, and scoping **Work IQ** in the agent.

### Infrastructure Changes

N/A

### Content Changes

- Replaced **GPT-5 Chat** with **GPT-6 Luna** in Getting Started and Challenge 1, with a note that GPT-5 Chat is retired. Replaced the unsupported credit claim with a note that building, testing and evaluating consume **Copilot Credits** with any model.
- Renamed the GitHub Copilot harness to **Microsoft Copilot harness**. Replaced the **New experience** toggle steps with creating the agent from the Home page, and kept the warning that standard harness agents have no Skills section.
- Added a new **Work IQ** scoping task in Challenge 1 (Build tab > **Tools** > **Work IQ** > **Sources**), an instruction line to keep Work IQ out of IT answers, a success criterion, and a knowledge check against the activity trace.
- Updated testing steps to use **Debug mode** and the activity trace in place of the Monitor tab in the full version.
- Labelled the workflow tool as (preview) and added a note that connector actions run with the invoking user's connections, plus a SharePoint connection prompt hint for Teams.
- Added optional extensions: the **Evaluate** tab (preview), **Memory** and a Copilot on Windows diagnostics note (preview).
- Added Next steps bullets for event triggers and agent accounts (preview), and, in the full version, an optional fourth skill with **Generate with AI** and a **Microsoft IQ** note on reusable skills.
- Aligned names to **IT Support Copilot** and **Autonomous IT Troubleshooting Agent**, and corrected step and challenge cross-references, a field name hint and code fence indentation.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-09-16</summary>
  
## Release Date: 2026-09-16

### Summary of Changes

Performed end-to-end lab testing and validations, with major content updates.

### Infrastructure Changes

N/A

### Content Changes

- The lab has been updated to use the **new Microsoft Copilot Studio experience**, and all instructions now guide learners to build, test, and publish their agent within that experience.
- The agent build flow has been aligned to the new experience, covering agent creation, knowledge, skills, workflow-based ticket creation, and publishing to Microsoft Teams.
- A parallel **high-level** version of the guide has been introduced alongside the existing step-by-step guide, allowing the lab to be delivered at either altitude.
- In the high-level version, instructions were rewritten to be **goal-oriented**: each task now leads with the outcome the learner must achieve and the exact values their work must use, while navigation and click-by-click direction has been removed so learners determine the approach themselves.
- All resource names, configuration values, and success criteria were preserved across both versions, so either version produces the same end result.
- Agent instructions and skill descriptions were refined to ensure the agent reliably follows the intended troubleshooting paths, and test prompts were updated to match.
- The guide has also been updated to align with the latest Copilot Studio UI for improved clarity and accuracy.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-09-16

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>

<details>
  <summary>2026-03-30</summary>
  
## Release Date: 2026-03-30

### Summary of Changes

Performed end-to-end lab testing and validations, with major content updates.

### Infrastructure Changes

N/A

### Content Changes

- The guide has also been updated to align with the latest Copilot Studio UI for improved clarity and accuracy.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-03-30

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>

<details>
  <summary>2026-03-03</summary>
  
## Release Date: 2026-03-03

### Summary of Changes

Performed end-to-end lab testing and validations, with major content updates.

### Infrastructure Changes

N/A

### Content Changes

- The content has been updated, and the Power Platform environment creation steps have been moved to the Power Platform Admin Center, as the Power Apps portal currently has intermittent issues while creating environments.

- Added a step to ensure the Early Release Cycle option is unchecked during environment creation. This helps prevent the agent provisioning issue, where agents may get stuck in the Provisioning state due to a bug in the latest Copilot Studio releases.

- The guide has also been updated to align with the latest Copilot Studio UI for improved clarity and accuracy.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-03-03

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>




