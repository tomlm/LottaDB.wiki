# Operating Rules

How [[rules|Rules]] run once they are configured, and how to watch and steer them.

## Where each action runs

| Action | Runs |
| --- | --- |
| [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save) | Inside the save, before the object is written |
| [`.Do()`](Rule-Actions#do-run-a-task-in-the-save), [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) | Inside the save or delete, after the object is written, before it returns |
| [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue), [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue), [`.MaterializeQueued()`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) | Later, from a queue |
| [`.After()`](Rule-Events#afterdelay-some-time-after-the-save) / [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds) then [`.Do()`](Rule-Actions#after-a-delay-do-and-modify) or [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify) | From a queue, when the time comes |
| A [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) refresh or backfill | From a queue |
| `.Every().Do()` | When its time comes |

## How queued work runs

- A save sends **one message** to the queue of the object's concrete type, listing the rules the save matched. The message never holds the object. A delayed rule gets a message of its own, hidden until its time.
- When the message comes up, the object is read once and the listed rules run in order: [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue), then [`.MaterializeQueued()`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) and any [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) refresh, then [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue).
- A handler is given the object **as it is when the run comes up**. If the object was deleted meanwhile, the work is dropped.
- Two runs for the same object never overlap within a process.
- `MaxConcurrency` objects are worked on at once.
- A [batch rule](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) takes up to its batch size of ready messages from a queue of its own and runs them as one call. Each message is still settled by itself. A message the batch cannot take (a retry, a second one for an object already in it) is put back, ready at once, and runs on its own.
- With `QueueMode.Auto` (the default), queued work and schedules run by themselves while the database is open.

Queued rules and [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) need queue storage. Every built-in provider (Azure, Memory, FileSystem, SQLite, Lucene) has it. A catalog without it throws `NotSupportedException` when the database opens.

## Failures

| Where the rule runs | Where its error goes |
| --- | --- |
| Inside a save or delete ([`.Do()`](Rule-Actions#do-run-a-task-in-the-save), [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save), [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects), a filter) | `ObjectResult.Errors` of that save or delete. The save or delete still happens. |
| From a queue | Retried. After `RuleMaxAttempts` runs, set aside. |
| A schedule | `RuleSchedule.LastError`. Not retried; the work runs again at the next time. |

```csharp
var result = await db.SaveAsync(note);
if (result.Errors.Count > 0)
{
    // log rule failures
}
```

Retries of queued work:

| | |
| --- | --- |
| What counts as a failure | The handler throws, the filter throws, or the run outlasts `RuleTimeout` |
| Delay | `RuleRetryDelay` before the second run, doubling each time, up to 5 minutes |
| Scope | The failed rule only. Rules that succeeded for that save are not run again. |
| Limit | After `RuleMaxAttempts` runs the work is set aside in the type's poison queue |
| Not a failure | The database is disposed mid-run. The work stays queued. |

## Status

```csharp
RulesStatus status = await db.Rules.StatusAsync();
```

`status.Rules` has one entry per queued rule, [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) rule and schedule. [`.Do()`](Rule-Actions#do-run-a-task-in-the-save) and [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save) in the save have no name and are not listed.

| `RuleStatus` | What it is |
| --- | --- |
| `Rule` | The identity: `Note/summarize`, `schedule/nightly-cleanup` |
| `Running` | Runs in progress in this process |
| `Poisoned` | Pieces of work set aside. A lower bound when more than 32 are set aside for the type. |
| `LastError` | The most recent failure in this process; null after a success |
| `Orphaned` | True when no rule in the configuration has this identity and set-aside work remains |

`status.Types` has one entry per object type that has had work queued:

| `RuleTypeStatus` | What it is |
| --- | --- |
| `Type` | The full name of the object type |
| `Waiting` | Messages in the type's queue, including any in progress, waiting for a retry, or waiting for their time. Approximate. |
| `Poisoned` | Work set aside for any rule of the type. Approximate. |
| `Orphaned` | True when the configuration has no queued rule for the type any more. Its waiting work is not run. |

Waiting work is counted per type, not per rule, because one message lists every rule a save matched.

## Retry, discard, backfill

```csharp
int n = await db.Rules.RetryAsync("summarize");      // run a rule's set-aside work again
n = await db.Rules.DiscardAsync("summarize");        // or drop it
n = await db.Rules.BackfillAsync("summarize");       // queue a rule for every object its filter is true for
```

| Method | What it does | Returns |
| --- | --- | --- |
| `RetryAsync(rule)` | Puts a rule's set-aside work back in its queue, with a fresh count of attempts | How many pieces were put back |
| `DiscardAsync(rule)` | Deletes a rule's set-aside work | How many were deleted |
| `BackfillAsync(rule)` | Queues the rule for every stored object its filter is true for now, as if each had just been saved | How many objects it was queued for |

- `rule` is the full identity (`Note/summarize`), or the name alone when only one rule has it. No match, or several, throws `ArgumentException`.
- **Backfill** is for a rule that is new, or whose handler or projection changed. It takes [`Changed()`](Rule-Events#changed-only-when-something-changed) to be true. It finds objects through the search index when the index can express the filter (`[Queryable]` properties compared with constants), and reads every object when it cannot.

## Renaming and removing rules

| Change | Waiting work | Set-aside work |
| --- | --- | --- |
| A rule is renamed | Run once by all of the type's queued rules | Listed under the old identity, marked `Orphaned` |
| A rule is removed | The same, if the type still has queued rules | The same |
| A type's last queued rule is removed | Not run; the type is listed as `Orphaned` | Stays until discarded |

For orphaned work, `RetryAsync("Note/old-name")` runs it with all of the type's current queued rules, and `DiscardAsync("Note/old-name")` drops it. Use the full identity.

## Testing

Set `QueueMode.Manual` and run the queued work yourself, so the test knows when it is done:

```csharp
var db = await catalog.GetDatabaseAsync("test", config =>
{
    config.QueueMode = QueueMode.Manual;
    config.Rules.When<Note>(n => Changed(n.Content)).ModifyQueued(Summarize);
});

await db.SaveAsync(new Note { NoteId = "n1", Content = "Hello" });
await db.DrainAsync();
Assert.NotNull((await db.GetAsync<Note>("n1"))!.Summary);
```

```csharp
Task<int> DrainAsync(int? max = null, CancellationToken cancellationToken = default)
```

- Runs schedules that are due, then the queued work that is waiting, and returns how much it ran.
- Work that is not due yet (a retry's delay, an [`.After()`](Rule-Events#afterdelay-some-time-after-the-save), an [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds)) stays waiting.
- With `QueueMode.Manual` it is the only thing that runs queued rules.

In-save actions ([`.Do()`](Rule-Actions#do-run-a-task-in-the-save), [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save), [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects)) need none of this: they are done when the save returns.

## Settings

Set on the configuration; see [[Configuration]].

| Setting | Default | What it does |
| --- | --- | --- |
| `QueueMode` | `Auto` | `Auto`: queued rules and schedules run by themselves. `Manual`: only in `db.DrainAsync()`. |
| `MaxConcurrency` | 4 | How many objects' queued rules are worked on at once |
| `RuleMaxAttempts` | 5 | Runs of a rule for an object before its work is set aside |
| `RuleRetryDelay` | 2 s | The wait before the second run; doubles each time, up to 5 minutes |
| `RuleTimeout` | 5 min | How long one run of a rule may take; a batch may take it for each of its objects |
| `MaxQueueHops` | 16 | How long a chain of queued rules triggering one another may get before the next link is set aside |

## Keep in mind

- **Everything queued is delivered at least once.** Write queued handlers so that running twice is harmless.
- **[`.RefreshWhen<TOther>()`](Materialized-Objects#refresh-when-the-projection-reads-other-objects) and `BackfillAsync` find objects through the search index**, which lags writes made by other processes by up to `MaxSearchStaleness`.
- **Deletes have [`.Do()`](Rule-Events#whendeletedt-a-delete) and [`.DoQueued()`](Rule-Events#whendeletedt-a-delete) only.** There is no `.Modify()` and no `.Materialize()` for a delete.
- **A failed schedule run is not retried** before its next time.
- **Chains are bounded.** [`.Do()`](Rule-Actions#do-run-a-task-in-the-save) rules stop when the same type appears twice in a chain. Queued rules that trigger one another stop after `MaxQueueHops` links.

For what is stored (queues, the `_produced` and `_source` columns, schedule records), see [[Architecture]].
