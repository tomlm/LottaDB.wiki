# Rules

A rule says **when** to do something and **what** to do.

```csharp
config.Rules.When<Note>(n => n.IsPublished).DoQueued(NotifyFollowers);
//           ^ event: a published note is saved   ^ action: run a task, from the queue
```

LottaDB owns the queues, retries and status.

Rules are like database triggers with one difference: **a rule never rolls back the save.** A rule that fails is reported or retried, and the object stays saved.

## Rule Concepts

Each rule has 2 parts.

| Part | Question it answers |
| --- | --- |
| **Event** | When does the rule fire? |
| **Action** | What work is done? |

## Events

Events define when a handler should be executed.

### Event Methods

| Event | Description | Example |
| ----- | ----------- | ------- |
| [**.When\<T\>()**](Rule-Events#whent-a-save) | An object of type `T` is saved: created or changed. | `config.Rules.When<Note>()` |
| [**.WhenDeleted\<T\>()**](Rule-Events#whendeletedt-a-delete) | An object of type `T` is deleted. The action is given the object as it was. | `config.Rules.WhenDeleted<Note>()` |
| [**.Every()**](Rule-Events#every-a-schedule) | A time comes round, by interval or cron expression. No object is involved. | `config.Rules.Every("0 2 * * *")` |

### Conditions

A condition is a filter passed to [`.When<T>()`](Rule-Events#whent-a-save) or [`.WhenDeleted<T>()`](Rule-Events#whendeletedt-a-delete). The rule fires only for objects the filter is true for.

| Condition | Description | Example |
| --- | --- | --- |
| **None** | Every save (or delete) of a `T` | `.When<Note>()` |
| **A state** | Every save while the object is in that state | `.When<Note>(n => n.IsPublished)` |
| [**Changed()**](Rule-Events#changed-only-when-something-changed) | Only a save that changes one of the named values. A new object counts as changed. | `.When<Note>(n => Changed(n.Content))` |
| **Changed() and a state** | Only the save that puts the object into that state | `.When<Note>(n => Changed(n.IsPublished) && n.IsPublished)` |

> NOTE
>
> A filter runs inside the save. Keep it quick, and look only at the object.


### Deferring execution

| You want                      | Write                                         | The work runs                       |
| ----------------------------- | --------------------------------------------- | ----------------------------------- |
| Some time after a save        | `.After(delay)` then [`.Do()`](Rule-Actions#after-a-delay-do-and-modify) or [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify)     | From the queue, when the time comes |
| At a time the object holds    | `.At(item => time)` then [`.Do()`](Rule-Actions#after-a-delay-do-and-modify) or [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify) | From the queue, when the time comes |
| Every so often, for no object | `.Every(interval or cron)` then [`.Do()`](Rule-Actions#on-a-schedule-do)         | When the time comes                 |

> NOTE
>
> [`.After()`](Rule-Events#afterdelay-some-time-after-the-save) and [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds) check the condition in the save and again when the time comes.


### Event scenarios

| You want to act                  | Write                                          |
| -------------------------------- | ---------------------------------------------- |
| On every save                    | [`.When<T>()`](Rule-Events#whent-a-save)                                   |
| While an object is in some state | `.When<T>(x => x.State)`                       |
| When a value changes             | `.When<T>(x => Changed(x.Value))`              |
| When an object enters a state    | `.When<T>(x => Changed(x.State) && x.State)`   |
| When an object is deleted        | [`.WhenDeleted<T>()`](Rule-Events#whendeletedt-a-delete)                            |
| Some time after a change         | `.When<T>(x => Changed(...)).After(delay)`     |
| At a time the object holds       | `.When<T>().At(x => x.Time)`                   |
| Every so often                   | `.Every(interval)` or `.Every(cron, timeZone)` |

## Actions

Actions define the code you want to execute when the conditions are right.

### Action Methods

| Action | Methods | Description | Example |
| --- | --- | --- | --- |
| **Do** | [**.Do()**](Rule-Actions#do-run-a-task-in-the-save) / [**.DoQueued()**](Rule-Actions#doqueued-run-a-task-from-the-queue) | Execute code when an object changes. | Send an email, update a counter |
| **Modify** | [**.Modify()**](Rule-Actions#modify-change-the-object-in-the-save) / [**.ModifyQueued()**](Rule-Actions#modifyqueued-change-the-object-from-the-queue) | Modify the object with additional information | Stamp a time, write a summary |
| **Materialize** | [**.Materialize()**](Rule-Actions#materialize-keep-derived-objects) / [**.MaterializeQueued()**](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) | Maintain and create objects that are related to this object | A view, a set of links |

### Queued methods

Normally actions are executed **immediately** in the context of the Save/Change to the database. The **Queued** methods defer the action execution via a durable Queue, ensuring that the action is performed as a background task.

[**.DoQueuedBatch()**](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) and [**.ModifyQueuedBatch()**](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) are queued methods whose handler is given several objects in one call: a batch API, a model given several texts at once.

### Action Scenarios

| The work                                                    | Action            |
| ----------------------------------------------------------- | ----------------- |
| Create/update a ViewModel whenever Model changes            | [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects)  |
| Create/update a ViewModel that is slow to build             | [`.MaterializeQueued()`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) |
| Add additional properties to an object whenever it changes. | [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save)       |
| Use LLM to generate additional properties for an object     | [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue) |
| Write a log for an object.                                  | [`.Do()`](Rule-Actions#do-run-a-task-in-the-save)           |
| Send a notification to user about the object.               | [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue)     |
| Call a service that takes many objects in one request       | [`.DoQueuedBatch()`](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) |
| Have a model classify or embed many objects in one call     | [`.ModifyQueuedBatch()`](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) |


## Examples

Rules are set in the database's configuration:

```csharp
using static Lotta.Rule;   // for Changed(...)

var db = await catalog.GetDatabaseAsync("mydb", config =>
{
    config.Store<Note>();
    config.Store<NoteView>();

    // Change the object, in the save: stamp every note as it is written
    config.Rules.When<Note>().Modify(StampModifiedAt);

    // Change the object, queued: summarize when the content changes
    config.Rules.When<Note>(n => Changed(n.Content)).ModifyQueued(Summarize);

    // Keep derived objects: one NoteView per note
    config.Rules.When<Note>().Materialize(note =>
        new NoteView { Id = $"nv-{note.NoteId}", Content = note.Content });

    // Run a task, in the save: keep a count per author
    config.Rules.When<Note>().Do(RefreshAuthorStats);

    // Run a task, queued: tell followers when a note is published
    config.Rules.When<Note>(n => Changed(n.IsPublished) && n.IsPublished).DoQueued(NotifyFollowers);

    // Later: remind three days after an invite is sent, if it is still open
    config.Rules.When<Invite>(i => Changed(i.SentAt) && !i.Accepted)
        .After(TimeSpan.FromDays(3)).Do(SendReminder);

    // On a schedule: clean up every night at 02:00 UTC
    config.Rules.Every("0 2 * * *").Do(NightlyCleanup);
});
```


## More

| Page                | What it covers                                               |
| ------------------- | ------------------------------------------------------------ |
| [[Rule Events]]     | When a rule fires: [`.When<T>()`](Rule-Events#whent-a-save), [`.WhenDeleted<T>()`](Rule-Events#whendeletedt-a-delete), [`.Every()`](Rule-Events#every-a-schedule), filters, [`Changed()`](Rule-Events#changed-only-when-something-changed), [`.After()`](Rule-Events#afterdelay-some-time-after-the-save), [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds) |
| [[Rule Actions]]    | What a rule does: [`.Do()`](Rule-Actions#do-run-a-task-in-the-save), [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue), [`.Modify()`](Rule-Actions#modify-change-the-object-in-the-save), [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue), [`.Materialize()`](Rule-Actions#materialize-keep-derived-objects), [`.MaterializeQueued()`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue), handlers, rule names |
| [[Operating Rules]] | How queued work runs, retries, status, backfill, testing, settings |

Scenarios:

| Page                           | You want to                                                  |
| ------------------------------ | ------------------------------------------------------------ |
| [[Materialized Objects]]         | Keep views, links and other derived objects in step with their source |
| [[Background Work]]            | Do expensive work off the save: summaries, embeddings, email, webhooks |
| [[Scheduled and Delayed Work]] | Run periodic tasks, reminders and expiry                     |

## The whole API

### Events

| Method | Follows | Description |
| --- | --- | --- |
| [`.When<T>(filter?)`](Rule-Events#whent-a-save) | `config.Rules` | An object of type `T` is saved |
| [`.WhenDeleted<T>(filter?)`](Rule-Events#whendeletedt-a-delete) | `config.Rules` | An object of type `T` is deleted |
| [`.Every(interval \| cron, timeZone?)`](Rule-Events#every-a-schedule) | `config.Rules` | A schedule: an interval or a cron expression |
| [`.After(delay)`](Rule-Events#afterdelay-some-time-after-the-save) | `.When<T>()` | Defer the work until some time after the save |
| [`.At(item => time)`](Rule-Events#atitem--time-at-a-time-the-object-holds) | `.When<T>()` | Defer the work until a time the object holds |

### Actions

| Method | Follows | Description | Runs |
| --- | --- | --- | --- |
| [`.Do([name,] handler)`](Rule-Actions#do-run-a-task-in-the-save) | `.When<T>()`<br />`.WhenDeleted<T>()`<br />`.After()`, `.At()`<br />`.Every()` | Run a task | Immediately, in the save<br />Immediately, in the delete<br />[From the queue, when the time comes](Rule-Actions#after-a-delay-do-and-modify)<br />[When the time comes](Rule-Actions#on-a-schedule-do) |
| [`.DoQueued([name,] handler)`](Rule-Actions#doqueued-run-a-task-from-the-queue) | `.When<T>()`<br />`.WhenDeleted<T>()` | Run a task | From the queue |
| [`.Modify([name,] handler)`](Rule-Actions#modify-change-the-object-in-the-save) | `.When<T>()`<br />`.After()`<br /> `.At()` | Change the object | Immediately before the write<br />[From the queue, when the time comes](Rule-Actions#after-a-delay-do-and-modify) |
| [`.ModifyQueued([name,] handler)`](Rule-Actions#modifyqueued-change-the-object-from-the-queue) | `.When<T>()` | Change the object | From the queue |
| [`.DoQueuedBatch([name,] batchSize, handler)`](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) | `.When<T>()` | Run a task, for several objects in one call | From the queue |
| [`.ModifyQueuedBatch([name,] batchSize, handler)`](Rule-Actions#doqueuedbatch-and-modifyqueuedbatch-several-objects-in-one-call) | `.When<T>()` | Change several objects in one call | From the queue |
| [`.Materialize([name,] projection)`](Rule-Actions#materialize-keep-derived-objects) | `.When<T>()` | Keep derived objects | Immediately |
| [`.MaterializeQueued([name,] projection)`](Rule-Actions#materializequeued-keep-derived-objects-from-the-queue) | `.When<T>()` | Keep derived objects | From the queue |

### On an open database

| Method | Description |
| --- | --- |
| `db.Rules.When<T>(filter?).Do(handler)` | Add a rule for saves; disposing the result removes it |
| `db.Rules.WhenDeleted<T>(filter?).Do(handler)` | Add a rule for deletes; disposing the result removes it |
| `db.Rules.StatusAsync()` | What is waiting, what was set aside, and the last error, for each rule |
| `db.Rules.RetryAsync(rule)` | Queue again the work that was set aside |
| `db.Rules.DiscardAsync(rule)` | Drop the work that was set aside |
| `db.Rules.BackfillAsync(rule)` | Run a rule for the objects already stored |
| `db.DrainAsync(max?)` | Run the queued work now |

See [[Operating Rules]] for the last five.
