# Storing Typed Objects

Typed objects are C# classes with attributes that describe how to store and index them. LottaDB uses reflection to discover keys, queryable properties, and build Lucene field mappers.

## Registering types

Tell LottaDB about your types when creating a database:

```csharp
var db = await catalog.GetDatabaseAsync("mydb", config =>
{
    config.Store<Actor>();
    config.Store<Note>();
});
```

## Attribute-based modeling

Add attributes to your POCO classes:

* **`[Key]`** marks the unique identity property. Supports manual values or auto-generated ULIDs.
* **`[Queryable]`** makes a property queryable via LINQ, indexed in Lucene, and promoted to a Table Storage column.
* **`[DefaultSearch]`** (class-level) sets which property is the default target for free-text queries.

```csharp
public class Note
{
    [Key]
    public string NoteId { get; set; } = "";

    [Queryable(QueryableMode.NotAnalyzed)]  // exact match
    public string AuthorId { get; set; } = "";

    [Queryable]                              // full-text search (string default)
    public string Content { get; set; } = "";

    [Queryable(Vector = true)]               // full-text + vector similarity search
    public string Summary { get; set; } = "";

    public DateTimeOffset Published { get; set; }  // stored in JSON, not indexed
    public List<string> Tags { get; set; } = new(); // complex types just work
}
```

## Fluent modeling

For POCO classes you don't own, use fluent configuration:

```csharp
config.Store<BareNote>(s =>
{
    s.SetKey(n => n.NoteId);
    s.AddQueryable(n => n.AuthorId).NotAnalyzed();
    s.AddQueryable(n => n.Content);
});
```

## CRUD Operations

```csharp
// Save
await db.SaveAsync(new Actor { Username = "alice", DisplayName = "Alice" });

// Get
var actor = await db.GetAsync<Actor>("alice");

// GetMany with server-side filter
await foreach (var note in db.GetManyAsync<Note>(n => n.AuthorId == "alice")) { ... }

// Search (Lucene full-text)
var results = db.Search<Note>("lucene").ToList();
var results = db.Search<Note>(n => n.Content.Contains("lucene")).ToList();

// Delete
await db.DeleteAsync<Note>("note-123");

// Bulk save
await db.SaveManyAsync([actor1, actor2, note1]);

// Optimistic concurrency (read-modify-write)
await db.ChangeAsync<Actor>("alice", a => a.Counter++);
```

All returned objects are annotated with key, ETag, and cached JSON via [[Object Metadata]].

## Polymorphism

Register a base type and its derived types. Queries on the base type return all subtypes:

```csharp
config.Store<Person>();
config.Store<Employee>();  // extends Person

// Returns both Person and Employee instances
var people = db.GetManyAsync<Person>().ToList();

// Search also returns subtypes
var results = db.Search<Person>("department:engineering").ToList();
```

## Default Search Property

By default, LottaDB creates a synthetic `_content_` field that concatenates all analyzed string properties for free-text search. You can override this with `[DefaultSearch]`:

**Attribute-based:**
```csharp
[DefaultSearch(nameof(Content))]
public class Article
{
    [Key]
    public string Id { get; set; } = "";

    [Queryable]
    public string Title { get; set; } = "";

    [Queryable]
    public string Body { get; set; } = "";

    [Queryable(Vector = true)]
    public string Content { get => $"{Title} {Body}"; }  // composed search field
}
```

**Fluent:**
```csharp
config.Store<Article>(s =>
{
    s.SetKey(a => a.Id);
    s.AddQueryable(a => a.Title);
    s.AddQueryable(a => a.Body);
    s.AddQueryable(a => a.Content).Vector();
    s.DefaultSearch(a => a.Content);
});
```

Now `Search<Article>("lucene")` targets `Content`, while `a.Title.Query("lucene")` still targets `Title` directly.

## Triggers

Register handlers that run after save or delete:

```csharp
config.On<Note>(async (note, kind, db) =>
{
    if (kind == TriggerKind.Saved)
        Console.WriteLine($"Note saved: {note.NoteId}");
});
```

See [[Triggers and Views]] for materialized views and cascading handlers.
