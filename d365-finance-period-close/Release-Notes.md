# AI-Accelerated Period-End Close: Copilot in D365 Finance

Welcome to the **AI-Accelerated Period-End Close: Copilot in D365 Finance** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are Copilot in Dynamics 365 Finance moving to **Microsoft 365 Copilot** (preview), retired AI features replaced with standard features, and renamed menu paths.

### Infrastructure Changes

N/A

### Content Changes

- Rebuilt Challenge 1 around **Microsoft 365 Copilot** (Dynamics 365 ERP apps agent): list accrual vouchers, then create the June journal with each change reviewed. The FA-2047 depreciation is now a manual judgment step. Added the Copilot switcher explanation and a data check in Getting Started. Copilot steps are labelled preview and sandbox only, with a manual fallback for each.
- Rebuilt Challenge 2 around **Actual vs Budget** exported to Excel and **Finance Agent** variance analysis (preview), with the executive summary saved through **Office in Copilot** (Word). Added the **Financial reporting** add-in to the prerequisites and an optional **ERP Analytics MCP** server task (preview).
- Renamed "AI automatic matching" to **Run matching rules** in Challenge 3 and retitled it "Bank Reconciliation with Matching Rules". Replaced "Generic CSV" with BAI2 or ISO20022, and "Transfer to General Journal" with **Mark as new** or **Generate voucher**. Added automatic matching preview results and an optional **Account Reconciliation Agent** step (preview).
- Replaced the AI cash flow forecast in Challenge 4 with **Calculate cash flow forecasts** and the **Cash overview - current company** workspace, with a note that Finance insights is deprecated. Rebased the late-payment step on aging snapshots and settled invoice history.
- Updated Challenge 4 Teams reminders to use "Post adaptive card and wait for a response", and added optional notes on the **Financial period close workspace** (preview) and **Finance Agent** in Microsoft Copilot chat (preview).
- Unified menu paths, removed Power BI from the overview, and replaced broken Additional Resources links in all four challenges.
- Fixed wording and consistency issues: hint placement, the Challenge 4 success criterion and the due date filter wording.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
