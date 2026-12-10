# Real-Time Operational Intelligence with Microsoft Fabric Real-Time Intelligence

Welcome to the **Real-Time Operational Intelligence with Microsoft Fabric Real-Time Intelligence** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are updated Real-Time Dashboard visuals, the rename to **Fabric Activator**, and new Eventstream destination steps. The Getting Started page was also rewritten to describe this lab.

### Infrastructure Changes

N/A

### Content Changes

- Rebuilt the SLA tile in Challenge 4 as a **KPI** visual in Gauge mode with thresholds and a reference line, and replaced the treemap with a **Bar chart** ordered by lowest stock.
- Updated dashboard time filtering to use the default **Time range** filter with `_startTime` and `_endTime`, and added an optional **Custom visual** (preview) with its paid capacity requirements.
- Renamed "Data Activator" to **Fabric Activator** in Challenge 5, updated alert steps to use **Set alert** on a dashboard tile, and made the native absence of data (heartbeat) condition the main path for rule 2, with a fallback.
- Updated Challenge 2 to describe **Direct ingestion** into the Eventhouse (Save, Publish, then Configure > Get data) and renamed "Custom App" to **Custom endpoint** across Challenges 1 and 5.
- Marked the **Copilot** step as optional on trial capacity, since Copilot in Fabric needs paid F2 or higher, and updated the capacity wording.
- Added notes on business events in Challenge 5 and the retired **Anomaly Detector** item in Challenge 3 (KQL anomaly functions are the supported approach).
- Rewrote Getting Started for the Contoso real-time operations scenario, with the lab file list including `product_categories.csv`, and removed stray text and a broken image line.
- Fixed wording and consistency issues: the filtered branch in the diagram, the `--burst` hint, the generator notebook wording and the CSV loading step.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
