# Scheduled and Delayed Work

Three [[events|Rule Events]] run work at a time other than "now":

| You want | Use | Tied to an object |
| --- | --- | --- |
| A periodic task: every hour, every night at 02:00 | [`Rules.Every()`](#periodic-tasks-every) | No |
| Something a while after a change: a reminder | [`.After(delay)`](#a-while-after-a-change-after) | Yes |
| Something at a time the object holds: an expiry | [`.At(item => time)`](#at-a-time-the-object-holds-at) | Yes |

What follows each is plain [`.Do()`](Rule-Actions#after-a-delay-do-and-modify) (run a task) or, for [`.After()`](Rule-Events#afterdelay-some-time-after-the-save) and [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds), [`.Modify()`](Rule-Actions#after-a-delay-do-and-modify) (change the object). None of them can run inside a save, so there is no `Queued` in the name.

## Periodic tasks: `.Every()`

```csharp
// Every 24 hours
config.Rules.Every(TimeSpan.FromHours(24)).Do(SyncWithGraph);

// Cron: 02:00 Pacific time, every day
config.Rules.Every("0 2 * * *", TimeZoneInfo.FindSystemTimeZoneById("Pacific Standard Time"))
    .Do(NightlyCleanup);

static async Task NightlyCleanup(RuleContext context, CancellationToken ct)
{
    await context.Db.DeleteManyAsync<Session>(s => s.Ended, ct);
}
```

A schedule's handler takes no object: `(RuleContext context, CancellationToken ct)`.

### Interval or cron

| Form | When it runs |
| --- | --- |
| `.Every(TimeSpan)` | First, one interval after the schedule is first seen. Then one interval after the run before was started. |
| `.Every(cron, timeZone?)` | At the times the expression gives, in the time zone (UTC when none is given) |

Cron expressions have five fields, or six with seconds first:

| Expression | Meaning |
| --- | --- |
| `*/15 * * * *` | Every 15 minutes |
| `0 * * * *` | On the hour |
| `0 2 * * *` | 02:00 every day |
| `0 9 * * 1-5` | 09:00 Monday to Friday |
| `0 0 1 * *` | Midnight on the first of each month |
| `*/30 * * * * *` | Every 30 seconds (six fields) |

Use a cron expression with a time zone for "02:00 local time"; it follows daylight saving. An interval drifts with when the program was first started.

### How a schedule runs

- **One process runs each time.** Each schedule has one stored record with its next time. A process claims a run by moving that time on with a conditional write, so of several processes only one succeeds.
- **Missed times are made up for with one run.** A nightly job on a machine that was off for a week runs once when it comes back, not seven times.
- **A failed run is not retried.** The error is recorded and the work runs again at the next time. If the work must not be skipped, have the handler save an object and do the work in a [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue) rule on it, which is retried.
- `context.IdempotencyKey` is the same for one scheduled time, whoever runs it.
- Schedules run while the database is open (`QueueMode.Auto`), or in `db.DrainAsync()`.
- Schedules need no queue storage.

### The schedule's record

```csharp
var schedule = await db.GetAsync<RuleSchedule>(RuleSchedule.KeyOf("nightly-cleanup"));
Console.WriteLine($"next {schedule!.NextRun}, last {schedule.LastRun}, error {schedule.LastError}");
```

| `RuleSchedule` property | What it is |
| --- | --- |
| `Id` | The record's key: `_schedule-nightly-cleanup` |
| `NextRun` | When the schedule next runs |
| `LastRun` | When the last run was started; null before the first |
| `LastError` | What the last run's failure said; null when it succeeded |

`db.Rules.StatusAsync()` lists each schedule as `schedule/{name}`.

### Naming

A schedule is named like any rule: after the method (`NightlyCleanup` gives `nightly-cleanup`), or given: `.Do("nightly-cleanup", async (context, ct) => ...)`.

## A while after a change: `.After()`

```csharp
config.Rules.When<Invite>(i => Changed(i.SentAt) && !i.Accepted)
    .After(TimeSpan.FromDays(3))
    .Do(SendReminder);
```

| Step | |
| --- | --- |
| 1 | An invite is saved with a new `SentAt`: a wait of three days starts |
| 2 | Three days later the invite is read again |
| 3 | Still not accepted: `SendReminder` runs. Accepted: nothing happens. |

- **The filter is checked again when the time comes**, so there is nothing to cancel when the reason goes away.
- **Every matching save starts a wait of its own.** Name the change that starts it with [`Changed()`](Rule-Events#changed-only-when-something-changed). With `.When<Invite>(i => !i.Accepted)`, every save of an open invite would send another reminder three days later.
- The delay may be longer than the 7 days a queue can hide a message; the wait is then made in steps.
- The work runs from the queue: it is retried when it fails, and may run more than once.

More examples:

```csharp
// Follow up a week after an order ships
config.Rules.When<Order>(o => Changed(o.Status) && o.Status == "Shipped")
    .After(TimeSpan.FromDays(7))
    .Do(AskForReview);

// Archive a ticket thirty days after it is closed, if it is still closed
config.Rules.When<Ticket>(t => Changed(t.ClosedAt) && t.ClosedAt != null)
    .After(TimeSpan.FromDays(30))
    .Modify("archive", (ticket, context, ct) => { ticket.Archived = true; return Task.CompletedTask; });
```

Delayed work runs from the queue, so it needs a name like any queued rule. A method gives its own (`.Do(AskForReview)` is `ask-for-review`); a lambda is given one, as `"archive"` above.

## At a time the object holds: `.At()`

```csharp
config.Rules.When<Session>().At(s => s.ExpiresAt).Do(EndSession);
```

The time is read in the save, and **again when it comes**:

| The object then gives | Result |
| --- | --- |
| The same time, or an earlier one | The action runs |
| A later time (the session was extended) | The action waits for it |
| Null | The action is dropped |
| No object (it was deleted) | The action is dropped |

- A time already past runs the action as soon as it can be.
- Every save starts a wait, so a time that is changed can run the action more than once. Make the handler safe to run twice, or have it check the object first.

More examples:

```csharp
config.Rules.When<TodoItem>(t => !t.Done).At(t => t.DueAt).Do(NotifyOverdue);
config.Rules.When<Trial>().At(t => t.EndsAt).Modify(MarkExpired);
```

## `.Do()` or `.Modify()` after a delay

| | `.Do(handler)` | `.Modify(handler)` |
| --- | --- | --- |
| For | A task: a reminder, a call to a service | A change to the object: mark it expired, archive it |
| The handler is given | The object as it is when the time comes | A copy of it, to edit |
| Afterwards | Nothing is stored | The copy is written back if it changed |
| Behaves like | [`.DoQueued()`](Rule-Actions#doqueued-run-a-task-from-the-queue) | [`.ModifyQueued()`](Rule-Actions#modifyqueued-change-the-object-from-the-queue) |

## Which to use

| Situation | Use | Why |
| --- | --- | --- |
| "Every night, delete ended sessions" | [`.Every()`](Rule-Events#every-a-schedule) | One pass over many objects |
| "Three days after sending, remind" | [`.After()`](Rule-Events#afterdelay-some-time-after-the-save) | Starts from a change to one object |
| "When this session's expiry comes" | [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds) | The object holds the time, and it can move |
| "Every hour, check each trial for expiry" | [`.At()`](Rule-Events#atitem--time-at-a-time-the-object-holds), not [`.Every()`](Rule-Events#every-a-schedule) | No polling, and each object is handled at its own time |

## Testing

```csharp
config.QueueMode = QueueMode.Manual;
...
await db.DrainAsync();     // runs schedules that are due, and delayed work whose time has come
```

Work that is not due yet stays waiting. See [[Operating Rules]].
