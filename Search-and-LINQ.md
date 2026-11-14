# Search and LINQ

LottaDB stores two representations of every object: one in **table storage** (the source of truth) and one in a **Lucene** index (for fast search). `GetManyAsync()` queries table storage and `Search()` queries the Lucene index.

## Search<T>()

Full-text search against the Lucene index. Returns `IQueryable<T>` with full LINQ support. Each returned object is annotated with its ETag and key via [[Object Metadata]].

```csharp
// Free-text query
var results = db.Search<Note>("lucene").ToList();

// LINQ predicate
var results = db.Search<Note>(n => n.Content.Contains("lucene")).ToList();

// Lucene query syntax with field qualifier
var results = db.Search<Note>("AuthorId:alice AND Content:lucene").ToList();
```

## GetManyAsync (Table Storage)

Filters on `[Queryable]` properties are executed by table storage server-side.

```csharp
// All actors
var all = db.GetManyAsync<Actor>().ToList();

// Server-side filter (AuthorId is [Queryable])
var aliceNotes = db.GetManyAsync<Note>(n => n.AuthorId == "alice")
    .ToList();

// Polymorphic query -- returns Person and Employee
var people = db.GetManyAsync<Person>().ToList();
```

## Search (Lucene)

Filters on `[Queryable]` properties are executed against the Lucene index, supporting full-text search.

```csharp
// Full-text search
var results = db.Search<Note>()
    .Where(n => n.Content.Contains("lucene"))
    .ToList();

// Exact match on NotAnalyzed field
var active = db.Search<Note>()
    .Where(n => n.AuthorId == "alice")
    .ToList();

// Free-text query
var results = db.Search<Note>("foo bar").ToList();

// Lucene query syntax
var results = db.Search<Note>("Title:foo AND bar").ToList();
```

## Supported LINQ operators

`Search<T>()` returns an `IQueryable<T>` that translates standard LINQ operators into Lucene queries. Most of LINQ-to-objects works; the parts that don't throw at translation time with a clear message.

| LINQ | Lucene equivalent |
| --- | --- |
| `Where(d => d.Field == value)` | `TermQuery` |
| `Where(d => d.Field != value)` | Boolean `MUST_NOT` |
| `Where(d => d.Field.StartsWith("foo"))` | `PrefixQuery` |
| `Where(d => d.Field.EndsWith("foo"))` | `WildcardQuery` (`*foo`) |
| `Where(d => d.Field.Contains("foo"))` | `WildcardQuery` (`*foo*`) |
| `Where(d => d.Numeric > 5)` etc. | `NumericRangeQuery` |
| `Where(d => d.Field == null)` | Negated existence query |
| `&&`, `\|\|`, `!` | Boolean `MUST` / `SHOULD` / `MUST_NOT` |
| `OrderBy`, `OrderByDescending`, `ThenBy`, `ThenByDescending` | Multi-field `Sort` |
| `Skip(n).Take(m)` | `IndexSearcher.Search(query, n + m)` window |
| `First` / `FirstOrDefault` / `Single` / `SingleOrDefault` | `Take(1)` |
| `Any()` / `Any(predicate)` | `TotalHits > 0` |
| `Count()` / `LongCount()` | `TotalHits` |
| `Min` / `Max` | `Sort` ascending/descending + `Take(1)` |
| `Sum` / `Average` / `Distinct` / `All` / `Aggregate` / `Contains(item)` | Run on the loaded results (the query's filters still run in Lucene) |
| `join` | Lucene join query when the keys allow it, otherwise joined in memory (see [Joins](#joins)) |
| `.Facets(out var facets, ...)` | Facet counts in the same search (see [[Facets]]) |
| `Where(d => d.Field.Query("text*"))` | Parsed Lucene query on a specific field |
| `Where(d => d.Query("text*"))` | Parsed Lucene query on default search property |
| `Where(d => d.Field.Similar("text"))` | `VectorQuery` on field (KNN or cosine similarity) |
| `Where(d => d.Similar("text"))` | `VectorQuery` on default search property |
| `Select(d => new { ... })` | Document projection (read only the fields you reference) |

## Collection Contains ("IN" queries)

The LINQ `collection.Contains(field)` pattern translates to an efficient `TermsFilter` -- a single-pass filter that matches documents whose field value appears in the collection. This is the Lucene equivalent of SQL's `IN` operator.

```csharp
var allowedCategories = new[] { "tech", "science", "health" };

var articles = db.Search<Article>()
    .Where(a => allowedCategories.Contains(a.Category))
    .ToList();
```

This produces `ConstantScoreQuery(TermsFilter([Category:tech, Category:science, Category:health]))` -- much more efficient than chaining `||` equality checks, especially for large collections. Works with arrays, lists, and any `IEnumerable<T>`, including captured variables.

You can combine it with other predicates:

```csharp
var results = db.Search<Article>()
    .Where(a => allowedCategories.Contains(a.Category) && a.WordCount > 500)
    .ToList();
```

An empty collection matches nothing (returns zero results).

## Joins

LINQ `join` works across object types in the same database:

```csharp
var results = (
    from note in db.Search<Note>()
    join actor in db.Search<Actor>() on note.AuthorId equals actor.Username
    select new { note.Content, actor.DisplayName }
).ToList();
```

The result is what LINQ to Objects gives for the same data: `Skip`, `Take`, `First`, `Count` and `Any` apply to the joined rows, and `where` and `orderby` after the join can use either side.

### Joins that run inside Lucene

From LottaDB 5.3.0, a join runs inside Lucene, without loading both sides, when:

- one key is a string `[Key]` property (a numeric key is joined in memory), and
- the other is a string property indexed as `NotAnalyzed`, and
- both sides are `db.Search<T>()` queries on the same database.

```csharp
public class Actor
{
    [Key]
    public string Username { get; set; } = "";
}

public class Note
{
    [Key]
    public string NoteId { get; set; } = "";

    [Queryable(QueryableMode.NotAnalyzed)]   // foreign key: one exact term
    public string AuthorId { get; set; } = "";
}
```

How much is saved depends on what the query returns:

- **One side returned** (`select note`, `Count()`, `Any()`): the other side becomes a filter on the search. Only the returned objects are loaded, and `OrderBy`, `Skip` and `Take` run in Lucene.
- **Both sides returned** (`select new { note.Content, actor.DisplayName }`): the rows are built in memory, but only objects that have a match on the other side are loaded.

```csharp
// Notes written by German actors, newest first, one page. Actors are never loaded.
var page = (
    from note in db.Search<Note>()
    join actor in db.Search<Actor>(a => a.Country == "DE") on note.AuthorId equals actor.Username
    orderby note.Published descending
    select note
).Take(20).ToList();
```

### Joins that run in memory

Any other join still works: each side is searched, then the rows are joined in memory. That includes joins on:

- an analyzed string (the default for `[Queryable]` strings, including auto-queryable ones),
- a number, date or `Guid`,
- a computed or composite key (`on a.X + a.Y equals ...`),
- a key from a custom `SetKey(x => ...)` expression,
- objects in two different databases, or a local list.

Filters on each side still run in Lucene first. To move such a join into Lucene, declare the foreign key as `[Queryable(QueryableMode.NotAnalyzed)]`.

A join to a `[Key]` or a `NotAnalyzed` property is case-sensitive, whichever way it runs: `Bob` joins `Bob`, not `bob`. A join between two analyzed strings compares them as they are indexed, so single words join case-insensitively.

Group joins (`join ... into`) are not supported.

### More examples

Multiple joins chain naturally; each one is decided separately:

```csharp
var results = (
    from article in db.Search<Article>()
    join author in db.Search<Actor>() on article.AuthorId equals author.Username
    join category in db.Search<Category>() on article.CategoryId equals category.Id
    select new { article.Title, author.DisplayName, category.Label }
).ToList();
```

Method syntax also works:

```csharp
var results = db.Search<Note>()
    .Join(
        db.Search<Actor>(),
        note => note.AuthorId,
        actor => actor.Username,
        (note, actor) => new { note.Content, actor.DisplayName })
    .ToList();
```

## Changes in 5.3.0

LottaDB 5.3.0 moves to Lucene.Net.Linq 4.8.10, which changed some results to match LINQ to Objects. If you upgrade, check queries that do any of these:

- **`OrderBy` after `OrderBy`:** the later one is now the primary sort and the earlier one breaks ties. Before, the first was primary. `ThenBy` is unchanged.
- **`Where` or `OrderBy` after `Take`/`Skip`:** they now apply to the page. Before, they ran ahead of the paging.
- **`Count()` after `Take`:** it now honours the `Take`.
- **`Min`/`Max`/`First` after `Take`/`Skip`:** they now answer for the page.
- **Joins:** paging and `Count`/`Any` now apply to the joined rows. Before, they applied to the first query, ahead of the join.
- **`Sum`, `Average`, `Distinct`, `All`, `Aggregate`:** they now work; before, they threw. They read every matching object, so filter first.
- **`Similar()` with other conditions:** the other conditions now narrow the objects before the nearest are chosen, also when they are in a separate `Where`. Before, a separate `Where` was applied after the nearest K were chosen and could leave too few rows. `Skip(5).Take(5)` now returns the sixth to tenth nearest.
