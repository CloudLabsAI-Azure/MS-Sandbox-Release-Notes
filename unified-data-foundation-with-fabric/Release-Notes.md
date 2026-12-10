# Unified Data Foundation with Fabric

Welcome to the **Unified Data Foundation with Fabric** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content in both the standard and advanced versions to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are **Lakehouse schemas**, **Fabric Runtime 2.0**, the **Azure Maps** visual, and the renamed capacity overage setting.

### Infrastructure Changes

N/A

### Content Changes

- Updated Challenge 1 and Challenge 3 so Lakehouse schemas stay checked and tables land under **Tables > dbo**, with the Challenge 4 check updated in the advanced version.
- Added notes that new workspaces run **Fabric Runtime 2.0** (Spark 4.1, Python 3.13) and to tell the coach if a notebook import fails.
- Replaced the Map visual with the **Azure Maps** visual and a bubble layer in Challenge 6, with a note to ask the coach to confirm the tenant setting.
- Renamed overage protection to **Capacity overage** (kept off) in Getting Started, and added the **Fabric capacity administrator** setting to the F2 create step in the standard version.
- Added the **Direct Lake** type choice to the semantic model step in Challenge 6 of the standard version.
- Added optional extensions: **materialized lake views** with data quality constraints, **Copilot in notebooks** (preview), **MLflow 3** in Fabric, and a **Power BI** custom data app note (preview).
- Replaced the Azure ML SDK v1 link with **MLflow 3** in Fabric, and replaced broken links with the materialized lake views pages.
- Aligned the lakehouse name to `contoso_lakehouse_<DeploymentID>`, titles, intros, headings, success criteria and ML measures across the challenges.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
