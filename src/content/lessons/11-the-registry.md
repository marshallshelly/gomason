---
title: "The registry"
part: orm
order: 11
summary: "Cache table metadata once, read it from many goroutines, and never parse the same struct twice."
topics:
  - sync.RWMutex
  - package design
  - lazy initialisation
minutes: 50
draft: false
---

Imagine your ORM is serving real traffic.

Every request runs a query, and every query starts the same way:
`Select[User](db)` needs to know `User`'s table and columns. That means walking
its fields and running course 10's parser over every tag.

On every query. For a struct that never changes while the program runs.

So you decide to parse each model once and keep the result. But hundreds of
goroutines are asking for `User` at the same moment, and the first of them finds
nothing cached yet.

How do you parse each model exactly once, when everyone might ask at once?

By the end of this course, you'll have built the ORM's registry, and you'll have
seen a bug in it that the race detector can't find.

## Understanding the problem

Let's first measure what we'd be saving. Here's a small `parse` built on course
10's `ParseTag`, and the cheapest possible cache next to it, in your `greet`
module:

```go
type TableMetadata struct {
	Name    string
	Columns []string
}

type User struct {
	ID    int64  `po:"id,primaryKey,bigserial"`
	Name  string `po:"name,varchar(200),notNull"`
	Email string `po:"email,varchar(320),unique,notNull"`
}

func parse(t reflect.Type) (*TableMetadata, error) {
	meta := &TableMetadata{Name: strings.ToLower(t.Name())}
	for f := range t.Fields() {
		tag, err := ParseTag(f.Tag.Get("po"))
		if err != nil {
			return nil, err
		}
		meta.Columns = append(meta.Columns, tag.Name)
	}
	return meta, nil
}

type Registry struct {
	tables map[reflect.Type]*TableMetadata
}

func (r *Registry) Get(t reflect.Type) (*TableMetadata, bool) {
	m, ok := r.tables[t]
	return m, ok
}
```

And two benchmarks, in the shape course 09 taught:

```go
var sink *TableMetadata

func BenchmarkParseUncached(b *testing.B) {
	t := reflect.TypeFor[User]()
	for b.Loop() {
		sink, _ = parse(t)
	}
}

func BenchmarkParseCached(b *testing.B) {
	t := reflect.TypeFor[User]()
	m, _ := parse(t)
	r := &Registry{tables: map[reflect.Type]*TableMetadata{t: m}}
	for b.Loop() {
		sink, _ = r.Get(t)
	}
}
```

Let's run them.

```bash
go test -bench=Parse -benchmem -run='^$' .
```

```text
BenchmarkParseUncached-11    	  949777	      1214 ns/op	    1832 B/op	      42 allocs/op
BenchmarkParseCached-11      	160490306	         7.529 ns/op	       0 B/op	       0 allocs/op
```

Look at the results.

Parsing three fields costs over a microsecond and 42 allocations. The map lookup
costs under eight nanoseconds and allocates nothing. Your numbers will differ;
the gap won't.

**That gap is the whole reason this package exists.**

### The obvious attempt

So let's cache on first use. If the type is in the map, return it. If not, parse
it and store it:

```go
func (r *Registry) GetOrRegister(t reflect.Type) *TableMetadata {
	if m, ok := r.tables[t]; ok {
		return m
	}
	m := &TableMetadata{Name: t.Name()}
	r.tables[t] = m
	return m
}

type User struct{ ID int64 }
type Post struct{ ID int64 }

func main() {
	r := &Registry{tables: map[reflect.Type]*TableMetadata{}}
	types := []reflect.Type{reflect.TypeFor[User](), reflect.TypeFor[Post]()}
	var wg sync.WaitGroup
	for i := range 100 {
		wg.Go(func() {
			r.GetOrRegister(types[i%2])
		})
	}
	wg.Wait()
	fmt.Println("done")
}
```

A hundred goroutines, two models, like a server's first second of traffic.
**Does this work?** Let's run it six times:

```bash
for i in 1 2 3 4 5 6; do go run . 2>&1 | head -1; done
```

```text
done
done
fatal error: concurrent map read and map write
fatal error: concurrent map read and map write
fatal error: concurrent map writes
fatal error: concurrent map read and map write
```

Look at the results. Twice it worked. Four times the program crashed.

Why?

A Go map isn't safe for one goroutine to write while another reads or writes it.
Course 07 showed this, and the fix: a lock.

So the cache needs a lock. The question is which one, and where to put it.

## Step 1: Choose the lock

Course 07 said to reach for `sync.RWMutex` when reads heavily outnumber writes.
A registry is the extreme case: each model is written once, ever, and read on
every query.

So `RWMutex` should win easily. Let's check. Here's the same map behind each kind
of lock:

```go
func (r *RW) Get(t reflect.Type) *meta { r.mu.RLock(); defer r.mu.RUnlock(); return r.m[t] }
func (r *MU) Get(t reflect.Type) *meta { r.mu.Lock(); defer r.mu.Unlock(); return r.m[t] }
```

`data` is a one-entry map, and `key` is `reflect.TypeFor[User]()`. Each
benchmark calls `Get` from every core at once with `b.RunParallel`:

```go
func BenchmarkRWMutex_MapLookup(b *testing.B) {
	r := &RW{m: data}
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			_ = r.Get(key)
		}
	})
}
```

**How big is the gap?** Make a guess. Many readers, one map lookup each.

```bash
go test -bench=MapLookup -benchmem -run='^$' .
```

```text
BenchmarkRWMutex_MapLookup-11    	11604012	       100.4 ns/op	       0 B/op	       0 allocs/op
BenchmarkMutex_MapLookup-11      	12485833	        96.68 ns/op	       0 B/op	       0 allocs/op
```

Look at the results. There's no gap. On this run the plain `Mutex` was slightly
faster, and on the next run it may not be.

Why?

`RLock` isn't free. It atomically updates a shared reader count, and every core
has to fight over the one cache line that count lives on. A `Mutex` fights over
one word too. When the work inside the lock is a single map lookup, the fight for
the lock is almost the whole cost, and both locks lose about equally.

Let's change one thing: make each reader hold the lock longer. `GetLong` does the
same lookup twenty times inside the critical section:

```go
func (r *RW) GetLong(t reflect.Type) (m *meta) {
	r.mu.RLock()
	defer r.mu.RUnlock()
	for range 20 {
		m = r.m[t]
	}
	return m
}
```

`MU` gets the same method with `Lock`.

```text
BenchmarkRWMutex_LongRead-11    	 8195431	       143.6 ns/op	       0 B/op	       0 allocs/op
BenchmarkMutex_LongRead-11      	 4705268	       256.0 ns/op	       0 B/op	       0 allocs/op
```

Now `RWMutex` is almost twice as fast. The readers genuinely overlap: while one
holds the read lock, the others can hold it too.

So the rule isn't "reads outnumber writes, therefore `RWMutex`". **`RWMutex` pays
off in proportion to how long readers hold the lock.** For a bare map lookup it's
a wash.

That leaves an honest question about the ORM. Its hot path, a lookup by type, is
exactly the bare map lookup that gains nothing. What earns the `RWMutex` is the
other reader:

```go
func AllTables() map[string]*schema.TableMetadata {
	mu.RLock()
	defer mu.RUnlock()
	return maps.Clone(names)
}
```

That copies the whole map while holding the read lock. The migration pipeline
calls it, and it's the long read the second benchmark measured. Course 07's
advice was right for the ORM, just not for the reason you'd guess.

## Step 2: Parse on first use

Query builders don't register models up front. They ask for a model the first
time a query needs it, and the registry parses it then. This is **lazy
initialisation**: doing the work on first use instead of at startup.

Here's the natural version. Read under `RLock`; on a miss, take the write lock
and parse. To watch it, we count misses and parses, and make `parse` take two
milliseconds:

```go
type Registry struct {
	mu     sync.RWMutex
	m      map[reflect.Type]*meta
	misses atomic.Int64
	parses atomic.Int64
}

func (r *Registry) parse(t reflect.Type) *meta {
	r.parses.Add(1)
	time.Sleep(2 * time.Millisecond) // parsing takes a while
	return &meta{name: t.Name()}
}

func (r *Registry) GetOrRegister(t reflect.Type) *meta {
	r.mu.RLock()
	got, ok := r.m[t]
	r.mu.RUnlock()
	if ok {
		return got
	}
	r.misses.Add(1)

	r.mu.Lock()
	defer r.mu.Unlock()
	m := r.parse(t)
	r.m[t] = m
	return m
}
```

Now let's release 200 goroutines at the same type at once. A closed channel works
as a starting gun: every goroutine waits on it, and `close` lets them all go.

```go
type User struct{ ID int64 }

func main() {
	r := &Registry{m: map[reflect.Type]*meta{}}
	start := make(chan struct{})
	got := make(chan *meta, 200)
	var wg sync.WaitGroup
	for range 200 {
		wg.Go(func() {
			<-start // wait until every goroutine is ready
			got <- r.GetOrRegister(reflect.TypeFor[User]())
		})
	}
	close(start)
	wg.Wait()
	close(got)

	distinct := map[*meta]bool{}
	for m := range got {
		distinct[m] = true
	}
	fmt.Printf("%d missed, %d parses, %d distinct pointers\n",
		r.misses.Load(), r.parses.Load(), len(distinct))
}
```

Let's understand what's happening:

- `misses` counts goroutines that found nothing under the read lock.
- `parses` counts how often `parse` actually ran.
- `distinct` collects every pointer the goroutines got back. If the registry
  works, there's exactly one.

**Does every goroutine get the same metadata?** Let's run it six times.

```text
1 missed, 1 parses, 1 distinct pointers
1 missed, 1 parses, 1 distinct pointers
1 missed, 1 parses, 1 distinct pointers
1 missed, 1 parses, 1 distinct pointers
1 missed, 1 parses, 1 distinct pointers
1 missed, 1 parses, 1 distinct pointers
```

It looks correct. Now let's run it six times under the race detector:

```bash
go run -race .
```

```text
1 missed, 1 parses, 1 distinct pointers
5 missed, 5 parses, 5 distinct pointers
2 missed, 2 parses, 2 distinct pointers
3 missed, 3 parses, 3 distinct pointers
2 missed, 2 parses, 2 distinct pointers
2 missed, 2 parses, 2 distinct pointers
```

Look at the results.

The race detector printed no warning. But five of the six runs parsed `User` more
than once, and handed back more than one pointer.

Why?

There's a gap between `RUnlock` and `Lock`. Two goroutines can both miss under the
read lock, then queue up for the write lock. The first parses and stores its
result. The second gets the lock next, and it never looks at the map again: it
parses too, and overwrites the first.

Every access is properly locked, which is why `-race` is silent. **This is a logic
race, not a data race, and the race detector can't see it.** It only changed the
timing enough to make the bug show up.

The extra parse isn't the real damage. The extra pointers are. Two callers now
hold different metadata for the same type, and the map keeps whichever was
written last.

### Hold the window open

The gap is a few nanoseconds wide, which is why this kind of bug ships. Let's make
it impossible to miss. Add one line after the miss, as if the scheduler paused
the goroutine right there:

```go
	r.misses.Add(1)
	time.Sleep(time.Millisecond) // hold the window open
```

```text
200 missed, 200 parses, 200 distinct pointers
```

Every goroutine missed, and every goroutine parsed. Two hundred different
pointers for one type.

## Step 3: Check again under the write lock

The fix is one more lookup, after the write lock is held:

```go
	r.mu.Lock()
	defer r.mu.Unlock()
	if got, ok := r.m[t]; ok { // someone registered while we waited
		return got
	}
	m := r.parse(t)
```

Let's run it with the window still held open, and then under `-race`:

```text
200 missed, 1 parses, 1 distinct pointers
200 missed, 1 parses, 1 distinct pointers
```

Look at the results. All 200 goroutines got past the read check, and only one
parsed. Each of the other 199 took the write lock, found the entry the first one
had stored, and returned it.

This is **double-checked locking**: a cheap check without the exclusive lock, and
a second check with it. **The first check makes the common case fast; the second
makes it correct.** In Go it's one of the few places the pattern is both correct
and necessary.

## Step 4: Key by type, not by name

One more decision: what's the map's key?

A string looks simpler than a `reflect.Type`. Let's see what happens with two
packages in one codebase, each with its own `User`:

```go
// admin/user.go
package admin

type User struct{ ID, Email string }

// billing/user.go
package billing

type User struct{ ID, StripeID string }
```

```go
func main() {
	a := reflect.TypeFor[admin.User]()
	b := reflect.TypeFor[billing.User]()
	fmt.Printf("%-13s Name()=%q String()=%q\n", "admin.User", a.Name(), a.String())
	fmt.Printf("%-13s Name()=%q String()=%q\n", "billing.User", b.Name(), b.String())

	byName := map[string]string{}
	byType := map[reflect.Type]string{}
	for _, t := range []reflect.Type{a, b} {
		byName[t.Name()] = t.String()
		byType[t] = t.String()
	}
	fmt.Println("keyed by Name():", len(byName), "entries for 2 models")
	fmt.Println("keyed by Type:  ", len(byType), "entries for 2 models")
}
```

**How many entries does each map hold?**

```text
admin.User    Name()="User" String()="admin.User"
billing.User  Name()="User" String()="billing.User"
keyed by Name(): 1 entries for 2 models
keyed by Type:   2 entries for 2 models
```

Look at the results.

`Name()` is the bare identifier, so both types are `"User"`, and the name-keyed
map silently merges two models into one. A `reflect.Type` is the type's identity,
package included, so two different types never collide.

**Key a cache by what something is, not by what it's called.** That's course 08's
`Type` versus `Kind` distinction paying off: here you want identity, not shape.

## What have we built?

Let's take a step back. Each step added one piece of the registry.

| Piece | Job |
|---|---|
| map keyed by `reflect.Type` | parse each model once, and never mix up two models with one name |
| `sync.RWMutex` | lets many readers in at once, so a long read like `AllTables` doesn't block queries |
| read check under `RLock` | the fast path every query takes after the first |
| second check under `Lock` | makes sure only one goroutine ever parses a type |

And the flow looks like this:

**`Select[User](db)` → `tableOf[User]()` → `registry.GetOrRegister((*User)(nil))` → read check hits → `*schema.TableMetadata`**

Here's the real registry, from pebble's `pkg/registry`:

```go
var (
	mu     sync.RWMutex
	tables = map[reflect.Type]*schema.TableMetadata{}
	names  = map[string]*schema.TableMetadata{}
)

// GetOrRegister returns model's metadata, parsing it on first use.
func GetOrRegister(model any) (*schema.TableMetadata, error) {
	t := structType(reflect.TypeOf(model))
	mu.RLock()
	table, ok := tables[t]
	mu.RUnlock()
	if ok {
		return table, nil
	}

	mu.Lock()
	defer mu.Unlock()
	if table, ok := tables[t]; ok {
		return table, nil
	}
	table, err := schema.Parse(t)
	if err != nil {
		return nil, fmt.Errorf("failed to parse model %s: %w", t.Name(), err)
	}
	tables[t] = table
	names[table.Name] = table
	return table, nil
}
```

It's the same shape as yours, double check included. A few things to notice:

- **There's no `Registry` type.** Every query builder used the one global
  registry, so a type with a constructor only added a step. Package functions
  over one mutex-guarded pair of maps say the same thing with less to explain.
- **`schema.Parse` has no cache of its own.** The registry is the cache. Parse
  always parses.
- **Two maps, deliberately.** `tables` is keyed by type, for the query builders,
  which always have a `T`. `names` is keyed by table name, for the migration
  pipeline, which reads SQL and only has a string.
- `structType` unwraps pointers, so `User{}`, `&User{}` and `(*User)(nil)` all
  find the same entry.

The query builders call it through one small helper in `pkg/builder/db.go`:

```go
func tableOf[T any]() *schema.TableMetadata {
	// A nil *T: boxing a T value would copy the whole struct on every query.
	table, _ := registry.GetOrRegister((*T)(nil))
	return table
}
```

Course 06's type parameter becomes course 08's `reflect.Type` right here. Passing
a nil `*T` instead of a `T` value means a query on a wide struct copies nothing.

The rest of the package is small. `Get` and `GetByName` are reads. `AllTables`
copies the name map for the migration pipeline. `RegisterMetadata` stores tables
that the CLI built from source files without a Go type (course 14), and `Clear`
empties both maps for tests. That's four read locks and three write locks, and the
read path is the one every query takes.

One important thing to remember: the name map can still collide.

Step 4 showed what a name-keyed map does with two models called `User`. The
`tables` map is safe from that. But both models resolve to the table name `user`,
and `names[table.Name] = table` simply replaces the first with the second. After
registering both, `GetByName("user")` returns billing's `User`, and `AllTables`
holds one table, not two.

The ORM doesn't guard against it, on the grounds that two models claiming one
table are already broken. The fix is on your side: give each model its own table
name.

## Build something

Turn course 10's parser into a registry of your own:

```go
func NewRegistry() *Registry
func (r *Registry) GetOrRegister(model any) (*TableMetadata, error)
func (r *Registry) GetByName(name string) (*TableMetadata, error)
```

`GetOrRegister` takes `any`, so unwrap pointers and reject a non-struct with an
error rather than a panic, using course 08's `Kind` loop. Keep both maps. Then
write two tests:

1. **One parse under contention.** Count parses with an `atomic.Int64`, release
   100 goroutines at the same type, and assert the count is exactly 1.
2. **One pointer.** Collect what every goroutine got back, and assert there's
   exactly one distinct pointer.

```bash
go test -race ./...
```

Then delete the second check and run the tests twenty times, with and without
`-race`. Be ready for an uncomfortable result.

<details>
<summary>Compare with yours</summary>

```go
var parses atomic.Int64 // counts parse calls, for the tests

type Registry struct {
	mu     sync.RWMutex
	tables map[reflect.Type]*TableMetadata
	names  map[string]*TableMetadata
}

func NewRegistry() *Registry {
	return &Registry{
		tables: map[reflect.Type]*TableMetadata{},
		names:  map[string]*TableMetadata{},
	}
}

func (r *Registry) GetOrRegister(model any) (*TableMetadata, error) {
	t := reflect.TypeOf(model)
	for t != nil && t.Kind() == reflect.Pointer {
		t = t.Elem()
	}
	if t == nil || t.Kind() != reflect.Struct {
		return nil, fmt.Errorf("registry: want a struct, got %v", t)
	}

	r.mu.RLock()
	got, ok := r.tables[t]
	r.mu.RUnlock()
	if ok {
		return got, nil
	}

	r.mu.Lock()
	defer r.mu.Unlock()
	if got, ok := r.tables[t]; ok {
		return got, nil
	}
	meta, err := parse(t)
	if err != nil {
		return nil, err
	}
	r.tables[t] = meta
	r.names[meta.Name] = meta
	return meta, nil
}

func (r *Registry) GetByName(name string) (*TableMetadata, error) {
	r.mu.RLock()
	defer r.mu.RUnlock()
	meta, ok := r.names[name]
	if !ok {
		return nil, fmt.Errorf("registry: no table %q", name)
	}
	return meta, nil
}
```

`parse` is the one from the start of this course, with `parses.Add(1)` as its
first line. Here's what the validation does with things that aren't structs:

```go
r := NewRegistry()
_, err := r.GetOrRegister(42)
fmt.Println(err)
_, err = r.GetOrRegister((*int)(nil))
fmt.Println(err)
_, err = r.GetOrRegister(nil)
fmt.Println(err)
```

```text
registry: want a struct, got int
registry: want a struct, got int
registry: want a struct, got <nil>
```

And the tests pass:

```text
$ go test -race -count=1 ./...
ok  	m	1.122s
```

Now the broken version, without the second check, twenty runs each:

```bash
for i in $(seq 20); do go test -count=1 . >/dev/null 2>&1 && echo pass || echo FAIL; done | sort | uniq -c
for i in $(seq 20); do go test -race -count=1 . >/dev/null 2>&1 && echo pass || echo FAIL; done | sort | uniq -c
```

```text
  20 pass
  15 FAIL
   5 pass
```

And here's one of the failures:

```text
--- FAIL: TestOneParseUnderContention (0.00s)
    registry_test.go:43: parsed 2 times, want 1
--- FAIL: TestOnePointer (0.00s)
    registry_test.go:50: got 2 distinct pointers, want 1
FAIL
```

Let's understand what's happening:

- **The validation happens before any lock.** Unwrapping a pointer and checking
  `Kind` touch no shared state, and doing them first keeps the critical sections
  as short as step 1 says they should be.
- **`parse` runs while holding the write lock.** That's a microsecond of exclusive
  access, which feels wrong until you count how often it happens: once per model.
  Parsing outside the lock would let two goroutines parse the same type, which is
  the bug we just fixed.
- **The error return is why this isn't a `sync.Once` per type.** A `Once` can't
  fail, so you'd have to store the parse error and replay it, and you'd end up
  writing this anyway.
- **Without `-race`, the broken version passed all twenty runs.** With it, it
  failed fifteen, and the race detector still reported no data race. It only
  slowed things down enough for the window to open. On another machine the counts
  will be different.

That's the uncomfortable part. **You can't test your way to confidence about this
bug.** A hundred goroutines released at once still mostly run one after another,
because the first one through finishes before the scheduler gets to the rest.

Keep both tests. They document the invariant, and they'll sometimes catch a
regression. But the reason to write the second check is that it's *correct*, not
that a test demanded it. You prevent this kind of bug by reasoning about the
window, and by reviewers who know the pattern.

</details>

## A cache is a promise

When you first see a registry, it looks like the easiest code in the ORM: a map
and a lock.

But we got there one step at a time. We measured why it's worth having. We
crashed a plain map, picked a lock and found it mattered less than course 07
suggested, then found a bug that every test and the race detector missed. And we
learned why the key is a type, not a name.

The promise a cache makes is that everyone sees the same thing. The second check
is what keeps it.

Before moving on, delete the second check from your registry again and run your
tests under `-race` until one fails. Then put it back and run them until you
believe it.

## Next

The query builder. You have metadata keyed by type, and a generic entry point
from course 06. Next they meet, and `Select[User]` starts producing real SQL
with real placeholders.
