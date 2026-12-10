# Developing a Custom Retrieval-Augmented Generation (RAG) Application Using Azure Microsoft Foundry

Welcome to the **Developing a Custom Retrieval-Augmented Generation (RAG) Application Using Azure Microsoft Foundry** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the retired AI Hub and classic SDK replaced by the **Microsoft Foundry** resource and **azure-ai-projects** 2.x, updated tracing steps, and the rename of Azure AI Search to **Foundry IQ (Azure AI Search)**. Both the standard and the "-s" versions were updated.

### Infrastructure Changes

N/A

### Content Changes

- Replaced the **AI Hub** flow in Challenge 1 of the "-s" version with a **Microsoft Foundry** resource with project management enabled and a default project, and added a step to copy the Project endpoint. Updated the model to **gpt-5-mini** at 20K TPM Global Standard, and Challenge 1 success criteria in both versions now say **Build** > **Models**.
- Renamed **Azure AI Search** to **Foundry IQ (Azure AI Search)** in the overview and challenges of both versions, with a note that the Azure portal resource is still the search service.
- Replaced **Management Center** with **Manage** > **Project details** > **Connected resources** > **Add connection** in the "-s" Challenge 2, preferring Microsoft Entra ID authentication with an API key fallback.
- Updated the SDK steps: the project connection string is now the Project endpoint, `azure-ai-projects==1.0.0b5` is replaced by `azure-ai-projects` 2.x, and the retired `azure-ai-inference` is replaced by the `openai` package. The standard Challenges 3 and 4 code snippets now use `openai_client` calls.
- Rewrote the tracing steps in Challenges 4 and 5 for the new portal: connect Application Insights under **Build** > **Agents** > **Traces** > **Connect**, view traces under **Traces**, and filter on Success = True. Client-side GenAI instrumentation is labelled preview. Added a **Log Analytics Reader** note, an external agent registration note, and a **Foundry Toolkit** local tracing tip.
- Added optional extensions: a comparison with a **Foundry IQ** knowledge base under **Build** > **Knowledge**, **Microsoft Retriever 1** (preview), knowledge graphs (preview), the **Foundry IQ** resource in every new project (preview), and **Serverless** pricing for the search service.
- Added an optional evaluation section in the standard Challenge 5 with the **builtin.groundedness** and **builtin.retrieval** evaluators, plus a note on **Insights** and multi-turn evaluation, with rubric evaluators labelled preview.
- Replaced old Additional Resources links with current Microsoft Foundry pages, fixed the "-s" working directory path and JumpVM name (now LabVM), and fixed a typo.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-08-18</summary>
  
## Release Date: 2026-08-18

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-08-18

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

</details>

<details>
  <summary>2026-03-10</summary>
  
## Release Date: 2026-03-10

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-03-10

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---

