# Agentic DevOps: AI-Driven Release Failure Triage

Welcome to the **Agentic DevOps: AI-Driven Release Failure Triage** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are a model upgrade to **gpt-5.4-mini**, the rename of Azure AI Search to **Foundry IQ (Azure AI Search)**, the move to the Toolbox consumer endpoint, and new optional extensions for the latest Microsoft Foundry features.

### Infrastructure Changes

N/A

### Content Changes

- Replaced **gpt-5-mini** with **gpt-5.4-mini** in Challenge 1, with **gpt-5.4-nano** as the fallback, and added a Global Standard availability check. The deployment name **triage-chat** is unchanged.
- Renamed Azure AI Search to **Foundry IQ (Azure AI Search)** across the prerequisites, Challenges 4 and 5 and Getting Started, and updated the portal search step. Replaced the classic grounding link with the **Foundry IQ** pages.
- Updated Challenge 5 to use the **Toolbox** consumer endpoint, with a note on the versioned URL for testing and a test-then-promote approach.
- Made the Data Collection Endpoint in Challenge 2 conditional ("only if needed"), and changed the record-values steps to read the logs ingestion endpoint from the Data Collection Rule JSON view, with the Data Collection Endpoint as a fallback.
- Clarified the **Azure AI Search** agentic retrieval notes in Challenge 4: minimal effort skips model-based planning, higher effort levels use **triage-chat**, and the Basic tier remains the tested tier.
- Added optional Challenge 4 extensions: the managed **Foundry IQ** resource (preview), **Microsoft-Retriever-1** with knowledge graphs (preview), and **Microsoft-Decision-1.1** as a classifier stretch task.
- Added optional Challenge 5 extensions: the **Toolbox** monitoring dashboard, **Agent controls** compared with the code guard (preview), the remote **Azure DevOps MCP Server**, and notes on the **Foundry CLI (azd ai)**, **Azure SRE Agent** (preview) and **Agent Framework** approval mode.
- Added optional Challenge 6 extensions: multi-turn evaluation and Insights, rubric evaluators and human annotation (preview), external agent registration with **Application Insights**, and cost budgets (preview). Replaced the classic tracing link with the current Microsoft Foundry tracing guide.
- Added a Getting Started note on avoiding personal access tokens in favour of Microsoft Entra tokens. The lab still uses the personal access token.
- Corrected cross-references, the personal access token scope count, a duplicate Workspace ID step, a baseline wording mismatch and a conflicting connection name.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  
  <summary>2026-09-07 - Onboarded</summary>

### Summary of Changes

Performed end-to-end lab testing, with content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

No Validations as it only has prompting in copilot studio.

### Testing Notes

- **Testing Date**: 2026-09-07

### Testing Scope 

Successfully completed end-to-end lab testing. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

</details>