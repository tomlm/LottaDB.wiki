# Background Work

Some work is too slow or too unreliable to do inside a save: a call to a model, a file to parse, an email to send. Put it in a **queued** action. The save returns at once, and LottaDB runs the work later, retries it when it fails, and keeps track of what is stuck.

Each queued action is the queued form of an in-save one:

| The work | In the save | Queued |
| --- | --- | --- |
| Runs a task; the object is input only | [`.Do()`](Rule-Actions#do-run-a-task-in-the-save) | [`.DoQueued()`](#run-a-task-doqueued) |
| Changes the object itself | [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save) | [`.ModifyQueued()`](#change-the-object-modifyqueued) |

Both are [[Rule Actions]].

## When to queue

| Queue it when | Keep it in the save when |
| --- | --- |
| It calls a model or another service | It only touches the database |
| It can fail for reasons outside your control | A failure is a bug |
| It takes more than a few milliseconds | It is quick |
| The caller does not need the result at once | The caller reads the result straight after saving |

## Change the object: `.ModifyQueued()`

```csharp
config.Rules.When<Note>(n => Changed(n.Content)).ModifyQueued(Summarize);

static async Task Summarize(Note note, RuleContext context, CancellationToken ct)
{
    note.Summary = await model.SummarizeAsync(note.Content, ct);
}
```

What happens:

| Step | |
| --- | --- |
| 1 | `SaveAsync(note)` returns as soon as the note is stored |
| 2 | A message for `Note/summarize` waits in the `Note` queue |
| 3 | The handler is given a copy of the note as it is then, and sets `Summary` |
| 4 | LottaDB sees the copy differs and writes it back |

- The handler only edits the object. It does not save it.
- **Name the inputs with [`Changed()`](Rule-Events#changed-only-when-something-changed).** It does two jobs:
  - The rule runs only when the content changed, so writing the summary back does not start it again.
  - If someone saved the note while the model was working, the summary is still applied to the newer version as long as the content is the same.

More examples:

```csharp
// An embedding for vector search
config.Rules.When<Passage>(p => Changed(p.Text)).ModifyQueued(Embed);

// Text out of an uploaded file
config.Rules.When<Attachment>(a => Changed(a.BlobName)).ModifyQueued(ExtractText);

// Classification, only for mail that is not yet filed
config.Rules.When<Mail>(m => Changed(m.Subject, m.Body) && m.Folder == null).ModifyQueued(Classify);
```

### Concurrent edits

| While the handler ran | Result |
| --- | --- |
| Nobody saved the object | The copy is written back |
| Someone saved it; the [`Changed()`](Rule-Events#changed-only-when-something-changed) inputs are the same, and they did not touch the properties the handler set | The handler's properties are applied to the newer version |
| Someone changed an input | The result is dropped. Their save queued a fresh run. |
| The filter has no [`Changed()`](Rule-Events#changed-only-when-something-changed) and someone saved the object | The result is dropped |

The handler is never called again because of a conflict, so a slow model call is not repeated needlessly.

## Run a task: `.DoQueued()`

```csharp
config.Rules.When<Note>(n => Changed(n.IsPublished) && n.IsPublished)
    .DoQueued("notify", async (note, context, ct) =>
        await mail.SendAsync(note, idempotencyKey: context.IdempotencyKey, ct));
```

- **Delivered at least once.** A run can be repeated after a crash or a timeout. Give `context.IdempotencyKey` to the other service; it is the same on every retry of one piece of work.
- `Changed(n.IsPublished) && n.IsPublished` means "was just published". Without [`Changed()`](Rule-Events#changed-only-when-something-changed), every later save of a published note would notify again.
- `context.Attempt` says which run this is, for logging.
- Changes the handler makes to the object are not stored. That is what [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue) is for.

More examples:

```csharp
config.Rules.When<Order>(o => Changed(o.Status) && o.Status == "Shipped").DoQueued(SendShippingEmail);
config.Rules.When<Customer>(c => Changed(c.Email)).DoQueued(SyncToCrm);
```

## Several steps for one object

Queued actions for one save run in a fixed order: [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue), then [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue).

```csharp
config.Rules.When<Document>(d => Changed(d.Body))
    .ModifyQueued(Summarize)              // 1. fills in d.Summary
    .DoQueued(PushToSearchService);       // 2. sees the summary
```

A step that fails is retried by itself. The steps that succeeded are not run again.

## After a delete

`.WhenDeleted<T>().DoQueued()` runs a task from the queue once an object is gone, with the same retries:

```csharp
config.Rules.WhenDeleted<Note>(n => n.IsPublished).DoQueued(RemoveFromSearchService);
```

The handler is given the object as it was. LottaDB keeps the deleted object aside until the last of its queued rules has run, then removes it for good; meanwhile its key is free and nothing can read it. See [[Rule Events]].

## Slow work behind a view

[`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) runs inside the save, so keep its projection quick. When the projection itself is slow, use [`.MaterializeQueued()`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue): the same rule, run from the queue with retries. See [[Materialized Objects]].

## Writing a handler that is safe

| Rule | Why |
| --- | --- |
| Safe to run twice | Everything queued is delivered at least once |
| Reads the object it is given, not one captured earlier | It is given the object as it is when the run comes up |
| Honours the `CancellationToken` | A run that outlasts `RuleTimeout` is cancelled and counted as a failure |
| Throws when it fails | That is what starts a retry |

## When it fails

- A failed run is retried after `RuleRetryDelay` (2 s), doubling each time up to 5 minutes.
- After `RuleMaxAttempts` (5) runs the work is **set aside**, and nothing more happens until you act:

```csharp
var status = await db.Rules.StatusAsync();
foreach (var rule in status.Rules.Where(r => r.Poisoned > 0))
    Console.WriteLine($"{rule.Rule}: {rule.Poisoned} set aside, last error: {rule.LastError}");

await db.Rules.RetryAsync("summarize");      // run it again
await db.Rules.DiscardAsync("summarize");    // or drop it
```

## Several objects in one call

When the cost is mostly the call, not the object (a batch API, a model given several texts at once), use [`.DoQueuedBatch()`](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) or [`.ModifyQueuedBatch()`](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call). The handler is given what is ready, up to the batch size, and marks the objects it could not do:

```csharp
config.Rules.When<Thread>(t => Changed(t.Summary)).ModifyQueuedBatch("classify", 10, async (batch, ct) =>
{
    var answers = await model.ClassifyAsync(batch.Select(b => b.Item.Summary), ct);
    foreach (var (item, answer) in batch.Zip(answers))
        if (answer is null) item.Fail(new InvalidDataException("no answer"));
        else item.Item.Topics = answer.Topics;
});
```

Each object is still retried and set aside by itself, and work being retried is run alone.

## Running it again for everything

When a rule is new, or its handler changed:

```csharp
await db.Rules.BackfillAsync("summarize");   // queues the rule for every object its filter is true for
```

## How much runs at once

`MaxConcurrency` (4) is how many objects' queued work is in progress at once. Two runs for the same object never overlap within a process.

See [[Operating Rules]] for the rest: settings, status in full, and testing.
