# Schema Migration

## Automatic schema detection

When you change your type registrations (add a new `[Queryable]` property, register a new type, add or modify a dynamic schema, etc.), LottaDB detects the schema change on startup and automatically rebuilds the Lucene index from table storage.

```csharp
// v1: only Actor registered
var db = await catalog.GetDatabaseAsync("main", c => c.Store<Actor>());

// v2: added Note -- schema changed, index auto-rebuilt
var db = await catalog.GetDatabaseAsync("main", c =>
{
    c.Store<Actor>();
    c.Store<Note>();  // new! triggers rebuild
});
```

The schema hash includes both typed registrations and [[Dynamic Schemas]] definitions. Changing a dynamic schema's queryable properties also triggers an automatic rebuild on the next startup.

## Manual rebuild

You can force a rebuild at any time:

```csharp
await db.RebuildSearchIndex();
```

This deletes the entire Lucene index and re-indexes all entities (typed and dynamic) from Table Storage in a single pass. Does not run `On<T>` or `OnSchema` handlers.

## Runtime schema updates

For dynamic schemas, `UpdateSchemaAsync` hot-swaps the schema definition and re-indexes only that schema's documents without restarting or rebuilding the entire index:

```csharp
await db.UpdateSchemaAsync("Person", newSchema);
```

See [[Dynamic Schemas]] for details.
