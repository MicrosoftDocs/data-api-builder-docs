---
title: Feature availability
description: Review available features in Data API builder for Azure Databases. This article includes features across multiple databases and API platforms.
author: mahyon
ms.author: mahyon
ms.reviewer: jerrynixon
ms.service: data-api-builder
ms.topic: reference
ms.date: 12/04/2026
# Customer Intent: As a developer, I want to compare feature availability across databases so that I can choose a supported configuration for my application.
---

# Feature availability for Data API builder

These tables list the features available in Data API builder (DAB).

## Database version

| Database | Abbreviation | Min. Version |
| --- | --- | --- |
| SQL Server | MSSQL | Version 2016 |
| Azure SQL Database | MSSQL | N/A (PaaS) |
| Azure SQL Managed Instance | MSSQL | N/A (PaaS) |
| SQL Server on Azure VMs | MSSQL | Version 2016 |
| Arc-enabled SQL Server | MSSQL | Version 2016 |
| SQL database in Fabric | MSSQL | N/A (PaaS) |
| Azure Cosmos DB for NoSQL | COSMOSDB | N/A (PaaS) |
| PostgreSQL | PGSQL | Version 11 |
| Azure Database for PostgreSQL Flexible Server | PGSQL | Version 11 |
| MySQL | MySQL | Version 8 |
| Azure Database for MySQL Flexible Server | MySQL | Version 5.7 |
| Azure Synapse Analytics (Dedicated SQL pool) | DWSQL¹ | N/A (PaaS) |

## Default transaction isolation levels

Data API builder uses the following default transaction isolation levels.

| Database type | Isolation level | More information |
| --- | --- | --- |
| Microsoft SQL | Read Committed | [Azure SQL](/sql/t-sql/language-elements/transaction-isolation-levels) |
| PostgreSQL | Read Committed | [PostgreSQL](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED) |
| MySQL | Repeatable Read | [MySQL](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html#isolevel_repeatable-read) |

## Cloud and hosting environments

Data API builder runs in any environment with container support. The following are common cloud deployment targets:

| Environment | Supported |
| --- | :---: |
| Microsoft Azure | ✅ Yes |
| Amazon Web Services (AWS) | ✅ Yes |
| Google Cloud Platform (GCP) | ✅ Yes |
| Any other cloud provider | ✅ Yes |
| On-premises | ✅ Yes |

## GraphQL

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [Pagination](keywords/after-graphql.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Throttling | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Filtering](keywords/filter-graphql.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Aggregation](concept/graphql/aggregate-data.md) | ✅ Yes | ✖️ No | ✅ Yes | ✖️ No | ✅ Yes |
| [Sorting](keywords/orderby-graphql.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Selection](keywords/select-graphql.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Query-type](concept/graphql/overview.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Mutation-type](concept/graphql/overview.md) | ✅ Yes | ⚠️ Partial | ✅ Yes | ✅ Yes | ✅ Yes |
| Multi-Mutation | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| Advanced GroupBy | ✅ Yes | ✖️ No | ✅ Yes | ✖️ No | ✅ Yes |
| Advanced Having | ✅ Yes | ✖️ No | ✅ Yes | ✖️ No | ✅ Yes |
| [Schema Generation](concept/graphql/overview.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Schema Attribute (`@model`) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| Schema Attribute (`@authorize`) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| User Provided Schema | ✖️ No | ✅ Yes | ✖️ No | ✖️ No | ✖️ No |
| Subscription | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [Nitro](concept/graphql/overview.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Cache Headers](concept/cache/http-headers.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Level 1 Cache: Memory](concept/cache/level-1.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Level 2 Cache: Redis](concept/cache/level-2.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |

## GraphQL Relationship Navigation

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [One-To-Many / Query](configuration/entities.md#relationships-entity-name-entities) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [One-To-Many / Mutation](configuration/entities.md#relationships-entity-name-entities) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| [Many-To-Many / Query](configuration/entities.md#relationships-entity-name-entities) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Many-To-Many / Mutation](configuration/entities.md#relationships-entity-name-entities) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| [Cross-Source Relationships](configuration/entities.md#relationships-entity-name-entities) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [Cross-Source Joins](configuration/entities.md#relationships-entity-name-entities) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |

## REST

| Feature | MSSQL | Cosmos² | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [`PUT`](concept/rest/overview.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`POST`](concept/rest/overview.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`PATCH`](concept/rest/overview.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`DELETE`](concept/rest/overview.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`GET`](concept/rest/overview.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Pagination](keywords/after-rest.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [OData-like `$Select`](keywords/select-rest.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [OData-like `$Filter`](keywords/filter-rest.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| OData-like `$Count` | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [OData-like `$OrderBy`](keywords/orderby-rest.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [OData-like `$First`](keywords/first-rest.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`$After` (Cursor paging)](keywords/after-rest.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [OpenAPI Document](concept/rest/openapi.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Swagger UI](concept/rest/openapi.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Permission-aware OpenAPI](concept/rest/openapi.md#permission-aware-openapi) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Advanced REST Paths](concept/rest/overview.md#advanced-rest-paths-with-subdirectories) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Keyless PUT and PATCH](concept/rest/overview.md#keyless-put-and-patch-for-autogenerated-primary-keys) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Cache Headers](concept/cache/http-headers.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Level 1 Cache: Memory](concept/cache/level-1.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [Level 2 Cache: Redis](concept/cache/level-2.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [POCO-ready Payload](concept/rest/overview.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| OpenAPIReference | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |

## Supported Database Objects

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| Tables | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| Views | ✅ Yes | ✖️ No | ✅ Yes | ✖️ No | ✅ Yes |
| Stored Procedures | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| Proc Parameters | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| Functions | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| Collections | ✖️ No | ✅ Yes | ✖️ No | ✖️ No | ✖️ No |
| Field Mapping | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |

## Entity Permissions

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [`C`reate](configuration/entities.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [`R`ead](configuration/entities.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [`U`pdate](configuration/entities.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [`D`elete](configuration/entities.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [`E`xecute](configuration/entities.md) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| [Include Fields](configuration/entities.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Exclude Fields](configuration/entities.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |

## Database Policy

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [`C`reate](concept/security/database-policies.md) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| [`R`ead](concept/security/database-policies.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`U`pdate](concept/security/database-policies.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`D`elete](concept/security/database-policies.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [`E`xecute](concept/security/database-policies.md) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [Single-Table Policies](concept/security/database-policies.md) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| [Multi-Table Policies](concept/security/database-policies.md) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [Request Policy](concept/security/database-policies.md) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |

## Authentication Features

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [UAMI (Entra ID)⁴](concept/security/authenticate-entra.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [SAMI (Entra ID)⁴](concept/security/authenticate-entra.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Azure EasyAuth](concept/security/authenticate-easy-auth.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [On-Behalf-Of (OBO)](concept/security/authenticate-on-behalf-of.md) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [Unauthenticated Provider](concept/security/authenticate-unauthenticated.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Role Inheritance](concept/security/role-inheritance.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| API-key security | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |

## Other features

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [JSON data type support](reference-database-specific-features.md#json-data-type-support) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [XML data type support](reference-database-specific-features.md#xml-data-type-support) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [Native vector data type support](reference-database-specific-features.md#vector-data-type-support) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [Auto Configuration](configuration/autoentities.md) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [HTTP Response Compression](concept/rest/overview.md#http-response-compression) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Application Insights](concept/monitor/application-insights.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Log Analytics | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| File Logging | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Session Context](concept/security/row-level-security.md) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| Multiple Data Sources | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Cross-Source Join | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [OpenTelemetry](concept/monitor/open-telemetry.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Health Endpoints](concept/monitor/health-checks.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Custom Log Levels](concept/monitor/log-levels.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [.NET Aspire](mcp/quickstart-dotnet-aspire.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [MCP³](mcp/overview.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |

## MCP Server

> [!NOTE]
> MCP Server features require Data API builder version 1.7 or later.

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| [DML-tool: CREATE](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [DML-tool: READ](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [DML-tool: UPDATE](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [DML-tool: DELETE](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [DML-tool: EXECUTE](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [DML-tool: DESCRIBE](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [DML-tool: AGGREGATE](mcp/data-manipulation-language-tools.md#aggregate_records) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| [Stored Procedure as Tool](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| [Custom MCP Tools](mcp/data-manipulation-language-tools.md#custom-tools-for-stored-procedures) | ✅ Yes | ✖️ No | ✖️ No | ✖️ No | ✅ Yes |
| Server Instructions | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Object metadata](mcp/how-to-add-descriptions.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Field metadata](mcp/how-to-add-descriptions.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [Parameter metadata](mcp/how-to-add-descriptions.md) | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| [READ: Pagination](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [READ: `$Select`](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [READ: `$Filter`](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [READ: `$Count`](mcp/data-manipulation-language-tools.md) | ✖️ No | ✖️ No | ✖️ No | ✖️ No | ✖️ No |
| [READ: `$OrderBy`](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [READ: `$First`](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |
| [READ: `$After`](mcp/data-manipulation-language-tools.md) | ✅ Yes | ✖️ No | ✅ Yes | ✅ Yes | ✅ Yes |

## Container Orchestration Platforms

Data API builder runs on any container runtime or orchestration platform. Common platforms include:

| Platform | Supported |
| --- | :---: |
| Azure Container Apps (ACA) | ✅ Yes |
| Azure Container Instances (ACI) | ✅ Yes |
| Azure Kubernetes Service (AKS) | ✅ Yes |
| AWS Elastic Container Service (ECS) | ✅ Yes |
| AWS Elastic Kubernetes Service (EKS) | ✅ Yes |
| Google Kubernetes Engine (GKE) | ✅ Yes |
| Kubernetes (any distribution) | ✅ Yes |
| Docker | ✅ Yes |
| Any other container runtime | ✅ Yes |

## Azure deployment services

| Feature | MSSQL | Cosmos | PGSQL | MySQL | DWSQL¹ |
| --- | :---: | :---: | :---: | :---: | :---: |
| Azure Container Apps | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Azure Container Instances | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Azure Kubernetes Services | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Azure Web App for Containers | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Azure Red Hat OpenShift | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Azure Spring Apps | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Azure Service Fabric | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |
| Azure Virtual Machine | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |

## Unsupported data types

Data API builder doesn't support some data types for each database platform. These limitations are typically due to serialization constraints or lack of native support in the underlying database driver.

### Microsoft SQL

| Data type | Description |
| --- | --- |
| `geography` | Geospatial data representing Earth's surface. |
| `geometry` | Planar spatial data using Cartesian coordinates. |
| `hierarchyid` | Hierarchical data management. |
| `rowversion` | Row versioning for concurrency control. |
| `sql_variant` | Values of various SQL Server-supported data types. |
| `vector` | Vector data. |

### PostgreSQL

| Data type | Description |
| --- | --- |
| `bytea` | Binary string storage. |
| `date` | Calendar dates (year, month, day). |
| `smalldatetime` | Less precise date and time storage. |
| `datetime2` | Not native; typically handled by `timestamp`. |
| `timestamptz` | Dates and times with time zone. |
| `time` | Time of day without date. |
| `localtime` | Current time based on system clock. |

### MySQL

| Data type | Description |
| --- | --- |
| `UUID` | Universally Unique Identifiers. |
| `DATE` | Calendar dates. |
| `SMALLDATETIME` | Less precise date and time storage. |
| `DATETIME2` | Not native; typically handled by `datetime`. |
| `DATETIMEOFFSET` | Dates and times with time zone. |
| `TIME` | Time of day without date. |
| `LOCALTIME` | Current time based on system clock. |

### Azure Cosmos DB for NoSQL

Azure Cosmos DB for NoSQL is schema-agnostic, so data type restrictions don't apply in the same way as relational databases.

## Footnotes

¹ DWSQL reflects support for Dedicated SQL pool only. Serverless SQL pool isn't supported.

² Cosmos is supported in DAB via GraphQL. DAB doesn't generate REST endpoints for Cosmos because the API for NoSQL provides a native REST API. For more information, see [Azure Cosmos DB: REST API Reference](/rest/api/cosmos-db/).

³ MCP (Model Context Protocol) is an endpoint-level capability, not database-specific.

⁴ Managed identity support uses Azure `DefaultAzureCredential`, which supports both System-Assigned (SAMI) and User-Assigned (UAMI) managed identities. UAMI requires setting the `AZURE_CLIENT_ID` environment variable.
⚠️ **Partial** for Cosmos DB mutations means basic create, update, and delete operations are supported, but not all mutation types (such as multi-mutation) are available.