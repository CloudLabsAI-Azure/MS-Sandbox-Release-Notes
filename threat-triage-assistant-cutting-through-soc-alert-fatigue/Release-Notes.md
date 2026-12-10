# Threat Triage Assistant: Cutting Through SOC Alert Fatigue

Welcome to the **Threat Triage Assistant: Cutting Through SOC Alert Fatigue** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are corrected KQL queries for **Microsoft Sentinel** and **Microsoft Defender**, the new Sentinel **ISOC** experience, and new optional notes on automation and triage features.

### Infrastructure Changes

N/A

### Content Changes

- Updated the Challenge 2 queries by removing event ID 4672 and every `Description` condition from the **SecurityIncident** queries, with notes on why.
- Updated the Challenge 4 queries to fall back to the unsuffixed `RuleName` and `Account` column names with `column_ifexists`.
- Added a note in Challenge 1 on why the lab uses analytics rules instead of the recommended custom detections, and a note about the **Data & Connectors** overview tab (preview).
- Added an **ISOC** paragraph to Getting Started, with the opt-in date and a note on preview retention and SIEM breadth, plus a note that ISOC tenants show **Analytics** and **Automation** as top-level menu items.
- Added Challenge 3 bullets for **Playbook Generator**, standard versus enhanced automation rules, and the **Defender SOC** connector (preview).
- Added a Challenge 2 discussion on the **Triage Agent** and why the lab keeps manual KQL triage.
- Added Challenge 4 notes on ISOC retention and cost for the SOC report, comparing KQL exclusion with Defender alert tuning, and an audit log note for automation rules (preview).

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
