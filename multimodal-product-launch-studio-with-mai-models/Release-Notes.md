# Multimodal Product Launch Studio with MAI Models

Welcome to the **Multimodal Product Launch Studio with MAI Models** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are a model upgrade to **gpt-5.4-mini**, the current **Microsoft Foundry** portal paths and environment variables, and updated tracing and agent-to-agent steps.

### Infrastructure Changes

N/A

### Content Changes

- Replaced **gpt-4.1** with **gpt-5.4-mini** and renamed the deployment to `chat-launch`. The portal path is now **Build > Catalog > Model Catalog**.
- Replaced `FOUNDRY_CONNECTION_STRING` with `FOUNDRY_PROJECT_ENDPOINT` and `FOUNDRY_MODEL`, and added Entra sign-in with `az login`.
- Updated tracing to use `APPLICATIONINSIGHTS_CONNECTION_STRING` and **Traces > Connect** instead of an OTLP endpoint. The platform is now registered as an external agent and traces are viewed under the agent.
- Updated Challenge 4 to enable incoming **A2A** through the documented PATCH call, with an Entra token, the A2A-Version header and the **Foundry Agent Consumer** role. Renamed the product to **Microsoft Foundry** and updated links.
- Added optional items in Challenge 3: **MAI-Image-2.7**, fal video models and **MAI-Voice-2.1** (preview), the web search tool for grounding, and a **Foundry IQ** knowledge base for brand guidelines.
- Added optional items in Challenges 4 to 6: **Microsoft-Decision-1.1**, Foundry evaluators with a rubric evaluator (preview), an `azd ai eval --fail-on` gate (preview), a hosted agent deploy with `azd ai agent`, and a local Azure SQL Database container note (preview).
- Made the quality gate wording accurate, added checkpoint recovery to success criteria, and aligned objectives with the tasks.
- Fixed typos, a task cross-reference and an incomplete note, and removed a commented-out script block.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
