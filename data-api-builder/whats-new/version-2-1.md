---
title: What's new in Data API builder version 2.1 (October 2026)
description: Explore native SQL JSON and vector types, PostgreSQL improvements, MCP security and tool updates, and runtime changes in the Data API builder 2.1 release series.
author: mahyon
ms.author: mahyon
ms.reviewer: sidandrews
ms.service: data-api-builder
ms.topic: whats-new
ms.date: 12/04/2026
# Customer Intent: As a developer, I want to learn what's new in DAB 2.1 so that I can take advantage of new features and plan my upgrade.
---

# What's new in Data API builder version 2.1 (October 2026)

> [!NOTE]
> Version 2.1 is generally available, starting with 2.1.5. This page covers the 2.1 release series, including the 2.1.7 maintenance release. Use the latest 2.1 patch for fixes in this series.

Data API builder (DAB) 2.1 expands SQL data type and PostgreSQL support, strengthens Model Context Protocol (MCP) security, and updates the runtime to .NET 10. You also get MCP tool hot reload, text embeddings, more flexible endpoint paths, and an opt-in non-root container variant.

## Introducing: native SQL JSON and vector types

DAB 2.1 adds support for native `json` and `vector` columns in SQL Server and Azure SQL when your database supports these types. You can expose these columns without converting them to another database type.

### Why?

You can keep JSON documents and embedding vectors in their native SQL columns while accessing your data through DAB. JSON values return as strings on reads. Vector support covers REST and GraphQL reads and writes.

Support for the `vector` data type doesn't add a vector-similarity query API.

### Read the docs

- [SQL JSON data type support](../reference-database-specific-features.md#json-data-type-support)
- [SQL vector data type support](../reference-database-specific-features.md#vector-data-type-support)
- [Feature availability by database](../feature-availability.md)

## PostgreSQL aggregation, arrays, and filters

DAB 2.1 adds GraphQL `groupBy` and aggregation support for PostgreSQL, read-only support for one-dimensional array columns, and DateTime filter support. PostgreSQL database policies now also apply to `PUT` and `PATCH` operations.

### Why?

You can calculate grouped summaries through GraphQL and read supported PostgreSQL arrays without writing a custom endpoint. Array columns appear as GraphQL lists and JSON arrays in REST and MCP responses.

Array support is read-only. You can't write array columns or use OData `$filter` expressions on them.

### Read the docs

- [Aggregate data with GraphQL](../concept/graphql/aggregate-data.md)
- [PostgreSQL array support](../reference-database-specific-features.md#array-columns)
- [Database authorization policies](../concept/security/database-policies.md)

## MCP security and tool hot reload

DAB 2.1 adds a configurable host allowlist for the MCP HTTP endpoint. DAB checks incoming `Host` and `Origin` headers to help protect against DNS rebinding. The `describe_entities` tool also limits schema visibility according to the caller's role and permissions.

### Configuration requirements

Set `runtime.mcp.allowed-hosts` to the host names your clients use to reach DAB. Loopback hosts are always trusted. An empty list permits only loopback hosts.

```json
{
  "runtime": {
    "mcp": {
      "allowed-hosts": [
        "api.contoso.com"
      ]
    }
  }
}
```

Keep host validation enabled for deployed endpoints. The allowlist doesn't replace authentication or entity permissions.

### Refresh tools during development

With configuration hot reload in development mode, you can add, remove, or update custom MCP tools without restarting DAB. Successful reloads refresh tool descriptions and stored-procedure parameter schemas. If a candidate tool registry fails validation, DAB keeps the previous valid registry.

Initialized standard input/output (`stdio`) clients receive `notifications/tools/list_changed` when tool discovery changes. HTTP clients can request the updated tool list, but DAB doesn't push tool-list change notifications over HTTP. Changes to startup settings, such as the MCP endpoint path or enablement, still require a restart.

### Read the docs

- [MCP runtime configuration](../configuration/runtime.md#mcp-runtime)
- [Custom MCP tools](../mcp/how-to-configure-custom-tools.md)
- [MCP standard input/output transport](../mcp/stdio-transport.md)

## Multi-segment REST and GraphQL base paths

DAB 2.1 lets you configure multi-segment runtime paths, such as `/api/v2` and `/graphql/v2`. These settings control the base path for an entire endpoint, rather than an individual entity's REST path.

### Why?

You can place your API under a versioned or shared URL prefix without changing entity names.

```json
{
  "runtime": {
    "rest": {
      "path": "/api/v2"
    },
    "graphql": {
      "path": "/graphql/v2"
    }
  }
}
```

With this fragment, a REST entity whose path is `books` uses `/api/v2/books`, and GraphQL requests use `/graphql/v2`.

### Read the docs

- [REST runtime configuration](../configuration/runtime.md#rest-runtime)
- [GraphQL runtime configuration](../configuration/runtime.md#graphql-runtime)

## Introducing: text embeddings and embedding caching

DAB 2.1 adds an internal text embedding service with OpenAI and Azure OpenAI providers, plus optional Redis-backed embedding caching. You configure the service through `runtime.embeddings`.

### Why?

You can generate embeddings through DAB and reuse cached results across instances. Embedding generation is separate from native SQL `vector` column support.

The embedding REST endpoint is disabled by default. If you enable it, configure the allowed roles and your provider credentials. Keep API keys outside the configuration file by using environment variable references.

### Read the docs

- [Embedding options in the 2.1.5 configuration schema](https://github.com/Azure/data-api-builder/blob/v2.1.5/schemas/dab.draft.schema.json)
- [Environment variable references](../concept/config/env-function.md)

## Runtime and container updates

DAB 2.1 moves to .NET 10, Microsoft.Data.SqlClient 6.x, and Hot Chocolate 16.6.4. Install .NET 10 before running the 2.1 CLI as a .NET tool. The release also includes Linux and macOS ARM64 tool packages and the `Microsoft.DataApiBuilder.Core` NuGet package.

If you already installed the CLI as a global tool, update to the latest 2.1 patch and verify the version:

```dotnetcli
dotnet tool update --global Microsoft.DataApiBuilder --version 2.1.7
dab --version
```

### Non-root container variant

DAB 2.1 adds an opt-in `runtime-nonroot` Docker build target. The default container variant continues to run as root for compatibility.

When you use the non-root variant, make sure the container user can read mounted configuration files and write to any configured log locations.

### Read the docs

- [.NET 10 downloads](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Run DAB in a Docker container](../deployment/local-container.md)
- [Version 2.1.5 Docker build targets](https://github.com/Azure/data-api-builder/blob/v2.1.5/Dockerfile)

## Application-name telemetry and MCP health checks

DAB 2.1 includes an anonymous configuration fingerprint in the database connection's application name for SQL Server, Azure SQL, Azure Synapse Analytics dedicated SQL pools, and PostgreSQL. You can inspect the value with `dab appname`. Set `DAB_TELEMETRY_APPNAME_OPT_OUT=1` to reduce it to version-only information.

The comprehensive health endpoint also adds an MCP probe, so you can include MCP availability in your health monitoring.

### Read the docs

- [Application-name telemetry design](https://github.com/Azure/data-api-builder/blob/v2.1.5/docs/design/application-name-telemetry.md)
- [Health checks](../concept/monitor/health-checks.md)

## General improvements and fixes

DAB 2.1 also improves authorization and runtime reliability:

- GraphQL `orderBy` arguments respect column-level authorization.
- Database authorization policies bind claim values as typed parameters rather than interpreting claim contents as policy syntax.
- Concurrent `PUT` and `PATCH` upserts for the same key handle contention correctly.
- Cached reads with no results return HTTP 200 with an empty payload.
- Multi-file configurations with `autoentities` validate correctly.
- Custom JWT authentication resolves to the registered bearer scheme.

> [!IMPORTANT]
> Check these upgrade boundaries: DAB refuses to start in production when EasyAuth providers lack the expected Azure environment signals. The `POST /configuration` endpoint accepts only loopback requests.

### Read the docs

- [Authorization behavior](../concept/security/authorization-overview.md)
- [EasyAuth configuration](../concept/security/authenticate-easy-auth.md)
- [Version 2.1.5 release notes](https://github.com/Azure/data-api-builder/releases/tag/v2.1.5)

## Releases in the 2.1 series

The GA release includes the features developed in the 2.1 release candidates. Use the GitHub release notes for the complete change list and downloadable assets.

| Release | Date | Highlights |
| --- | --- | --- |
| [2.1.5 (GA)](https://github.com/Azure/data-api-builder/releases/tag/v2.1.5) | October 1, 2026 | Introduces the generally available 2.1 feature set and includes release-candidate fixes. |
| [2.1.7](https://github.com/Azure/data-api-builder/releases/tag/v2.1.7) | November 20, 2026 | Fixes NuGet audit failures that block CI restore. |

For the previous release's features, see [What's new in Data API builder 2.0](version-2-0.md).
