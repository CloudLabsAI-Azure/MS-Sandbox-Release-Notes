# Build a Governed AI Data Product on Microsoft Fabric

Welcome to the **Build a Governed AI Data Product on Microsoft Fabric** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the new **Fabric IQ** ontology experience, natural-language ontology rules, the **Agent 365** observability flow, and the current **Foundry** tool connection steps.

### Infrastructure Changes

N/A

### Content Changes

- Challenge 3: moved the whole challenge to the new ontology experience (**+ Add** menu, **Explorer**, **Configure** page), with a note that the old experience retires on January 31, 2027. Relationship types, **Bind data** steps and secondary sources were updated.
- Challenge 3: replaced the Activator rule tables with natural-language rules created with **Home > + Add > Rule**, and replaced the graph step with **Home > Manage > Graph** (**Materialize**). The ontology agent step now asks a question and compares it with the SQL check.
- Challenge 3: renamed the tenant settings to **Users can create ontology (preview) items** and **Users can create Fabric items**. Added optional notes on `list_ontology_rules` and an operations agent (preview).
- Challenge 5: replaced the data agent governance step with the **Agent 365** observability flow, covering the tenant setting, license, roles, **Agents > All agents**, **Purview** and **Defender** queries. Added notes on newly created agents and data residency.
- Challenge 5: connected the data agent through **Build > Tools > Connect a tool > Fabric IQ**, and updated the Python sample to `get_openai_client(agent_name=...)` without `extra_body`. Added a background mode hint (preview).
- Challenge 5: reworded the **Foundry IQ** and **Fabric IQ** guidance, added an optional ontology grounding extension (preview), an optional **Microsoft Copilot** and Fabric apps extension, an MCP server governance discussion (preview), and a second-user step to test the Bronze boundary.
- Challenge 4: noted that an ontology can act as an MCP server, as an optional stretch (preview).
- Challenge 2: added `ai_analyze_sentiment`, pinned **Runtime 1.3** with a **Runtime 2.0** note, and noted that AI functions default to **gpt-5-mini**.
- Challenge 1: added a hint about primary keys on exposed tables and corrected the `_by_pk` note.
- Fixed a renamed staging table, challenge references, success criteria and authoring leftovers.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
