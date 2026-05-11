# Triggers and Materialized Views

## Triggers via `On<T>`

Triggers run inline after each save or delete. They receive the object, the trigger kind (`Saved` or `Deleted`), and the full DB instance.

```csharp
var db = await catalog.GetDatabaseAsync("mydb", config =>
{
    config.Store<Note>();
    config.On<Note>(async (note, kind, db) =>
    {
        Console.WriteLine($"Note {note.NoteId} was {kind}");
    });
});
```

## Materialized views

Use `On<T>` triggers to build derived objects that stay in sync automatically. Whenever the trigger runs you can create/update/delete other objects.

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
    config.On<Note>(async (note, kind, db) =>
    {
        if (kind == TriggerKind.Deleted)
        {
            await db.DeleteManyAsync<NoteView>(nv => nv.NoteId == note.NoteId);
            return;
        }

        var actor = await db.GetAsync<Actor>(note.AuthorId);
        await db.SaveAsync(new NoteView
        {
            Id = $"nv-{note.NoteId}",
            NoteId = note.NoteId,
            AuthorDisplay = actor?.DisplayName ?? "",
            Content = note.Content,
        });
    });
});
```

Handlers can trigger further handlers (cascading views). Cycle detection prevents infinite loops -- if the same type appears twice in a handler chain, processing stops.

## Dynamic schema handlers

For [[Dynamic Schemas]], use `OnSchema` to register handlers:

```csharp
config.OnSchema("Person", async (doc, kind, db) =>
{
    var name = doc.RootElement.GetProperty("Name").GetString();
    Console.WriteLine($"Person {kind}: {name}");
});
```

## Error handling

Handler errors never block the source save/delete. They are captured in `ObjectResult.Errors`:

```csharp
var result = await db.SaveAsync(note);
if (result.Errors.Count > 0)
{
    // log handler failures
}
```
