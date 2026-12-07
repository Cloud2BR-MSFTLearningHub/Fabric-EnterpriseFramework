# Lakehouse: Security \& Governance

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2025-05-08

------------------------------------------

<details>
<summary><b>List of References</b> (Click to expand)</summary>

- [Workspace roles in Lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/workspace-roles-lakehouse)
- [How lakehouse sharing works](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sharing)

</details>

<details>
<summary><b>Table of Contents</b> (Click to expand)</summary>

- [Read all SQL endpoint data](#read-all-sql-endpoint-data)
- [Read all Apache Spark and subscribe to events](#read-all-apache-spark-and-subscribe-to-events)
- [Lakehouse Semantic Model](#lakehouse-semantic-model)
- [SQL Analytics Endpoint](#sql-analytics-endpoint)

</details>

> `Lakehouse`is a `specific type of data architecture within Microsoft Fabric`that combines the features of data lakes and data warehouses. `It allows for the storage and processing of both structured and unstructured data`, providing the flexibility of a data lake with the performance and management features of a data warehouse. <br/> <br/>

<div align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/fd102034-660b-4f93-8aa1-ccda4e4d1893" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

| **Permission**                                 | **Definition**                                                                 | **Use Cases**                                                                                                                                                                                                 |
|-----------------------------------------------|---------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Read all SQL endpoint data | Read all data through the SQL analytics endpoint, without SQL policy restrictions. | Query lakehouse tables through the SQL endpoint with authorized SQL clients. It does not grant write access. |
| Read all with Apache Spark | Read lakehouse data through Spark and OneLake APIs, in addition to the base Read permission. | Read data from authorized Spark or OneLake clients; this permission alone does not grant the ability to execute Spark jobs or write data. |
| Execute Apache Spark | Use the Lakehouse Livy endpoint to execute Spark jobs. | Grant separately when needed; execution and data access are distinct permissions. |
| SubscribeOneLakeEvents | Subscribe to OneLake events generated for the lakehouse. | Event subscriptions are distinct from Spark job events. See the current sharing documentation for known permission limitations. |

Sharing a lakehouse grants read access, not write access. Write access requires an appropriate workspace role. Permissions for a semantic model or other item are separate. The screenshots below illustrate an earlier interface; use the [current sharing documentation](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sharing) for the latest controls and known limitations.

<https://github.com/user-attachments/assets/2974bdee-4b02-4750-ba6c-b745215e0f82>

## Read all SQL endpoint data

> Base Read and Read all with SQL analytics endpoint are distinct permissions. This SQL read permission does not itself grant OneLake event subscriptions.

> Lakehouse Manage Permissions: 

<img width="550" alt="image" src="https://github.com/user-attachments/assets/a2559d8a-35b9-456b-a14c-81c9bb5d2b9c" /> | 

<img width="550" alt="image" src="https://github.com/user-attachments/assets/2f0c625d-2cbb-43c0-930a-a2ee29eff60f" />

> When `Read all SQL endpoint data`:

<img width="550" alt="image" src="https://github.com/user-attachments/assets/19a31eaf-79e6-4836-a380-75137823e315" />

> `Read` access is granted, you add more permissions.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2035ae73-f247-493d-905c-d9a3d76ec5f2" />

## Read all Apache Spark and subscribe to events

> Read all with Apache Spark supplements base Read. Execute Apache Spark and SubscribeOneLakeEvents are separate permissions; the sharing dialog has a documented temporary limitation for event subscriptions.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/88691b89-1356-49a1-9945-8ec82c21ae3a">

<img width="800" alt="image" src="https://github.com/user-attachments/assets/124e1a5f-728f-4360-bdeb-3e4b86fe33bd">

## Lakehouse Semantic Model

> Permissions:
>
> - Reshare <br/>
> - Build <br/>
> - Write 

<img width="550" alt="image" src="https://github.com/user-attachments/assets/f767acdc-6491-4576-a99e-337cf6f2b37c" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a574988f-f78c-43be-b29c-150f67599386">

## SQL Analytics Endpoint 

> Permissions:
>
> - Read <br/>
> - Read Data <br/>
> - Read All 

<img width="550" alt="image" src="https://github.com/user-attachments/assets/969433d1-5ceb-4369-a11f-26a29bb606dd" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/60241837-759f-44f6-8934-67bb98002ada" />

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1459-limegreen" alt="Total views">
  <p>Refresh Date: 2025-10-15</p>
</div>
<!-- END BADGE -->
