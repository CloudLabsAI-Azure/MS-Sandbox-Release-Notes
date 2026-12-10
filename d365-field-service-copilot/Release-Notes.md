# AI-Powered Work Orders: Copilot in D365 Field Service for Technicians and Dispatchers

Welcome to the **AI-Powered Work Orders: Copilot in D365 Field Service for Technicians and Dispatchers** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are replacing invented or retired settings with the current **Copilot** features in **Dynamics 365 Field Service**, the new **Scheduling Operations Agent** (preview), and a rebuilt mobile and reporting flow.

### Infrastructure Changes

N/A

### Content Changes

- Rebuilt Challenge 1 as "Configure Copilot Work Order Summary": turn on Copilot for work order, configure **Summary Configuration**, and compare default and configured summaries. Removed the incident type suggestion task and the tasks built on the retired side pane chat.
- Rewrote Challenge 2 around the **Scheduling Operations Agent** (preview): setup with security roles, booking status optimization method and **Priority Value**, then goal, scope and plan, a review before apply, and interactive **Suggest schedule**. Replaced the Bing Maps prerequisite with **Connect to Maps** and added a note that the agent uses Copilot Studio credits.
- Rewrote Challenge 3 for the new mobile experience, with the work order summary and the AI-powered work order update (preview), and a note that the side pane chat retires January 1, 2027. Added an optional **Service Agent** step (preview).
- Rebuilt the Challenge 4 flow on the **Microsoft Dataverse** connector with the row modified trigger, and corrected the Completed status code and the **Time To Promised** field.
- Updated Challenge 4 reporting to use Power BI **Get Data** > **Dataverse**, with the table list and **Enable TDS endpoint** note. Added optional inspection template (preview) and Power BI data app (preview) extensions, and noted **Fabric** as an option.
- Added optional read-only **Microsoft Copilot** and **Work IQ** steps, with a licence note.
- Updated Getting Started and the overview with the paid environment requirement, version, credits and settings checks.
- Replaced broken links, unified the Teams channel name and technician count, and corrected the success criterion table count.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
