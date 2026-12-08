# From Data to Decisions: Building an Intelligent Enterprise with Fabric IQ, Foundry IQ, and Work IQ

Welcome to the **From Data to Decisions: Building an Intelligent Enterprise with Fabric IQ, Foundry IQ, and Work IQ** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

## Release Notes
<details>
  <summary>2026-12-08</summary>

## Release Date: 2026-12-08

### Summary of Changes

The lab guide was updated across Exercises 1–7 to match the current Fabric, Foundry and Copilot Studio experiences. The main change is that Azure AI Search now indexes the Gold data directly from OneLake, which replaces the ADLS Gen2 upload.

### Infrastructure Changes

1. The lab user is assigned the **Foundry User** role on the resource group and the Entra **Fabric Administrator** role through post-deployment scripts.
2. A model-restriction policy limits which models learners can deploy.
3. The ARM template was updated to match the OneLake-based flow; the storage account upgrade is no longer part of the lab.

### Content Changes

1. Exercise 4 indexes the Gold JSON exports from OneLake using the search service's managed identity (Contributor on the workspace). It also adds a **Web** knowledge source to the Foundry IQ knowledge base, and notes the Azure AI Search to **Foundry IQ (Azure AI Search)** rename.
2. Steps were aligned to the current UI: Data preview tabs, **+ Add cell**, Semantic Model **Editing** mode, the new Activator alert flow, the Monitor **Job runs** view (interactive runs show **Stopped**) and the OneLake security roles.
3. Copilot Studio steps were updated to the new experience, with republishing to Teams (**Force newest version**) so the agent serves the latest knowledge. Sign-in now uses the Temporary Access Pass, and the ODL User01/User02 names were corrected.
4. Workspace names now use the DeploymentID inject key throughout, and the scenario text was aligned with what the exercises actually build.
5. Optional **Explore the latest** blocks were added in Exercises 5–7 (Agent status summary, Real-Time hub Rules insights, Guided guardrails setup, OneLake members/data views), with screenshots refreshed and wording polished across the guide.

## Validations

Validations all succeed

### Testing Notes

- **Testing Date**: 2026-12-08

### Testing Scope

Exercises 5–7 were run end to end in a live lab environment, including the Copilot Studio agent answering from Azure AI Search in Teams. Exercises 1–4 were updated and reviewed against the current portal experiences.

---

</details>


<details>
  <summary>2026-11-17</summary>

## Summary of Changes

Improved the workshop labs with clearer instructions, updated workflows, and refreshed screenshots to better reflect the learner experience and current portal interfaces.

## Content and Workflow Updates

- The lab guide instructions have been updated across all exercises to reflect the latest UI changes and added inject keys wherever required.

## Screenshot Updates

### Exercise 1

- Added inject keys for the workspace created and updated the screenshots accordingly.
- Task 1, Step 1 : Screenshot updated as per new UI update.
- Task 2, Step 6 : Screenshot updated as per new UI update.

### Exercise 2

- Added inject keys for the workspace created and updated the screenshots accordingly.
- Task 2, Step 5 : Screenshot updated as per new UI update.

### Exercise 3

- Task 2, Step 1 : Screenshot updated as per new UI update.
- Task 2, Step 4 : Screenshot updated as per new UI update.
- Task 2, Step 5 : Screenshot updated as per new UI update.
- Task 1, Step 6 : Screenshot updated as per new UI update.
- Task 1, Step 8 : Screenshot updated as per new UI update.

### Exercise 4

- Task 1, Step 7 : Screenshot updated as per new UI update.
- Task 3, Step 2 : Screenshot updated as per new UI update.
- Task 4, Step 16 : Screenshot updated as per new UI update.

### Exercise 5

- Task 1, Step 12 : Screenshot updated as per new UI update.
- Task 4, Step 5 : Screenshot updated as per new UI update.
- Task 4 (Flow 3 , Topic 1), Step 8 : Screenshot updated for clarity.

### Exercise 6

- Added inject keys for the workspace created and updated the screenshots accordingly.

### Exercise 7

- Task 1, Step 4 : Screenshot updated as per new UI update.
- Task 2, Step 5 : Screenshot updated as per new UI update.
- Task 2, Step 5 : Screenshot updated as per new UI update.
  

## Testing Notes

- **Testing Date:** 2026-11-17

## Testing Scope

- Reviewed lab sequencing and updated instructions for clarity and consistency.
- Checked that updated and added screenshots align with the corresponding learner steps.


</details>