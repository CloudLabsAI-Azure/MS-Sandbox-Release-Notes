# Intelligent Content Processing

Welcome to the **Intelligent Content Processing** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content in both versions to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are model upgrades to **gpt-5.4-mini**, renamed Foundry portal paths, retired features replaced, and new **Content Understanding** options.

### Infrastructure Changes

N/A

### Content Changes

- Replaced the retired **gpt-4.1**, **gpt-4.1-mini** and **gpt-4o-mini** models with **gpt-5.4-mini**, with **Global Standard** deployments and retirement schedule notes.
- Updated portal navigation to **Build > Agents** and **Build > Models**, renamed the role to **Foundry Owner**, and replaced the agent ID step with saving agent names and versions.
- Rewrote the pipeline challenge: **Connected Agents** is not available in the new **Foundry Agent Service**, and workflows are retired, so the chain now runs in a **Microsoft Agent Framework** sequential workflow, with hand-off tests run agent by agent.
- Renamed Document Intelligence to **Azure Document Intelligence in Foundry Tools**, added notes on the unified Studio with **Content Understanding**, and dropped General Document in favour of **Layout**.
- Added optional extensions: **Content Understanding** analyzers with per-field confidence, a classifier comparison (preview), agentic mode (preview), **Foundry IQ** knowledge source (preview), a package for Agent Framework (preview), structured outputs, **Microsoft-Decision-1.1**, and **Cosmos DB Shell** with the AI-assisted data modeler (preview).
- Added an overview note on when to use Content Understanding or Document Intelligence versus LLM extraction, which has no built-in confidence.
- Aligned resource names, folder paths and sample file names across Challenges 1, 4 and 5, fixed typos and field names, and replaced dead links.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-02-22</summary>
  
## Release Date: 2026-02-22

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-02-22

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---





