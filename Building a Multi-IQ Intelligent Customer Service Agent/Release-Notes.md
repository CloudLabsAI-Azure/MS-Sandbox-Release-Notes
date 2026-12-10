# Building a Multi-IQ Intelligent Customer Service Agent

Welcome to the **Building a Multi-IQ Intelligent Customer Service Agent​​** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the rename of Azure AI Search to **Foundry IQ**, private storage replacing anonymous blob access, and updated Copilot Studio harness, tool and Node.js guidance. The standard version, the advanced version and the Microsoft IQ Developer Track version were all updated.

### Infrastructure Changes

N/A

### Content Changes

- Renamed **Azure AI Search** to **Foundry IQ (Azure AI Search)** on first use and **Foundry IQ** after that, across the overview, getting started and all challenges. Product labels that still say Azure AI Search, such as the Copilot Studio knowledge option, were left as they are.
- Replaced anonymous and public blob access with a private container, using managed identity (**Storage Blob Data Reader**) or a connection string. The anonymous-access steps were removed.
- Updated the **Azure Functions** challenges. The advanced version now uses the Node.js v4 programming model (`app.http`), and the runtime is **Node.js 24 LTS** (with a fallback to 22 LTS in the standard version). The function base URL now comes from the Default domain on the Function App Overview.
- Updated the Copilot Studio steps. The lab now creates a standard harness agent through **Other ways to build** or the classic experience, notes the harness options, and marks the REST API tool feature as preview. The agent flow tile and the Tools page labels were updated.
- Added **gpt-5.4-mini** as the fallback if **gpt-5-mini** cannot be deployed in a new subscription, and noted the gpt-5-mini retirement date.
- Rebuilt the Microsoft IQ Developer Track on the current surfaces. The knowledge base and retrieve endpoint on the search service replace the old knowledge REST calls, token scope and roles were updated, and the **Work IQ** and **Fabric IQ** tools replace the People API and Graph path. Agent 365 steps now use the Microsoft 365 admin center Agents Overview and Registry, and Application Insights telemetry replaces custom OpenTelemetry.
- Added a Microsoft IQ overview (Foundry IQ, Fabric IQ, Work IQ and Agent 365) and optional extensions, including **Fabric IQ**, **Work IQ**, **Microsoft-Decision-1.1**, a multi-turn evaluation, and an Agent 365 registry check. Preview items are labelled "(preview)".
- Fixed step numbering, wording and link problems, replaced outdated links, and corrected the overview and repository tree.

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

In this hack, the learners will build a multi-IQ intelligent customer service agent that unifies grounded policy knowledge, real-time business context, and expert escalation routing into a single, orchestrated experience for customer service teams. Leveraging Microsoft Foundry, Azure AI Search, Azure Functions, and Microsoft Copilot Studio (with Dataverse and Power Automate), plus mock APIs simulating Fabric IQ, Work IQ, and Agent 365-style behaviors, you'll design an end-to-end solution that delivers evidence-backed answers to policy questions, enriches responses with operational context, and intelligently escalates issues to the right internal experts.

### Infrastructure Changes

N/A

### Content Changes

Onboarded the content as per the shared agenda, with six challenges designed to progressively build on one another, and completed the feasibility check.

### Screenshot Changes

N/A

## Validations

No validations have been authored for this lab.

### Testing Notes

- **Testing Date**: 21-08-2026

### Testing Scope

End-to-end feasibility check for all for challenges have been completed, final round of testing has to be done before the delivery.

---
</details>

---
