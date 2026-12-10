# Autonomous AP Automation: AI Invoice Processing, 3-Way Match, and Cash Flow Intelligence

Welcome to the **Autonomous AP Automation: AI Invoice Processing, 3-Way Match, and Cash Flow Intelligence** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the new **AI Builder** and **Copilot Studio** labels, saved prompts replacing the GPT action, and the standard harness for the agent.

### Infrastructure Changes

N/A

### Content Changes

- Updated **AI Builder** model creation. The Structured type is replaced by General documents or Invoices, navigation uses **More > AI hub > AI models**, and collections need at least five documents. Flow steps now use **Process documents** with field value and confidence score outputs.
- Replaced the AI Builder GPT action with saved prompts (Remittance advice, CFO brief) called with **Run a prompt**, and added a human review step before the remittance email.
- Updated Challenge 3 to call the agent through the **Microsoft Copilot Studio** connector **Execute Agent and wait**, with a Dataverse event trigger alternative. The standard harness is named explicitly, with the Microsoft Copilot harness as an optional stretch. Supporting flows are now agent flows.
- Updated connector action names and the Dataverse trigger to **When a row is added, modified or deleted** with Filter rows.
- Updated the Power BI part of Challenge 5. The dataset is now called a semantic model, with a sample DAX query. OData is kept as a small-lab shortcut, with **Link to Fabric** described as an optional alternative.
- Added a Copilot Credits or AI Builder credits prerequisite and a note on Invoice capture limits.
- Added optional items: the ERP apps plugin, the dynamic ERP MCP server, native receipt matching, a prompt with JSON output comparison, a Power BI data app (preview), and Copilot Q&A over the semantic model.
- Clarified test data counts, corrected link labels, removed a Field Service reference, added 61 to 90 day aging buckets, and fixed wording in several places.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
