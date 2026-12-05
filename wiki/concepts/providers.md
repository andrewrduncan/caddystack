# Providers

A provider is an abstract contract for one category of capability, such as data access, file storage or running an agent. Workflows and patterns only ever call providers. A **backing** is a concrete implementation of a provider for a specific technology, chosen by configuration. Source: [kickoff](../../raw/2026-12-05-kickoff.md).

## Why

- Workflows stay the same when the underlying system changes (local DB in development, Databricks in production).
- One integration written as a backing is reusable by every workflow.
- Capabilities can be described to agents uniformly, so the design-time agent can choose and wire them.

## Shape (draft)

```
Provider (contract)          e.g. DatabaseProvider
  ├── declares operations     query, insert, update, delete, describeSchema, transaction
  ├── declares capabilities   supportsTransactions, supportsSchema, maxBatchSize
  └── Backing (implementation)
        ├── NativeSqliteBacking
        ├── PostgresBacking
        ├── DatabricksBacking
        └── SalesforceBacking
```

Open points about the shape:

- **Capability negotiation.** Not every backing can do everything (Salesforce has no arbitrary SQL joins). A backing should declare what it supports so a workflow or agent can check before it relies on it. **Open.**
- **Escape hatch.** Some workflows will need a backing-specific feature. Allow a typed "native" call, or forbid it? **Open.**
- **Configuration and secrets.** Backings get connection details from configuration and credentials from `SecretsProvider`, never from workflow definitions.
- **Lifecycle.** Connect, health check, dispose; pooling where relevant.
- **Observability.** Every provider call is traced with inputs, outputs, timing and cost.

## Candidate providers

| Provider | Operations (first pass) | Example backings |
|---|---|---|
| `DatabaseProvider` | query, insert, update, upsert, delete, describe schema, transaction | SQLite, PostgreSQL, SQL Server, Databricks, Snowflake, Salesforce |
| `StorageProvider` | read, write, list, delete, move, metadata, signed URL | Local FS, S3, Azure Blob, GCS, SharePoint, Google Drive |
| `AgentProvider` | run, stream, use tools, structured output, memory | Claude, other hosted LLMs, local models |
| `MessagingProvider` | send, receive, thread, attach | Email, Slack, Teams, SMS |
| `HumanTaskProvider` | request approval, request input, remind, escalate, resolve | Built-in web inbox, Slack, Teams, email |
| `EventProvider` | schedule, webhook, watch, publish, subscribe | Cron, HTTP, file watcher, Kafka, SQS, Service Bus |
| `SecretsProvider` | get, rotate, list | OS keychain, env, HashiCorp Vault, AWS/Azure/GCP key stores |
| `DocumentProvider` | parse, extract, OCR, render | Local parsers, cloud document AI |
| `SearchProvider` | index, search, vector search | SQLite FTS, pgvector, Elasticsearch, Azure AI Search |
| `HttpProvider` | call REST, GraphQL, SOAP, RPC endpoints | Generic client, OpenAPI-generated clients |

This list is a starting point; settle it in the [feature inventory](../topics/features.md).
