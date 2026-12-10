# Agentic Supply Chain Resilience: Supplier Risk Intelligence Agent

Welcome to the **Agentic Supply Chain Resilience: Supplier Risk Intelligence Agent** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the retired Bing Search API replaced by **Web IQ**, new Copilot Studio trigger and harness steps, and updated Dynamics 365 connector names.

### Infrastructure Changes

N/A

### Content Changes

- Replaced the retired **Bing Search API v7** with the **Web IQ News Search API** in the overview, Getting Started and Challenge 2, including the HTTP request, Parse JSON schema and secret key handling. Added the **Copilot Studio Web Search** option as a low-code alternative.
- Updated the **HTTP** action wording: it is premium, so a premium Power Automate entitlement is now a prerequisite.
- Renamed the connector to **Fin & Ops Apps (Dynamics 365)** and its actions, and updated Challenges 3 and 4 to use **Purchase order headers V2** and **lines V2**.
- Updated Challenge 3 to use the standard harness, a **Recurrence** event trigger on the agent Overview page, and agent flow tools, replacing the custom endpoint flow. Added the **Microsoft Copilot harness** as an optional stretch.
- Updated Challenge 5 with the **Azure Maps** visual, a Fabric or Premium capacity prerequisite for **Export to File**, and pinning tiles through the **PowerBI.com** integration in Dynamics 365.
- Added optional extensions: **Dynamics 365 ERP MCP server** (preview), **Supply risk assessment** OTIF as an on-time source, the **ERP apps plugin** in Copilot Cowork, **Procurement Agent** (preview), and **Power BI** data app write-back (preview).
- Fixed the keyword expression, the number of flows, and replaced dead links in Challenges 1 to 4 and Getting Started.

## Validations

No changes to the validations in this update.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
