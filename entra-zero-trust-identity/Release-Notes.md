# Zero Trust Identity Foundations: Securing AI Transformation with Microsoft Entra

Welcome to the **Zero Trust Identity Foundations: Securing AI Transformation with Microsoft Entra** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are renamed Microsoft Entra portal labels, updated passkey and agent identity guidance, and new optional extensions for recent Entra features.

### Infrastructure Changes

N/A

### Content Changes

- Updated Challenge 1 passkey steps with the passkey profile opt-in and **Allow self-service set up**, changed the **Authentication strengths** path, and made the **Security Copilot** step conditional on the E5 or E7 rollout.
- Updated portal paths: **Identity Governance** to **ID Governance** in the PIM paths, and **Monitoring** to **Monitoring & health** in diagnostic settings and sign-in logs.
- Updated Challenge 2 to use **Log Analytics Contributor** instead of Reader, with a `SigninLogs | take 10` test query, and added a note on targeting all resources.
- Updated Challenge 3 so the Tor test uses **pilotuser03**, added an optional step to confirm user compromise on **pilotuser02**, and a note on the Medium and High baseline.
- Updated Challenge 4 so agents run under their own agent identity, replacing the PIM session wording. Added an MFA gap comparison with phased rollout plans, and optional steps for authentication context on Global Administrator activation and **Backup and Recovery**.
- Added optional extensions: a Conditional Access policy plan (preview), dynamic groups (preview), identity verification (preview) and passkey registration campaigns.
- Added a **Microsoft Entra** AI readiness link in the Additional Resources of Challenge 1.
- Fixed the Getting Started table (Security Copilot row, pilot admin account row), the overview policy row, and the Challenge 3 step wording and results.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
