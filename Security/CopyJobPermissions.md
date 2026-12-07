# Copy Job: Security \& Governance

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2025-05-08

------------------------------------------

> `Copy Job` in Microsoft Fabric is a `data movement operation` that enables users to transfer data from one location to another within the Fabric ecosystem or from external sources. It supports a wide range of connectors and formats, allowing seamless ingestion into `OneLake`, `Data Warehouses`, or `Lakehouses`. Copy Jobs are ideal for `ETL/ELT workflows, data onboarding, and integration scenarios`, providing a scalable and efficient way to automate data loading and refresh processes across environments.

<details>
<summary><b>List of References</b> (Click to expand)</summary>

- [What is the Copy job in Data Factory for Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/data-factory/what-is-copy-job)
- [Learn how to create a Copy job in Data Factory for Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/create-copy-job)

</details>

> [!NOTE]
> Workspace roles and item permissions are different access paths. Check the [Fabric sharing model](https://learn.microsoft.com/en-us/fabric/fundamentals/share-items) and current item-specific permissions before granting access; SQL `GRANT` statements aren't a substitute for Fabric item permissions.

<div align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/6f7d1d11-733a-492f-b63e-0da371908e35" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

> [!IMPORTANT]
> `Workspace roles in Microsoft Fabric (Admin, Member, Contributor, Viewer) grant access to all items within the workspace, not just Copy Jobs.` This includes Dashboards,
> Semantic Models, Data Warehouses, Notebooks, Pipelines, and more. Item permissions and source and destination connection permissions must also be considered.

| **Workspace Role** | **Access to Copy Jobs**                                                                 |
|--------------------|------------------------------------------------------------------------------------------|
| **Admin**          | Full control: create, edit, delete, monitor, and manage permissions for Copy Jobs.       |
| **Member**         | Can create, edit, and run Copy Jobs; can also share them with others.                    |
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
