# Running an SME on AI: Copilot in Business Central for Sales, Inventory, and Finance

Welcome to the **Running an SME on AI: Copilot in Business Central for Sales, Inventory, and Finance** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The guide is now pinned to **Business Central** online version 29, and the main themes are prompt-driven Copilot features, the current forecasting and bank reconciliation experiences, and updated period-end steps.

### Infrastructure Changes

N/A

### Content Changes

- Challenge 1: rewrote **Suggest sales lines** as prompt-driven (preview, English only) with the **Confidence** column, and moved the discount check to the line price or **Microsoft Copilot in Business Central** (preview), opened from the **Copilot** button in the header.
- Challenge 2 and the overview: renamed the topic to **AI Marketing Text**, replaced the keyword comparison with an attributes comparison, used the real action names (**Create draft**, **Suggest marketing text**, **Generate**, **Regenerate**, **Keep it**) and verified results in the **Marketing Text** FactBox.
- Challenge 3: rewrote the bank reconciliation step around **Copilot > Post difference to G/L account**. Kept **Match Automatically** as a teaching step, and teams record auto-matched and Copilot matched counts.
- Challenge 4: rebuilt around the **Sales and Inventory Forecast** extension and the **Inventory Forecasting** Power BI report, and replaced the Planning Worksheet with the **Requisition Worksheet**. Added an optional **Payables Agent** task (draft only, no posting).
- Challenge 5: explained the navigator lists **Advanced APIs**, **Standard APIs v2.0** and **Web services (legacy)**. Added an optional **Power BI** data app extension (preview) and reworded the Power BI Pro or Premium Per User requirement.
- Challenge 6: replaced the Assisted Setup close wizard with a close checklist built from the official period-end tasks. Months are now locked with **Allow Posting From/To**, with a warning not to run **Close Year**. Prompts were changed to questions the read-only Copilot can answer.
- Getting Started: replaced the **Feature Management** check with the **Copilot & agent capabilities** page. Added seed data guidance for items without marketing text and for replenishment setup.
- Challenge 1: added an optional **Sales Order Agent** stretch with a shared mailbox set up by the facilitator.
- Replaced or removed broken documentation links across Challenges 1 to 6 and shortened a repeated caveat in the overview.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
