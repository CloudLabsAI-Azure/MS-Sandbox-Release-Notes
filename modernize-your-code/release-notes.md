# Modernize your Code

Welcome to the **Modernize your Code** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the move from the retired connected agents and classic agent IDs to prompt agents in **Microsoft Foundry**, a model upgrade to **gpt-5.4-mini**, and an updated code sample.

### Infrastructure Changes

- Updated the sample app in `codefiles` to use **AIProjectClient** and the **Responses API** with `agent_reference`, replacing the **azure-ai-agents** library.
- Changed the environment keys in `.env.example` to agent names and updated `requirements.txt` to match.

### Content Changes

- Replaced the **Default Agent** and `asst_` agent IDs with prompt agents under **Build** > **Agents**, identified by name and version, in Challenges 2, 3 and 4.
- Removed the connected agents tasks from Challenges 3 and 4, and replaced the portal workflows in Challenge 4 with a code-orchestrated pipeline, with a retirement note. The stop rule is now defined in code (stop when `valid=false`).
- Replaced **gpt-4.1** and **gpt-4.1-mini** with **gpt-5.4-mini** in Challenge 1 and the overview, with a deprecation note.
- Updated Challenge 1 portal paths to **Build** > **Catalog** > **Model Catalog** and **Build** > **Models**, renamed **Azure AI Owner** to **Foundry Owner**, and changed the hub wording to the **Foundry resource** and its project.
- Updated Challenge 5 to match the new app code and removed the Container Apps and Azure Container Registry criteria.
- Added optional extensions: **Agent Framework** SequentialBuilder in Challenge 4, a local **Azure SQL Database** container (preview) in Challenge 3, and a **Cosmos DB** Shell note in Challenge 5.
- Added mentions of **Copilot in SSMA for Oracle** and **Azure Catalyst** to the overview, and marked retry and scale as production considerations.
- Fixed typos, the Challenge reference, success criteria and dead links.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-03-04</summary>
  
## Release Date: 2026-03-04

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-03-04

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---

