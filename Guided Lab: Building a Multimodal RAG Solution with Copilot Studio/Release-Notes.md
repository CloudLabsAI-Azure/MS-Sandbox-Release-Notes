
# Building a Multimodal RAG Solution with Copilot Studio

Welcome to the **Building a Multimodal RAG Solution with Copilot Studio** release notes. On this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, and other relevant changes for the lab.

## Overview

This Page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:

- Testing dates
- Descriptions of changes to lab infrastructure
- Updates to content or documentation
- Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team. Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes


<details>
  <summary>2026-12-11</summary>

## Release Date: 2026-12-11

### Summary of Changes

- Updated the lab for Microsoft Ignite 2026 with a new multimodal feature: gpt-5.2 now writes text descriptions of the diagrams and figures in the documents during indexing, so the Copilot Studio agent can answer questions about them.

- Updated the lab guide to the current Microsoft Foundry, Foundry IQ and Copilot Studio UI.

### Infrastructure Changes

- NA

### Content Changes

- **Getting Started:** the Power Platform environment is now created as a Trial environment, since Developer environments are retired. The overview now mentions the gpt-5.4, gpt-5.2 and text-embedding-ada-002 models.

- **Exercise 1:** added a "Multimodal RAG in this lab" section and steps to switch to the ODL_User environment. Fixed a step that showed a raw tag instead of the learner's DID.

- **Exercise 2:** updated to the Foundry IQ knowledge base flow. Learners upgrade the Azure OpenAI resource to Microsoft Foundry and create a knowledge base with an Azure Blob Storage knowledge source using the Standard content extraction mode. Added steps to deploy gpt-5.2 and select it as the knowledge source's chat completions model, a check of the index and the image descriptions in Search explorer, and a note on running the indexer again if it fails.

- **Exercise 3:** updated the Copilot Studio steps to the new UI and added a question about a diagram in the documents.

- **Exercise 4:** added a validation note and rewrote the lab summary.

- Renamed Azure AI Search to Foundry IQ (Azure AI Search) across the guide.

### Screenshot Update

- Retook the screenshots where the Microsoft Foundry, Azure portal or Copilot Studio UI had changed.

- Added new screenshots for the gpt-5.2 deployment steps and replaced the knowledge source screenshot.

- Removed the unused screenshots.

### Testing Notes

- **Testing Date**: 2026-12-11

### Testing Scope

- Conducted end-to-end testing of the lab environment. The lab guide was updated with few screenshots and improvements to ensure better clarity and user experience

- Checked that the updated lab guide renders correctly on all pages in the CloudLabs guide pane.

</details>

<details>
  <summary>2026-05-04</summary>

## Release Date: 2026-05-04

### Summary of Changes 

-  Updated the lab guide for improved clarity and accuracy, enhancing the overall user experience.

### Infrastructure Changes

- NA

### Content Changes

- Refined a few instructions to improve clarity and enhance the overall user experience.

- All instructions have been verified to match the existing lab flow, and no new instructions were added.

### Screenshot Update

- All screenshots have been validated to align with the latest UI, with no additional screenshots introduced.
  
### Testing Notes

- **Testing Date**: 2026-05-04

### Testing Scope 

- Conducted end-to-end testing of the lab environment. The lab guide was updated with few screenshots and minor improvements to ensure better clarity and user experience

</details>
