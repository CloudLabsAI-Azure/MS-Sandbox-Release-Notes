# Intelligent Document Processing

Welcome to the **Intelligent Document Processing** Readme.md . In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the unified Studio for **Azure Document Intelligence in Foundry Tools**, private storage replacing anonymous access, and a new Power BI Desktop install path. Both the standard and the advanced versions were updated.

### Infrastructure Changes

N/A

### Content Changes

- Renamed the service to **Azure Document Intelligence in Foundry Tools** on first mention, with a line that it is part of Foundry Tools alongside **Content Understanding**.
- Replaced the hard-coded Studio URL with the unified Studio and the invoice analyzer, with the classic Studio as the fallback. Steps now describe the outcome and accept either the Studio or the Foundry portal playground.
- Reversed the anonymous access step in Challenge 4. Blob anonymous access stays disabled and the container is set to Private, with success criteria and verification updated and an optional **Storage Blob Data Reader** hint.
- Replaced the Chocolatey install with the Microsoft Store or Download Center for **Power BI Desktop**.
- Added **Organizational account** as the preferred sign-in in Challenge 5, with the account key as the fallback.
- Fixed the Power Query expansion for the current JSON shape (`valueCurrency > amount`, `valueString`, `valueDate`) and added a confidence threshold rule and a date check update in the standard version.
- Added optional items: a **Content Understanding** invoice analyzer comparison, agentic mode and the CLI (preview), normalised dates and numbers, and a Power BI custom data app (preview, advanced version).
- Added an F0 page and size limit note, a step to copy the key and endpoint, a 2,000 page limit note, and corrected VM naming and section placement.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-03-04</summary>
  
## Release Date: 2026-02-26

### Summary of Changes

Performed end-to-end lab testing and validations, with no major content updates.

### Infrastructure Changes

N/A

### Content Changes

N/A

## Validations

Validations are good.

### Testing Notes

- **Testing Date**: 2026-02-26

### Testing Scope 

Successfully completed end-to-end lab testing and validation. Thoroughly reviewed and validated all lab instructions, ensuring they are accurate, up to date, and aligned with the latest changes. 

---

