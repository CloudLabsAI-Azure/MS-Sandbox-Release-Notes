# Discover, Classify & Protect: Securing Sensitive Data with Microsoft Purview​

Welcome to the **Knowledge-Ready Deal Team: Accelerating Pre-Sales with Microsoft IQ​​Discover, Classify & Protect: Securing Sensitive Data with Microsoft Purview** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the move from the compliance portal to the **Microsoft Purview** portal, the renamed **Microsoft Purview Message Encryption**, and new optional extensions for the latest Purview data security features.

### Infrastructure Changes

N/A

### Content Changes

- Changed the compliance portal links to the **Microsoft Purview** portal in Challenges 4 and 5, and updated the steps to open Outlook or Word from the App launcher.
- Renamed Microsoft 365 Message Encryption to **Microsoft Purview Message Encryption** across the overview, Getting Started and Challenge 4. Challenge 4 also now accepts social sign-in or a one-time passcode for the encrypted message portal.
- Updated Challenge 2 with a note on on-demand classification billing (pay-as-you-go or per-user licensing), guidance for the Azure subscription pop-up, and a note that **Content Explorer** can take up to seven days to show results.
- Updated the objectives to review scan results on the **Estimation overview** and **Items for review** tabs, and added a note that the unified classification management experience (preview) may change menu paths.
- Updated Challenge 3 PowerShell guidance: check **Get-AipService** first and run **Enable-AipService** only if the service is disabled, plus shell requirements. Added a note about default sensitivity labels and policies that may already exist.
- Added optional extensions: a service-side auto-labeling policy in simulation mode and a default library label task (preview) in Challenge 3, and an oversharing review with a **DSPM** custom data risk assessment in Challenge 5.
- Added a short "What's New After Ignite 2026" section to the overview covering recurring classification refresh, enhanced built-in sensitive information types and DLP for Copilot.
- Renamed Challenge 5 to "Validate Label Impact for Users". The Challenge 4 test email is now sent without manually selecting Encrypt, so the mail flow rule is proven by itself.
- Fixed typos, folder naming, step numbering and stage count wording across the guide.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-08-31</summary>

## Release Date: 2026-08-31

### Summary of Changes

Onboarded this lab as a new 5 hour, Hack in a Day on which learners use Microsoft Purview to discover where sensitive data lives, close the gaps built-in classifiers miss, and classify and protect that data end to end with sensitivity labels and enforced email encryption. Using Microsoft 365 (SharePoint and OneDrive), Microsoft Purview Information Protection, the Exchange admin center, and everyday Word and Outlook workflows, you design an end-to-end data-security solution that finds sensitive content, labels and protects it, and proves that protection behaves correctly for real users.

### Infrastructure Changes

N/A

### Content Changes

Onboarded the content as per the shared agenda, with five challenges designed to progressively build on one another, and completed the feasibility check.

### Screenshot Changes

N/A

## Validations

No validations have been authored for this lab.

### Testing Notes

- **Testing Date**: 11-09-2026

### Testing Scope

End-to-end feasibility check for all for challenges have been completed, final round of testing has to be done before the delivery.

---
</details>

---
