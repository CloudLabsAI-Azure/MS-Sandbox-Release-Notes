# AI-Accelerated SOC: Phishing Triage, Threat Hunting, and Custom Promptbooks with Defender XDR and Security Copilot​

Welcome to the **AI-Accelerated SOC: Phishing Triage, Threat Hunting, and Custom Promptbooks with Defender XDR and Security Copilot​** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the move of threat intelligence into **Microsoft Defender**, the removal of an outdated add-in step, **Security Copilot** inclusion for E5 and E7, and new optional **Perception** and **Triage Agent** tasks.

### Infrastructure Changes

N/A

### Content Changes

- Overview: replaced the MDTI line with **Threat intelligence in Microsoft Defender** (**Overview** and **Intel explorer**). Added optional **Intel explorer** notes in Challenges 1 and 3, and described **Cases** as part of **ISOC** in the Defender portal.
- Challenge 1: removed the add-in deployment step from the setup script, renumbered the verify step and removed the add-in lines from verification.
- Getting Started and Challenge 1: explained that E5 and E7 include **Default Security Copilot Capacity**, covering both capacity models, and made the first-run wizard tolerant of auto-provisioned tenants.
- Getting Started and Challenge 1: added the agents-first homepage note (**All history > New session**) and an optional **Defender Chat** note (preview). The standalone portal stays the main path.
- Challenge 1: updated the false-positive scenario to **Microsoft Entra Connect Sync**.
- Challenge 2: added optional Step 7 for **Perception** and **Investigate attack**, marked optional because **Perception** may not be set up in lab tenants.
- Challenge 3: added an optional **Detect emerging threats** step (preview).
- Challenge 5: replaced the Phishing Triage Agent link with **Triage Agent in Microsoft Defender** and added an optional extension. Learners confirm the **Auto-Resolve** rule is off before reporting.
- Housekeeping fixes in Challenges 1 to 4: removed leftover task comments, clarified the isolation note, and aligned objectives and success criteria with the steps.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-08-05</summary>

## Release Date: 2026-08-05

### Summary of Changes

Onboarded this lab as a new 5-6 hour, L300 Hack in a Day on Microsoft Security Copilot and Microsoft Defender XDR. Learners act as Security Operations Analysts at fictional Zava Financial Services, where alert fatigue and manual investigations slow the SOC down. Across five challenges, they investigate a simulated multi-stage attack, use AI-assisted KQL threat hunting, build a reusable SOC investigation promptbook, and configure an AI-powered Phishing Triage Agent to automate repetitive investigations.

### Infrastructure Changes

N/A

### Content Changes

Onboarded the content as per the shared agenda, with five challenges designed to progressively build on one another, and completed the feasibility check.

### Screenshot Changes

N/A

## Validations

No validations have been authored for this lab.

### Testing Notes

- **Testing Date**: 05-08-2026

### Testing Scope

End-to-end feasibility check for all five challenges have been completed, final round of testing has to be done before the delivery

---
</details>

---
