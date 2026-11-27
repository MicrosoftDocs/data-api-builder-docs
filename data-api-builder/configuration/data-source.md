---
title: Configuration schema - Data source section
description: The Data API Builder configuration file's Data source top-level section with details for each property.
author: mahyon
ms.author: mahyon
ms.reviewer: sidandrews
ms.service: data-api-builder
ms.topic: reference
ms.date: 11/25/2026
show_latex: true
# Customer Intent: As a developer, I want to understand data source configuration so that I can connect Data API builder to my database correctly.
---

# Data source

The `data-source` section defines the database access details. It also defines database options.

## Data source settings

|Property|Description|
|-|-|
|[data-source](#data-source-1)|Object containing database connectivity settings|
|[data-source.database-type](#data-source-1)|Database used by the back end: `mssql`, `postgresql`, `mysql`, `cosmosdb_nosql`, `cosmosdb_postgresql`|
|[data-source.connection-string](#data-source-1)|Connection string for the selected database type|
|[data-source.options](#data-source-1)|Database-specific properties (for example, options for SQL Server, Cosmos DB, etc.)|
|[data-source.options.database](#data-source-1)|Name of the Azure Cosmos DB for NoSQL database (required when `database-type = cosmosdb_nosql`)|
|[data-source.options.container](#data-source-1)|Name of the Azure Cosmos DB for NoSQL container (required when `database-type = cosmosdb_nosql`)|
|[data-source.options.schema](#data-source-1)|Path to the GraphQL schema file (required when `database-type = cosmosdb_nosql`)|
|[data-source.options.set-session-context](#data-source-1)|Enables sending JSON Web Token (JWT) claims as session context (SQL Server only)|
|[data-source.health](#health-data-source)|Object configuring health checks for the data source|
|[data-source.health.enabled](#health-data-source)|Enables the health check endpoint|
|[data-source.health.name](#health-data-source)|Identifier used in the health report|
|[data-source.health.threshold-ms](#health-data-source)|Maximum duration in milliseconds for health check query|
|[data-source.user-delegated-auth](#user-delegated-auth)|Object configuring On-Behalf-Of (OBO) user-delegated authentication (mssql only)|
|[data-source.user-delegated-auth.enabled](#user-delegated-auth)|Enables OBO authentication|
|[data-source.user-delegated-auth.provider](#user-delegated-auth)|OBO identity provider (currently `EntraId` only)|
|[data-source.user-delegated-auth.database-audience](#user-delegated-auth)|Target audience for the downstream SQL token|

## Format overview

```json
{
  "data-source": {
    "database-type": <string>,
    "connection-string": <string>,
    "options": {
      // mssql only
      "set-session-context": <true> (default) | <false>,
      // cosmosdb_nosql only
      "database": <string>,
      "container": <string>,
      "schema": <string>
    },
    "health": {
      "enabled": <true> (default) | <false>,
      "name": <string>,
      "threshold-ms": <integer; default: 1000>
    },
    "user-delegated-auth": {
      "enabled": <true> | <false> (default),
      "provider": <string>,
      "database-audience": <string>
    }
  },
  "data-source-files": ["<string>"]
}
```

## Data source

|Parent|Property|Type|Required|Default|
|-|-|-|-|-|
|`$root`|`data-source`|object|✔️ Yes|-|

### Nested properties

|Parent|Property|Type|Required|Default|
|-|-|-|-|-|
|`data-source`|`database-type`|enum|✔️ Yes|None|
|`data-source`|`connection-string`|string|✔️ Yes|None|
|`data-source`|`options`|object|❌ No|None|

### Property values

|`database-type`|Description|Min Version|
|-|-|-|
|`mssql`|SQL in Fabric|-
|`mssql`|Azure SQL Database|-
|`mssql`|Azure SQL MI|-
|`mssql`|SQL Server|2016
|`dwsql`|Azure Synapse Analytics|-
|`dwsql`|Fabric Warehouse|-
|`dwsql`|Fabric SQL Analytics endpoint|-
|`postgresql`|PostgreSQL|ver. 11
|`mysql`|MySQL|ver. 8
|`cosmosdb_nosql`|Azure Cosmos DB for NoSQL|-
|`cosmosdb_postgresql`|Azure Cosmos DB for PostgreSQL|-

### Format

```json
{
  "data-source": {
    "database-type": <string>,
    "connection-string": <string>,
    "options": {
      "<key-name>": <string>
    }
  }
}
```

### Example: Azure SQL & SQL Server

```json
"data-source": {
  "database-type": "mssql",
  "connection-string": "Server=tcp:myserver.database.windows.net,1433;Initial Catalog=MyDatabase;User ID=MyUser;Password=MyPassword;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;",
    "options": {
      "set-session-context": true
    }
}
```

 > [!NOTE]
 > Data API builder uses [`SqlClient`](https://www.nuget.org/packages/Microsoft.Data.SqlClient) for Azure SQL and SQL Server, which supports [these](/dotnet/api/system.data.sqlclient.sqlconnection.connectionstring) connection string variants.

#### Use `SESSION_CONTEXT`

For Azure SQL and SQL Server, Data API builder can include Claims info in SQL's [`SESSION_CONTEXT`](../reference-database-specific-features.md#session_context).

```sql
CREATE PROC GetUser @userId INT AS
BEGIN
    -- Use claims
    IF SESSION_CONTEXT(N'user_role') = 'admin' 
    BEGIN
        RAISERROR('Unauthorized access', 16, 1);
    END

    SELECT Id, Name, Age, IsAdmin
    FROM Users
    WHERE Id = @userId;
END;
```

### Example: Azure Cosmos DB

```json
"data-source": {
  "database-type": "cosmosdb_nosql",
  "connection-string": "@env('SQL_CONNECTION_STRING')",
  "options": {
    "database": "Your_CosmosDB_Database_Name",
    "container": "Your_CosmosDB_Container_Name",
    "schema": "Path_to_Your_GraphQL_Schema_File"
  }
}
```

> [!NOTE]
> The "options" specified (`database`, `container`, and `schema`) are specific to Azure Cosmos DB.

### Environment variables

Use environment variables to keep plain text secrets out of your configuration file. 

> [!TIP]
> Data API builder supports both the [`@env()` function](../concept/config/env-function.md) and [`.env` files](https://www.dotenv.org/docs/security/env.html).

```json
"data-source": {
  "database-type": "mssql",
  "connection-string": "@env('SQL_CONNECTION_STRING')"
}
```

### Connection resiliency

Data API builder uses Exponential Backoff to retry database requests after transient errors.

|Attempts|First|Second|Third|Fourth|Fifth|
|-|-|-|-|-|-|
|Seconds|2s|4s|8s|16s|32s|

### Managed service identities (MSI)

Managed service identities (MSI) are supported with `DefaultAzureCredential` defined in the [`Azure.Identity`](https://www.nuget.org/packages/Azure.Identity) library. Learn more about [Managed identities in Microsoft Entra for Azure SQL](/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity?view=azuresql&preserve-view=true).

#### User-assigned managed identities (UAMI)

For user-assigned managed identity, append the *Authentication* and *User ID* properties to your connection string while substituting in your user-assigned managed identity's client ID: `Authentication=Active Directory Managed Identity; User Id=<UMI_CLIENT_ID>;`.

#### System-assigned managed identity (SAMI)

For system-assigned managed identity, append the *Authentication* property and exclude the *UserId* and *Password* arguments from your connection string: `Authentication=Active Directory Managed Identity;`. 


## Health (Data source)

|Parent|Property|Type|Required|Default|
|-|-|-|-|-|
|`data-source`|`health`|object|No|–|

Data API builder supports multiple configuration files, each with its own data source. This configuration block allows each data source to have its own health configuration.

### Nested properties

|Parent|Property|Type|Required|Default|
|-|-|-|-|-|
|`data-source.health`|`enabled`|boolean|No|true|
|`data-source.health`|`name`|string|No|database-type|
|`data-source.health`|`threshold-ms`|integer|No|1000|

### Check name

Because multiple configuration files can point to data sources of the same type, those data sources can't be distinguished in the health report. Use `name` to assign a unique, identifiable label used only in the health report.

### Check behavior

The simplest possible query—specific to the database type—is executed against the given data source to validate that the connection can be opened. Use the `threshold-ms` property to configure the maximum acceptable duration (in milliseconds) for that query to complete.

### Format

```json
{
  "data-source": {
    "health": {
      "enabled": <true> (default) | <false>,
      "name": <string>,
      "threshold-ms": <integer; default: 1000>
    }
  }
}
```

## User-delegated auth

|Parent|Property|Type|Required|Default|
|-|-|-|-|-|
|`data-source`|`user-delegated-auth`|object|No|–|

On-Behalf-Of (OBO) user-delegated authentication for SQL Server and Azure SQL. When enabled, DAB exchanges the incoming user token for a downstream SQL token so the database authenticates as the actual calling user. This feature is supported only for `mssql` data sources and requires Microsoft Entra ID authentication upstream.

[!INCLUDE[Note - DAB 2.0 preview](../includes/note-dab-2-preview.md)]

### Nested properties

|Parent|Property|Type|Required|Default|
|-|-|-|-|-|
|`data-source.user-delegated-auth`|`enabled`|boolean|No|false|
|`data-source.user-delegated-auth`|`provider`|enum (`EntraId`)|No|`EntraId`|
|`data-source.user-delegated-auth`|`database-audience`|string|Yes (when enabled)|None|

- `enabled`—turns OBO on or off.
- `provider`—the identity provider for the token exchange. Currently only `EntraId` is supported.
- `database-audience`—the target audience for the downstream SQL token (for example, `https://database.windows.net`).

### Required environment variables

When OBO is enabled, set the API app client ID and tenant ID, then choose one application credential:

| Variable | Value | Required for |
|----------|-------|--------------|
| `DAB_OBO_CLIENT_ID` | Application (client) ID of the DAB API app registration | Both options |
| `DAB_OBO_TENANT_ID` | Microsoft Entra tenant ID | Both options |
| `DAB_OBO_CLIENT_SECRET` | Client secret for the DAB API app registration | Client secret (leave unset if using workload identity federation) |
| `DAB_OBO_MANAGED_IDENTITY_CLIENT_ID` | Client ID of the user-assigned managed identity | Workload identity federation (leave unset if using client secret option) |

For secretless setup and version availability, see [Use workload identity federation (secretless)](../concept/security/authenticate-on-behalf-of.md#use-workload-identity-federation-secretless).

> [!IMPORTANT]
> On builds that support federation, set exactly one credential variable: `DAB_OBO_CLIENT_SECRET` or `DAB_OBO_MANAGED_IDENTITY_CLIENT_ID`. If you set both or neither, DAB fails configuration validation when OBO is enabled. Restart DAB after changing these settings.

Existing client-secret configurations remain supported. Federation changes the application credential, not the caller's SQL identity. It adds no JSON properties or CLI flags. OBO permissions, consent, and SQL access requirements stay the same. Keep result caching disabled.

### Per-user connection pooling

When OBO is enabled, DAB maintains separate SQL connection pools per user so that one user's access token is never reused for another user's request.

> [!NOTE]
> Per-user connection pooling applies only when OBO authentication is active. Standard deployments are unaffected.

### Format

```json
{
  "data-source": {
    "database-type": "mssql",
    "connection-string": "@env('SQL_CONNECTION_STRING')",
    "user-delegated-auth": {
      "enabled": <true> | <false> (default),
      "provider": <string>,
      "database-audience": <string>
    }
  }
}
```

### Example

```json
{
  "data-source": {
    "database-type": "mssql",
    "connection-string": "@env('SQL_CONNECTION_STRING')",
    "user-delegated-auth": {
      "enabled": true,
      "provider": "EntraId",
      "database-audience": "https://database.windows.net"
    }
  }
}
```

> [!IMPORTANT]
> OBO is supported only for `mssql`. The `database-audience` property is required when OBO is enabled. Running this configuration against a non-MSSQL data source fails validation.