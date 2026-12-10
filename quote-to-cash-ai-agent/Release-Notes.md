# Quote to Cash AI Agent

Welcome to the **Quote to Cash AI Agent** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. Both the Dynamics 365 and the Microsoft 365 versions were updated. The main themes are the standard harness and **Microsoft Copilot harness** in **Copilot Studio**, the move to **agent flows**, and updated Teams publishing steps.

### Infrastructure Changes

N/A

### Content Changes

- Updated agent creation to use the standard harness (**Other ways to build**, or **...** > **Open classic experience**), with an explainer on harnesses in the overview and Challenge 2, and a note on the **Topics** tab.
- Renamed the flow trigger to **When an agent calls the flow**, and changed the flow creation path to agent > **Tools** > **Add tool** > **Agent flow**, or **Workflows** > **More create options** > **Build with standard orchestration** > **Agent flows**. Added a 100 second response limit hint.
- Changed **Call an action** to **Add node** > **Add a tool**, and added an optional prompt JSON output note.
- Rewrote the Teams steps in Challenge 6: publish first, then **Channels** > **Microsoft 365 and Microsoft Teams** > **Add channel** > **See agent in Teams** > **Add**.
- Added **Copilot Credits** notes for agent flows and prompts in Getting Started, including the AI Builder credit end of life, and a step to turn off the checker flow in the Microsoft 365 version.
- Updated the Getting Started application users path to **Settings** > **Users + permissions** > **Application users**, and changed the Password label to **Temporary Access Pass**.
- Added optional extensions: **Classify**, **Extract** and **Code** nodes (preview), autonomous triggers (preview), upgrade to the **Microsoft Copilot harness** (preview), and proactive cards posted as the agent.
- Updated the Dynamics 365 version for the quote removal after **Make Invoice**, an optional quote PDF task, and a note on the **Business Central** MCP server.
- Removed leftover track wording and replaced broken links across both versions.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
