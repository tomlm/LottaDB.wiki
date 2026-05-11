# Architecture: Catalogs and Databases

LottaDB uses a two-level hierarchy:

- **Catalog** (`LottaCatalog`) -- a grouping that maps to one Azure Table and one blob container. Owns shared infrastructure: storage clients, analyzer, embedding generator.
- **Database** (`LottaDB`) -- an isolated partition within a catalog, with its own type registrations.

```
Catalog ("userX")          <- one Azure Table "userX", one blob container "/userX"
+-- Database "notes"            <- PartitionKey="notes", Lucene index at userX/notes
|   +-- Store<Note>()
|   +-- On<Note>(handler)
+-- Database "todos"            <- PartitionKey="todos", Lucene index at userX/todos
|   +-- Store<Todo>()
+-- Database "settings"         <- PartitionKey="settings", Lucene index at userX/settings
    +-- Store<UserPrefs>()
```

Multiple databases in a catalog share a table but are fully isolated -- data in one database is invisible to another.

## Multi-Tenancy

Each tenant gets their own catalog. Multiple databases within a catalog provide logical separation for different data types or use cases.

```csharp
// Per-tenant catalog
var catalog = new LottaCatalog(tenantId, connectionString);

// Separate databases for different concerns
var notesDb = await catalog.GetDatabaseAsync("notes", c => c.Store<Note>());
var todosDb = await catalog.GetDatabaseAsync("todos", c => c.Store<Todo>());

// Tenant leaves -- drop all databases for the tenant
await catalog.DeleteAsync();
```

### Listing and managing databases

```csharp
// Discover all databases in a catalog
var databases = await catalog.ListAsync();
// ["notes", "todos", "settings"]

// Delete a single database (other databases unaffected)
await notesDb.DeleteDatabaseAsync();
```

## LottaCatalog Operations

| Operation | Description |
| --- | --- |
| **GetDatabaseAsync()** | Get or create a database within the catalog |
| **ListAsync()** | List all database IDs in the catalog |
| **DeleteAsync()** | Delete the entire catalog (all databases) |
| **Dispose()** | Dispose all managed database instances |

## Catalog-level settings

Infrastructure settings live on the catalog and are shared across all databases:

```csharp
var catalog = new LottaCatalog("myapp", connectionString, catalog =>
{
    catalog.Analyzer = new StandardAnalyzer(LuceneVersion.LUCENE_48);
    catalog.EmbeddingGenerator = myEmbeddingGenerator;
});
```

| Setting | Description | Default |
| --- | --- | --- |
| **TableServiceClientFactory** | Factory for Azure Table Storage client | `new TableServiceClient(connectionString)` |
| **LuceneDirectoryFactory** | Factory for Lucene index directory | `AzureDirectory` backed by blob storage |
| **Analyzer** | Lucene analyzer for text analysis | `EnglishAnalyzer` |
| **EmbeddingGenerator** | Embedding generator for vector search | `null` (disabled) |
