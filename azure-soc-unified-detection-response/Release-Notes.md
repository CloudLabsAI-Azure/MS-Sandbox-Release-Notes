# Building an Azure SOC: Unified Detection and Automated Response

Welcome to the **Building an Azure SOC: Unified Detection and Automated Response** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the move of Microsoft Sentinel into the Defender portal, license and eligibility notes, and new optional automation and detection stretches.

### Infrastructure Changes

N/A

### Content Changes

- Added two paths in Challenge 1 for creating the workspace. Path A creates it from the **Defender portal** under **SIEM workspaces**. Path B keeps the classic flow, with a note that Sentinel in the Azure portal is unsupported after March 31, 2027.
- Added a license and eligibility note (**Defender Suite**, **Microsoft 365 E5 or E7**, and **Microsoft Entra ID P2**) and the unified security operations framing to Getting Started and the overview.
- Added a hint to choose **Classic connectors - Microsoft Sentinel** in the connector selector in Challenge 1, and an optional **Overview** tab step (preview).
- Added an optional **Generated playbook** task in Challenge 3, a note on **Standard** versus **Enhanced** automation rules, and optional **case tasks** in Challenges 3 and 4.
- Added optional stretches in Challenge 2: compare with the **Detection Authoring Agent**, and rebuild the rule on SigninLogs with a 5 minute custom frequency.
- Added an optional audit search for the automation rule creation record in Challenge 4, labelled preview.
- Reworded "within minutes" claims in the overview and Challenge 4 to match the rule's hourly run.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
