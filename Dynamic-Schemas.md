# Dynamic Schemas

Dynamic schemas let clients define document types via JSON Schema at runtime, without writing C# classes. The schema declares only the **queryable properties** -- the actual JSON documents can have any shape and are stored/retrieved as-is.

## Registration

Register a schema when creating a database:

```csharp
var schema = JsonDocument.Parse("""
{
    "properties": {
        "Name": { "type": "string" },
        "Age":  { "type": "integer" }
    },
    "key": "Id",
    "keyMode": "Auto"
}
""").RootElement;

var db = await catalog.GetDatabaseAsync("default", config =>
{
    config.StoreSchema("Person", schema);
});
```

### Schema format

| Field | Description | Default |
|-------|-------------|---------|
| `properties` | Object mapping property names to `{ "type": "..." }` definitions | Required |
| `key` | Name of the key property | `"Id"` |
| `keyMode` | `"Auto"` (generate ULID) or `"Manual"` (caller must provide) | `"Auto"` |

### Type mapping

| JSON Schema type | CLR type | Lucene behavior |
|-----------------|----------|-----------------|
| `"string"` | `string` | Analyzed (full-text searchable) |
| `"integer"` | `int` | Numeric field (range queries) |
| `"number"` | `double` | Numeric field (range queries) |
| `"boolean"` | `bool` | Keyword (exact match) |

Properties not listed in the schema are still stored in the JSON -- they're just not indexed or queryable.

## CRUD Operations

All dynamic operations use `JsonDocument` as the document type. Each returned document is annotated with its key and ETag via [[Object Metadata]].

### Save

```csharp
var doc = JsonDocument.Parse("""{ "Name": "Alice", "Age": 30, "Email": "alice@test.com" }""");
await db.SaveAsync("Person", doc);

// Key is available via metadata
var key = doc.GetKey();
```

If the document has an ETag (from a previous read), `SaveAsync` performs a conditional write. See [[Object Metadata]] for details.

### Get

```csharp
var doc = await db.GetAsync("Person", key);
doc.RootElement.GetProperty("Name").GetString();  // "Alice"
doc.GetETag();  // ETag for concurrency
```

### Delete

```csharp
await db.DeleteAsync("Person", key);
```

## Search

Search uses Lucene query syntax against the queryable properties defined in the schema:

```csharp
// Field query
var results = db.SearchDocuments("Person", "Name:Alice").ToList();

// Numeric range
var results = db.SearchDocuments("Person", "Age:[20 TO 30]").ToList();

// Free-text (searches all analyzed string properties)
var results = db.SearchDocuments("Person", "alice").ToList();

// All documents
var results = db.SearchDocuments("Person").ToList();
```

Returns `IEnumerable<JsonDocument>`. Each document has its ETag and key annotated.

## Listing with OData filter

Query Table Storage with an optional OData filter on queryable (tag) columns:

```csharp
// All documents
await foreach (var doc in db.GetManyDocumentsAsync("Person")) { ... }

// Server-side filter on queryable properties
await foreach (var doc in db.GetManyDocumentsAsync("Person", 
    filter: "Age gt 20 and Name eq 'Alice'")) { ... }
```

## Batch Save

```csharp
var docs = new[]
{
    JsonDocument.Parse("""{ "Name": "Alice", "Age": 30 }"""),
    JsonDocument.Parse("""{ "Name": "Bob", "Age": 25 }"""),
    JsonDocument.Parse("""{ "Name": "Charlie", "Age": 35 }"""),
};

await db.SaveManyAsync("Person", docs);
```

Writes are batched transactionally (auto-flushed at 100 ops). OnSchema handlers run after each batch commit.

## Runtime Schema Updates

Hot-swap a schema definition without restarting. Only the affected schema's documents are re-indexed:

```csharp
var newSchema = JsonDocument.Parse("""
{
    "properties": {
        "Name": { "type": "string" },
        "Age":  { "type": "integer" },
        "Email": { "type": "string" }
    }
}
""").RootElement;

await db.UpdateSchemaAsync("Person", newSchema);
// Email is now queryable -- existing documents are re-indexed
```

New properties that didn't exist in older documents will simply be absent from their index. Removed properties are no longer indexed but the data remains in the JSON.

## Handlers

Register handlers that fire after save or delete of dynamic documents:

```csharp
config.OnSchema("Person", async (doc, kind, db) =>
{
    if (kind == TriggerKind.Saved)
    {
        var name = doc.RootElement.GetProperty("Name").GetString();
        Console.WriteLine($"Person saved: {name}");
    }
});
```

Handlers run for `SaveAsync`, `SaveManyAsync` (after each batch commit), and `DeleteAsync`. Handler errors are captured in `ObjectResult.Errors`.

## Implementation details

Dynamic documents are stored with a `_dynamic_` prefix on the type name in both Table Storage and Lucene (e.g. `_dynamic_Person`). This cleanly separates them from CLR-typed entities and prevents clients from accessing internal typed objects through the dynamic API.
