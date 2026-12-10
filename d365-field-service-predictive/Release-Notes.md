# Predictive Field Service: IoT-Triggered Work Orders and Copilot Studio Technician Guide

Welcome to the **Predictive Field Service: IoT-Triggered Work Orders and Copilot Studio Technician Guide** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are a simpler IoT Hub to Event Grid routing flow, corrected Dynamics 365 Field Service data values, and a rewritten Challenge 3 around the **Scheduling Operations Agent** (preview).

### Infrastructure Changes

N/A

### Content Changes

- Updated IoT Hub routing in Challenges 1 and 2: dropped the custom Event Grid endpoint step, changed the routing query to use `$body`, documented the **Event Grid** payload envelope, and added the route **Test** feature and content type requirements for the simulator.
- Updated the Power Automate flow in Challenge 2: the trigger is now **When a resource event occurs**, with new bindings for Priority, Service Account, Incident Type and Work Order Type, a `guid()` work order number, and corrected status codes.
- Rewrote Challenge 3 around the **Scheduling Operations Agent** (preview): requirement characteristics, priority values, booking status optimization methods, a custom goal, and a plan with **Apply automatically**. Added version, role, credit and map prerequisites.
- Updated Challenge 4 to publish to **Teams** and **Microsoft Copilot**, with the prompt node or **AI Builder** prompt action, the standard harness, and an optional **Service Agent** (preview) comparison.
- Updated Challenge 5 with a **Dataverse** trigger replacing the deprecated one, corrected DAX, and the Power BI embedded system dashboard path.
- Added optional extensions: **Fabric Eventstream** route, **Power BI** data app (preview), Copilot questions over the semantic model, **Enhanced characteristics** (preview), and **Microsoft-Decision-1.1**.
- Aligned PDF names, device-to-asset mapping, telemetry interval, **IoTEventLog** fields and prerequisites, and removed outdated links and references.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
