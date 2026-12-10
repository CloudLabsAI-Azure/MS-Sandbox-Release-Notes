# AI-Powered Network Diagnostics & Optimization Assistant

Welcome to the **AI-Powered Network Diagnostics & Optimization Assistant** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are a model upgrade to **gpt-5.4-mini**, the retired "Add your data" flow replaced by a **Foundry IQ** knowledge base and agent, and renamed portal labels.

### Infrastructure Changes

N/A

### Content Changes

- Rewrote Challenge 4: the playground **Add your data** flow was replaced by Build > Knowledge, a **Foundry IQ** knowledge base over the Challenge 3 index, and a prompt agent under Build > Agents. The agent connection is labelled (preview).
- Replaced **gpt-4.1-mini** with **gpt-5.4-mini** (GA, retires 2027-09-21) in Challenges 2 and 4, with a region and capacity fallback note and a link to the model retirement schedule.
- Renamed "Azure AI Search" to **Foundry IQ (Azure AI Search)** across the overview, Getting Started and the challenges.
- Updated Challenge 3 to the current **Import data** wizard order (Azure Blob Storage, then RAG), a **Microsoft Foundry** vectorizer with system assigned identity, and steps to enable the search service identity and assign **Foundry Project Manager**.
- Replaced **Models + Endpoints** with Build > Models, added a **New Foundry** toggle reminder in Getting Started, and updated Learn links to Microsoft Foundry and Foundry IQ pages.
- Added optional extensions: knowledge graphs (preview), per-project Foundry IQ resource (preview), **Microsoft-Retriever-1** (preview), multi-turn evaluation, **Web IQ Weather**, **Microsoft-Decision-1.1** triage in Challenge 5, and serverless pricing for search.
- Fixed leftover manufacturing wording in Getting Started and several naming and cross-reference issues (index name copy step and code-files naming).

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
