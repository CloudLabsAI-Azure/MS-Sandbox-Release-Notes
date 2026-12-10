# Data Analysis with Generative AI (GenAI)

Welcome to the **Data Analysis with Generative AI (GenAI)** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are a model upgrade to **gpt-5.4-mini**, the rename of Azure AI Search to **Foundry IQ**, renamed **Microsoft Foundry** portal labels, and a rebuilt Challenge 4.

### Infrastructure Changes

N/A

### Content Changes

- Rewrote Challenge 4. The "Add your data" playground flow is replaced by a **Foundry IQ** knowledge base over the Challenge 3 index, a prompt agent under **Build > Agents**, and the knowledge base connected as a tool (preview).
- Replaced **gpt-4.1-mini** with **gpt-5.4-mini** across the overview, Challenges 2, 4 and 5, with a note to pick the nearest option if Global Standard or the 20K TPM capacity is unavailable.
- Renamed **Azure AI Search** to **Foundry IQ (Azure AI Search)**, with a note that the endpoint, SDKs, roles and resource type are unchanged.
- Updated Challenge 3. The import flow starts from **Import data** on the search service Overview, the vectorizer kind is **Microsoft Foundry**, and the steps now enable a system-assigned managed identity and assign **Foundry Project Manager**.
- Updated portal labels to **Build > Models** and **Microsoft Foundry portal**, renamed Challenge 2 to Deploy Models in Microsoft Foundry, and aligned objectives with the Foundry resource.
- Listed the .env values in Challenge 5 and told learners where to find the endpoint and keys.
- Added optional items: Serverless pricing, a **Foundry IQ** resource note (preview), knowledge graphs and **Microsoft-Retriever-1** (preview), **Code Interpreter**, and multi-turn evaluation.
- Fixed typos and moved links to the current Microsoft Foundry pages.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
