# End-to-End Zero Trust Defence: Detecting and Containing a Supply Chain Attack

Welcome to the **End-to-End Zero Trust Defence: Detecting and Containing a Supply Chain Attack** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the new **Defender for Identity** sensor v3.x activation flow, retired advanced hunting table guidance, the incident cases experience, and new optional agentic security tasks. Both the SMB and the standard versions were updated.

### Infrastructure Changes

N/A

### Content Changes

- Standard version, Challenge 1: reordered the sensor step. The v2.x package steps are removed, the server is onboarded to **Defender for Endpoint** first, and sensor v3.x is activated from **Sensor management** or confirmed if activation was automatic. Added the September 2026 or later cumulative update note.
- Both versions: removed the `AADSignInEventsBeta` hints and replaced them with notes that `EntraIdSignInEvents` depends on the **Entra ID P2** license.
- Standard version: added notes for the incident cases experience (**Cases > Incident**, preview) and changed **Microsoft Defender XDR portal** to **Microsoft Defender portal**. Added the **Default Security Copilot Capacity** check for E5 and E7 tenants.
- SMB version: updated the server licence to **Defender for Endpoint for Servers** or **Defender for Servers Plan 1**, and added the **Incident settings** (preview) and **Scope** wizard steps in Challenge 1. The isolation step now offers **Full isolation** when shown.
- Standard version, Challenge 5: turned the promptbook values into `<VendorAccount>`, `<Device>` and `<IncidentId>` inputs. Challenge 4 clarifies the classic **Secure Score**, and Challenge 1 now lists the commands Challenge 2 expects.
- Added optional **ISOC** case management notes in both versions, and in the standard version optional **Perception**, **Attack Investigation Agent**, **Recon Agent** playbooks and case task steps.
- Added optional Conditional Access policy plan notes (preview) in both versions. The SMB version also adds an optional **PIM** extension (preview), an **Entra Backup and Recovery** mention (preview), an endpoint health dashboard note (preview) and the **Defender deployment tool**.
- Replaced broken links, updated the Tor sign-in URL to the **My Apps** address and removed the **Get-ADUser** expectation in Challenge 2.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
