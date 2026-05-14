# Object Metadata and Concurrency

LottaDB attaches storage metadata (key, ETag, cached JSON) to objects as sidecar data using `ConditionalWeakTable`. This keeps domain objects clean -- no base classes, no interfaces, no extra properties required.

## Extension Methods

Every object returned from LottaDB has metadata attached automatically:

```csharp
var actor = await db.GetAsync<Actor>("alice");

actor.GetKey();   // "alice"
actor.GetETag();  // "W/\"...\""  -- for optimistic concurrency
actor.GetJson();  // "{\"Username\":\"alice\",...}" -- cached JSON from read
```

### GetKey() / SetKey()

`GetKey()` returns the storage key. It checks two sources in order:
1. Key from ObjectMetadata (set by LottaDB on read/save)
2. Value of the property marked with `[Key]` (via cached reflection using runtime type)

This means `GetKey()` works on both objects returned from LottaDB and freshly created objects with a `[Key]` property:

```csharp
var fromDb = await db.GetAsync<Actor>("alice");
fromDb.GetKey();  // "alice" (from metadata)

var fresh = new Actor { Username = "bob" };
fresh.GetKey();  // "bob" (from [Key] attribute on Username)
```

### GetETag() / SetETag()

`GetETag()` returns the Azure Table Storage ETag for optimistic concurrency. Set automatically by LottaDB on every read (`GetAsync`, `GetManyAsync`, `Search`) and write (`SaveAsync`).

### GetJson() / SetJson()

`GetJson()` returns the cached JSON representation from the last read. This is a snapshot -- it is **not** updated when the object is mutated in memory. Useful for serializing to a web API response without an extra `JsonSerializer.Serialize()` call.

## Optimistic Concurrency

`SaveAsync` automatically detects whether an object has an ETag:

- **Has ETag** -- conditional write using `If-Match`. Throws `ConcurrencyException` if another writer modified the entity since it was read.
- **No ETag** -- unconditional upsert (insert or replace).

```csharp
// Read -- ETag is attached automatically
var actor = await db.GetAsync<Actor>("alice");

// Modify and save -- conditional write (ETag present)
actor.DisplayName = "Alice Updated";
await db.SaveAsync(actor);  // throws ConcurrencyException if stale

// New object -- no ETag, unconditional upsert
var newActor = new Actor { Username = "bob", DisplayName = "Bob" };
await db.SaveAsync(newActor);  // always succeeds (upsert)
```

After a successful save, the object's ETag is updated in place. Anyone holding a reference to the object sees the new ETag.

### ConcurrencyException

Thrown when a conditional save fails because the entity was modified by another writer:

```csharp
try
{
    await db.SaveAsync(actor);
}
catch (ConcurrencyException ex)
{
    // ex.Key -- the entity key
    // ex.EntityType -- the CLR type
    // Re-read and retry, or return 409 Conflict to the client
}
```

## Web API Pattern

For HTTP APIs with standard ETag-based concurrency:

```csharp
// GET endpoint
var actor = await db.GetAsync<Actor>(id);
Response.Headers.ETag = actor.GetETag();
return actor;

// PUT endpoint
var updated = JsonSerializer.Deserialize<Actor>(requestBody);
updated.SetETag(Request.Headers.IfMatch);  // attach client's ETag
await db.SaveAsync(updated);               // conditional write
```

## Dynamic Documents

The same metadata works with `JsonDocument` for [[JsonDocumentType]]:

```csharp
var doc = await db.GetAsync("Person", key);
doc.GetKey();   // the document key
doc.GetETag();  // for conditional writes
doc.GetJson();  // cached JSON

// Conditional write -- auto-detected from ETag
await db.SaveAsync("Person", doc);
```

## How It Works

Metadata is stored in a single `ConditionalWeakTable<object, ObjectMetadata>` keyed by object identity. This means:

- Metadata set via `object` is readable via `T` and vice versa
- Metadata is garbage-collected when the object is collected (no memory leaks)
- The `[Key]` property lookup uses `obj.GetType()` (runtime type) with a `ConcurrentDictionary<Type, PropertyInfo?>` cache -- reflection happens once per type
