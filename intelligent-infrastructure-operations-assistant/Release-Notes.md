# Agentic InfraOps: Intelligent Infrastructure Operations Assistant

Welcome to the **Agentic InfraOps: Intelligent Infrastructure Operations Assistant** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. Both the standard and SolutionGuides versions were updated. The main themes are the move to the **Responses API** and **Microsoft Foundry** naming, updated VM and model guidance, and new optional observability extensions.

### Infrastructure Changes

N/A

### Content Changes

- Updated Challenge 5 to call agents by name with the **Responses API** (`agent_reference`) and the `azure-ai-projects` SDK, and removed `azure-ai-agents` from the dependency list with a deprecation note.
- Replaced "Azure AI Foundry" and "Foundry Agent SDK" with **Microsoft Foundry** and the `azure-ai-projects` SDK, and moved Additional Resources links to the current Foundry paths.
- Updated VM guidance in Challenge 1: **Standard_B2s_v2** and **Windows Server 2025 Datacenter: Azure Edition** in the standard version, and a retirement note for **Standard_B2s** with a current-generation fallback in the SolutionGuides version.
- Updated model guidance: **gpt-5.4-mini** replaces gpt-5-mini in the SolutionGuides version, and the standard version keeps gpt-5-mini with a retirement note (2027-07-13).
- Replaced the "no built-in hand-off" wording with app-side orchestration and added the **A2A tool** and **Microsoft Agent Framework** as alternatives, with optional extensions for a **Logic Apps** agent action (preview) and **Microsoft-Decision-1.1**.
- Added optional **Azure Monitor** health models in Challenge 2, plus a disk query and DCR and project endpoint copy steps in the standard version.
- Added evaluations and an agent optimizer pass in Challenge 4 (standard version), and optional **Azure Copilot Observability Agent**, **Azure SRE Agent** (preview) and observability skills plugin (preview) notes in Challenges 2 and 6.
- Added optional notes on server-side tracing, MCP tools and keyless Event Grid publishing, plus Foundry role notes.
- Fixed wording and consistency issues: the 15 minute stress test text, condition and subject values, duplicate bullets, credential wording and typos.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
