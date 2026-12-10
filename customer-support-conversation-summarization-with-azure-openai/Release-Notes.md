# Customer Support Conversation Summarization with Azure OpenAI

Welcome to the **Customer Support Conversation Summarization with Azure OpenAI** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are renamed services, the move from Language Studio and Speech Studio to the **Microsoft Foundry** portal, a model upgrade, and a prompt-based approach to summarization.

### Infrastructure Changes

N/A

### Content Changes

- Renamed services to **Azure Language** and **Azure Speech in Foundry Tools**, and **Azure OpenAI in Microsoft Foundry Models**, across the overview, Getting Started and the challenges.
- Replaced **Language Studio** and **Speech Studio** with the **Microsoft Foundry** portal.
- Updated Challenge 1 to use one Foundry resource and project and to deploy **gpt-5.4-mini** (retires 2027-09-21), with a warning not to use **gpt-4o** and **gpt-4o-mini** (retire 2027-04-14) and a pointer to the retirement schedule.
- Replaced the separate Language summarization, sentiment and key phrases tasks with one prompt-based JSON task, and added a deprecation note for the Language features. Language is kept as an optional step for PII.
- Updated Challenge 2 to use the Foundry speech-to-text playground and fast transcription with **LLM Speech** enhanced mode and diarization (GA).
- Added optional extensions: the **Content Understanding** `prebuilt-callCenter` fast path (GA), **Conversation PII** (preview) and **Microsoft-Decision-1.1** categories.
- Updated Challenge 3 to use **Foundry evaluations** on a golden dataset, with an optional **Power BI** data app (preview).
- Updated titles, the overview challenge list, the Getting Started heading and the Additional Resources links.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
