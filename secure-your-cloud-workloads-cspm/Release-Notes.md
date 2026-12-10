# Secure Your Cloud Workloads: CSPM with Microsoft Defender for Cloud

Welcome to the **Secure Your Cloud Workloads: CSPM with Microsoft Defender for Cloud** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. All three versions (the exercise-based, SMB and use case versions) were updated. The main themes are Defender portal integration and plan management, the two secure scores, retired or changed recommendations, and updated Security Copilot availability.

### Infrastructure Changes

N/A

### Content Changes

- Added **Defender portal** coverage: **Cloud secure score** captured alongside the classic score at each checkpoint, an **Exposure Management** attack path view with choke points, and plan management notes labelled preview (**Define Cloud Security plans**, the "Managed in" check).
- Updated **Security Copilot** wording for **Microsoft 365 E5 and E7** inclusion, with a check that it is provisioned and the fallback prompts kept.
- Replaced retired or changed items: the MFA recommendation became "more than one owner on subscriptions", TLS 1.0 and Key Vault soft delete workload items were replaced, and the "Switch to classic view" step was removed in favor of **Group by title** with individual recommendations.
- Updated server protection steps: **Defender for Servers Plan 2** is enabled earlier for JIT, EDR remediation uses the **Fix** option, expected **MDE.Windows** and **MDE.Linux** extensions are listed, and out-of-support wording for Windows Server 2016 and Ubuntu 18.04 was added.
- Added Key Vault guidance for Azure RBAC vaults (Azure CLI 2.90.0 or later), automatic MDE offboarding notes, and email notification settings for both alerts and attack paths.
- Added optional extensions: **CNAPP Executive Summary** and Cloud Posture reports, **CIEM** and serverless checks, the **Posture Prioritization Agent** (preview), **Microsoft Perception** and Recon Agent playbooks (preview), new server security experience (preview), exemptions (preview) and **MCSB v2** (preview). Vulnerability shielding and AI Readiness Initiatives are discussion notes only.
- Fixed wording and consistency issues: titles, identity edge descriptions, the architecture diagram, JIT step order, and Challenge 3 intro wording.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
