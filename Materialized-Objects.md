# Materialized Objects

A **materialized object** is an object that LottaDB makes from another object and keeps in step with it. The most common kind is a view: a read model shaped for a screen or a query. Reading one is a plain `GetAsync` or search.

```csharp
config.Rules.When<Note>().Materialize(note =>
    new NoteView { Id = $"nv-{note.NoteId}", Content = note.Content });
```

You say what should exist for a `Note`. LottaDB creates it, updates it, and deletes it.

## Concepts

| Concept | Description | In the example |
| --- | --- | --- |
| **Source** | The object a materialized object is made from. | The `Note` |
| **Projection** | Your function: given one source, it returns what should exist for it. | `note => new NoteView { ... }` |
| **Materialized object** | What the projection returns, stored as an ordinary object. | The `NoteView` |
| **Owner** | The one source and rule a materialized object belongs to. | Note `n1`, rule `Note/note-view` |
| **Scope** | The rule's filter: which sources have materialized objects at all. | Every `Note` |
| **Refresh** | Running the projection again because *another* object it reads has changed. | Not used here |
| **Backfill** | Running the projection for sources that are already stored. | Not used here |

Two methods do the work, and one adds to them:

| Method | Description |
| --- | --- |
| [**.Materialize()**](Rule-Actions#materialize-keep-derived-objects) | Runs the projection immediately, in the save. |
| [**.MaterializeQueued()**](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) | Runs the projection from the queue, shortly after the save. |
| [**.RefreshWhen\<TOther\>()**](#refresh-when-the-projection-reads-other-objects) | Follows either: runs the projection again when another object changes. |

### The lifetime of a materialized object

A materialized object lives and dies with its source.

| What happens | What LottaDB does |
| --- | --- |
| The source is saved for the first time | Runs the projection and **creates** what it returns |
| The source is saved again | Runs the projection; **saves** what is new or different, **deletes** what is no longer returned, and writes nothing for what is the same |
| The source leaves the scope (the filter is false) | **Deletes** what the source produced |
| The source is deleted | **Deletes** what the source produced |
| Another object the projection reads changes | Runs the projection again, if you asked for it with `.RefreshWhen<TOther>()` |

> NOTE
>
> If you want an object to be created but **not** tied to its source, do not use `.Materialize()`. Save it yourself in a [`.Do()`](Rule-Actions#do-run-a-task-in-the-save) handler; LottaDB will then never delete it.

## Creating

### One object per source

```csharp
config.Store<Note>();
config.Store<NoteView>();

config.Rules.When<Note>().Materialize(note => new NoteView
{
    Id = $"nv-{note.NoteId}",       // the view's own [Key]
    NoteId = note.NoteId,
    Content = note.Content,
});
```

```csharp
await db.SaveAsync(new Note { NoteId = "n1", Content = "Hello" });
var view = await db.GetAsync<NoteView>("nv-n1");     // already there
```

### Several objects per source

Return a collection.

```csharp
config.Rules.When<Note>().Materialize(note =>
    note.Mentions.Select(m => new Link { Id = $"{note.NoteId}->{m}", From = note.NoteId, To = m }));
```

This also suits parts of a document stored as objects of their own (passages, chunks, lines):

```csharp
config.Rules.When<ItemDocument>().Materialize("passages", PassageDocument.For);
```

### Rules for creating

- **The type is an ordinary stored type.** Register it with `config.Store<NoteView>()`. It can have `[Queryable]` properties and be searched like any other.
- **The projection sets the key.** A materialized object is stored under its own `[Key]`.
- **The key must be the same on every run.** Derive it from the source's key, as `nv-{note.NoteId}` does. A key that changes from run to run deletes the old object and creates a new one each time.
- **Return `null`, or an empty collection, for nothing.** A source that should have no materialized object is fine.
- **A projection cannot return objects of its source's type.** A `Note` projection cannot produce `Note` objects.
- **Two objects with the same key from one run is an error.**

## Changing

Every save of the source runs the projection again and compares the result with what the source produced before.

```csharp
// The note mentions alice and bob: two Link objects exist.
await db.SaveAsync(new Note { NoteId = "n1", Mentions = ["alice", "bob"] });

// Saved again mentioning only alice.
await db.SaveAsync(new Note { NoteId = "n1", Mentions = ["alice"] });
```

| Object | After the second save |
| --- | --- |
| `n1->alice` | Left alone: it is the same as before |
| `n1->bob` | Deleted: the projection no longer returns it |

### Rules for changing

- **Only differences are written.** A projection that returns the same as before writes nothing.
- **What is no longer returned is deleted.**
- **Do not edit a materialized object by hand.** The next run of its source overwrites the edit. If you delete one by hand, the next run makes it again.
- **A materialized object can be a source too.** It is saved like any object, so rules for its type run, including its own `.Materialize()` rules.

## Deleting

You never delete a materialized object yourself. There are three ways one goes away:

```csharp
config.Rules.When<Note>(n => n.IsPublished)
    .Materialize(note => new FeedEntry { Id = $"feed-{note.NoteId}", Title = note.Title });
```

| What you do | What happens to the `FeedEntry` |
| --- | --- |
| Delete the note | Deleted, in the same delete |
| Save the note with `IsPublished = false` (it leaves the scope) | Deleted |
| Change the projection's result so it returns `null` for this note | Deleted |

### Rules for deleting

- **Deleting a source deletes everything it produced**, for every `.Materialize()` and `.MaterializeQueued()` rule, inside the delete.
- **Deletes follow chains.** If `Note` produces `NoteView` and `NoteView` produces `NoteCard`, deleting the note deletes both.
- **Nothing else is deleted.** Objects a handler saved with `.Do()` or `.DoQueued()` are not tracked and stay.
- **With `.MaterializeQueued()`, leaving the scope is cleaned up from the queue**, shortly after the save. Deleting the source still cleans up inside the delete.

## Ownership

Each materialized object has exactly **one owner**: one source and one rule. That is what lets LottaDB delete it safely: nothing else can be depending on it.

```csharp
// Wrong: every note tagged "azure" tries to produce the same Tag object.
config.Rules.When<Note>().Materialize(note =>
    note.Tags.Select(t => new Tag { Id = t }));
```

The second note to produce `Tag "azure"` fails with `InvalidOperationException`: "... belongs to ...". An object that many sources feed is an [aggregate](#what-materialize-is-not-for), not a materialized object.

### Rules for ownership

| Rule | Detail |
| --- | --- |
| **One owner** | Two sources, or two rules, producing the same key is an error. Give them different keys. |
| **Taking over** | An object with that key that was saved by hand, or left by a rule that no longer exists, is taken over by the rule that produces it. |
| **Renaming a rule** | What the old name produced is handed to the new name the next time each source runs. |
| **Removing a rule** | What it produced stays, with no owner. Delete it yourself if you do not want it. |

### How ownership is kept

It is stored beside the objects, not in their JSON, so your types need no extra properties.

| Where | What | Example |
| --- | --- | --- |
| The source's row | The keys it produced, per rule | `{"Note/tags": ["n1#a", "n1#b"]}` |
| Each materialized object's row | The rule and the source's key | `Note/tags n1` |

See [[Architecture]].

## Scope and inputs: the filter

The filter on `.When<T>()` does two jobs for a materialize rule.

```csharp
// Scope: published notes. Inputs: Title.
config.Rules.When<Note>(n => n.IsPublished && Changed(n.Title)).Materialize(ProjectFeedEntry);
```

| Part of the filter | What it means | Example |
| --- | --- | --- |
| **Scope**: everything except `Changed()` | Which sources have materialized objects. A source that leaves the scope loses what it produced. | `n.IsPublished` |
| **Inputs**: [`Changed()`](Rule-Events#changed-only-when-something-changed) | What the projection reads. A save that leaves these alone skips the projection, and what exists is kept. | `Changed(n.Title)` |

### Rules for the filter

- **No filter** means every source is in scope and the projection runs on every save.
- **Name the inputs when the projection is costly.** It saves the work on saves that change something else.
- **Name every input.** A property the projection reads but `Changed()` does not name will leave the materialized object stale when only that property changes.

## Refresh: when the projection reads other objects

A projection may read other objects. `.Materialize()` alone runs only when the **source** is saved, so a change to the other object would leave the result stale. `.RefreshWhen<TOther>()` closes that gap.

```csharp
config.Rules.When<Note>()
    .Materialize(ProjectNoteView)
    .RefreshWhen<Actor>(actor => Changed(actor.DisplayName),               // which saves of an actor matter
                        actor => note => note.AuthorId == actor.Username); // which notes depend on that actor

static async Task<NoteView?> ProjectNoteView(Note note, RuleContext context, CancellationToken ct)
{
    var author = await context.Db.GetAsync<Actor>(note.AuthorId, ct);
    return author == null ? null : new NoteView
    {
        Id = $"nv-{note.NoteId}",
        AuthorDisplay = author.DisplayName,
        Content = note.Content,
    };
}
```

| What happens | Result |
| --- | --- |
| A note is saved | The projection runs for that note, in the save |
| An actor's `DisplayName` changes | The projection is queued for every note that actor wrote |
| An actor is saved with the same `DisplayName` | Nothing |
| An actor is deleted | The projection is queued for every note that actor wrote |

| Parameter | What it is |
| --- | --- |
| `when` | Which saves of the other object matter. Leave it out for all. Use `Changed()` to name what the projection reads. |
| `sources` | Given the object that changed, a condition that is true for the sources whose projection reads it. |

### Rules for refresh

- **A refresh always runs from the queue**, not inside the other object's save. The materialized objects catch up shortly afterwards.
- **A refresh runs only the projection.** The sources are not saved again.
- **The sources are found through the search index.** Make the properties in `sources` `[Queryable]` (here `Note.AuthorId`), or every object is read.
- **One `.RefreshWhen<TOther>()` per type read.** A projection that reads actors and tags takes two.
- **A refresh that fails is retried, then set aside.** See [[Operating Rules]].

> NOTE
>
> A projection that reads only its own source never needs `.RefreshWhen<TOther>()`.

## Immediate or queued

| | `.Materialize()` | `.MaterializeQueued()` |
| --- | --- | --- |
| **The projection runs** | Immediately, in the save | From the queue |
| **The materialized objects exist** | When the save returns | Shortly after |
| **A projection that throws** | Is in the save's `ObjectResult.Errors` | Is retried, then set aside; shown in `StatusAsync` |
| **Use it for** | Quick projections | Slow ones: walking a graph, reading many objects, calling a model |

```csharp
config.Rules.When<Note>().MaterializeQueued(ProjectNeighbourhood);
```

Everything else on this page is the same for both: lifetime, ownership, scope, refresh, backfill.

### When only part of it is slow

Split the work, so the quick part is there at once:

```csharp
// 1. The slow part, from the queue, stored on the source
config.Rules.When<Document>(d => Changed(d.Body)).ModifyQueued(Summarize);

// 2. The view, in the save, reading what step 1 stored
config.Rules.When<Document>().Materialize(doc =>
    new DocumentCard { Id = $"card-{doc.Id}", Title = doc.Title, Summary = doc.Summary });
```

When `Summarize` writes the summary back, that write is a save of the document, so the card is brought up to date.

## Backfill: sources that are already stored

A projection runs when its source is saved. Sources stored *before* the rule existed, or before its code changed, have nothing, or have the old result, until they are saved again. A backfill runs the projection for them.

```csharp
await db.Rules.BackfillAsync("note-view");
```

### Rules for backfill

- **It queues the projection for every source the filter is true for.** Nothing runs inside the call.
- **Use it after adding a rule** to a database that already has sources.
- **Use it after changing a projection's code**, so existing materialized objects are rebuilt.
- **It finds sources through the search index**, like a refresh.
- **It is safe to run twice.** A projection that returns the same as before writes nothing.

## Naming

A materialize rule needs a name that stays the same across builds: ownership, refreshes and backfills are filed under it.

| You write | Rule |
| --- | --- |
| `.Materialize(ProjectNoteView)` | `Note/project-note-view`, from the method |
| `.Materialize(note => new NoteView { ... })` | `Note/note-view`, from the type produced |
| `.Materialize("passages", PassageDocument.For)` | `ItemDocument/passages`, as given |

Two lambdas for one source type that produce the same type need names.

## Errors

| The projection runs | A failure |
| --- | --- |
| Immediately, in the save | Is in the save's `ObjectResult.Errors`. The source is still saved, and what it produced before is left as it is. |
| From the queue (`.MaterializeQueued()`, a refresh, a backfill) | Is retried, then set aside. See [[Operating Rules]]. |

## Saving many sources

Use `SaveManyAsync`. It writes what all of its sources produce together, in batches, which is much quicker than one `SaveAsync` per object.

> NOTE
>
> Within a `SaveManyAsync`, a later rule of the same object does not yet see what its `.Materialize()` rule produced.

## What materialize is not for

| You want | Use instead |
| --- | --- |
| An object fed by **many** sources: a count of notes per author, one `Tag` per tag name | A [`.Do()`](Rule-Actions#do-run-a-task-in-the-save) rule that recomputes it (below) |
| An object that should **outlive** its source: an audit entry | A `.Do()` or [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue) rule that saves it |
| To change the **source itself** | [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save) or [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue) |

An aggregate by hand:

```csharp
config.Rules.When<Note>().Do(RefreshAuthorStats);
config.Rules.WhenDeleted<Note>().Do(RefreshAuthorStats);

static async Task RefreshAuthorStats(Note note, RuleContext context, CancellationToken ct)
{
    var count = context.Db.Search<Note>().Count(n => n.AuthorId == note.AuthorId);
    await context.Db.SaveAsync(new AuthorStats { Id = note.AuthorId, Notes = count }, ct);
}
```

Inside a `.Do()` rule, search already reflects the save or delete that triggered it.

## Keep in mind

- **Refresh and backfill lag other processes.** They find sources through the search index, which lags writes made by other processes by up to `MaxSearchStaleness`. `.Materialize()` itself does not use the index.
- **A source's ETag can change without a save.** A refresh or backfill that changes which keys a source produces gives the source a new ETag, because the list of keys is kept on the source's row.
- **Queue storage is needed.** `.MaterializeQueued()`, refreshes and backfills use a queue. Every built-in provider has one.
