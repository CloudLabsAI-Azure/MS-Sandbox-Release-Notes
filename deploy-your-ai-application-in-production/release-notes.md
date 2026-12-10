# Deploy your AI Application in Production

Welcome to the **Deploy your AI Application in Production** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. Both the standard and advanced versions were updated. The main themes are the OpenAI v1 API pattern, model updates to **gpt-5.4-mini**, renamed **Microsoft Foundry** links and roles, and updated Azure security notes.

### Infrastructure Changes

N/A

### Content Changes

- Replaced the dated api-version and **AzureOpenAI** client with the **v1 API** pattern in Challenges 3 to 5. The `OpenAIApiVersion` secret was removed (in the advanced version, replaced by `OpenAIBaseUrl`), and the test script now uses `OpenAI(base_url=...)`.
- Changed the token scope to `https://ai.azure.com/.default` using `get_bearer_token_provider`, and standardized the endpoint format on `.openai.azure.com`.
- Updated model guidance in Challenge 1: **gpt-5.4-mini** and **gpt-5.4-nano** replace the old fallback (standard version) or are offered as the fallback (advanced version, which keeps **gpt-5-mini** with its 2027-07-13 retirement note), with a region and quota check first.
- Turned the custom domain task in Challenge 1 into a read-only verification of `customSubDomainName`.
- Updated Learn links to the current **Microsoft Foundry** paths and labels, and replaced the private link and network security link in Challenge 2.
- Added Azure notes: Azure CLI 2.90.0 or later for Key Vault, RBAC as the default for new vaults (advanced version), the VM public IP as the explicit outbound path, and renamed Foundry roles with the Foundry User role GUID.
- Added optional stretches: multi-turn evaluation, diagnostics and **Azure Monitor** health models, a Responses API call, and discussion notes on **PIM** (preview) and **Agent Grid** (preview).
- Fixed typos and clarified the Hack-vm and JumpVM naming in Getting Started, and aligned the Challenge 2 success criterion.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-03-05</summary>
  
## Release Date: 2026-03-05

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-03-05

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>




