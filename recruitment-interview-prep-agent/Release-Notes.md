# Recruitment Interview Prep Agent

Welcome to the **Recruitment Interview Prep Agent** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content in both versions to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the standard harness versus the **Microsoft Copilot harness** in Copilot Studio, renamed Teams channel labels, and new optional evaluation and skills tasks.

### Infrastructure Changes

N/A

### Content Changes

- Added a first step in Challenge 1 to select **Other ways to build** (or open the classic experience), and stated that the lab uses the standard harness, where Topics and **Generative answers** nodes are available. Added a "Which Copilot Studio Harness?" section to the overview.
- Renamed the channel in Challenge 5 to the **Microsoft 365 and Microsoft Teams** tile, with updated option names, and noted that Teams supports personal chats only.
- Added an optional **Evaluation** test set task in Challenge 3, and an optional **Evaluate** tab task with Capability use and Classification (preview) in the other version.
- Updated Challenge 1 in the other version to clear or remove **Work IQ** workloads the agent does not need, with a new success criterion.
- Added optional skills tasks (generate a skill with AI, reuse and share skills with **Browse skills** preview) and an optional memory task, with a warning not to store candidate personal data.
- Added preview notes for dedicated **agent accounts**, **Work IQ** human approval, the request information action and workflow tools, and a **Copilot Credits** note for the **Microsoft Copilot** harness.
- Updated Challenge 3 with off settings for **Web search** and general knowledge in each Generative answers node, and named the question variables.
- Renamed the response variable in Challenge 4 to **ShortlistReport**, added a hint for the Compose expression, and fixed the Challenge 3 footer, live interview wording, typos, and dead links.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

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



