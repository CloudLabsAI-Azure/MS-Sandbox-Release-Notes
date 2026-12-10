# Zero Trust Landing Zone: Segmentation and Conditional Access by Design​

Welcome to the **Zero Trust Landing Zone: Segmentation and Conditional Access by Design​​** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. All three versions (the SMB, SMB 2 and standard versions) were updated. The main themes are updated VM sizes and images, **Azure Bastion Developer** replacing public RDP, renamed **Conditional Access** portal labels, and new optional extensions.

### Infrastructure Changes

N/A

### Content Changes

- Replaced **Standard_B2s** with **Standard_B2s_v2** in Challenge 1 of all three versions, and changed the image to **Windows Server 2025 Datacenter** (with fallbacks) in the SMB 2 and standard versions.
- Added notes on private subnets and default outbound access being off, including NAT gateway as an option and expected activation warnings on the private VM.
- Moved to **Azure Bastion Developer** for connecting to vm-web in the SMB and standard versions (no public IP, no open RDP), and added it as an optional step in the SMB 2 version.
- Updated Conditional Access labels: **Network (formerly Locations)**, **Monitoring & health**, **Target resource** in What If, and consistent identity picker wording. Test sign-ins now use a non-admin app because of mandatory MFA on admin portals.
- Updated storage steps for **Public network access** and the **Private endpoints** tab, and added the optional **network security perimeter** (GA) step with Transition then Enforced mode.
- Added optional **Conditional Access policy plans** (preview), **Entra Backup and Recovery** (GA) view steps, a **Key Vault** RBAC step and a **PIM** My Access note (preview), plus a one-line note on Backup and Recovery Premium (preview). In the standard version, CA01 is now switched from report-only to On with a real MFA prompt check.
- Renamed the policy CA03 to CA02 in the SMB and SMB 2 versions, and fixed wording issues such as the Azure portal sign-in line, Additional Resources link text and the "no scripting required" claim.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-08-21</summary>

## Release Date: 2026-08-21

### Summary of Changes

Onboarded this lab as a new 3–4 hour, L200 Hack in a Day on Microsoft Azure and Microsoft Entra ID. Learners act as Cloud Security Engineers at fictional Zava Financial Services, where flat networks, public service exposure, and location-based access create security risks. Across four challenges, they build network segmentation, secure Azure Key Vault with private endpoints, and implement Conditional Access policies for MFA and location-based access.

### Infrastructure Changes

N/A

### Content Changes

Onboarded the content as per the shared agenda, with four challenges designed to progressively build on one another, and completed the feasibility check.

### Screenshot Changes

N/A

## Validations

No validations have been authored for this lab.

### Testing Notes

- **Testing Date**: 21-08-2026

### Testing Scope

End-to-end feasibility check for all for challenges have been completed, final round of testing has to be done before the delivery

---
</details>

---
