# Building Intelligent AI Agents with Microsoft Foundry

Welcome to the **Building Intelligent AI Agents with Microsoft Foundry** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content in both versions to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the rename of Azure AI Search to Foundry IQ, new server-side tracing in the Foundry portal, the Web Search tool replacing the Bing-based flow, and notes about the upcoming Phi-4-reasoning retirement.

### Infrastructure Changes

N/A

### Content Changes

- Renamed Azure AI Search to **Foundry IQ (Azure AI Search)** in the overview and Challenges 1 to 4, including headings, steps and success criteria. A note explains that endpoints, SDK packages and role names still say Search.
- Added a retirement note (2027-01-17) for **Phi-4-reasoning** in Challenge 1, with notes in Challenges 2 and 3 to use the replacement deployment name. One version names **gpt-5.4-mini** as an example replacement.
- Rewrote tracing in Challenge 5 around **Build > Agents > Traces**: connect **Application Insights**, assign **Log Analytics Reader**, rerun a Challenge 4 agent, and review traces, spans and the conversation view.
- Added **Web Search tool** content. One version adds an optional extension to compare health citations with **Web IQ**. The other rewrites the Challenge 4 section for the Web Search tool, marks the Bing resource as optional in Challenge 1, and adds a note that PHI must not be sent in queries.
- Added optional extensions: **Foundry IQ knowledge base** (preview), a knowledge graph and **Microsoft-Retriever-1** (preview), multi-turn evaluation, the **agent optimizer**, and **Microsoft-Decision-1.1**.
- Replaced DeepSeek-R1 and Azure AI Inference wording with **DeepSeek-V4-Flash** and the OpenAI client from the project, and replaced threads and runs wording with conversations and responses in one version.
- Updated the overview and Challenge 1 for the Foundry resource and project, the **Foundry User** role, and **Microsoft Agent Framework** as the successor to Semantic Kernel.
- Replaced dead Additional Resources links with current Microsoft Learn pages, and fixed typos and success criteria across the challenges.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-09-30</summary>
  
## Release Date: 2026-09-30

### Summary of Changes

Performed end-to-end lab testing and validations. Resolved the codebase issues identified during testing by deploying the updated codebase, removed the agent cleanup steps from the lab guide, and added inline validations.

### Infrastructure Changes

- Deployed the updated workshop codebase to resolve the issues identified during testing, including package version conflicts in the observability (OpenTelemetry tracing) setup, embeddings client authentication, and environment variable loading in the notebooks.

- Reviewed the ODL and template configurations.

### Content Changes

- Removed the agent and resource cleanup steps from Challenges 3, 4, and 5, so the agents created during the lab remain available for validation.

- Added inline validations for the **Azure AI Search** service, **Grounding with Bing Search** resource, and **Foundry project** (Challenge 1), **HealthTipsAgent** (Challenge 3), **health-search-agent** and **fitness-agent-search** (Challenge 4), and the **Application Insights** resource (Challenge 5).

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-09-30

### Testing Scope 

Successfully completed end-to-end lab testing and validation across all five challenges. Verified the updated codebase, the agent creation flows, and the newly added inline validations. Reviewed the ODL and template configurations, and thoroughly reviewed all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes.

---
</details>

<details>
  <summary>2026-08-19</summary>
  
## Release Date: 2026-08-19

### Summary of Changes

Updated the lab to align with the current Microsoft Foundry experience. The retired AI Hub + Project architecture has been replaced with the unified Foundry resource, all model deployments have been refreshed to the latest models, and the environment configuration and tracing setup have been reworked accordingly.

### Infrastructure Changes

- Replaced the **Azure AI Hub + separate Foundry Project** creation flow with a single **Foundry resource** that provisions a default project, as the Hub-based path is no longer available.

- Updated the GPT model from **GPT-4.1** to **GPT-5.5**.

- Updated the DeepSeek model from **DeepSeek-R1** to **DeepSeek-V4-Flash**.

- Updated the Phi model from **Phi-4** to **Phi-4-reasoning**, and applied the 50K TPM rate limit to this deployment.

- Added steps to enable the **system-assigned managed identity** on the Azure AI Search resource, and to assign the **Cognitive Services OpenAI User** role on the Foundry resource to both the ODL user and the Search service identity.

- Added **Application Insights** provisioning from the Azure portal for tracing, replacing the retired *Tracing > Create new* option in the Foundry portal.

### Content Changes

- Updated the lab guide content based on the infrastructure change and testing feedback.

- Fixed the typos and grammatical errors identified during lab testing.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-08-19

### Testing Scope 

Successfully completed end-to-end lab testing and validation across all five challenges. Verified the unified Foundry resource creation, all four model deployments (GPT-5.5, text-embedding-3-large, DeepSeek-V4-Flash, and Phi-4-reasoning), the AI Search and Bing grounding connections, role assignments, the updated `.env` configuration, the Foundry Agent RAG flow, and Application Insights tracing. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes.

</details>