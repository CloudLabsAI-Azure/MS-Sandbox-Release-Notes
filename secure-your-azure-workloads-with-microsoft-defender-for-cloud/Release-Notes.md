# Secure Your Azure Workloads with Microsoft Defender for Cloud

Welcome to the **Secure Your Azure Workloads with Microsoft Defender for Cloud** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the new classic secure score wording, new Kubernetes and malware features in **Microsoft Defender for Cloud**, and updated plan management guidance.

### Infrastructure Changes

N/A

### Content Changes

- Renamed "secure score" to **classic secure score** in every challenge, and added a note that the Defender portal shows a different, risk-based **Cloud secure score** that will not match.
- Added a facilitator note to keep the lab subscription on Azure-based plan management, with a warning about the effect on Challenges 1, 3 and 4 and the Defender portal path to check it.
- Replaced the DevOps orientation task in Challenge 4 with a **Kubernetes misconfiguration enforcement** review in Audit mode. Also added a check for the Upgrade Azure Kubernetes Service Version recommendation.
- Added malware items: an optional on-demand malware scan of the storage account in Challenge 3, and malware as an agentless scanning category in Challenge 5.
- Added optional tasks: a Defender portal task with cloud inventory in Challenge 1, an exemption task (preview) done last, opening sample alerts as incidents in the Defender portal, and a **CNAPP Executive Summary** PDF export.
- Added notes on **MCSB v2** (preview, leave Off) and on the TLS 1.2 minimum for Azure Storage since February 3, 2026.
- Added discussion questions on vulnerability shielding and identity-based JIT (preview), and a coach demo note for the **Microsoft Perception Triage Agent**.
- Fixed resource group naming to `ODL-DFC-<DeploymentID>`, a broken overview link, and several success criteria and summary claims.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
