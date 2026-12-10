# Create and Publish Power BI Dashboards & Reports

Welcome to the **Create and Publish Power BI Dashboards & Reports** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the retirement of Q&A in favour of Copilot, the **Azure Maps** visual replacing the Map visuals, and updated mobile, dashboard and sharing guidance.

### Infrastructure Changes

N/A

### Content Changes

- Replaced the deprecated Q&A experience in Challenge 3 with **Explore Natural Language Analytics with Copilot**, using the Copilot pane in the report (needs F2 or higher, or P1 or higher capacity). **Microsoft Copilot (Fabric IQ, preview)** is the fallback for Pro-only labs. Questions, success criteria, outcomes and conclusion were updated.
- Replaced Q&A settings with **Prepare the Semantic Model for Copilot** (clear names, descriptions and synonyms), and added a note that standalone Power BI Copilot and app Copilot retire on January 15, 2027.
- Replaced the Map and Filled Map setup with the **Azure Maps** visual and the admin setting **Users can use the Azure Maps visual**.
- Rewrote the mobile task around **Auto-create** in Mobile layout view, with a phone layout check, and removed tablet and responsive claims.
- Updated dashboard testing to cover filters, slicers, drill-down and cross-filtering in the report, and stated that dashboards cannot be filtered or sliced. Alerts are limited to gauge, KPI and card tiles.
- Replaced the marketplace with **AppSource visuals**, added a style preset to the branding task, and added an org app with an Executives audience to the sharing task.
- Added optional steps: **From Insight to Action** with Power BI Desktop for Apps (preview) and a Microsoft Copilot revenue question.
- Corrected the workspace image step, separated drill-through from drill-down, removed Power Platform tools from the stack, aligned the overview with the challenge page, and removed a broken training link.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
