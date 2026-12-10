# Know Your Data: Discover, Classify, and Protect Sensitive Information with Microsoft Purview

Welcome to the **Know Your Data: Discover, Classify, and Protect Sensitive Information with Microsoft Purview** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. All three versions (learner-built, standard and SMB) were updated. The main themes are the renamed **Microsoft Purview portal** and Data explorer labels, new Copilot DLP and default policy behavior, and updated Security Copilot availability.

### Infrastructure Changes

N/A

### Content Changes

- Renamed portal labels and navigation paths to match the current **Microsoft Purview portal**, including **Data Explorer** (formerly Content explorer), the **Data Explorer List viewer** and **Data Explorer Content viewer** role groups, and the Information protection > Policies > Auto-labeling policies path.
- Updated the **Security Copilot** wording to say it is included for eligible **Microsoft 365 E5 and E7** tenants (phased rollout), may be auto-provisioned, and is not required for graded tasks. Added a Getting Started check that it is available.
- Updated the Challenge 2 labeling steps: scope settings for Files and Emails, encryption settings (user access expiry and offline access), the note that auto-labelled documents get encryption but not the watermark, and simulation timing of up to 12 hours.
- Updated the Challenge 3 DLP steps: "Notify users with policy tips", the endpoint DLP activities (**Paste to supported browsers**, **Upload to a restricted cloud service domain**, **Generative AI websites** group), simulation mode, and **Edge for Business** inline DLP as an alternative path.
- Added the **Microsoft Copilot, Copilot Chat, and Copilot Cowork** DLP location with an optional step to block Highly Confidential items, with sensitive information type prompt blocking noted as rolling out or preview.
- Updated Challenge 4 for the unified alert queue (**Alerts (preview)**), the **Risky AI usage** and **Risky Agents (preview)** templates, the HR connector start on the Data connectors page, and **Summarize with Copilot**. Added optional notes on the insider risk triage agent (preview).
- Added optional extensions: **DSPM** posture review, **Data Security Posture Agent** (preview), adaptive scopes (GA), default library labels (preview) and unified classification management (preview). Planned January 2027 items (enhanced SIT types, DLP for local agents) are described as announced only.
- Added timing guidance (Content explorer counts can take up to seven days, and 14 days for SharePoint files) and fixed wording issues such as "Task 1" to "Step 1", consistent SSN type naming and a consistent success criterion.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-08-11</summary>

## Release Date: 2026-08-11

### Summary of Changes

Onboarded this lab as a 6 hour Hack in a Day on Microsoft Purview. Learners act as data security engineers at fictional Zava, discovering sensitive data, classifying it with sensitivity labels and auto-labeling, protecting it with DLP, and detecting insider risk across four challenges. Testing found all four challenges had been written for a pre-seeded tenant, so each was reworked to have learners generate their own evidence. The validation scripts were rebuilt after several were found to pass incorrect work or fail correct work.

### Infrastructure Changes

- Added the Entra directory commands to enable **sensitivity labels for Microsoft 365 groups and sites**, which has no portal equivalent. Without it the Groups & sites controls stay unavailable and Challenge 2 Task 1 cannot be completed.

- Completed the Purview tenant configuration the lab depends on: sensitivity labels created and published, auto-labeling policy in simulation across Exchange, SharePoint and OneDrive, both DLP policies, and the insider risk policy.

- Removed **endpoint DLP blocking** from scope. It needs an onboarded device, which this environment does not provide, so Challenge 3 is now scored on the policy configuration.

- Removed **Microsoft Security Copilot** references, as it is not provisioned in this environment.

- Raised the exhausted **VM runtime limit** with CloudLabs. The lab now needs the VM for one step only and could be made fully browser-based if container labelling is enabled during tenant preparation.

### Content Changes

- Rewrote all four challenge guides so learners create the data they later discover, classify, protect and investigate.

- Corrected the label name in Challenge 2, where the guide instructed learners to apply **Zava Confidential** while the validator grades **Zava Highly Confidential**.

- Stated explicitly how the DLP rule conditions combine in Challenge 3, which as written could never match the content created in Challenge 1.

- Rewrote Challenge 4 around the HR connector dependency, as the departing-user template only raises alerts once a connector supplies a departure date.

- Updated the Spec and Getting Started pages, which still advertised pre-seeded evidence and Security Copilot.

- Rewrote three graded questions that asked for counts from data that does not exist.

- Fixed the typos and grammatical errors identified during lab testing.

### Screenshot Changes

N/A

## Validations

Validations have been authored but are not enabled for this release. The lab is graded on the learner's recorded findings.

Eight grading defects were fixed in the validator scripts this cycle, including checks that passed policies with none of the required logic and one that could never pass a correct rule.

### Testing Notes

- **Testing Date**: 2026-08-10

### Testing Scope

Built all four challenges end to end in the live tenant as the lab account, covering sensitive information type discovery, label creation and publishing, the auto-labeling policy in simulation across all three workloads, both DLP policies with their full rule logic, and the insider risk policy on the correct template. 21 of 22 configuration checks passed. Reviewed all lab instructions against the current Purview portal. A final round of testing on a fresh deployment is required before delivery.

---
</details>

---
