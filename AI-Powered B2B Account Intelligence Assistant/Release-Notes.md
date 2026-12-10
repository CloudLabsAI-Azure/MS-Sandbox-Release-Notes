# AI-Powered B2B Account Intelligence Assistant

Welcome to the **AI-Powered B2B Account Intelligence Assistant** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

## Overview
This page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the rename of Azure AI Search to **Foundry IQ (Azure AI Search)**, updated vectorization and authentication steps in Challenge 3, and new optional extensions. Both the step-by-step and high-level versions were updated.

### Infrastructure Changes

N/A

### Content Changes

- Renamed **Azure AI Search** to **Foundry IQ (Azure AI Search)** on first mention per page, and **Foundry IQ** after that, across the overview, Getting Started and all challenges. The Challenge 3 title, objectives, steps and success criteria were updated to match.
- Reworked Challenge 3: the vectorization kind is now **Microsoft Foundry**, authentication uses **System assigned identity**, and a new step enables the search service managed identity and assigns **Foundry Project Manager** on the Foundry resource. The high-level version also assigns **Storage Blob Data Reader** on the storage account. An API key remains as a fallback note.
- Changed the Challenge 3 region guidance to pick a region that supports agentic retrieval, with the region support link.
- Reworked Challenge 4: replaced **Chat Playground** with the **Model playground**, aligned **Save as agent** with the portal wording, and explained the difference between classic search (index) and agentic retrieval (knowledge base). Success criteria now read "Foundry IQ knowledge base connected to the agent", and the agent instructions tell it to use the knowledge base and cite sources.
- Added optional steps in Challenge 4 for **Web search** (Web IQ) and a multi-turn evaluation, plus a note that playground evaluations are billed by default. The step-by-step version also selects the **gpt-5.6-terra** deployment as the knowledge base model and suggests comparing low and medium retrieval reasoning effort.
- Added optional notes labelled preview for knowledge graphs and **Microsoft-Retriever-1** (Challenge 4), the built-in **Foundry IQ** resource (Challenge 3), and **Salesforce in Copilot** with Data 360 federation (Challenge 5, high-level version). Added a note on the **Serverless** tier in Challenge 3.
- Added a **Microsoft IQ** paragraph and a short "Build or buy" note on the **Dynamics 365 Sales** plugin in the overview.
- Updated resource links to the current Microsoft Foundry playgrounds, **What is Microsoft Foundry** and **What is Foundry IQ** pages, and replaced a broken RAG link in the step-by-step version.
- Fixed informal and broken sentences, renamed the final Azure portal bullet in Getting Started, and renamed the Foundry IQ entry in the Challenge 5 environment list.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-09-11</summary>

## Release Date: 2026-09-11

### Summary of Changes

Upgraded the AI models to current-generation equivalents, adjusted the app code for compatibility, added a parallel high-level (goal-oriented) version of the lab, and performed end-to-end lab testing and validation. Updated with the new UI screenshots of the Environment tab UI changes in the Getting Started page.

### Infrastructure Changes

Deployed model changed from `gpt-4.1-mini` to `gpt-5.6-terra` (current-generation reasoning model), and Embedding model changed from `text-embedding-ada-002` to `text-embedding-3-small`.

### Content Changes

- Updated with the new UI screenshots of the Environment tab UI changes in the Getting Started page.
- Added a parallel high-level version of the full lab (overview, getting-started, challenges 1–5, masterdoc.json, media) with goal-oriented, challenge-style instructions in place of click-by-click steps — same resources, models, and validation as the original.

### Validations

Validations are good. Challenge 5 validation is not working.

### Testing Notes

- **Testing Date**: 2026-09-11

### Testing Scope

Successfully completed end-to-end lab testing and validation. Challenge 5 validation is not working properly. 

</details>

-----

<details>
  <summary>2026-05-25</summary>

## Release Date: 2026-05-25

### Summary of Changes

Performed end-to-end lab testing and validations. Updated with the new UI screenshots of the Environment tab UI changes in the Getting Started page.

### Infrastructure Changes

N/A

### Content Changes

- Updated with the new UI screenshots of the Environment tab UI changes in the Getting Started page.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-05-25

### Testing Scope

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes.

</details>
