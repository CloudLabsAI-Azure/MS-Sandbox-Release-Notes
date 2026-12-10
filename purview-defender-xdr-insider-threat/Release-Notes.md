# Purview and Defender XDR Insider Threat Investigation

Welcome to the **Purview and Defender XDR Insider Threat Investigation** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the current **HR connector** and **Insider Risk Management** settings, a rebuilt **Data Security Investigations** challenge, corrected advanced hunting queries and updated Microsoft Graph code.

### Infrastructure Changes

N/A

### Content Changes

- Challenge 5: added the `Prefer: include-unknown-enum-members` header to the alerts function, which now follows `@odata.nextLink`. Replaced `category` with `categories` (a list) in the parsing code, report lines, objectives and success criteria.
- Challenge 1: rewrote the **HR connector** steps (**Settings > Data connectors > My connectors > Add connector > HR**, preview). Data is uploaded with the sample script and checked with **Download log**. Added the HR connector app registration prerequisite and the firewall note.
- Challenge 1: moved the data collection window to **Settings > Insider Risk Management > Policy timeframes**, and rewrote the indicators step around the real indicators and risk score boosters.
- Challenge 2: removed the severity threshold step, described data sharing as a single on or off setting, and noted that email exfiltration events are not carried into the **Defender** incident. Challenge 3 verifies email with `EmailEvents`.
- Challenge 3: accepted both `UsbDriveMounted` and `UsbDriveMount`, fixed the drive path regex, and added an optional `DataSecurityEvents` query.
- Challenge 4: rebuilt around **Data Security Investigations**, created from the **IRM** case or the **Defender** incident, with a **Query builder**, audit search, categorization, risk examination and AI search. Added the pay-as-you-go prerequisite and an optional local agent DLP discussion (announced).
- Challenge 2: added optional steps for the **Data Security Triage Agent** (preview), the unified alert queue (preview) and **Activity Explorer** content preview (preview), with a note that an uncategorized alert is expected.
- Challenge 3 and Getting Started: named **ISOC** as the SOC surface, added an optional **Perception** step, and updated the **Security Copilot** inclusion note for E5.
- Replaced **Microsoft Purview compliance portal** with **Microsoft Purview portal** across the pages and removed custodian and eDiscovery wording.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
