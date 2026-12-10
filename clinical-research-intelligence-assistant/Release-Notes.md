# AI-Powered Clinical Research Intelligence Assistant

Welcome to the **AI-Powered Clinical Research Intelligence Assistant** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the retired playground "Add your data" flow replaced by a **Foundry IQ** knowledge base and agent, the move to **gpt-5.4-mini**, and the rename of Azure AI Search to **Foundry IQ (Azure AI Search)**.

### Infrastructure Changes

N/A

### Content Changes

- Rewrote Challenge 4 to replace the retired playground "Add your data" flow. Learners now use **Build** > **Knowledge** to connect the **Foundry IQ** service, create a knowledge base over the Challenge 3 index, create a prompt agent under **Build** > **Agents**, connect the knowledge base, and test the glioblastoma prompts with citations. The agent connection over MCP is labelled (preview).
- Replaced **gpt-4.1-mini** with **gpt-5.4-mini** in Challenges 2 and 4, with a note to pick the nearest available deployment type or capacity if Global Standard is not available in the region.
- Renamed **Azure AI Search** to **Foundry IQ (Azure AI Search)** in titles, intros, steps, objectives and success criteria across the overview, Getting Started and the challenges. Challenge 3 notes that the endpoint, SDK package names, roles and resource type are unchanged.
- Updated Challenge 3: **Import data (new)** is now **Import data**, the vectorization kind is **Microsoft Foundry**, and authentication uses **System assigned identity**. New steps enable the managed identity on the search service and assign **Foundry Project Manager** on the parent Foundry resource.
- Replaced **Models + Endpoints** > **Deploy base model** with **Build** > **Models** in Challenge 2, and updated the Additional Resources link to **What is Microsoft Foundry**.
- Added optional extensions: knowledge graphs (preview), **Web IQ** health-aware ranking, and a multi-turn evaluation under **Build** > **Evaluations** in Challenge 4. Added optional notes in Challenge 3 on the **Foundry IQ** resource in every new project (preview) and **Serverless** pricing next to Basic.
- Cleaned up Getting Started and the overview by removing manufacturing leftovers, and aligned the overview challenge titles with the page titles. The overview now describes the Foundry-powered agent that Challenge 4 builds.
- Fixed a stray backslash in Challenge 1 and the order of copying the Index Name in Challenge 3.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
