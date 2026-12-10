# Call Center data analysis using Azure AI services and Azure OpenAI

Welcome to the **Call Center data analysis using Azure AI services and Azure OpenAI** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are renamed products (**Microsoft Foundry**, **Foundry Tools**), updated portal paths and labels, and the replacement of the retiring prompt flow Compare note. Both the standard and advanced versions were updated.

### Infrastructure Changes

N/A

### Content Changes

- Renamed **Azure AI Foundry** to **Microsoft Foundry** and **Azure AI services** to **Foundry Tools** across the overview, Getting Started and the challenges. The advanced version uses **Azure Speech (Foundry Tools)**, with a note that the resource type is still Microsoft.CognitiveServices/accounts.
- Replaced the prompt flow Compare note in Challenge 4 with Foundry evaluations (**Build** > **Evaluations**) and, in the standard version, the model playground compare for up to three models. Both state the April 20, 2027 prompt flow retirement.
- Updated Challenges 1 and 4 in the standard version to the **Build** > **Models** path, renamed **Chat Playground** to **model playground**, and kept the **New Foundry** toggle only as a fallback note.
- Made the model text neutral so it refers to the model deployment from the lab parameters, and added a note in the advanced version to check the Speech Submit Transcription Job api-version (versions 3.0, 3.2-preview.1 and 3.2-preview.2 retired March 31, 2026; 2025-10-15 is the latest GA).
- Changed **Query editor (Preview)** to **Query editor**, recommended Entra authentication, and updated the Challenge 5 export step to **Download data as** > **CSV** in the standard version. Added a note in the advanced version that anonymous blob access is prohibited by default and must be turned on for the lab only, and that Speech Studio does not support the Foundry resource type.
- Added optional extensions: fast transcription with Speech REST API 2025-10-15 (Challenge 2), **Microsoft-Decision-1.1** for Prompt B and Foundry evaluations with a golden dataset (Challenges 4 and 5), **Foundry IQ (Azure AI Search)** next to the keyword search (Challenge 5, standard version), and a **Power BI data app** (preview) in Challenge 6.
- Added further optional extensions in the advanced version: **Agentic Workflow (preview)** in Challenge 3, the Content Understanding **prebuilt-callCenter** analyzer on Call_apply_loan.wav in Challenge 4, and Copilot over the semantic model in Challenge 6 for tenants with Microsoft 365 Copilot.
- Restored missing steps in the advanced version: the manual transcription job review in Challenge 2 and the publish, credentials, dashboard and refresh steps in Challenge 6, with matching success criteria. Added a second keyword query (pharmacy) in Challenge 5.
- Fixed small issues: the number of rows, the **Deployment-id** inject key, the first-detection wait text, a link to the managed identity Learn page, and aligned the Getting Started title with the overview title.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-09-10</summary>

## Release Date: 2026-09-10

### Summary of Changes

Corrected the lab guide to match the current deployment assets and Azure portal experience: fixed the ARM template file name and parameter label used in Challenge 1, switched the sample audio file referenced across Challenges 4 and 5. Replaced the Getting Started screenshots affected by the Environment tab UI changes.

### Infrastructure Changes

No infrastructure changes. The lab now references the renamed deployment template `azuredeploy-01.json` (previously `azuredeploy-logicapp.json`).

### Content Changes

- **Getting Started:** Sign-in step now instructs learners to enter a **Temporary Access Pass** instead of a password; refreshed the `gs-leave-2.png` and `gs-leave-3.png` screenshots for the updated Environment tab UI.
- **Challenge 1:** Updated the custom template file name and deployment parameter label; added a note pointing learners to the Environment tab for any additional values; model verification now routes through the **Microsoft Foundry portal > Model deployments**, with a note on turning off the new Foundry experience toggle when the portal opens on the project creation screen instead of the existing resource.
- **Challenge 3:** Minor formatting fix in the Logic App run history steps.
- **Challenge 4:** Replaced references to `bad_review.wav` with `Call_apply_loan.wav` in the transcript review step and the SQL comparison query.
- **Challenge 5:** Replaced `bad_review` with `Call_apply_loan` in the row-validation steps and the `SELECT Summary` query.
- **Challenge 6:** Power BI report save step now uses **File > Save As** instead of **File > Save**.

### Validations

Challenge 5 validation is not working, will look into that in next cycle, except all validations are working fine.

### Testing Notes

- **Testing Date**: 2026-09-10

### Testing Scope

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes.

</details>