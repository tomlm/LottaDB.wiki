# Rule Events

Events define when a handler should be executed. An event is the first half of a [[rule|Rules]]; the second half is an action, see [[Rule Actions]].

## Event Methods

| Method | Description | Example | Actions it allows |
| --- | --- | --- | --- |
| [**.When\<T\>()**](#whent-a-save) | An object of type `T` is saved: created or changed. | `config.Rules.When<Note>()` | [`.Do()`](Rule-Actions#do-run-a-task-in-the-save), [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue), [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save), [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue), [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects), [`.MaterializeQueued()`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) |
| [**.WhenDeleted\<T\>()**](#whendeletedt-a-delete) | An object of type `T` is deleted. The action is given the object as it was. | `config.Rules.WhenDeleted<Note>()` | [`.Do()`](Rule-Actions#do-run-a-task-in-the-save), [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue) |
| [**.Every()**](#every-a-schedule) | A time comes round, by interval or cron expression. No object is involved. | `config.Rules.Every("0 2 * * *")` | [`.Do()`](Rule-Actions#on-a-schedule-do) |
| [**.After()**](#afterdelay-some-time-after-the-save) | Follows `.When<T>()`: the work runs that long after the save. | `.After(TimeSpan.FromDays(3))` | [`.Do()`](Rule-Actions#after-a-delay-do-and-modify), [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify) |
| [**.At()**](#atitem--time-at-a-time-the-object-holds) | Follows `.When<T>()`: the work runs at a time taken from the object. | `.At(s => s.ExpiresAt)` | [`.Do()`](Rule-Actions#after-a-delay-do-and-modify), [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify) |

A filter passed to `.When<T>()` or `.WhenDeleted<T>()` is the rule's condition: see [Filters](#filters-only-some-objects) and [`Changed()`](#changed-only-when-something-changed).

> NOTE
>
> An event for a base type also fires for derived types: a `.When<BlobFile>()` rule fires for a saved `BlobPhoto`.

## `.When<T>()`: a save

```csharp
RuleBuilder<T> When<T>(Expression<Func<T, bool>>? filter = null) where T : class, new()
```

```csharp
config.Rules.When<Note>().Do(RefreshAuthorStats);
```

With no filter, the rule fires for every save of a `Note`, new or changed. "Save" covers `SaveAsync`, `SaveManyAsync` and `ChangeAsync`.

## Filters: only some objects

```csharp
config.Rules.When<Note>(n => n.IsPublished).Do(AddToFeed);
```

The filter says which objects the rule is for.

> NOTE
>
> A filter runs inside the save. Keep it quick, and look only at the object.

- A plain filter describes a **state**. `n => n.IsPublished` is true on every save of a published note, not only on the save that published it.
- A filter that throws puts its error in the save's `ObjectResult.Errors`. The save still happens.

When the filter is checked depends on the action:

| Action | Checked | When false |
| --- | --- | --- |
| [`.Do()`](Rule-Actions#do-run-a-task-in-the-save), [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save) | In the save, before the handler | The handler does not run |
| [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue), [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue) | In the save, and again when the queued run comes up | In the save: nothing is queued. At the run: the rule is skipped. |
| [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) | In the save | What the object produced is deleted |
| [`.MaterializeQueued()`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) | In the save | A run is queued, which deletes what the object produced |
| Delayed [`.Do()`](Rule-Actions#after-a-delay-do-and-modify), [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify) | In the save, and again when the time comes | In the save: no wait starts. When the time comes: the rule is skipped. |

The second check is on the object as it is at that time. An object that stopped matching while its work was waiting is skipped.

## `Changed()`: only when something changed

```csharp
using static Lotta.Rule;

config.Rules.When<Note>(n => Changed(n.IsPublished) && n.IsPublished).DoQueued(NotifyFollowers);
config.Rules.When<Mail>(m => Changed(m.Subject, m.Body)).ModifyQueued(Classify);
```

`Changed(a, b, ...)` is true when any of the values differs from the version the save replaces. It turns a state into an **event**.

| Filter | Fires |
| --- | --- |
| `n => n.IsPublished` | On every save of a published note |
| `n => Changed(n.IsPublished) && n.IsPublished` | On the save that publishes a note |
| `n => Changed(n.Content)` | On a save that changes the content, and on a new note |
| `m => Changed(m.Subject, m.Body)` | On a save that changes either |

How it works:

- A new object counts as changed.
- Nothing extra is stored. A loaded object carries the JSON it was loaded with, and the save compares against that.
- An object saved without having been loaded is compared with the stored version, which is read first. This read happens only for types that have `Changed()` rules.
- When a queued run comes up, and in a backfill, `Changed()` is taken to be true and the rest of the filter is checked.
- `Changed()` only means something inside a filter. Calling it anywhere else throws `InvalidOperationException`.

`Changed()` also tells two actions what their inputs are:

| Action | Extra meaning |
| --- | --- |
| [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue) | Names the handler's inputs. A result is applied to a newer version of the object only when these are still the same. See [[Rule Actions]]. |
| [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) | Names the projection's inputs. The projection is skipped on saves that leave them alone. See [[Materialized Objects]]. |

## `.WhenDeleted<T>()`: a delete

```csharp
DeletedRuleBuilder<T> WhenDeleted<T>(Expression<Func<T, bool>>? filter = null) where T : class, new()
```

```csharp
config.Rules.WhenDeleted<Note>().Do((note, context, ct) =>
    context.Db.DeleteManyAsync<Comment>(c => c.NoteId == note.NoteId, ct));
```

A delete has one kind of work, in both forms:

| Action | Runs | On failure |
| --- | --- | --- |
| `.Do(handler)` | Inside the delete, after the object is removed | Reported in the delete's `ObjectResult.Errors` |
| `.DoQueued([name,] handler)` | Later, from the queue | Retried, then set aside |

```csharp
// Tell an outside service the note is gone, with retries
config.Rules.WhenDeleted<Note>(n => n.IsPublished).DoQueued(RemoveFromSearchService);
```

- Either way the handler is given the object as it was.
- The filter looks at the deleted object. It cannot use [`Changed()`](#changed-only-when-something-changed) (`ArgumentException`).
- There is no [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save) (nothing is left to change) and no [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) (what a [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects) rule produced for the object is deleted for you).
- For [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue), the deleted object is kept aside as a **tombstone** until its rules have run:
  - The object's key is free at once. Saving a new object under it does not disturb the rules of the delete.
  - No read, query or search sees a tombstone.
  - One queue message lists all the delete's queued rules. Each is given the object as it was, under its own key.
  - When the last rule has run, the tombstone is removed. A rule that is set aside keeps it until that work is retried or discarded.
  - An object of any size works, as for a save.
- A [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue) rule for deletes cannot be backfilled: there are no stored objects to run it for.

## `.After(delay)`: some time after the save

```csharp
DelayedRuleBuilder<T> After(TimeSpan delay)
```

```csharp
config.Rules.When<Invite>(i => Changed(i.SentAt) && !i.Accepted)
    .After(TimeSpan.FromDays(3))
    .Do(SendReminder);
```

- What follows is [`.Do()`](Rule-Actions#after-a-delay-do-and-modify) (run a task) or [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify) (change the object). Both run from the queue when the time comes, and are retried like [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue) and [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue).
- The filter is checked in the save, and **again when the time comes**. An invite accepted in the meantime gets no reminder.
- The delay may be longer than the 7 days a queue can hide a message. The wait is then made in steps.
- A negative delay throws `ArgumentOutOfRangeException`.

> NOTE
>
> Every matching save starts a wait of its own. Name the change that starts it with [`Changed()`](#changed-only-when-something-changed), or every save of the object starts another.

## `.At(item => time)`: at a time the object holds

```csharp
DelayedRuleBuilder<T> At(Func<T, DateTimeOffset?> time)
```

```csharp
config.Rules.When<Session>().At(s => s.ExpiresAt).Do(EndSession);
config.Rules.When<Trial>().At(t => t.EndsAt).Modify(MarkExpired);
```

The time is read in the save and **again when it comes**:

| The object then gives | Result |
| --- | --- |
| The same time, or an earlier one | The action runs |
| A later time (the session was extended) | The action waits for it |
| Null | The action is dropped |

- What follows is [`.Do()`](Rule-Actions#after-a-delay-do-and-modify) or [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify), run from the queue, as after [`.After()`](#afterdelay-some-time-after-the-save).
- A time already past runs the action as soon as it can be.
- Every save starts a wait, so a time that is changed can run the action more than once. Make the handler safe to run twice.

## `.Every()`: a schedule

```csharp
ScheduleBuilder Every(TimeSpan interval)
ScheduleBuilder Every(string cron, TimeZoneInfo? timeZone = null)
```

```csharp
config.Rules.Every(TimeSpan.FromHours(24)).Do(SyncWithGraph);

config.Rules.Every("0 2 * * *", TimeZoneInfo.FindSystemTimeZoneById("Pacific Standard Time"))
    .Do(NightlyCleanup);      // 02:00 local time, every day
```

| Parameter | What it is |
| --- | --- |
| `interval` | The first run is one interval after the schedule is first seen. Each later run is one interval after the one before was started. Zero or negative throws. |
| `cron` | Five fields (minute, hour, day of month, month, day of week), or six with seconds first. Text that is not a cron expression throws `ArgumentException`. |
| `timeZone` | The zone the cron expression is in. UTC when null. |

- [`.Do()`](Rule-Actions#on-a-schedule-do) is the only action, and its handler takes no object: `(RuleContext context, CancellationToken ct)`.
- When several processes have the database open, one of them runs each time.

See [[Scheduled and Delayed Work]] for how schedules run and what they store.

## Events on an open database

`db.Rules.When<T>(filter?)` and `db.Rules.WhenDeleted<T>(filter?)` start a rule on an open database. Only [`.Do()`](Rule-Actions#do-run-a-task-in-the-save) is available there, and it returns a handle that removes the rule when disposed:

```csharp
using var rule = db.Rules.When<Note>(n => n.IsPublished).Do(Refresh);
```
