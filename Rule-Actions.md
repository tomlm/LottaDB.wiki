# Rule Actions

Actions define the code you want to execute when the conditions are right. An action is the second half of a [[rule|Rules]]; the first half is an event, see [[Rule Events]].

## Action Methods

| Action | Methods | Description | Example |
| --- | --- | --- | --- |
| **Do** | [**.Do()**](#do-run-a-task-in-the-save) / [**.DoQueued()**](#doqueued-run-a-task-from-the-queue) | Execute code when an object changes. The object is input only. | Send an email, update a counter |
| **Modify** | [**.Modify()**](#modify-change-the-object-in-the-save) / [**.ModifyQueued()**](#modifyqueued-change-the-object-from-the-queue) | Modify the object. The handler edits it, LottaDB stores it. | Stamp a time, write a summary |
| **Materialize** | [**.Materialize()**](#materialize-keep-derived-objects) / [**.MaterializeQueued()**](#materializequeued-keep-derived-objects-from-the-queue) | Maintain and create objects that are related to this object. The handler returns what should exist. | A view, a set of links |

### Queued methods

Normally actions are executed **immediately** in the context of the Save/Change to the database. The **Queued** methods defer the action execution via a durable queue, ensuring that the action is performed as a background task.

| Details | Immediate | Queued |
| --- | --- | --- |
| **The save waits for it** | Yes | No |
| **Objects** | The object being saved | The object as it is when the handler is executed |
| **On failure** | Reported in `ObjectResult.Errors`; the save still happens | Retried, then set aside |
| **Runs** | Once | At least once |

### Batch methods

[**.DoQueuedBatch()**](#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) and [**.ModifyQueuedBatch()**](#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) are [`.DoQueued()`](#doqueued-run-a-task-from-the-queue) and [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue) for work whose cost is mostly per call: the handler is given several objects at once.

### Several actions

Several actions may follow one event:

```csharp
config.Rules.When<Document>(d => Changed(d.Body))
    .Modify(StampModifiedAt)
    .ModifyQueued(Summarize)
    .DoQueued(PushToSearchService);
```

> NOTE
>
> An event with no action makes opening the database throw `InvalidOperationException`.

## The handler

[`.Do()`](#do-run-a-task-in-the-save), [`.DoQueued()`](#doqueued-run-a-task-from-the-queue), [`.Modify()`](#modify-change-the-object-in-the-save) and [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue) take the same handler:

```csharp
delegate Task RuleHandler<in T>(T item, RuleContext context, CancellationToken cancellationToken);

static async Task Summarize(Note note, RuleContext context, CancellationToken ct) { ... }
```

| Parameter | What it is |
| --- | --- |
| `item` | The object that was saved or deleted. For [`.Modify()`](#modify-change-the-object-in-the-save), the object about to be written. For [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue), a copy to edit. It carries its key and ETag (`item.GetKey()`, `item.GetETag()`). |
| `context` | See below |
| `cancellationToken` | In the save, the save's token. For a queued action, cancelled when the run outlasts `RuleTimeout` (a failure), or when the database is disposed (not a failure: the work stays queued). |

| `RuleContext` member | What it is |
| --- | --- |
| `Db` | The database the rule runs on, to query, save or delete anything |
| `Rule` | The rule's name, such as `summarize`. Empty for [`.Do()`](#do-run-a-task-in-the-save) and [`.Modify()`](#modify-change-the-object-in-the-save), which have none. |
| `Attempt` | 1 on the first run, 2 on the first retry, and so on. Always 1 in the save. |
| `IdempotencyKey` | The same on every retry of one piece of work. Made from the object's type, key and ETag at the save that caused the run, and the rule's name. |

## `.Do()`: run a task, in the save

```csharp
RuleBuilder<T> Do(RuleHandler<T> handler)
```

```csharp
config.Rules.When<Note>().Do(RefreshAuthorStats);

static async Task RefreshAuthorStats(Note note, RuleContext context, CancellationToken ct)
{
    var count = context.Db.Search<Note>().Count(n => n.AuthorId == note.AuthorId);
    await context.Db.SaveAsync(new AuthorStats { Id = note.AuthorId, Notes = count }, ct);
}
```

**Useful for:**

- Counters and totals that many objects feed (aggregates).
- Cascading a delete to related objects: `.WhenDeleted<Note>().Do()`.
- Refreshing a UI when data changes, with `db.Rules` (below).
- Anything where the caller should see the result as soon as the save returns.

**How it behaves:**

- Runs after the object is written and indexed, so a search inside the handler already sees the change.
- The save does not return until the handler is done.
- What the handler saves or deletes is part of the save's `ObjectResult.Changes`.
- Changes the handler makes to `item` are **not** stored. Use [`.Modify()`](#modify-change-the-object-in-the-save) for that.
- Never retried. What it throws is in `ObjectResult.Errors`; the save still happens.
- If the same type appears twice in a chain of `.Do()` rules triggering one another, processing stops there.

**On an open database**, `db.Rules` adds a `.Do()` rule and removes it when the handle is disposed:

```csharp
using var rule = db.Rules.When<Note>().Do((note, context, ct) =>
{
    RefreshNoteList();
    return Task.CompletedTask;
});
```

## `.DoQueued()`: run a task, from the queue

```csharp
RuleBuilder<T> DoQueued(string name, RuleHandler<T> handler)
RuleBuilder<T> DoQueued(RuleHandler<T> handler)            // named after the method
```

```csharp
config.Rules.When<Note>(n => Changed(n.IsPublished) && n.IsPublished)
    .DoQueued("notify", async (note, context, ct) =>
        await mail.SendAsync(note, idempotencyKey: context.IdempotencyKey, ct));
```

**Useful for:**

- Email, push notifications, webhooks.
- Calls to another service or system of record.
- Any task too slow or too unreliable to make the save wait for.
- The same after a delete: `.WhenDeleted<Note>().DoQueued(RemoveFromSearchService)`. The handler is given the object as it was. See [[Rule Events]].

**How it behaves:**

- The save returns at once. The handler runs later.
- Every save the filter is true for queues it.
- **Delivered at least once.** It may run more than once for one save, so give `context.IdempotencyKey` to an outside service so it can drop duplicates.
- Retried with a delay that doubles; set aside after `RuleMaxAttempts` runs.
- Changes the handler makes to `item` are not stored. Use [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue) for that.

More: [[Background Work]].

## `.Modify()`: change the object, in the save

```csharp
RuleBuilder<T> Modify(RuleHandler<T> handler)
```

```csharp
config.Rules.When<Note>().Modify((note, context, ct) =>
{
    note.ModifiedAt = DateTimeOffset.UtcNow;
    note.Slug = Slugify(note.Title);
    return Task.CompletedTask;
});
```

**Useful for:**

- Stamping a time or a user.
- Normalising a value: trimming, lower-casing, a slug.
- Working out one property from others, when that is quick.

**How it behaves:**

- Runs **before** the object is written. The one write stores what the handler changed.
- The handler is given the caller's own object, so the caller sees the change when the save returns.
- `.Modify()` actions run in the order they were added, before any [`.Do()`](#do-run-a-task-in-the-save) or [`.Materialize()`](#materialize-keep-derived-objects), which see the object as changed.
- [`Changed()`](Rule-Events#changed-only-when-something-changed) in the filter compares what the caller is saving with the version it replaces.
- The save waits for it. Keep it quick; for slow work use [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue).
- The handler must not change the object's key.
- It runs on every save of the type the filter is true for: `SaveAsync`, `SaveManyAsync`, `ChangeAsync`, and the write an [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue) makes.
- Never retried. What it throws is in `ObjectResult.Errors`, and the object is still saved, as the handler left it.

## `.ModifyQueued()`: change the object, from the queue

```csharp
RuleBuilder<T> ModifyQueued(string name, RuleHandler<T> handler)
RuleBuilder<T> ModifyQueued(RuleHandler<T> handler)        // named after the method
```

```csharp
config.Rules.When<Note>(n => Changed(n.Content)).ModifyQueued(Summarize);

static async Task Summarize(Note note, RuleContext context, CancellationToken ct)
{
    note.Summary = await model.SummarizeAsync(note.Content, ct);
}
```

**Useful for:**

- Summaries, embeddings and classification from a model.
- Text extracted from an uploaded file.
- Anything looked up from a slow service and stored on the object.

**How it behaves:**

- The save returns at once. The handler runs later.
- The handler is given a **copy**, edits it, and returns nothing.
- Afterwards LottaDB compares the copy with the original and writes it back only if something changed.
- The rule's own write does not start the rule again.
- Retried with a delay that doubles; set aside after `RuleMaxAttempts` runs. It may run more than once for one save.

**When someone else saved the object while the handler ran:**

| Situation | Result |
| --- | --- |
| The filter names inputs with [`Changed()`](Rule-Events#changed-only-when-something-changed), they are still the same, and nobody touched the properties the handler set | Only the handler's properties are applied to the newer version |
| Anything else | The result is dropped. A save that changed the inputs queued a fresh run. |

The handler is never called again because of a conflict. This is why a `.ModifyQueued()` rule's filter should name its inputs with [`Changed()`](Rule-Events#changed-only-when-something-changed).

More: [[Background Work]].

## `.Modify()` or `.ModifyQueued()`?

| | `.Modify()` | `.ModifyQueued()` |
| --- | --- | --- |
| The handler is given | The object being saved | A copy of the stored object |
| Writes | None of its own: the save's write carries it | One more, if the copy changed |
| The caller sees the change | When the save returns | On a later read |
| Good for | Quick, certain work | Slow or unreliable work |

## `.DoQueuedBatch()` and `.ModifyQueuedBatch()`: several objects in one call

```csharp
RuleBuilder<T> DoQueuedBatch(string name, int batchSize, BatchRuleHandler<T> handler)
RuleBuilder<T> DoQueuedBatch(int batchSize, BatchRuleHandler<T> handler)        // named after the method
RuleBuilder<T> ModifyQueuedBatch(string name, int batchSize, BatchRuleHandler<T> handler)
RuleBuilder<T> ModifyQueuedBatch(int batchSize, BatchRuleHandler<T> handler)    // named after the method

public delegate Task BatchRuleHandler<T>(RuleBatch<T> batch, CancellationToken cancellationToken);
```

```csharp
// Tag mail in Outlook, 20 messages to one Graph $batch call
config.Rules.When<Message>(m => Changed(m.Categories))
    .DoQueuedBatch("outlook-tag", 20, async (batch, ct) =>
    {
        var responses = await graph.BatchAsync(batch.Select(b => Patch(b.Item, b.Context.IdempotencyKey)), ct);
        foreach (var (item, response) in batch.Zip(responses))
            if (!response.IsSuccess)
                item.Fail(new HttpRequestException(response.Error));
    });

// Classify ten threads with one model call
config.Rules.When<Thread>(t => Changed(t.Summary))
    .ModifyQueuedBatch("classify", 10, async (batch, ct) =>
    {
        var answers = await model.ClassifyAsync(batch.Select(b => b.Item.Summary), ct);
        foreach (var (item, answer) in batch.Zip(answers))
            if (answer is null)
                item.Fail(new InvalidDataException("no answer for this thread"));
            else
                item.Item.Topics = answer.Topics;
    });
```

**Useful for:**

- A service with a batch call: Graph's `$batch`, a bulk API.
- A model given several texts at once: embeddings, classification, short summaries.
- Any queued work whose cost is mostly the call, not the object.

**The batch:**

| | |
| --- | --- |
| `batch` | A `RuleBatch<T>`: a list of `RuleBatchItem<T>`, never empty, each a different object. Also `batch.Db` and `batch.Rule`. |
| `batch[i].Item` | The object as it is when the batch runs. For `.ModifyQueuedBatch()`, a copy to edit. |
| `batch[i].Context` | That object's own run: its `Attempt` and its `IdempotencyKey`. |
| `batch[i].Fail(error)` | That object's work failed. The others are not affected. |
| `batchSize` | The most objects one call is given: 1 to `Rule.MaxBatchSize` (32). |

**How it behaves:**

- **A batch is whatever is ready.** It never waits to fill: a single save is run at once, as a batch of one.
- **Each object is still its own work.** When the handler returns, every object not marked with `Fail()` is done. A failed one is retried and set aside by itself, as for [`.DoQueued()`](#doqueued-run-a-task-from-the-queue). Throwing fails them all.
- **Retries run alone.** Work that has failed before is never put in a batch, so one bad object cannot keep failing the others.
- **Time.** A batch may take `RuleTimeout` for each of its objects.
- **A queue of its own.** A batch rule's work is kept apart from the type's other queued rules, so it is not run in their order.
- **One at a time when it must be:** `db.DrainAsync(max)` with a limit, and a retry, give the handler a batch of one.
- A save of one of the batch's own objects inside the handler does not start the rule again.

**`.ModifyQueuedBatch()` writes back** the copies the handler changed and did not fail, all together, each only if its object is still the version it was copied from. When one was saved by someone else meanwhile, each is written by itself, exactly as [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue) writes, with the same [conflict rules](#modifyqueued-change-the-object-from-the-queue). The result is that of a run for each object alone. A failed copy is never written, however far the handler got with it.

To keep a service within its limits, give the rule a concurrency limit of its own; it then counts batches:

```csharp
.DoQueuedBatch("outlook-tag", 20, TagAsync, new QueuedRuleOptions { MaxConcurrency = 1 });   // one batch in flight
```

The `embed` rule LottaDB registers for vector fields is a `.ModifyQueuedBatch()`. See [[Vector Search]].

## `.Materialize()`: keep derived objects

```csharp
MaterializeBuilder<T> Materialize<TView>(string name, projection)
MaterializeBuilder<T> Materialize<TView>(projection)       // named after the method, or the type produced
```

```csharp
config.Rules.When<Note>().Materialize(note =>
    new NoteView { Id = $"nv-{note.NoteId}", Content = note.Content });
```

**Useful for:**

- Materialized views: a read model shaped for a screen or a query.
- Link and edge objects made from an object's references.
- Parts of a document stored as objects of their own (passages, chunks, lines).

**How it behaves:**

- The projection returns what should exist for the object. LottaDB saves what is new or different, deletes what is no longer returned, and deletes all of it when the object is deleted.
- Runs inside the save, so the result is there when `SaveAsync` returns.
- The filter is the projection's scope: when it becomes false for an object, what the object produced is deleted.

Projection shapes (`TView : class, new()`):

| Projection | For |
| --- | --- |
| `Func<T, TView?>` | One object; null for none |
| `Func<T, IEnumerable<TView>>` | Several objects; empty for none |
| `Func<T, RuleContext, CancellationToken, Task<TView?>>` | One object, built with reads of other objects |
| `Func<T, RuleContext, CancellationToken, Task<IEnumerable<TView>>>` | Several objects, built with reads |

`.Materialize()` returns a `MaterializeBuilder<T>`:

| Method | What it does |
| --- | --- |
| `.RefreshWhen<TOther>(sources)` | Runs the projection again when an object it reads is saved or deleted |
| `.RefreshWhen<TOther>(when, sources)` | The same, only for the saves `when` is true for |

More: [[Materialized Objects]].

## `.MaterializeQueued()`: keep derived objects, from the queue

```csharp
config.Rules.When<Note>().MaterializeQueued(ProjectNeighbourhood);

static async Task<IEnumerable<Neighbour>> ProjectNeighbourhood(Note note, RuleContext context, CancellationToken ct)
{
    // walks the notes this one links to, and the notes those link to
}
```

[`.Materialize()`](#materialize-keep-derived-objects), queued: the same projections, the same `.RefreshWhen<TOther>()`, the same ownership of what is produced.

**Useful for:**

- A projection that reads many other objects, such as one that walks a graph.
- A projection that calls a model or another service.
- Any view the save should not wait for.

**How it differs from [`.Materialize()`](#materialize-keep-derived-objects):**

| | [`.Materialize()`](#materialize-keep-derived-objects) | `.MaterializeQueued()` |
| --- | --- | --- |
| The derived objects exist | When the save returns | Shortly after |
| A projection that throws | In the save's `ObjectResult.Errors` | Retried, then set aside; shown in `StatusAsync` |
| Deleting the object | Deletes what it produced, in the delete | The same |

More: [[Materialized Objects]].

## After a delay: `.Do()` and `.Modify()`

After [`.After()`](Rule-Events#afterdelay-some-time-after-the-save) or [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds) there are two actions, and both run from the queue when the time comes:

```csharp
DelayedRuleBuilder<T> Do(string name, RuleHandler<T> handler)
DelayedRuleBuilder<T> Do(RuleHandler<T> handler)           // named after the method
DelayedRuleBuilder<T> Modify(string name, RuleHandler<T> handler)
DelayedRuleBuilder<T> Modify(RuleHandler<T> handler)       // named after the method
```

```csharp
config.Rules.When<Invite>(i => Changed(i.SentAt) && !i.Accepted)
    .After(TimeSpan.FromDays(3)).Do(SendReminder);
config.Rules.When<Trial>().At(t => t.EndsAt).Modify(MarkExpired);
```

| Delayed action | Behaves like | So it is |
| --- | --- | --- |
| `.After().Do()`, `.At().Do()` | [`.DoQueued()`](#doqueued-run-a-task-from-the-queue) | Retried, at least once, needs a name |
| `.After().Modify()`, `.At().Modify()` | [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue) | Edits a copy, written back, needs a name |

They have no `Queued` in the name because nothing delayed can run inside the save. More: [[Scheduled and Delayed Work]].

## On a schedule: `.Do()`

```csharp
ScheduleBuilder Do(string name, ScheduleHandler handler)
ScheduleBuilder Do(ScheduleHandler handler)                // named after the method

delegate Task ScheduleHandler(RuleContext context, CancellationToken cancellationToken);
```

```csharp
config.Rules.Every("0 2 * * *").Do(NightlyCleanup);
```

A schedule's handler takes no object. It runs when its time comes, in whichever process claims that time. A failed run is recorded and not retried. More: [[Scheduled and Delayed Work]].

## Rule names

Actions that run from a queue, [`.Materialize()`](#materialize-keep-derived-objects) and schedules need a name that stays the same across builds, because waiting work is filed under it. [`.Do()`](#do-run-a-task-in-the-save) and [`.Modify()`](#modify-change-the-object-in-the-save) in the save have no name.

| | |
| --- | --- |
| Identity | The type and the name: `Note/summarize`. A schedule is `schedule/nightly-cleanup`. |
| Format | 3 to 40 lower-case letters and digits, with single hyphens between them |
| Unique | Among the rules for the type |

| You write | Name |
| --- | --- |
| `.ModifyQueued("summarize", handler)` | `summarize` |
| `.ModifyQueued(Summarize)` | `summarize`, from the method |
| `.DoQueued(handlers.NotifyFollowersAsync)` | `notify-followers` (the `Async` suffix is dropped) |
| `.DoQueued(async (n, c, ct) => ...)` | Throws `ArgumentException`: a lambda must be given a name |
| `.DoQueuedBatch(20, TagAsync)` | `tag`, from the method |
| `.After().Do(SendReminder)` | `send-reminder` |
| `.Materialize(ProjectNoteView)` | `project-note-view`, from the method |
| `.Materialize(note => new NoteView { ... })` | `note-view`, from the type produced |
| `.Every().Do(NightlyCleanup)` | `nightly-cleanup` |

**Renaming a rule:**

| Action | What happens to the old name's work |
| --- | --- |
| [`.DoQueued()`](#doqueued-run-a-task-from-the-queue), [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue), [the batch methods](#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call), delayed [`.Do()`](#after-a-delay-do-and-modify) and [`.Modify()`](#after-a-delay-do-and-modify) | Waiting work is run once by all of the type's queued rules. Work that was set aside shows in `StatusAsync` as `Orphaned`. |
| [`.Materialize()`](#materialize-keep-derived-objects) | What the old name produced is handed to the new name the next time each source runs. |

## The order actions run in

| Where | Order |
| --- | --- |
| In the save, before the write | [`.Modify()`](#modify-change-the-object-in-the-save), in the order added |
| In the save, after the write | The built-in index handlers, then [`.Do()`](#do-run-a-task-in-the-save) and [`.Materialize()`](#materialize-keep-derived-objects) in the order added |
| From the queue, for one save | [`.ModifyQueued()`](#modifyqueued-change-the-object-from-the-queue), then [`.MaterializeQueued()`](#materializequeued-keep-derived-objects-from-the-queue), then [`.DoQueued()`](#doqueued-run-a-task-from-the-queue) |
| From a queue of its own | [The batch methods](#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call), not ordered with the rules above |

See [[Operating Rules]] for queues, retries and status.
