---
title: "Executing queries with pgx"
part: orm
order: 13
summary: "Connect, run the SQL you built, and scan rows straight into your structs."
topics:
  - pgx
  - connection pools
  - row scanning
  - interfaces
  - batching
minutes: 80
draft: false
---

Imagine your query builder is finished.

`ToSQL()` hands you a string and a list of arguments, and every test passes in
microseconds (course 12). But nothing has touched a database yet.

Now you need to send that SQL to PostgreSQL and turn the answer back into
`[]User`.

That sounds like plumbing. But there's a mistake hiding in it that produces no
error, no panic, and the wrong answer. It's three lines long, and almost
everyone leaves it out the first time.

By the end of this course, you'll have an `All` method that can't make that
mistake, one code path for pools and transactions, and preloads that load each
relationship exactly once.

## Step 1: Open a pool and run the query

Install the driver:

```bash
go get github.com/jackc/pgx/v5
```

Then open a pool:

```go
pool, err := pgxpool.New(ctx, "postgres://localhost:5432/mydb?sslmode=disable")
if err != nil {
	return err
}
defer pool.Close()
```

A **pool** keeps a set of open connections, lends one out for each query and
takes it back afterwards.

Why not just open a connection?

Postgres starts a whole backend process for every connection. Opening one per
request is how you take a database down. A pool is also safe to share between
goroutines, so one pool serves the whole program.

Now let's run the SQL from course 12, scanning each row by hand:

```go
sql, args, err := Select[User](r).Where(Gt("age", 18)).ToSQL()
if err != nil {
	return nil, err
}

rows, err := pool.Query(ctx, sql, args...)
if err != nil {
	return nil, err
}
defer rows.Close()

var users []User
for rows.Next() {
	var u User
	if err := rows.Scan(&u.ID, &u.Email, &u.Age); err != nil {
		return nil, err
	}
	users = append(users, u)
}
return users, nil
```

Read that loop and decide whether it's correct.

It compiles. `go vet` is happy. It passes a test against a working database.

## Understanding the problem

Let's give it a query where the third row fails. The first two rows divide
fine, and the third divides by zero:

```go
const q = `select 10 / x from (values (1),(2),(0)) t(x)`

rows, err := conn.Query(ctx, q)
fmt.Println("Query error:", err)

var got []int
for rows.Next() {
	var n int
	rows.Scan(&n)
	got = append(got, n)
}
fmt.Println("collected:", got)
fmt.Println("rows.Err():", rows.Err())
```

**Predict all three lines.**

```text
Query error: <nil>
collected: [10 5]
rows.Err(): ERROR: division by zero (SQLSTATE 22012)
```

Look at the results.

`Query` succeeded. The loop ended normally. `rows.Next()` returned false, just as
it does at the end of a healthy result, so the function from Step 1 would have
returned `[10 5]` and a nil error.

Two rows out of three, reported as success. A truncated report, a partial
invoice, a page of search results with its tail missing, and nothing says so.

Why?

Postgres streams results. It had already sent you the first two rows when it
found the third was impossible. The error arrived mid-stream, and `Next` can
only say "stop".

**`rows.Next()` returning false means "no more rows", not "all the rows".** The
only way to tell the difference is to ask:

```go
if err := rows.Err(); err != nil {
	return nil, err
}
```

Those three lines go after every `rows.Next()` loop you'll ever write.

## Step 2: Scan into a struct

Writing `rows.Scan(&u.ID, &u.Email, &u.Age)` by hand is exactly the boilerplate
an ORM exists to remove. And we have what we need to generate it: the registry
knows the columns and their Go fields (course 11), and reflection can reach the
fields (course 08).

```go
func scanIntoStruct[T any](rows pgx.Rows, dst *T, table *TableMetadata) error {
	v := reflect.ValueOf(dst).Elem()
	targets := make([]any, 0, len(table.Columns))
	for _, col := range table.Columns {
		field := v.FieldByName(col.GoField)
		targets = append(targets, field.Addr().Interface())
	}
	return rows.Scan(targets...)
}
```

Let's understand what's happening:

- `reflect.ValueOf(dst).Elem()` is the struct itself, and it's addressable
  because we started from a pointer (course 08).
- `FieldByName` finds the field for each column.
- `field.Addr().Interface()` turns it into a `*int` or `*string` pointing
  *into the struct*, which is exactly what `Scan` wants.

It works. But it runs `FieldByName` for every column of every row.

## Step 3: Resolve each name once

How much does that cost? Let's measure building the scan targets for 1,000 rows
of a 10-column struct, by name every time versus by an index path looked up
once:

```text
BenchmarkScan1000RowsByName-11     	    3288	    364300 ns/op	       0 B/op	       0 allocs/op
BenchmarkScan1000RowsByIndex-11    	   10000	    102111 ns/op	       0 B/op	       0 allocs/op
```

Look at the results. Searching by name is over 3.5 times slower, and every
search finds the same field it found on the row before.

Why do we search at all?

A result's columns can't change halfway through it. So the first row can work
out where each column goes, and every row after it can reuse the answer.

Let's build that:

```go
type scanField struct {
	position int   // the column's position in the result
	index    []int // the field's index path in the struct
}

type rowScanner struct {
	table      *TableMetadata
	structType reflect.Type
	fields     []scanField
	targets    []any
}

func (s *rowScanner) scan(rows pgx.Rows, dest any) error {
	v := reflect.ValueOf(dest).Elem()
	if s.structType != v.Type() {
		s.plan(rows, v.Type()) // first row only
	}
	for _, f := range s.fields {
		s.targets[f.position] = v.FieldByIndex(f.index).Addr().Interface()
	}
	return rows.Scan(s.targets...)
}

func (s *rowScanner) plan(rows pgx.Rows, t reflect.Type) {
	s.structType = t
	s.fields = nil
	result := rows.FieldDescriptions()
	for i, fd := range result {
		for _, col := range s.table.Columns {
			if col.Name == fd.Name {
				f, _ := t.FieldByName(col.GoField)
				s.fields = append(s.fields, scanField{position: i, index: f.Index})
			}
		}
	}
	s.targets = make([]any, len(result)) // nil skips a column the model lacks
}
```

Let's understand what's happening:

- Each result loop makes one `rowScanner` and calls `scan` for every row.
- `plan` runs on the first row. It matches the result's columns, by name, to
  fields, and keeps each field's index path.
- Every later row uses `FieldByIndex` with the saved path, and reuses the same
  `targets` slice.
- `position` follows the *result*, not the table, so `SELECT email, id` works
  as well as `SELECT id, email`.

This is course 08's rule measured on your own code: **resolve the name once,
then use the index.**

**Predict: why doesn't the plan just use the column's `Position`?** The
metadata already has a `Position` field, sitting right there.

Because `Position` is a column counter: first column, second column, and so on.
It isn't a field index. Once course 10's embedded structs are flattened into
their parent, a column's field can live at an index path like `[2 0]`, which no
single number describes. `FieldByName` returns the real path, once, on the first
row.

**Now let's break it.** Reuse is where this can go wrong. Say a JSONB column
goes through one intermediate target that the scanner keeps between rows, and
the target ignores NULL:

```go
type jsonTarget struct{ raw []byte }

func (j *jsonTarget) Scan(src any) error {
	if src != nil {
		j.raw = src.([]byte)
	}
	return nil
}
```

Let's scan a row with `{"Theme":"dark"}` in that column, then a row where it's
NULL:

```text
first row:  &{Theme:dark}
second row: &{Theme:dark}
```

Look at the second row. It inherited the first row's value, because NULL wrote
nothing and the old bytes were still there.

That's why the real scanner reuses the slice of targets but never a target that
holds a row's value. Most JSONB fields go straight to pgx's own JSON decoding.
The two exceptions, a nullable JSONB column read into a field that can't be nil
and a named array type, get a fresh target on every row.

**Cache what the result fixes, never what a row owns.**

## Step 4: One interface for a pool and a transaction

Everything so far called `pool.Query`. Inside a transaction you have a `pgx.Tx`
instead, which is a different type.

The obvious answer is to write every builder twice, once for each. This ORM did
exactly that, and course 12 told you how it ended: the transaction copy quietly
lost `LATERAL` joins.

The better answer is course 05's: write down the methods you actually use.

Let's try it, and tidy up `Exec` while we're there. A plain count of affected
rows looks nicer than pgx's `CommandTag`:

```go
package main

import (
	"context"

	"github.com/jackc/pgx/v5"
)

type DB interface {
	Query(ctx context.Context, sql string, args ...any) (pgx.Rows, error)
	QueryRow(ctx context.Context, sql string, args ...any) pgx.Row
	Exec(ctx context.Context, sql string, args ...any) (int64, error)
}

var _ DB = pgx.Tx(nil)

func main() {}
```

**Does this compile?**

```text
main.go:15:12: cannot use pgx.Tx(nil) (value of interface type pgx.Tx) as DB value in variable declaration: pgx.Tx does not implement DB (wrong type for method Exec)
		have Exec(context.Context, string, ...any) (pgconn.CommandTag, error)
		want Exec(context.Context, string, ...any) (int64, error)
```

No. And the pool and `*pgx.Conn` fail the same way.

Why?

A type satisfies an interface only if its methods match exactly (course 05).
`pgx.Tx` returns a `CommandTag`, so the tidier signature turns away the very
types it was written for.

This ORM once shipped that signature. Fitting pgx to it took an adapter type,
then a wrapper around the pool, then a transaction type to carry them, then a
second set of builder functions to accept that. Hundreds of lines whose only job
was to undo one cosmetic choice.

Here's the interface pebble has now, in `pkg/builder/db.go`:

```go
type DB interface {
	Query(ctx context.Context, sql string, args ...any) (pgx.Rows, error)
	QueryRow(ctx context.Context, sql string, args ...any) pgx.Row
	Exec(ctx context.Context, sql string, args ...any) (pgconn.CommandTag, error)
	SendBatch(ctx context.Context, b *pgx.Batch) pgx.BatchResults
}

func Select[T any](db DB) *SelectQuery[T]
```

Let's check it against all three pgx types:

```go
var (
	_ builder.DB = (*pgxpool.Pool)(nil)
	_ builder.DB = (*pgx.Conn)(nil)
	_ builder.DB = pgx.Tx(nil)
)
```

This time `go build` prints nothing. All three satisfy it with no glue at all, so
`Select[User](pool)` and `Select[User](tx)` are the same function. The one
place that needs a count calls `tag.RowsAffected()`.

**Copy the signatures, don't improve them.**

## Step 5: Transactions

With one interface, a transaction is just a different `DB`:

```go
tx, err := pool.Begin(ctx)
if err != nil {
	return err
}
defer tx.Rollback(ctx)

if _, err := builder.Insert[User](tx).Values(u).ExecReturning(ctx); err != nil {
	return err
}

return tx.Commit(ctx)
```

Let's understand what's happening:

- `defer tx.Rollback(ctx)` goes straight after the error check, before any work.
  Every early return, and any panic, now rolls back (course 04).
- After `Commit`, the deferred `Rollback` does nothing but return an error we
  ignore. That's what makes the pattern safe to use everywhere.
- A savepoint is pgx's nested `tx.Begin(ctx)`. The ORM needs nothing extra.

One thing isn't obvious: **a transaction is one connection.** It can't have two
result sets open at once.

This ORM hit that with preloads. The query for the related rows ran while the
main result was still open, on the same connection. The fix was to close the
rows before loading relationships:

```go
if len(preloads) > 0 && len(results) > 0 {
	rows.Close()
	loader := &relationshipLoader{exec: db, table: table, preloads: preloads}
	if err := loader.loadRelationships(ctx, &results); err != nil {
		return nil, err
	}
}
```

The `defer rows.Close()` is still there for every other exit. Closing twice is
harmless. Closing too late is a stuck query.

## Step 6: One round trip per depth

A **preload** loads a model's relationships along with it.
`Preload("Profile", "Posts", "Posts.Comments")` needs four queries: the users,
then profiles and posts, which only need the user IDs, then comments, which need
the post IDs.

Profiles and posts don't depend on each other. So why wait for one before
sending the other?

pgx's `Batch` sends several queries in one go:

```go
batch := &pgx.Batch{}
batch.Queue(profilesSQL, userIDs).Query(func(rows pgx.Rows) error {
	// scan and assign profiles
})
batch.Queue(postsSQL, userIDs).Query(func(rows pgx.Rows) error {
	// scan and assign posts
})
if err := db.SendBatch(ctx, batch).Close(); err != nil {
	return err
}
// posts are loaded: queue comments on their IDs, send the next batch
```

Let's understand what's happening:

- Each callback runs inside `Close`, in the order the queries were queued.
- `Close` has read the whole batch before it returns. That's the one-connection
  rule again, handled for free: the next depth can't be sent until this one has
  been read.
- `SendBatch` is part of `DB`, and `pgx.Tx` has it too, so the same code runs
  inside a transaction.

Here are pebble's measurements against PostgreSQL 18, one user with two sibling
preloads:

```text
                       loopback   1 ms round trip
one query at a time      400µs        6.1ms
one batch                290µs        4.3ms
```

The saving is a round trip per sibling, so it grows with the distance to the
database.

### The posts that loaded twice

Grouping by depth means deciding what each depth contains, and that's where
this ORM had a bug. The loader before batching ran in two passes:

1. Load every direct preload, like `"Posts"`.
2. For every nested path, load its first field, then the rest on what came back.
   `"Posts.Comments"` loads `Posts`, then `Comments` on each post.

A hasMany loader gives the field an empty slice if it's nil, then appends each
row to its parent. Here's a small version of both passes, with a user who has
two posts:

```go
users := []User{{ID: 1}}
preloads := []string{"Posts", "Posts.Comments"}

// Pass 1: direct preloads.
for _, p := range preloads {
	if !strings.Contains(p, ".") {
		loadPosts(users)
	}
}
// Pass 2: nested preloads load their first field, then the rest.
for _, p := range preloads {
	if strings.Contains(p, ".") {
		loadPosts(users)
		// ...then comments on each post
	}
}

fmt.Println(len(users[0].Posts))
```

**Predict the number.**

```text
4
```

Look at the result. Two posts, four entries.

Why?

Pass 1 appended the two posts. Pass 2 loaded `Posts` again, found a slice that
wasn't nil, and appended the same two rows a second time. In the real loader,
comments then loaded onto all four, so the duplicates looked completely real.

It needs both names to happen. `Preload("Posts.Comments")` on its own was always
right, and that's the only form the test used. A real app listed both, and
showed every staff member on a task twice.

Two things made this bug, and both are worth recognising elsewhere:

- The work ran once per *name*, not once per *relationship*. Two strings naming
  one relationship meant two loads.
- The work wasn't idempotent. A belongsTo loaded twice overwrites the same field
  and nobody notices. A slice loaded twice grows.

The fix removes the first one. Before loading anything, merge the paths into a
tree, so each field appears once however many paths mention it. This is
pebble's `buildPreloadTree`:

```go
type preloadTree map[string]preloadTree

func buildPreloadTree(paths []string) preloadTree {
	root := preloadTree{}
	for _, path := range paths {
		node := root
		for field := range strings.SplitSeq(path, ".") {
			if node[field] == nil {
				node[field] = preloadTree{}
			}
			node = node[field]
		}
	}
	return root
}
```

Let's give it three paths:

```go
fmt.Println(buildPreloadTree([]string{"Posts", "Posts.Comments", "Profile"}))
```

```text
map[Posts:map[Comments:map[]] Profile:map[]]
```

Look at the results. One `Posts` node, with `Comments` under it.

The tree is also exactly what batching needs. **Its first level is the first
batch, and each level below is the next one.**

### One parent, many copies

The same release fixed a quieter bug. It's course 03's value-versus-pointer rule
turning up somewhere unexpected.

A post belongs to its author, held by value:

```go
type Post struct {
	ID     int
	Author Author // a value: every post holds its own copy
}
```

Two posts by the same author each get their own copy of that author. Now
`Preload("Author.Profile")` has to load a profile onto both copies. The loader
remembered where each key lived, so it could match rows back:

```go
byKey := make(map[any]int) // key -> index of its object
for i, p := range posts {
	byKey[p.Author.ID] = i
}

// One profile row comes back, for author 7.
posts[byKey[7]].Author.Profile = &Profile{Bio: "writes Go"}
```

Both posts are by author 7. **What does each post's author have?**

```text
post 1: author profile <nil>
post 2: author profile &{writes Go}
```

Look at post 1. Both copies have key 7, so the second write to `byKey` replaced
the first, and only the last copy got its profile.

The map needs every index that has the key. pebble's `parentKeys` builds
`map[any][]int`, and the loader assigns the row to each of them.

That creates the opposite problem for `Author *Author`. Now both posts point at
*one* author, so collecting the next depth would hold the same pointer twice,
and a hasMany under it would append every row twice: the first bug again. So
pebble's `relatedObjects` skips a pointer it has already collected:

```go
seen := make(map[uintptr]bool)
add := func(ptr reflect.Value) {
	if !seen[ptr.Pointer()] {
		seen[ptr.Pointer()] = true
		collected = reflect.Append(collected, ptr)
	}
}
```

Value copies are separate objects, and each one is loaded. A shared pointer is
one object, and it's loaded once. The test for this keeps both kinds of field on
one model, so a fix for one that breaks the other fails straight away.

### Many-to-many in one query

A manyToMany relationship goes through a junction table, like `post_tags`. It
could take two queries: the junction rows, then the tags. pebble does it in one
join, which also returns which post each tag belongs to:

```sql
SELECT j.post_id AS pebble_source_key, t.* FROM tags t INNER JOIN post_tags j ON t.id = j.tag_id WHERE j.post_id = ANY($1)
```

The scanner points result column 0 at a key variable instead of a field. No
table has a column called `pebble_source_key`, so the plan from Step 3 ignores
it for the struct.

## Why not database/sql?

Go's standard library has a database package. The usual argument for skipping
it is that it can't handle PostgreSQL's types.

Let's check whether that's still true. Here's a `text[]` scanned through
`database/sql` using pgx's `stdlib` driver, next to pgx itself:

```go
var tags []string
err := db.QueryRow(`select '{go,sql}'::text[]`).Scan(&tags)
```

```text
database/sql -> []string : [go sql]
pgx native   -> []string : [go sql]
```

Both work. Since pgx v5.11 on Go 1.27, `database/sql` scans arrays and ranges
directly, through Go 1.27's new `driver.RowsColumnScanner` interface. If you read
the old argument in an older blog post, it was true when it was written.

So what's left is cost. Here's the same 1,000-row, 4-column query through both:

```text
BenchmarkPgxNativeScan-11      300530 ns/op   6004 allocs/op
BenchmarkDatabaseSQLScan-11    576841 ns/op   8664 allocs/op
```

Look at the results. `database/sql` is about 1.9 times slower, with 44% more
allocations.

And some things it has no words for at all: `CopyFrom` for bulk loading,
`SendBatch` for the preloads above, `LISTEN`/`NOTIFY`.

**The honest case for pgx is speed and Postgres-only features, not "arrays don't
work".** Keep `database/sql` if you need to swap databases. That's the one thing
it really buys you, and the one thing this ORM doesn't want.

## What have we built?

Let's take a step back. Here's every piece between `ToSQL` and a `[]User`:

| Piece | Job |
|---|---|
| `pgxpool.Pool` | shares a few connections across the whole program |
| `rows.Err()` after the loop | tells "finished" apart from "broke halfway" |
| `rowScanner` | matches columns to fields on the first row, reuses it after |
| `DB` interface | lets a pool, a connection and a transaction run the same code |
| `rows.Close()` before preloads | keeps a transaction's one connection free |
| `pgx.Batch` per depth | sends sibling preloads in one round trip |
| `buildPreloadTree` | loads each relationship once however many paths name it |

And the flow looks like this:

**`Select[User](db)` → `ToSQL()` → `db.Query` → `scanner.scan` per row → `rows.Err()` → one batch per preload depth → `[]User`**

Here's pebble's `queryRows`, from `pkg/builder/exec.go`, which every `All`
calls:

```go
func queryRows[T any](ctx context.Context, db DB, table *schema.TableMetadata, sqlStr string, args []any, preloads []string) ([]T, error) {
	rows, err := db.Query(ctx, sqlStr, args...)
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var results []T
	var zero T
	scanner := newRowScanner(table)
	for rows.Next() {
		// Scanned in place: a separate item would be copied, and escape.
		results = append(results, zero)
		if err := scanner.scan(rows, &results[len(results)-1]); err != nil {
			return nil, err
		}
	}
	if err := rows.Err(); err != nil {
		return nil, err
	}

	if len(preloads) > 0 && len(results) > 0 {
		rows.Close()
		loader := &relationshipLoader{exec: db, table: table, preloads: preloads}
		if err := loader.loadRelationships(ctx, &results); err != nil {
			return nil, err
		}
	}
	return results, nil
}
```

It's the same shape as ours, with one more trick: each row is scanned straight
into its place in the result slice, so it's never copied.

The real `rowScanner` goes one step further than ours. For a field reached
without a pointer, it saves the field's byte offset and builds the `*F` pointer
directly, because `Addr().Interface()` turned out to be half of a row's cost.
pebble's own benchmark, reading from a fake result so no network is timed,
scans a plain 3-column row in about 14 ns with no allocations.

One important thing to remember: "no rows" is an error only where you asked for
one row. `All` returns an empty slice for an empty result. `First` returns
`pgx.ErrNoRows` itself, not wrapped and not a pebble error of its own, so you
check it exactly as you would with raw pgx. Here's `First` against a stand-in
`DB` that returns no rows:

```go
_, err := builder.Select[User](emptyDB{}).Where(builder.Eq("id", 42)).First(ctx)
fmt.Println(err)
fmt.Println(errors.Is(err, pgx.ErrNoRows))
```

```text
no rows in result set
true
```

## Build something

Give your builder from course 12 an `All` method:

```go
func (q *SelectQuery[T]) All(ctx context.Context) ([]T, error)
```

It calls `ToSQL`, runs the query, scans each row into a `T` using the registry's
columns, and returns `[]T`. Store a `DB`, not a `*pgxpool.Pool`, so a
transaction works without a second implementation.

Then write the test that matters. Not "does it return rows", but this one:

- Run a query that fails on a later row (`select 10 / x from (values (1),(0))
  t(x)` is enough) and check that `All` returns an **error**, not a short
  slice.

Write `All` without the `rows.Err()` check first, and watch that test fail while
every other test passes.

```bash
go test -race ./...
```

<details>
<summary>Compare with yours</summary>

```go
func (q *SelectQuery[T]) All(ctx context.Context) ([]T, error) {
	sql, args, err := q.ToSQL()
	if err != nil {
		return nil, err
	}

	rows, err := q.db.Query(ctx, sql, args...)
	if err != nil {
		return nil, fmt.Errorf("query %q: %w", sql, err)
	}
	defer rows.Close()

	var out []T
	scanner := &rowScanner{table: q.table}
	for rows.Next() {
		var item T
		if err := scanner.scan(rows, &item); err != nil {
			return nil, err
		}
		out = append(out, item)
	}
	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("query %q: %w", sql, err)
	}
	return out, nil
}
```

Let's understand what's happening:

- **The error names the SQL.** Course 04's `%w` keeps the chain, so a caller can
  still `errors.Is` the pgx error underneath, while the message says which
  statement failed. pebble's own `queryRows` returns pgx's error unchanged and
  leaves logging the statement to the caller. Both are fair choices; pick one
  and keep it.
- **`defer rows.Close()` and `rows.Err()` do different jobs.** `Close` gives the
  connection back to the pool. `Err` says whether the stream finished or broke.
- **`out` starts nil.** You don't know the row count, `rows` won't tell you,
  and `append` handles growth. A nil slice for zero rows is fine: `len` and
  `range` both work on it (course 02).
- **Nothing here is in `ToSQL`.** That separation is what made courses 12 and
  13 separate courses, and what lets every test in course 12 run without a
  database.

</details>

## Running a query is a loop with rules

When you first see `Select[User](db).Preload("Posts.Comments").All(ctx)`, it can
look like the ORM is doing something mysterious.

But we got there one rule at a time. We ran the SQL through a pool. We watched a
loop end early and report success, and added `rows.Err()`. We found each field
once instead of on every row, copied pgx's signatures instead of improving them,
and loaded every relationship once, one batch per depth.

That's all executing a query is.

Before moving on, break it on purpose. Remove the `rows.Err()` check, reuse a
JSONB target between rows, list `"Posts"` and `"Posts.Comments"` in a loader
without the tree. Reading a failure you caused is the fastest way to recognise
one you didn't.

## Next

Your models have to compile for reflection to see them. The CLI can't assume
that: `pebble generate` runs on source files in the middle of a refactor. Course
14 reads your structs with `go/ast` instead, and then has to prove the two
readers agree.
