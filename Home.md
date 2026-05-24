<img width="128" height="128" alt="icon" src="https://github.com/user-attachments/assets/ced85f96-5947-44b8-9f6e-3b1e52eedb46" />

# LottaDB

**LottaDB** is a .NET library that makes it easy to store any **POCO** in **Azure Table Storage** with full **Lucene** search, all with the goodness of **LINQ**.

## Why LottaDB?

- **A lotta bang for a little buck.** Table Storage is the cheapest durable storage in Azure. LottaDB adds Lucene so you get rich queries without the rich pricing.
- **A lotta power, without a lotta work.** Store any POCO/POJO objects with no configuration. AutoQueryable indexes every simple-type property automatically, identifying key by convention.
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

## Storage Providers

LottaDB ships as a core package plus separate provider packages. Install only what you need:

| Package | Method | Description |
| --- | --- | --- |
| `LottaDB` | `UseAzure(connectionString)` | Azure Table + Blob Storage (production). Built into the core package. |
| `LottaDB.Memory` | `UseMemory()` | In-memory storage. Fast, no dependencies. Ideal for unit tests. |
| `LottaDB.FileSystem` | `UseFileSystem(rootPath)` | File-based storage on disk. Good for local dev and debugging. |
| `LottaDB.SQLite` | `UseSQLite(rootPath)` | SQLite-backed storage. Single-file persistence for local dev. |

## Quick Example

Any C# class works out of the box -- no attributes required. AutoQueryable (on by default) indexes all simple-type properties automatically. A ULID key is generated if no `[Key]` property exists.

```csharp
public class Actor
{
    public string Username { get; set; } = "";
    public string DisplayName { get; set; } = "";
}

// Create a catalog with a connection string (Azure production)
var catalog = new LottaCatalog("myapp", connectionString);

// Or use the Use*() extension methods to pick a provider
var catalog = new LottaCatalog("myapp", catalog => catalog.UseAzure(connectionString));
var catalog = new LottaCatalog("myapp", catalog => catalog.UseMemory());
var catalog = new LottaCatalog("myapp", catalog => catalog.UseFileSystem(@"C:\data\myapp"));
var catalog = new LottaCatalog("myapp", catalog => catalog.UseSQLite(@"C:\data"));

// Create a database 
var db = await catalog.GetDatabaseAsync("Actors");

// save an object
await db.SaveAsync(new Actor { Username = "alice", DisplayName = "Alice" });

// get an object
var actor = await db.GetAsync<Actor>("alice");

// search for an object
var found = db.Search<Actor>().Where(a => a.DisplayName == "Alice").ToList();
```

## Documentation

### Getting Started
- [[Quick Start]] -- Zero to search in 5 minutes
- [[Architecture]] -- Catalogs, databases, multi-tenancy

### Storing Data
- [[Storing POCOs]] -- POCOs, attributes, fluent config, polymorphism
- [[Storing JSON]] -- Schema-free JSON, JsonSchema
- [[Object Metadata]] -- ETags, keys, cached JSON

### Querying Data
- [[CRUD Operations]] -- Save, Get, Delete, Change, bulk ops
- [[Search and LINQ]] -- Full-text search, LINQ queries, joins
- [[Vector Search]] -- Embeddings, .Similar() queries

### Advanced
- [[Concurrency]] -- Optimistic concurrency, ChangeAsync, parallel safety
- [[Triggers and Views]] -- On<T> handlers, materialized views
- [[Blob Storage]] -- Upload, download, metadata extraction
- [[Schema Migration]] -- Automatic index rebuilds
- [[Testing]] -- Storage providers, test patterns
- [[Configuration]] -- Catalog options, providers, Lucene settings
