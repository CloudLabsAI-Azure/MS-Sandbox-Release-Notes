# Build a Proactive Customer Care Agent in a Day

Welcome to the **Build a Proactive Customer Care Agent in a Day** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the standard harness and agent flows in Copilot Studio, updated Teams publishing steps, and new optional preview extensions.

### Infrastructure Changes

N/A

### Content Changes

- Updated Challenge 1 to use **Other ways to build** or **Open classic experience** instead of the old top bar switch, and replaced the "preview" note with an explanation that the lab uses the standard harness (topics and agent flows), which stays fully supported.
- Rewrote the flow challenge to start from **Workflows** > **More create options** > **Build with standard orchestration** > **Agent flows**, with the **Tools** path as an alternative and a step that adds the published flow through **Tools** > **Add a tool** > **Flow**. The overview and challenge now state that CustomerServiceFlow is a standard harness agent flow and not a new Workflow.
- Updated the Teams challenge to the **Microsoft 365 and Microsoft Teams** tile, clearing **Make agent available in Microsoft Copilot**, **Add channel** and **See agent in Teams**. Added a troubleshooting note on Copilot Credits for flow runs from Teams and the flow run history.
- Added Step 5 in Challenge 5 with a three-question evaluation test set and an optional multi-turn test.
- Added an "Optional Extensions (preview)" note in Challenge 6 covering the **Customer Conversation** harness, the **Escalate** tool, triggers for autonomous agents, **Work IQ** listen, **Foundry IQ**, and upgrading to the **Microsoft Copilot harness** (with warnings that knowledge sources are not migrated and credits are used).
- Replaced resource links with current Copilot Studio flow pages and added a note that the orchestrator can also call the flow as a tool.
- Fixed Getting Started and the overview (dataset note points to Challenge 1, SharePoint site setup), removed the two Employee files from the knowledge upload list, aligned the sign-in wording with **Temporary Access Pass**, and updated validation block wording from "task" to "Challenge".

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

Performed end-to-end lab testing and validations, with content and screenshot updates.

### Infrastructure Changes

N/A

### Content Changes

- Condensed granular, click-by-click step-by-step instructions into fewer, higher-level steps across Challenges 01-05, while preserving all credentials, exact values, and notes.
- Updated the "Click Next" pagination screenshot on the Overview, Getting Started, and Challenge 01-04 pages to reflect the current portal UI.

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
  <summary>2026-03-01</summary>
  
## Release Date: 2026-03-01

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

- **Testing Date**: 2026-03-01

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>




