# Rules and Materialized Views

## Rules

A rule says what to do when objects of a type are saved or deleted. Rules are like database triggers, except that they never roll back the save (an inline rule's exception goes into the save's `ObjectResult.Errors` and the object stays saved) and they can also queue durable work. Rules live under `Rules` on the configuration. Each names a type and an optional filter, then one or more actions:

- `.Do(handler)` runs inline, inside the save, after the object is written and indexed.
- `.Queue(name, handler)` runs later, from a queue, outside the write lock, and is retried until it succeeds.

A handler receives the object, the database, and a cancellation token: `Task Handler(T item, LottaDB db, CancellationToken ct)`.

```csharp
var db = await catalog.GetDatabaseAsync("mydb", config =>
{
    config.Store<Note>();
    config.Rules.When<Note>().Do(async (note, db, ct) =>
        Console.WriteLine($"Note {note.NoteId} was saved"));
    config.Rules.WhenDeleted<Note>().Do(async (note, db, ct) =>
        Console.WriteLine($"Note {note.NoteId} was deleted"));
});
```

### Filters

The optional filter chooses which saves (or deletes) a rule is for. It runs inside the save, so keep it quick and look only at the object:

```csharp
config.Rules.When<Note>(n => n.IsPublished).Do(UpdateFeedView);
config.Rules.WhenDeleted<Note>(n => n.IsPublished).Do(RemoveFeedView);
```

A filter that throws puts its error in the save's `ObjectResult.Errors`; the save still happens. Filters are expressions. One on indexed (`[Queryable]`) properties compared with constants lets `db.RequeueAsync(name)` (backfill) find the matching objects through the search index; one the index cannot express, such as comparing two fields, makes it read every object. For those, store a flag such as `NeedsSummary` and filter on that.

### Rules on an open database

`db.Rules` adds inline rules at runtime. `.Do` returns a handle; dispose it to remove the rule:

```csharp
using var rule = db.Rules.When<Note>().Do(Refresh);
```

Queued rules can only be added in the configuration.

## Materialized views

Use inline rules to build derived objects that stay in sync automatically. Inside an inline rule, search already reflects the change that triggered it: the object is indexed before any rule runs. Whenever a rule runs you can create, update or delete other objects.

```csharp
public class NoteView
{
    [Key]
    public string Id { get; set; } = "";

    [Queryable(QueryableMode.NotAnalyzed)]
    public string NoteId { get; set; } = "";

    [Queryable]
    public string AuthorDisplay { get; set; } = "";

    [Queryable]
    public string Content { get; set; } = "";
}

var db = await catalog.GetDatabaseAsync("mydb", config =>
{
    config.Store<Note>();
    config.Store<NoteView>();
    config.Rules.When<Note>().Do(async (note, db, ct) =>
    {
        var actor = await db.GetAsync<Actor>(note.AuthorId, ct);
        await db.SaveAsync(new NoteView
        {
            Id = $"nv-{note.NoteId}",
            NoteId = note.NoteId,
            AuthorDisplay = actor?.DisplayName ?? "",
            Content = note.Content,
        }, ct);
    });
    config.Rules.WhenDeleted<Note>().Do((note, db, ct) =>
        db.DeleteManyAsync<NoteView>(nv => nv.NoteId == note.NoteId, ct));
});
```

Rules can trigger further rules (cascading views). Cycle detection prevents infinite loops -- if the same type appears twice in a chain of inline rules, processing stops. Rules for a base type also run for derived types: a `When<BlobFile>` rule runs for an uploaded `BlobPhoto`.

## Queued rules

For work too slow to do inside a save, such as a model call, use `.Queue`. Every save the filter is true for queues a small message (type and key); the handler runs later on the object as it is then, and the filter is checked again first.

```csharp
config.Rules.When<Note>(n => n.SummarizedContent != n.Content)
      .Queue(Summarize)                                   // queue "summarize", named after the method
          .Priority(10)
          .Retry(maxAttempts: 3, delay: TimeSpan.FromSeconds(10))
          .Timeout(TimeSpan.FromMinutes(2));

config.Rules.When<Note>().Queue("audit", Audit).EverySave();
config.Rules.When<Mail>().Queue("classify", async (mail, db, ct) => { /* ... */ });   // a lambda needs a name
```

- **Names**: 3 to 40 lower-case letters, digits and single hyphens. `.Queue(Summarize)` names the queue after the method (`NotifyFollowersAsync` gives `notify-followers`).
- **`.Priority(n)`**: higher runs first.
- **`.EverySave()`**: one run per save; by default several saves of one object before the run comes up give one run.
- **`.Retry(maxAttempts, delay)`**: failed runs are retried with a doubling delay, then set aside in a poison queue (`db.RetryPoisonedAsync(name)`).
- **`.Timeout(t)`**: how long one run may take.
- A run may happen more than once for one save, so make the handler safe to repeat. Do slow work outside `ChangeAsync`, and inside it apply the result only if the object is unchanged.
- Queued work runs by itself while the database is open. In tests set `config.QueueMode = QueueMode.Manual` and call `db.DrainAsync()`.
- Deletes have inline rules only.

Renaming a rule leaves its old queue behind. `db.GetQueueStatusAsync()` reports it as `Orphaned`; move its work with `db.MoveQueuedAsync("old-name", "new-name")` or drop it with `db.DeleteQueueAsync("old-name")`. Nothing is deleted automatically.

## Built-in handlers

LottaDB has built-in inline handlers for:

- **Lucene indexing** -- every save/delete updates the Lucene index automatically
- **`JsonSchema`** -- when a [[JsonSchema]] entity is saved, the dynamic mapper is updated and documents are re-indexed if the schema changed. When deleted, the mapper and Lucene entries are removed.

## Error handling

Errors in inline rules never block the source save/delete. They are captured in `ObjectResult.Errors`:

```csharp
var result = await db.SaveAsync(note);
if (result.Errors.Count > 0)
{
    // log rule failures
}
```

Queued rules report failures through `db.GetQueueStatusAsync()` (`LastError`, `Poisoned`).
