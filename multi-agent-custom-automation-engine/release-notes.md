# Multi-Agent Custom Automation Engine

Welcome to the **Multi-Agent Custom Automation Engine** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content in all three versions to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are **Foundry IQ** naming, model retirement notes, Agent Framework hosting changes, and new optional Foundry features.

### Infrastructure Changes

N/A

### Content Changes

- Renamed Azure AI Search to **Foundry IQ (Azure AI Search)** across the overview, Getting Started and Challenges 1 and 3, and moved links to the current Foundry paths.
- Added retirement dates for **gpt-5.4** and **gpt-5.4-mini** and a note to use the newer GA model, and updated the Challenge 1 deployment steps to **Build > Models**.
- Updated Challenge 4 for the extra entry checkpoint on Agent Framework Python 1.13.0 or later, and Challenge 5 for **DefaultV2** user prompt attack detection with an optional custom guardrail for document attacks.
- Updated Challenge 6 for hosted agents: the `ResponsesHostServer` import, the `agent-framework-foundry-hosting` requirement, `PYTHONNOUSERSITE`, **Foundry Toolkit for VS Code**, and the **Foundry CLI** deploy path. Added a note on the **Cognitive Services OpenAI User** role for memory writes.
- Added optional stretches: **Agent Optimizer**, **Insights** and multi-turn evaluation, **Microsoft-Retriever-1** (preview), **CosmosCheckpointStorage** (preview), native workflow hosting (preview), **Toolbox** (preview), **Agent controls** (preview), and the model router **Auto** (preview).
- Added a **Network** row with egress controls to the layer table, a **Microsoft-Decision-1.1** row in Challenge 2, and **Cosmos DB Shell** tips in Challenges 3 and 4 of the other versions.
- Added a note that **Microsoft Agent Framework** is the successor to Semantic Kernel, and that the Semantic Kernel versions keep Semantic Kernel. Replaced the f-string query with a parameterized query and removed the Azure CLI install steps in those versions.
- Replaced classic portal wording with the current **Foundry** portal path, added a README step to Challenge 1 in one version, and cleaned up redundant and dead links.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-09-09</summary>

## Release Date: 2026-09-09

### Summary of Changes

Added a parallel high-level (goal-oriented) version of the lab content, and updated the deployment script's Python version for Semantic Kernel compatibility.

### Infrastructure Changes

- Updated the deployment script's Python version to 3.13 to satisfy Semantic Kernel's runtime requirements.

### Content Changes

- Converted all challenge content (overview, getting-started, challenges 1–5) into a new `high-level/` variant — objectives and required specifics (names, regions, IDs) kept, but click-by-click navigation removed so learners work out the portal path themselves.
- Original guided-lab content is unchanged; both versions ship side by side.

## Validations

Validation works for the lab

### Testing Notes

- **Testing Date**: 2026-09-09

### Testing Scope

Reviewed the high-level content for parity with the original (code blocks, inject/validation tags, and resource names verified unchanged). End-to-end learner walkthrough of the high-level path not yet performed.

</details>

<details>
  <summary>2026-08-12</summary>
  
## Release Date: 2026-08-12

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

Updated the GPT model from GPT-4.1-mini to GPT-5.4-mini.

### Content Changes

- Updated the GPT model from GPT-4.1-mini to GPT-5.4-mini.

- Fixed the typos and grammatical errors identified during lab testing.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-08-12

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

</details>

---

<details>
  <summary>2026-02-23</summary>
  
## Release Date: 2026-02-23

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-02-23

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---





