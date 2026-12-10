# SMB Security Hackathon: Build, Harden, Protect and Defend Zava Manufacturing

Welcome to the **SMB Security Hackathon: Build, Harden, Protect and Defend Zava Manufacturing** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are retired advanced hunting table guidance, current **Defender for Cloud** and **Purview** DLP wording, and new optional extensions for agentic security and Conditional Access.

### Infrastructure Changes

N/A

### Content Changes

- Prerequisites and Challenge 4-2: removed `AADSignInEventsBeta` from the union query and noted that `EntraIdSignInEvents` needs **Entra ID P2**, which is included in **Defender Suite for Business Premium**.
- Challenge 2-1: updated Step 5 to confirm the subscription shows **Managed** in Azure, with **Foundational CSPM** free for Azure-managed environments and paid **Defender CSPM** for Defender-portal-managed ones. Added a note for a read-only Defender plans page and the **Key Vault** plan.
- Challenges 3-1 and 3-2: changed the expected-result column to "record what you see" and added a note on enhanced sensitive information types from January 2027. Added an optional default library label (preview) on Payroll Records.
- Challenge 3-3: removed the manual **Generative AI Websites** group fallback and now says to wait and refresh. Added discussion items for **Copilot** DLP (preview), local AI agent DLP (announced, January 2027 preview) and **Defender** runtime protection for local AI agents.
- Challenge 4-5: added optional **Perception** Triage Agent, case view (**ISOC**) and **Conditional Access Optimization Agent** extensions. The incident view stays the main path.
- Challenge 2-3: added an optional **Azure Baseline Security Mode** review (preview) and a note that **Defender** posture policies are audit-only while Deny stays in **Azure Policy**.
- Challenges 1-3, 2-2 and 4-4: added an optional Conditional Access policy plans extension (preview), a **PIM** just-in-time VM connectivity note (preview) and a vulnerability shielding discussion note (preview).
- Rewrote tester notes as general guidance, removed an unverified date hint in Challenge 2-1 and let the Challenge 1-1 VM size criterion allow the recorded 2 vCPU alternate.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
