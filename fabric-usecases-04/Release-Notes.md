# Enterprise Data Quality at Scale with CDC, SCD Type 2, and Automated Quality Gates in Fabric

Welcome to the **Enterprise Data Quality at Scale with CDC, SCD Type 2, and Automated Quality Gates in Fabric** Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.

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

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are **Runtime 2.0** and the Spark connector for Fabric Data Warehouse replacing JDBC, updated **Copy job** CDC wording, and new optional extensions for data quality and recovery.

### Infrastructure Changes

N/A

### Content Changes

- Replaced the JDBC connection string with the **Spark connector for Fabric Data Warehouse** (`synapsesql`) in Challenges 1, 3 and 4. Challenge 3 now loads and stages data with the connector, with the **Runtime 2.0** requirement for writes, and Challenge 4 reads `dim_customer` with `spark.read.synapsesql` for the referential integrity rule. The SQL connection string is kept for the pipeline activity.
- Added **Runtime 2.0** to Getting Started, a step to select it in the workspace Spark settings in Challenge 1, and a line in Challenge 4 to run the notebook on it. The pages mention the announced Runtime 1.3 end of support.
- Renamed **Data pipeline** and **Fabric Pipeline** to **Pipeline** in Challenge 1 and Getting Started.
- Updated the **Copy job** CDC wording in Getting Started, Challenge 2 and the overview. CDC is stated as generally available, the read method uses the label **CDC-based incremental copy**, and the note covers inserts, updates and deletes with Merge (SCD Type 1) as the default update method.
- Added an optional extension in Challenge 4 for a **materialized lake view** with FAIL and WARN data quality rules, while keeping the notebook gate.
- Added notes in Challenge 5 on the **Lakehouse maintenance** activity (VACUUM and OPTIMIZE), the fact that VACUUM can break a shallow clone while CTAS gives a copy that survives it, and **SQL analytics endpoint time travel** (preview).
- Added optional notes in Challenge 6 on **Retry conditions** (preview) and the **Operations Agent** for pipelines (preview), and an optional **SCD Type 2 Copy job** discussion note in Challenge 3. Added one sentence each on **IDENTITY columns** and **COPY INTO** with workspace identity in Challenge 3.
- Removed the CloudLabs authoring section and meta text from Getting Started, and aligned the Challenge 6 title in the sequence with the page title.

## Validations

Validation scripts were not changed in this update. Some validation checks are flagged for review against the updated content.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>
