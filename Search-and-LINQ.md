# Search and LINQ

LottaDB stores two representations of every object: one in **table storage** (the source of truth) and one in a **Lucene** index (for fast search). `GetManyAsync()` queries table storage and `Search()` queries the Lucene index.

## Search<T>()

Full-text search against the Lucene index. Returns `IQueryable<T>` with full LINQ support. Each returned object is annotated with its ETag and key via [[Object Metadata]].

```csharp
// Free-text query
var results = db.Search<Note>("lucene").ToList();

// LINQ predicate
var results = db.Search<Note>(n => n.Content.Contains("lucene")).ToList();

// Lucene query syntax with field qualifier
var results = db.Search<Note>("AuthorId:alice AND Content:lucene").ToList();
```

## GetManyAsync (Table Storage)

Filters on `[Queryable]` properties are executed by table storage server-side.

```csharp
// All actors
var all = db.GetManyAsync<Actor>().ToList();

// Server-side filter (AuthorId is [Queryable])
var aliceNotes = db.GetManyAsync<Note>(n => n.AuthorId == "alice")
    .ToList();

// Polymorphic query -- returns Person and Employee
var people = db.GetManyAsync<Person>().ToList();
```

## Search (Lucene)

Filters on `[Queryable]` properties are executed against the Lucene index, supporting full-text search.

```csharp
// Full-text search
var results = db.Search<Note>()
    .Where(n => n.Content.Contains("lucene"))
    .ToList();

// Exact match on NotAnalyzed field
var active = db.Search<Note>()
    .Where(n => n.AuthorId == "alice")
    .ToList();

// Free-text query
var results = db.Search<Note>("foo bar").ToList();

// Lucene query syntax
var results = db.Search<Note>("Title:foo AND bar").ToList();
```
