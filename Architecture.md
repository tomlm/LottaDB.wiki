# Architecture: Catalogs and Databases

LottaDB uses a two-level hierarchy:

- **Catalog** (`LottaCatalog`) -- a grouping that maps to one Azure Table and one blob container. Owns shared infrastructure: storage clients, analyzer, embedding generator.
- **Database** (`LottaDB`) -- an isolated partition within a catalog, with its own type registrations.

```
Catalog ("userX")          <- one Azure Table "userX", one blob container "/userX"
+-- Database "notes"            <- PartitionKey="notes", Lucene index at userX/notes
|   +-- Store<Note>()
|   +-- Rules.When<Note>().Materialize(projection)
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

Infrastructure settings live on the catalog and are shared across all databases. Storage is configured via `Use*()` extension methods, and other settings are configured via the constructor's `configure` callback:

```csharp
// Connection string constructor -- Azure storage is configured automatically
var catalog = new LottaCatalog("myapp", connectionString);

// Or use Use*() methods to pick a provider explicitly
var catalog = new LottaCatalog("myapp", catalog => catalog.UseAzure(connectionString));
var catalog = new LottaCatalog("myapp", catalog => catalog.UseMemory());
var catalog = new LottaCatalog("myapp", catalog => catalog.UseFileSystem(@"C:\data"));
var catalog = new LottaCatalog("myapp", catalog => catalog.UseSQLite(@"C:\data"));

// Combine a provider with other catalog settings
var catalog = new LottaCatalog("myapp", catalog =>
{
    catalog.UseAzure(connectionString);
    catalog.Analyzer = new StandardAnalyzer(LuceneVersion.LUCENE_48);
    catalog.EmbeddingGenerator = myEmbeddingGenerator;
});
```

Each `Use*()` method configures all three storage concerns (table client, blob client, and Lucene directory) in one call. See [[Configuration]] for details on each provider.

| Setting | Description | Default |
| --- | --- | --- |
| **Analyzer** | Lucene analyzer for text analysis | `EnglishAnalyzer` |
| **EmbeddingGenerator** | Embedding generator for vector search | `null` (disabled) |

These properties are `internal` and can only be set through the constructor's `configure` callback -- not after construction.

## How rules are stored and run

Rules add three things to a database. None of them is in an object's JSON.

| What | Where | For |
| --- | --- | --- |
| Rule queues | One queue per concrete object type, with a poison queue beside it | `DoQueued`, `ModifyQueued`, `MaterializeQueued`, delayed actions, and `Materialize` refreshes |
| `_produced` and `_source` | Columns beside the object, next to `_type` and the ETag | `Materialize` |
| `RuleSchedule` records | One stored object per schedule | `Rules.Every` |

### Queues

- A save sends **one message** to the queue of the object's concrete type, listing the rules the save matched: `{ "key": "n1", "etag": "e7", "rules": ["Note/summarize", "Note/notify"] }`. The message never holds the object.
- A pump takes a message, reads the object once, and runs the listed rules in order: `ModifyQueued`, then `MaterializeQueued` and any `Materialize` refresh, then `DoQueued`. Two runs for the same object never overlap within a process.
- **A rule that fails is retried by itself.** The message is replaced in place by one that lists only what is left, hidden for a delay that doubles. After `RuleMaxAttempts` failures the rule's work is set aside in the type's poison queue.
- A delayed rule (`After`, `At`) gets a message of its own with a due time, hidden until then. A message that comes up early is hidden again, which is how waits longer than the 7 days a queue can hide a message are made.
- The queues are the only state rules keep about waiting work. There are no rows per rule or per object.

### Ownership of produced objects

`Materialize` records ownership on both sides:

| Where | What | Example |
| --- | --- | --- |
| The source's row | `_produced`: the keys it produced, per rule | `{"Note/tags": ["n1#a", "n1#b"]}` |
| Each produced object's row | `_source`: the rule and the source's key | `Note/tags n1` |

A run compares the keys the projection returns with the keys the source's row lists, reads those rows by key, saves the new and changed objects in a batch, and deletes the ones no longer produced. It does not use the search index. In a save, the projection runs before the source's row is written, so the one write records the new list.

`RefreshWhen` and `BackfillAsync` do use the search index, to find which objects to run again.

### Schedules

Each schedule has one `RuleSchedule` record with its next time. A process claims a run by moving that time on with an ETag-conditional write, so of several processes only one runs each time.

### Storage providers

Every built-in provider (Azure, Memory, FileSystem, SQLite, Lucene) supplies queue storage. A database with a `DoQueued`, `ModifyQueued`, `Materialize` or delayed rule on a catalog with no queue storage throws `NotSupportedException` when it is opened. Schedules need no queue storage.
