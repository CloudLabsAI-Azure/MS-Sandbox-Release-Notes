# Knowledge Navigator Agent

Welcome to the **Knowledge Navigator Agent** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the retired **GPT-5 Chat** model step replaced with current model guidance, topics and Power Automate flows replaced by skills and workflows, and updated Teams publishing steps. All three versions were updated: the standard, high-level and high-level v2 versions.

### Infrastructure Changes

N/A

### Content Changes

- Replaced the forced **GPT-5 Chat** model step. The high-level versions now use **GPT-6 Luna** (the default model is also allowed), and the standard version keeps the default model and points the model check to the agent Overview page, Model section. An optional stretch compares the default **GPT Chat Latest** with **GPT-6 Luna**.
- Replaced the Copilot Credit workaround with a note that building, previewing and testing consume Copilot Credits and that the tenant needs capacity.
- Moved the high-level versions from topics, trigger phrases and variable mapping to **skills** and the **workflow** tool (labelled preview), including the new Challenge 4 title and the **Generate with AI** tip. The standard version stays on the standard harness, with a "Which harness does this lab use?" section, and replaces Power Automate wording with agent flow.
- Added a **Work IQ** step in Challenge 2 (**Build** > **Tools** > **Work IQ** > **Sources**) to keep only SharePoint, with a test question and citation check. The standard version also adds an **Advanced settings** SharePoint filter step with **Use general knowledge** turned off.
- Updated Challenge 5 publishing to the **Teams + Microsoft 365** channel (the standard version uses the **Microsoft 365 and Microsoft Teams** tile), with an explicit **Publish** step, the Availability choice before saving, and **View in Teams**.
- Reworked Challenge 4: the email-document skill now calls the **Email Document Flow** tool, the activity trace confirms the tool ran with three inputs, and **Start new test session** replaces the old wording.
- Added optional extensions: **Memory**, skill sharing (preview), an **Evaluate** tab section (preview), a test set evaluation, **Request information** (preview), and notes on **Microsoft IQ**, agent accounts (preview), the **msagent CLI** and **Copilot Managed Runtime** (preview), and **Agent 365** management insights and **Entra Agent ID**.
- Replaced standard-harness Additional Resources links with current agents-experience articles, aligned department lists and skill names, and fixed leftover references and typos.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-05-05</summary>
  
## Release Date: 2026-05-05

### Summary of Changes

Performed end-to-end lab testing and validations, with major content updates.

### Infrastructure Changes

N/A

### Content Changes

- The guide has also been updated to align with the latest Copilot Studio UI for improved clarity and accuracy.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-05-05

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>

<details>
  <summary>2026-03-31</summary>
  
## Release Date: 2026-03-31

### Summary of Changes

Performed end-to-end lab testing and validations, with major content updates.

### Infrastructure Changes

N/A

### Content Changes

- The guide has also been updated to align with the latest Copilot Studio UI for improved clarity and accuracy.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-03-31

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>

<details>
  <summary>2026-03-04</summary>
  
## Release Date: 2026-03-04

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

- **Testing Date**: 2026-03-04

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>




