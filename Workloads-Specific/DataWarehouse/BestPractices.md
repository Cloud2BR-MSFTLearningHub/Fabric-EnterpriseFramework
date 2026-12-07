# Data Warehouse - Best Practices Overview

Costa Rica

[![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)
[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2025-07-17

----------

> Ensure that your data warehouse solution is engineered for scalability, resilience, and efficient integration of diverse data sources. Every component (from the core warehouse to mirrored databases) should adhere to strict best practices for structure, documentation, and management, ensuring long-term maintainability and robust disaster recovery.

<details>
<summary><b>List of References</b> (Click to expand)</summary>

- [Ingest data into the Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data)
- [Performance guidelines in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/guidelines-warehouse-performance)

</details>

<details>
<summary><b>Table of Content</b> (Click to expand)</summary>

- [Sample Warehouse Environment](#sample-warehouse-environment)
- [Structured Warehouse Implementation](#structured-warehouse-implementation)
- [Interactive Notebooks for Data Warehousing](#interactive-notebooks-for-data-warehousing)
- [Using Mirroring to Your Benefit](#using-mirroring-to-your-benefit)

</details>

<div align="center">
  <img src="https://github.com/user-attachments/assets/47c01e2a-48aa-4bc5-9a0f-fd2630618687" alt="Centered Image" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

## Sample Warehouse Environment 

> Develop an isolated sample warehouse to prototype, test, and train on the data warehouse structure. This environment mimics the production warehouse architecture but contains a representative subset of data. Its purpose is to validate new queries, ETL routines, and performance tuning while insulating production operations from potential disruptions. You can deploy a sample warehouse using anonymized or synthetic data. For example, use a smaller, mirrored version of the production warehouse structure to experiment with SQL queries, develop new ETL pipelines, or train team members without impacting live data and processes.

<https://github.com/user-attachments/assets/acaecdd1-e81c-4e3a-b14a-db054f700f3e>

## Structured Warehouse Implementation 

> Organize data into well-defined layers (often referred to as Bronze, Silver, and Gold). Layering can support management and governance, but doesn't guarantee performance. Follow [Fabric Warehouse performance guidance](https://learn.microsoft.com/en-us/fabric/data-warehouse/guidelines-warehouse-performance) for table design, statistics and query tuning instead of assuming traditional SQL Server indexing or partitioning features apply.

Create a warehouse solution that segments data as follows:

- Bronze Layer: Ingests raw, untransformed data maintaining source fidelity.
- Silver Layer: Applies data cleansing, validation, and enrichment.
- Gold Layer: Produces analytics-ready data. Choose table design and maintenance based on the Fabric workload, and integrate metadata catalogs and access controls for governance.

> Here is a [reference of a medallion architecture using only Fabric](./Medallion_Architecture/). If you need to handle `complex data transformations and large-scale data processing`, you can use our combined solution of **Fabric + Databricks**. This powerful combination leverages the strengths of both platforms to provide a robust data processing pipeline. This workshop on [Fabric with Databricks for Data Analytics](https://microsoft.github.io/TechExcel-Fabric-with-Databricks-for-Data-Analytics/) offers a comprehensive step-by-step guide on developing Medallion Architecture using Fabric and Databricks. <br/>

| Medallion Architecture using only Fabric | Medallion Architecture Fabric + Databricks | 
| --- | --- | 
|   <img width="550" alt="image" src="https://github.com/user-attachments/assets/b4394d54-9bb0-453b-abf8-cfaaa8e532d2" /> |   <img width="550" alt="image" src="https://github.com/user-attachments/assets/c866098c-ffd1-4438-bc77-565786c91601"> | 

## Interactive Notebooks for Data Warehousing 

> Use interactive notebooks as exploratory and documentation tools for your warehouse operations. These notebooks serve as an effective interface for testing queries, performing data analysis, and capturing transformation logic. Rich markdown annotations, code segmentation, and version control increase collaboration while ensuring reproducibility across the team.

Create notebooks that are segmented into distinct sections:

- Data Loading: Scripts to pull data from the warehouse.
- Data Transformation: Blocks that illustrate cleaning and enrichment steps.
- Analysis & Visualization: SQL queries and charts generated from warehouse data, supplemented with detailed markdown explanations and inline comments to clarify business logic.

## Using Mirroring to Your Benefit

> Fabric database mirroring replicates supported source data to OneLake for analytics, typically with low latency; delays and limitations vary by source. Metadata mirroring references source data via shortcuts rather than copying it. Mirroring is not a backup or disaster recovery solution and does not provide operational database failover. Plan and test source-specific backup and recovery separately. Review the current [mirroring overview](https://learn.microsoft.com/en-us/fabric/mirroring/overview) and [Fabric pricing](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/) for supported sources, availability, allowances and charges.

<div align="center">
  <img src="https://github.com/user-attachments/assets/ed868665-1823-42ff-9cd7-d0ee3310c184" alt="Centered Image" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

| **Mirroring Option**                             |  Details |
|--------------------------------------------------|--------------------|
| **Azure SQL Database and SQL Managed Instance** | Replicate supported source data for analytics; use each source's own backup and failover features for resilience. |
| **Snowflake** | Review database and metadata mirroring options and their source-specific prerequisites. |
| **Azure Cosmos DB and Azure Database for PostgreSQL** | Review supported configurations and source-specific limitations, then monitor replication health and latency. |
| **Other sources** | Consult the [supported source list](https://learn.microsoft.com/en-us/fabric/mirroring/overview#types-of-mirroring); preview status and capabilities differ by source. |

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1459-limegreen" alt="Total views">
  <p>Refresh Date: 2025-10-15</p>
</div>
<!-- END BADGE -->
