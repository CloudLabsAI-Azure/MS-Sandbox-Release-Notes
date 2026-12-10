# AI-Powered Data Security & Compliance Agen

Welcome to the **AI-Powered Data Security & Compliance Agen** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are model retirement guidance, current Logic Apps trigger names, least-privilege and lab-shortcut notes, and new optional tasks for **Microsoft-Decision-1.1**, the agent optimizer, **Foundry IQ** and **Microsoft Purview**. Both the advanced and standard versions were updated.

### Infrastructure Changes

N/A

### Content Changes

- Challenge 1: kept **gpt-5-mini** and added a note on its retirement on 2027-07-13. The fallback model is now **gpt-5.4-mini** (retires 2027-09-21), with a reminder to re-test.
- Challenge 1: added a least-privilege note (**Foundry User** to build, **Foundry Agent Consumer** for runtime) and kept **Foundry Owner** for the lab. Added a note that **All networks** and access keys are lab shortcuts, not production practice.
- Challenge 4: renamed the Logic App trigger to **When a resource event occurs** (**Azure Event Grid**) and replaced the **+ New step** wording with the current **Add an action** flow in the standard version.
- Challenge 4: added a stretch note for connecting to **Azure Cosmos DB** with the Logic App system-assigned identity and the **Cosmos DB Built-in Data Contributor** role. The access key stays as the main path.
- Challenges 2 and 3: added optional tasks using **Microsoft-Decision-1.1** to compare choice questions with the agent and to score severity with a low-probability human-review rule.
- Challenge 2: added an optional task for the agent optimizer from the **Optimize** tab, promoting the result as a new version. The standard version also gets an optional structured JSON output task and a **Text PII playground** cross-check.
- Challenge 4: added optional extensions for **Foundry IQ** grounding of the Compliance Advisor (preview) and a Standard logic app that calls Foundry agents on a schedule (preview).
- Challenges 2 and 5: added a **Microsoft Purview** discussion note (preview) and an optional **Purview Data Security** audit demo. The standard version also gets an optional **Cosmos DB Shell** query in Challenge 5.
- Challenge 3 and the overview: updated the orchestration guidance. Connected Agents is not available in the new Agent Service, so the lab points to the A2A tool and **Microsoft Agent Framework**, and notes that Foundry workflows retired on December 1, 2026.
- Fixed leftovers and consistency: removed an unused learning objective, added healthcare and low-risk tests to Challenge 4, aligned risk ID formats to RISK-001, and fixed task numbering and cross-references in the standard version.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-05-26</summary>
  
## Release Date: 2026-05-26

### Summary of Changes

Performed end-to-end lab testing and validations, with major content updates.

### Infrastructure Changes

N/A

### Content Changes

- The guide has also been updated to align with the latest UI for improved clarity and accuracy.

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-05-26

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---
</details>





