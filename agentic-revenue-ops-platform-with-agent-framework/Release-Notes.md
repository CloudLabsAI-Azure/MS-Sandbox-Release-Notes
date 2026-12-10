# Build an Agentic Revenue-Operations Platform with Microsoft Agent Framework

Welcome to the **Build an Agentic Revenue-Operations Platform with Microsoft Agent Framework** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are model upgrades, the new **Fabric IQ** tool and **Guardrails** in the Foundry portal, and Agent Framework code changes for sessions and tool approval.

### Infrastructure Changes

N/A

### Content Changes

- Replaced retired models: **gpt-5.4-mini** (recommended) or **gpt-5.4-nano** instead of the GPT-4.1 and GPT-4o families in Challenge 1, and **gpt-5.6-terra** instead of o4-mini in Challenge 4. Added retirement schedule notes.
- Replaced the Fabric data agent steps in Challenge 3 with the **Fabric IQ (OneLake Catalog)** tool flow (preview), and added a debrief note about using the semantic model from Copilot and Fabric apps.
- Replaced content filters in Challenge 5 with **Build > Guardrails**: named guardrails assigned to models and agents, four intervention points, and agent guardrail overrides.
- Updated the Agent Framework code in Challenges 4 and 5: **Python 3.11** or later, `create_session()` with saved and restored sessions, `Agent` instead of ChatAgent, and the new tool approval response flow. The final run snippet in Challenge 4 now uses `async def main()`.
- Renamed Azure AI Search to **Foundry IQ (Azure AI Search)** in Challenge 2, and updated portal paths to **Build > Models** and **Build > Agents** in Challenges 1, 3 and 4.
- Added optional extensions, labelled preview where applicable: a knowledge graph, **Microsoft-Retriever-1**, a per-project Foundry IQ resource, **Web IQ**, **FoundryMemoryProvider**, **Content Understanding** agentic mode, **Insights and agent optimizer**, multi-turn evaluation, model router and **Microsoft-Decision-1.1**.
- Aligned the overview and Challenge 2 on curated market signals instead of public web, and attached the knowledge base tool to the Pricing agent in Challenge 4.
- Fixed typos, renamed the analyzer input file, replaced links in Challenges 3 and 5, and replaced the upload step in Challenge 6 with a note that synthetic generation needs no upload.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
