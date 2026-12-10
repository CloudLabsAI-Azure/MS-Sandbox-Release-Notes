# Azure SRE Agent: Correlated Incident Response Across Customers

Welcome to the **Azure SRE Agent: Correlated Incident Response Across Customers** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are updated Azure SRE Agent billing wording, a newer API version, a new agent deletion path, and optional notes for the latest preview features.

### Infrastructure Changes

N/A

### Content Changes

- Removed the per-model unit multipliers and the "a third of the agent units" claim in Challenge 1. The text now explains metered per-model token rates and links to **Pricing and billing**.
- Updated the API version to **2026-07-01** and removed the preview API caveat in the CLI steps.
- Made **Settings > General > Delete agent** in the SRE Agent portal the primary cleanup path in Challenge 4, kept the resource group delete as the alternative, and added an optional `az sre agent delete` command.
- Updated the role assignment check so **Monitoring Contributor** at subscription scope, and possibly on the resource group, is recorded as service-created.
- Updated the Quickstart steps to use **Add resources** on the Azure resources card, and noted that Azure Monitor may already show as connected.
- Added optional notes: **Entra Agent ID** setup and the Agent 365 registry (preview), an `az sre managed-resource list` check (preview), the **Azure Monitor** health model, a global Deny for write CLI commands, and Teams integration with an agent identity Activity Log filter (preview).
- Added an Azure CLI 2.75.0 and **Microsoft.ManagedIdentity** note in Getting Started.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
