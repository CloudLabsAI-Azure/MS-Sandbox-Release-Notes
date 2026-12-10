# Visual Assistant with Generative AI (GenAI)

Welcome to the **Visual Assistant with Generative AI (GenAI)** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are replacing the retiring Custom Vision service with **Azure Content Understanding**, a model upgrade to **gpt-5.4-mini**, and the **Microsoft Foundry** rename.

### Infrastructure Changes

N/A

### Content Changes

- Rebuilt the vision part on **Azure Content Understanding**. Challenge 1 creates one **Microsoft Foundry** resource and project, Challenge 2 connects Content Understanding Studio and creates a custom-schema project, Challenge 3 runs and builds the analyzer, and Challenge 4 tests it on new images.
- Replaced the leftover Challenge 4 page with "Test the Defect Analyzer on New Images", which removes the gpt-35-turbo and Vision Studio steps.
- Added a **Custom Vision** retirement note with the September 25, 2028 date and recommended alternatives, and a teaching note on subtle defects.
- Replaced **gpt-4.1-mini** with **gpt-5.4-mini** in the overview and Challenge 5, with a note to pick the nearest option if Global Standard or 20K TPM is unavailable.
- Replaced Models + Endpoints with **Build > Models**, renamed Azure AI Foundry to **Microsoft Foundry**, and added the Foundry project endpoint to the recorded values.
- Added a note on the **Content Understanding** API version 2025-11-01.
- Added optional extensions in Challenge 5: **Microsoft-Decision-1.1**, Foundry evaluations under **Build > Evaluations**, and **Foundry IQ** (preview).
- Fixed the Getting Started sign-in and welcome text, aligned the overview and success criteria with the current pages, and updated resource links.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
