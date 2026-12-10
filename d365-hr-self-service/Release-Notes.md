# Modern HR Self-Service: Copilot in D365 HR for Onboarding, Leave, and Policy Q&A

Welcome to the **Modern HR Self-Service: Copilot in D365 HR for Onboarding, Leave, and Policy Q&A** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the move to **Dynamics 365 Human Resources** on the finance and operations infrastructure linked to Dataverse, native HR workflows and task management, and current Copilot Studio agent and prompt features.

### Infrastructure Changes

N/A

### Content Changes

- Reframed the overview and Getting Started around **Dynamics 365 Human Resources** on the finance and operations infrastructure. Getting Started now checks the **Fin & Ops Apps (Dynamics 365)** connector and HR virtual tables, and the lab table lists the Fabric link or virtual tables.
- Updated Challenges 1, 2 and 4 to remove the Hcm table names. Triggers now use **When a Business Event occurs** (Human Resources category) or the Dataverse trigger on an HR virtual table. The Challenge 4 DAX uses placeholder table names with a note to rename them.
- Rewrote Challenge 1 Step 3 to configure the native **Leave and absence request** workflow with a conditional decision on Amount and Leave type, with Power Automate kept for employee notifications. Added an optional manager approval through the Teams leave and absence app or Outlook.
- Replaced onboarding templates in Challenge 2 with a **Task management** checklist (**Onboarding setup**), and removed the custom task loop. Added an optional **Onboarding agent** task (preview).
- Updated Challenge 3: the agent is created on the standard harness (with an optional **Microsoft Copilot harness** stretch), the Leave Balance and Submit Leave topics call agent flows, and publishing uses the Teams and **Microsoft Copilot** channel. Step 7 now uses an evaluation test set with a 90% pass rate. Added an optional **Dynamics 365 ERP MCP server** tool.
- Updated Challenge 4: **Create text with GPT** is replaced by a custom prompt with the **Run a prompt** action, and the Power BI data source is now the Dataverse connector or the Fabric lakehouse SQL endpoint of a **Link to Microsoft Fabric**. Added optional extensions for **Copilot Cowork** with ERP apps and a **Power BI data app** (preview).
- Fixed dead Microsoft Learn links, unified "Onboarding checklists" and "Onboarding templates" wording, and reworded the knowledge base line in the overview.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
