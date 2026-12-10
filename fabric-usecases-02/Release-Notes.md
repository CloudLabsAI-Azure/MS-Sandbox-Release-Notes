# Build a Fabric Data Agent to Query Your Lakehouse in Plain English

Welcome to the **Build a Fabric Data Agent to Query Your Lakehouse in Plain English** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are updated Fabric tenant settings and Lakehouse labels, the rename to **Microsoft Copilot**, and new data agent features. Both the high-level and the detailed versions were updated.

### Infrastructure Changes

N/A

### Content Changes

- Updated the Fabric tenant settings in Challenge 1 to the current names, including **Users can use Copilot and other features powered by Azure OpenAI** and **Capacities can be designated as Fabric Copilot capacities**, with the Admin portal and OneLake catalog paths and a one-hour propagation note.
- Updated Lakehouse load labels (**Column header**, **Separator**, `_c0`) and replaced the CTAS hint with a Spark notebook rewrite with explicit casts, since the SQL analytics endpoint is read-only.
- Added a **Capacity overage** row and a note on the 3x overage rate for a throttled F2 in the high-level guide.
- Renamed **Microsoft 365 Copilot** to **Microsoft Copilot** in Challenge 4, with the license prerequisite updated and the preview claim removed.
- Updated the chart steps in Challenge 4 (built-in visuals or a code interpreter plot) and the code interpreter entry points (preview), with a note that built-in visuals do not render in Teams.
- Added notes that model upgrades can change first-pass results, and softened the baseline table to typical, not guaranteed.
- Added optional items: **Build agent with AI** (preview), a preview runtime comparison, `evaluate_data_agent` scoring (preview), the Model Context Protocol block, a feedback review note (preview), and a sensitivity label step with a Purview audit note (preview).
- Added a Fabric IQ and Microsoft IQ placement paragraph, added the Fabric portal URL to the sign-in step, and corrected a pass threshold to at least 8 of 10.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
