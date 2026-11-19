# Rules and Materialized Views

## Rules

A rule says what to do when an object is saved or deleted. Rules are like database triggers, except that they never roll back the save: a rule that fails is reported or retried, and the object stays saved.

A rule is **event, condition, action**:

| Part | API |
| --- | --- |
| Event | `config.Rules.When<T>()` (saved) or `config.Rules.WhenDeleted<T>()` (deleted) |
| Condition | An optional filter: `When<Note>(n => n.IsPublished)` |
| Action | A verb: `Do`, `Update`, `Maintain`, `Then` |

The verb says what kind of work it is. LottaDB owns the queues, retries and status.

| Verb | Kind of work | Runs | On failure |
| --- | --- | --- | --- |
| `.Do(...)` | Quick work | Inside the save | Reported in the save's `ObjectResult.Errors` |
| `.Update(...)` | Slow work that changes the object itself | Later, from a queue | Retried, then set aside |
| `.Maintain(...)` | Other objects kept in step with this one | Inside the save, or later with `.Queued()` | In `Errors`, or retried when queued |
| `.Then(...)` | Side effects outside the database | Later, from a queue | Retried, then set aside |

```csharp
using static Lotta.Rule;   // for Changed(...)

var db = await catalog.GetDatabaseAsync("mydb", config =>
{
    config.Store<Note>();
    config.Store<NoteView>();

    config.Rules.When<Note>().Do(UpdateCounter);                                  // in the save
    config.Rules.When<Note>(n => Changed(n.Content)).Update(Summarize);           // rule "Note/summarize"
    config.Rules.When<Note>().Maintain(note =>                                    // rule "Note/note-view"
        new NoteView { Id = $"nv-{note.NoteId}", Content = note.Content });
    config.Rules.When<Note>(n => Changed(n.IsPublished) && n.IsPublished)
          .Then("notify", async (note, context, ct) =>
              await mail.SendAsync(note, idempotencyKey: context.IdempotencyKey, ct));
    config.Rules.WhenDeleted<Note>().Do(RemoveFromFeed);
});
```

### Handlers

Every verb takes the same handler shape: `Task Handler(T item, RuleContext context, CancellationToken ct)`.

| `RuleContext` member | What it is |
| --- | --- |
| `Db` | The database the rule runs on |
| `Rule` | The rule's name, such as `summarize`; empty for `Do` |
| `Attempt` | 1 on the first run, 2 on the first retry, and so on |
| `IdempotencyKey` | The same on every retry of one piece of work |

### Filters and `Changed(...)`

The filter says which objects a rule is for. It runs inside the save, so keep it quick and look only at the object.

A plain filter is true for every save while its condition holds. To react to a change, use `Changed(...)`:

```csharp
config.Rules.When<Note>(n => Changed(n.IsPublished) && n.IsPublished).Then(NotifyFollowers);
config.Rules.When<Mail>(m => Changed(m.Subject, m.Body)).Update(Classify);
```

- `Changed(a, b)` is true when any of the values differs from the version the save replaces. A new object counts as changed.
- Nothing extra is stored: a loaded object carries the JSON it was loaded with. An object saved without having been loaded is compared with the stored version, which is read first.
- A filter that throws puts its error in the save's `ObjectResult.Errors`; the save still happens.

### Rule names

Rules that can run from a queue (`Update`, `Maintain`, `Then`) need a name that stays the same across builds.

- The identity is the type and the name: `Note/summarize`.
- A name is 3 to 40 lower-case letters, digits and single hyphens.
- `.Update(Summarize)` takes the name from the method (`NotifyFollowersAsync` gives `notify-followers`).
- A lambda must be named: `.Then("notify", async (note, context, ct) => ...)`. A `Maintain` lambda is named after the type it produces (`NoteView` gives `note-view`).

### Rules on an open database

`db.Rules` adds inline rules at runtime. `.Do` returns a handle; dispose it to remove the rule:

```csharp
using var rule = db.Rules.When<Note>().Do(Refresh);
```

The other verbs can only be added in the configuration.

## Materialized views: `Maintain`

`Maintain` takes a projection that returns what should exist for an object: one object, a collection, or null for nothing. LottaDB saves what is new or different, deletes what the object no longer produces, and deletes all of it when the object is deleted.

```csharp
// One view per note, built with a read of another object
config.Rules.When<Note>()
    .Maintain(ProjectNoteView)                                             // rule "Note/project-note-view"
    .RefreshWhen<Actor>(actor => Changed(actor.DisplayName),
                        actor => note => note.AuthorId == actor.Username);

// Several objects per note, in the background
config.Rules.When<Note>()
    .Maintain(note => note.Mentions.Select(m => new Link { Id = $"{note.NoteId}->{m}", From = note.NoteId, To = m }))
    .Queued();                                                             // rule "Note/link"

static async Task<NoteView?> ProjectNoteView(Note note, RuleContext context, CancellationToken ct)
{
    var author = await context.Db.GetAsync<Actor>(note.AuthorId, ct);
    return author == null ? null : new NoteView { Id = $"nv-{note.NoteId}", AuthorDisplay = author.DisplayName, Content = note.Content };
}
```

- **Keys.** A produced object is stored under its own `[Key]`, which the projection sets and keeps the same from run to run.
- **Inside the save by default.** `.Queued()` runs the projection from the queue, for projections that are slow.
- **The filter is the projection's scope.** When it becomes false for an object, what the object produced is deleted.
- **Name the inputs with `Changed(...)`** to skip the projection on saves that leave them alone: `When<Note>(n => Changed(n.Content, n.AuthorId)).Maintain(...)`.
- **One owner per object.** Two objects, or two rules, producing the same key is an error. An object saved by hand is taken over.
- **`RefreshWhen<TOther>(when, sources)`** runs the projection again when an object it reads changes. `when` says which saves of the other object matter; `sources` says which objects depend on it. A refresh always runs from the queue.
- **`db.Rules.BackfillAsync(rule)`** runs a projection again for every stored object, for example after its code changes.
- **Saving many objects:** use `SaveManyAsync`. It writes what all of its objects produce together.

Ownership is kept beside the objects, not in their JSON: the source's row lists the keys it produced, and each produced object's row names its rule and source. See [[Architecture]].

You can still build views by hand with `.Do(...)`: inside an inline rule, search already reflects the change that triggered it. Rules can trigger further rules. If the same type appears twice in a chain of inline rules, processing stops. Rules for a base type also run for derived types: a `When<BlobFile>` rule runs for an uploaded `BlobPhoto`.

## Background work: `Update` and `Then`

**`Update`** changes the object itself. The handler edits a copy and returns nothing; LottaDB writes the copy back if the handler changed it.

```csharp
config.Rules.When<Note>(n => Changed(n.Content)).Update(Summarize);

static async Task Summarize(Note note, RuleContext context, CancellationToken ct)
{
    note.Summary = await model.SummarizeAsync(note.Content, ct);
}
```

If the object was saved by someone else meanwhile, the result is applied to the newer version when the `Changed(...)` values are still the same and nobody else touched the properties the handler set. Otherwise it is dropped. The handler is never called again because of a conflict.

**`Then`** does work outside the database: email, webhooks, calls to other services. It is delivered at least once, so pass `context.IdempotencyKey` to the outside service so it can drop duplicates.

Both are retried with a doubling delay, and set aside after `RuleMaxAttempts` failures. Deletes have inline rules only.

## Timing

```csharp
config.Rules.When<Invite>(i => Changed(i.SentAt) && !i.Accepted)
    .After(TimeSpan.FromDays(3))
    .Then(SendReminder);                     // accepted in the meantime: nothing is sent

config.Rules.When<Session>().At(s => s.ExpiresAt).Then(EndSession);

config.Rules.Every(TimeSpan.FromHours(24)).Then(SyncWithGraph);
config.Rules.Every("0 2 * * *", TimeZoneInfo.FindSystemTimeZoneById("Pacific Standard Time"))
    .Then(NightlyCleanup);                   // 02:00 local time, every day
```

- **`.After(delay)`** runs the `Then` and `Update` actions that follow that long after the save. The filter is checked again when the time comes. Every matching save starts a wait of its own, so the filter usually names the change that starts it with `Changed(...)`.
- **`.At(item => time)`** runs them at a time taken from the object. The time is read again when it comes: a later time waits for it, and null drops the work.
- **`Rules.Every(...)`** is a schedule, for no object. Its handler is `(RuleContext context, CancellationToken ct)`. It takes a `TimeSpan` or a cron expression with a time zone (UTC when none is given). One process runs each time; times missed while nothing was running are made up for with one run. A failed run is recorded and runs again at the next time.

Each schedule keeps one stored record you can read: `await db.GetAsync<RuleSchedule>(RuleSchedule.KeyOf("nightly-cleanup"))`.

## Operating rules

```csharp
var status = await db.Rules.StatusAsync();   // per rule: running, set aside, last error; per type: waiting
await db.Rules.RetryAsync("summarize");      // run a rule's set-aside work again
await db.Rules.DiscardAsync("summarize");    // or drop it
await db.Rules.BackfillAsync("summarize");   // queue a rule for every object its filter is true for
```

- A rule is named in full (`Note/summarize`), or by name alone when only one rule has it.
- Queued work runs by itself while the database is open. In tests set `config.QueueMode = QueueMode.Manual` and call `db.DrainAsync()`.
- After a rename, work set aside under the old name shows in `StatusAsync` as `Orphaned`; retry or discard it by its full identity.

Settings are on the configuration; see [[Configuration]].

## Built-in handlers

LottaDB has built-in inline handlers for:

- **Lucene indexing** -- every save/delete updates the Lucene index automatically, before any rule runs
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

Rules that run from a queue report failures through `db.Rules.StatusAsync()` (`LastError`, `Poisoned`).
