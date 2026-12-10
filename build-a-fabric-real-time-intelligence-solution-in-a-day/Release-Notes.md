# Build A Fabric Real-Time Intelligence Solution in a Day

Welcome to the **Build A Fabric Real-Time Intelligence Solution in a Day** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the rename to **Fabric Activator**, **Live refresh** for dashboards, and a retired anomaly feature replaced with KQL functions.

### Infrastructure Changes

N/A

### Content Changes

- Renamed "Data Activator (Reflex)" and "Data Activator" to **Fabric Activator** across the overview, Getting Started and the challenge, and updated its resource link.
- Replaced "Auto-refresh (Continuous)" with **Live refresh**: confirm it under Manage > Refresh settings, set the Refresh rate limit and Fallback refresh interval, and check the per-visual last-refresh timestamp.
- Replaced the anomaly detector task with a Gold KQL function using `series_decompose_anomalies()` and an Activator alert, with a note not to use the retired **Anomaly Detector** item (no new items from December 1, 2026).
- Updated dashboard tasks: the CTR task now uses a **KPI** visual with a target and conditional formatting, and alerts are created both on the stream in **WebEventsStream_ES** and from a dashboard tile, with a comparison. Real-Time Dashboard is noted as GA.
- Added a Challenge 1 note that tables cannot be renamed and data cannot be deleted, truncated or purged while **OneLake Availability** is on.
- Added optional preview extensions: building two tiles with **Copilot**, joining a products Delta table as reference data in the Eventstream, workspace monitoring, and a **Fabric Maps** tile.
- Added a "Next steps" paragraph on **Fabric IQ**, ontology (preview), the operations agent, the data agent and MCP (preview), with capacity requirements noted.
- Changed "Leverage your Azure environment" to "Fabric environment" and replaced three outdated links (Eventhouse, Eventstream and KQL Reference).

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
