# Data Pipelines: Security \& Governance

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2025-05-08

------------------------------------------

> `Data Pipeline` in Microsoft Fabric is a `workflow orchestration tool` that enables users to design, schedule, and manage
> complex data workflows across various services and environments. It supports activities like `Copy Jobs`, `Data Flows`, `Notebook executions`, and
> `Spark jobs`, allowing seamless integration between `OneLake`, `Data Warehouses`, `Lakehouses`, and external sources.
> Data Pipelines are ideal for `ETL/ELT automation, data transformation, and end-to-end data integration`, providing a scalable and visual interface for building reliable and repeatable data processes.

<details>
<summary><b>List of References</b> (Click to expand)</summary>

- [Concept: Data pipeline Runs](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-runs)
- [Quickstart: Move and transform data with dataflows and data pipelines](https://learn.microsoft.com/en-us/fabric/data-factory/transform-data)
- [Ingest data into your Warehouse using data pipelines](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-pipelines)

</details>

> [!NOTE]  
> Workspace roles and item permissions are different access paths. Check the [Fabric sharing model](https://learn.microsoft.com/en-us/fabric/fundamentals/share-items) and current pipeline permissions before granting access; SQL `GRANT` statements aren't a substitute for Fabric item permissions.

<div align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/3d68fb14-8da1-4d6f-8059-360748252bfb" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

> [!IMPORTANT]  
> `Workspace roles in Microsoft Fabric (Admin, Member, Contributor, Viewer) grant access to all items within the workspace, not just Data Pipelines.` This includes Dashboards, Semantic Models, Data Warehouses, Notebooks, Copy Jobs, and more. Item and connection permissions must also be considered.

| **Workspace Role** | **Access to Data Pipelines**                                                                 |
|--------------------|-----------------------------------------------------------------------------------------------|
| **Admin**          | Full control: create, edit, delete, monitor, and manage permissions for Data Pipelines.       |
| **Member**         | Can create, edit, and run Data Pipelines; can also share them with others.                    |
| **Contributor**    | Can create and modify workspace items; sharing can also be possible with explicit Reshare permission. |
| **Viewer**         | Can view workspace content; additional item permissions can change available actions. |

<img width="700" alt="image" src="https://github.com/user-attachments/assets/93ccd9f1-a650-4663-a631-3b2b20434cae" />

<img width="700" alt="image" src="https://github.com/user-attachments/assets/ce0bcfe1-cce2-45e9-81ee-c58e89a7f089" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/097cb406-b4c8-4d49-88c2-6d4ea8cf7294" />

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1459-limegreen" alt="Total views">
  <p>Refresh Date: 2025-10-15</p>
</div>
<!-- END BADGE -->
