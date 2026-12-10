# Intelligent Workforce Planning: Talent Intelligence and Skills Gap Agent

Welcome to the **Intelligent Workforce Planning: Talent Intelligence and Skills Gap Agent** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are Dataverse virtual tables for HR data, the standard **Copilot Studio** harness, agent flows replacing callable flows, and **Run a prompt** replacing the retired GPT action.

### Infrastructure Changes

N/A

### Content Changes

- Overview and Getting Started: described the lab as **Dynamics 365 Human Resources** running on a finance and operations environment linked to a Power Platform environment. HR data is now read through **Dataverse** virtual tables, with the **Dataverse** connector replacing the **Human Resources** connector. Virtual tables are listed as a facilitator pre-provision.
- Challenge 5: replaced **Create text with GPT** with a custom prompt called through **Run a prompt** (text output). Removed the vague HTTP option and added **Populate a Microsoft Word template** and **Office in Copilot** as alternatives.
- Challenge 3 and the overview: replaced callable flows with agent flows (**When an agent calls the flow**, **Respond to the agent**), added a capacity prerequisite, and stated the standard harness (**Other ways to build**) with the **Microsoft Copilot** harness as an optional variant.
- Challenge 1: created skills from **Employee development > Links > Competency setup** with skill types and rating model levels, and replaced skill mapping profiles with job skills on three jobs. Replaced **User().Email** with a **SelectedEmployeeID** dropdown.
- Challenge 4: updated the Teams action to **Post message in a chat or channel** and aligned the channel name to **CHRO Workforce Planning**. Made the anonymous ID random and stored, and stopped using leave of absence in the promotion factor.
- Challenge 3: added optional **Microsoft Copilot** harness notes covering **Dataverse** tables as knowledge, **Work IQ** (the **Business apps** workload is preview) and **ERP in Work IQ** (preview).
- Challenge 5: added optional notes on the **ERP apps plugin**, a data app extension (preview), a semantic model question in **Copilot** and a **Purview** DLP discussion (preview, Challenge 4).
- Challenge 2: marked the Department aggregation workaround as the recommended default path.
- Removed or replaced broken links and corrected table and column counts and the concurrency link label.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
