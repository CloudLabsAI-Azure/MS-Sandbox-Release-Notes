# Extending Business Central with Power Platform, AL and Copilot Studio

Welcome to the **Extending Business Central with Power Platform, AL and Copilot Studio** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are clearer guidance on the Copilot Studio agent harnesses and Copilot Credits in Challenge 4, and new optional extensions using the **Business Central MCP server**.

### Infrastructure Changes

N/A

### Content Changes

- Rewrote the Challenge 4 note on the new Copilot Studio experience. The Spend Advisor is a standard harness agent (topics), the two data actions are **Microsoft Copilot harness** workflows, and the classic experience is kept where it matches the screen. A rename note was added.
- Added a note explaining why the standard harness is used and that the **Microsoft Copilot harness** is GA, plus a Copilot Credits troubleshooting note after publishing the first workflow. Added a hint to add the workflows at agent level (**Tools** > **Add a tool** > **Workflows**) if they do not appear in the topic.
- Added an optional Task 8 in Challenge 4 for the **Business Central MCP server** with a read-only configuration (API Tools on, two contoso API pages, Unblock Edit Tools off), with a note that charges are planned. It also covers an optional step for **Data Query Tools** and states the GA and preview label mismatch.
- Added an optional Task 9 in Challenge 4 to rebuild the agent on the **Microsoft Copilot harness**, rerun the Task 6 tests, and use memory for approver preferences only. Added a preview "What next" note on agent accounts at the end of Task 7.
- Added an optional variant in Challenge 3 to post the final Teams message as the Copilot Studio agent, and a Key insight note at Task 7 explaining why the approval tiers are nested explicitly.
- Added two notes in Challenge 5: an optional **msagent CLI** comparison (preview) and a runbook bullet on Copilot Credits capacity with **Agent 365 Cost Management** (preview).
- Fixed Getting Started: an incomplete sentence, the validation range (now Challenges 03 to 05), and "Include all components" changed to "Include all objects" in Challenge 5.

## Validations

No changes to the validations in this update.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
