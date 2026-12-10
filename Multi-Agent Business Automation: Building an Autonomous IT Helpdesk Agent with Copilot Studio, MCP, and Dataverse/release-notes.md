# Multi-Agent Business Automation: Building an Autonomous IT Helpdesk Agent with Copilot Studio, MCP, and Dataverse

Welcome to the **Multi-Agent Business Automation: Building an Autonomous IT Helpdesk Agent with Copilot Studio, MCP, and Dataverse** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

## Overview
This page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team.`

`Email Support: cloudlabs-support@spektrasystems.com`

<details>
  <summary>2026-12-10</summary>

## Release Date: 2026-12-10

### Summary of Changes

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the **Microsoft Copilot harness** and the standard harness path in **Copilot Studio**, the move to **agent flows**, and updated environment and Teams publishing steps.

### Infrastructure Changes

N/A

### Content Changes

- Added the standard harness path (turn off **New experience**, or use **Other ways to build** or **Open classic experience**) to Getting Started and Challenge 2, and a new "Which Harness Does This Lab Use?" section in the overview.
- Updated Challenge 1 for environments: unmanaged developer environments can no longer be created, a managed developer environment needs a premium licence, and a Sandbox environment is the alternative. Added a **Security group** row to the environment table.
- Added a step to turn on Dataverse search indexing in Challenge 1, an optional step to mark **Content** as Searchable (preview), and a Query check using the Web API.
- Renamed Power Automate flows to **agent flows** throughout, and updated Challenge 3 to use **Add tool** > **Create new** > **Agent flow** with **Publish** instead of Save, plus notes on real-time responses and the 100 second limit.
- Updated Challenge 4 publishing steps: explicit **Publish**, then **Microsoft 365 and Microsoft Teams** > **Add channel** > **See agent in Teams** > **Add**.
- Replaced the classic data fallback in Challenge 2 with re-adding the Dataverse knowledge source, and added a check for **Authenticate with Microsoft**.
- Added optional extensions: a multi-turn evaluation test set, copying the **Entra Agent ID**, management insights, condition groups and **Request information** (preview).
- Made Password Reset a message-only topic and added a note on **Transfer conversation** needing an engagement hub.
- Fixed challenge cross-references, task numbering, success criteria, a broken import link and a merged test input.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  
  <summary>2026-08-24 - Onboarded</summary>

### Summary of Changes

Performed end-to-end lab testing, with content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

No Validations as it only has prompting in copilot studio.

### Testing Notes

- **Testing Date**: 2026-08-24

### Testing Scope 

Successfully completed end-to-end lab testing. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

</details>