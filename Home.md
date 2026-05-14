<img width="128" height="128" alt="icon" src="https://github.com/user-attachments/assets/ced85f96-5947-44b8-9f6e-3b1e52eedb46" />

# LottaDB

**LottaDB** is a .NET library that makes it easy to store any **POCO** in **Azure Table Storage** with full **Lucene** search, all with the goodness of **LINQ**.

## Why LottaDB?

- **A lotta bang for a little buck.** Table Storage is the cheapest durable storage in Azure. LottaDB adds Lucene so you get rich queries without the rich pricing.
- **A lotta LINQ.** `GetManyAsync<T>()` and `Search<T>()`, .Where(), .OrderBy() etc.
- **A lotta fidelity.** Full JSON roundtrip. Lists, dictionaries, nested objects -- everything survives.
- **A lotta views.** `On<T>` triggers build materialized views with plain C#. No event buses, no eventual consistency -- just inline code.
- **A lotta tenants.** One catalog per tenant with multiple databases. Natural isolation, simple cleanup -- delete the catalog and everything goes with it.
- **A lotta nothing to operate.** Table Storage is serverless. Lucene runs in-process. No clusters, no connection pools, no ops team required.
- **A lotta schema safety.** Schema changes are detected automatically -- when your type registrations change, the Lucene index is rebuilt on startup.

### Sweet spot

LottaDB is ideal for **per-user or per-tenant workloads** -- think user profiles, settings, activity feeds, personal knowledge bases, mailboxes, or per-project data. Thousands of objects per tenant, thousands of tenants per deployment. Each tenant gets its own isolated catalog for pennies/month. It's not designed for billion-row analytics or high-throughput write-heavy pipelines.

## Installation

```
dotnet add package LottaDB
```

## Quick Example

```csharp
var catalog = new LottaCatalog("myapp", "<connection string>");
var db = await catalog.GetDatabaseAsync("default", config =>
{
    config.Store<Actor>();
});

await db.SaveAsync(new Actor { Username = "alice", DisplayName = "Alice" });
var actor = await db.GetAsync<Actor>("alice");
var found = db.Search<Actor>().Where(a => a.DisplayName == "Alice").ToList();
```

## Documentation

- [[Architecture]] -- Catalogs, databases, multi-tenancy
- [[Storing Typed Objects]] -- C# classes, attributes, fluent config, polymorphism
- [[Storing Dynamic Objects]] -- JsonDocumentType, QueryableProperty, JsonPath
- [[CRUD Operations]] -- Save, Get, Delete, Change, bulk ops
- [[Search and LINQ]] -- Full-text search, LINQ queries, joins
- [[Vector Search]] -- Embeddings, .Similar() queries
- [[Object Metadata]] -- ETags, keys, cached JSON, concurrency
- [[Blob Storage]] -- Upload, download, metadata extraction
- [[Triggers and Views]] -- On<T> handlers, materialized views
- [[Schema Migration]] -- Automatic index rebuilds
