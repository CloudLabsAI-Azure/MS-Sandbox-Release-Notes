# Implement Agent 365 to Observe, Govern, and Secure AI Apps, Copilot and Agents

Welcome to the **Implement Agent 365 to Observe, Govern, and Secure AI Apps, Copilot and Agents** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are **Microsoft Entra Agent ID** now being generally available, the new **Defender** AI agent inventory and **AgentsInfo** queries, renamed **Microsoft Purview** DLP locations, and new licence prerequisites.

### Infrastructure Changes

N/A

### Content Changes

- Added a "Licence Prerequisites" section to Getting Started, the overview and Challenges 4 and 6, covering Conditional Access for agents, ID Protection for agents and Defender security for Copilot Studio agents.
- Updated Entra navigation to **Entra ID** > **Agents** > **Agent identities** and removed the preview labels from the blade names. Replaced the Power Platform admin center Entra Agent ID toggle task with copying the **Entra Agent ID** from Copilot Studio.
- Added a "How Agents Access Resources" section to Challenge 4, updated the sign-in log filters for agent types, and added an optional **ID Protection** risky agents task (preview).
- Updated Challenge 2 with the **Agents without owners** and **Unmanaged agents** cards, new export columns, agent management insights, and a new task for the **Tools Registry**.
- Rewrote Challenge 6 for **Settings** > **Security for AI**, the **Microsoft 365** connector and the **Assets** > **AI agents** inventory. Rewrote all hunting queries against **AgentsInfo**, and added a **BehaviorInfo** query.
- Renamed the DLP location to **Microsoft Copilot, Copilot Chat, and Copilot Cowork** in Challenge 5, and added a web search blocking rule and an unlabelled file protection note (preview).
- Changed Challenge 7 to a pre-run item-level assessment with the 48 hour rule, added **DSPM** **AI observability**, and a verification step for **Restricted Content Discovery**.
- Added audit fields **AgentName**, **AgentId**, **Messages.JailbreakDetected** and **AccessedResources.XPIADetected** to Challenge 8, and removed Security Copilot from its title.
- Fixed typos, outdated Lab and Day references, a role assignment, and Contoso wording.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
