# Storing Dynamic Objects

Dynamic objects let clients define document types at runtime, without writing C# classes. A `JsonDocumentType` entity specifies which properties to extract from JSON documents for indexing and querying -- the actual JSON documents can have any shape and are stored/retrieved as `JsonDocument`.

## Defining a document type

Save a `JsonDocumentType` entity to register a new type:

```csharp
await db.SaveAsync(new JsonDocumentType
{
    Name = "Person",
    Properties = new()
    {
        new() { Name = "Name", Type = "string" },
        new() { Name = "Age", Type = "integer" },
    }
});
```

`JsonDocumentType` is auto-registered -- no configuration needed. On startup, all `JsonDocumentType` entities are loaded from Table Storage and their mappers initialized automatically.

### QueryableProperty

Each property defines a field to extract, index, and make queryable:

| Field | Description | Default |
|-------|-------------|---------|
| `name` | Lucene field name + Table Storage column name | Required |
| `type` | `"string"`, `"integer"`, `"number"`, or `"boolean"` | `"string"` |
| `jsonPath` | JSONPath for nested values (e.g. `"$.address.city"`) | Property name |

### Key

The `key` field specifies how to extract the document key:

```csharp
new JsonDocumentType { Name = "Person", Key = "id" }           // top-level property
new JsonDocumentType { Name = "Person", Key = "$.user.id" }    // nested via JSONPath
```

`KeyMode.Auto` (default) generates a ULID when the key is missing. `KeyMode.Manual` requires the caller to provide it.

## CRUD Operations

### Save

```csharp
var doc = JsonDocument.Parse("""{ "Name": "Alice", "Age": 30 }""");
await db.SaveAsync("Person", doc);

var key = doc.GetKey();    // auto-generated ULID
var etag = doc.GetETag();  // for optimistic concurrency
```

If the document has an ETag (from a previous read), `SaveAsync` performs a conditional write. See [[Object Metadata]].

### Get

```csharp
var doc = await db.GetAsync("Person", key);
doc.RootElement.GetProperty("Name").GetString();  // "Alice"
```

### Delete

```csharp
// Single document by key
await db.DeleteAsync("Person", key);

// Multiple documents by OData filter
await db.DeleteManyAsync("Person", filter: "Age gt 50");

// All documents of this type
await db.DeleteManyAsync("Person");
```

### Batch save

```csharp
await db.SaveManyAsync("Person", new[]
{
    JsonDocument.Parse("""{ "Name": "Alice", "Age": 30 }"""),
    JsonDocument.Parse("""{ "Name": "Bob", "Age": 25 }"""),
});
```

Writes are batched transactionally (auto-flushed at 100 ops).

## Search

We use pure Lucene query syntax against queryable properties because there are is no Type for Linq to reason over:

```csharp
var results = db.Search("Person", "Name:Alice").ToList();
var results = db.Search("Person", "Age:[20 TO 30]").ToList();
var results = db.Search("Person", "alice").ToList();   // free-text
var results = db.Search("Person").ToList();             // all
```

## Listing with OData filter

Likewise, you can do queries using OData syntax because there is no Type for Linq to reason over

```csharp
await foreach (var doc in db.GetManyAsync("Person")) { ... }

await foreach (var doc in db.GetManyAsync("Person",
    filter: "Age gt 20 and Name eq 'Alice'")) { ... }
```

## Managing document types

`JsonDocumentType` is a regular entity -- manage it with standard CRUD:

```csharp
// List all document types
await foreach (var dt in db.GetManyAsync<JsonDocumentType>()) { ... }

// Update -- adding a property triggers automatic reindex
await db.SaveAsync(new JsonDocumentType
{
    Name = "Person",
    Properties = new()
    {
        new() { Name = "Name", Type = "string" },
        new() { Name = "Age", Type = "integer" },
        new() { Name = "Email", Type = "string" },  // new!
    }
});

// Delete -- removes mapper and Lucene index entries
await db.DeleteAsync<JsonDocumentType>("Person");
```

The built-in `On<JsonDocumentType>` handler detects property changes and triggers a selective reindex -- only the affected type's Lucene entries are rebuilt.

## Compared to Typed Objects

| | [[Storing Typed Objects]] | Storing Dynamic Objects |
|---|---|---|
| **Definition** | C# class + attributes | `JsonDocumentType` entity |
| **Data type** | POCO (`T`) | `JsonDocument` |
| **Registration** | `config.Store<T>()` | `db.SaveAsync(new JsonDocumentType {...})` |
| **Save** | `SaveAsync(entity)` | `SaveAsync(name, doc)` |
| **Get** | `GetAsync<T>(key)` | `GetAsync(name, key)` |
| **GetMany** | `GetManyAsync<T>(predicate?)` | `GetManyAsync(name, filter?)` |
| **Search** | `Search<T>(query?)` | `Search(name, query?)` |
| **Delete** | `DeleteAsync<T>(key)` | `DeleteAsync(name, key)` |
| **DeleteMany** | `DeleteManyAsync<T>(predicate?)` | `DeleteManyAsync(name, filter?)` |
| **Batch save** | `SaveManyAsync(entities)` | `SaveManyAsync(name, docs)` |
| **Query (Table Storage)** | LINQ predicates | OData filter strings |
| **Query (Lucene)** | LINQ + query strings | Query strings only |
| **Nested properties** | Reflection on CLR properties | JsonPath (e.g. `$.address.city`) |
| **Polymorphism** | Base/derived types | Not supported |
| **Vector search** | Supported | Supported |
| **Schema changes** | Rebuild on startup | Selective reindex at runtime |
