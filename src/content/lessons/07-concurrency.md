---
title: "Goroutines and concurrency"
part: tools
order: 7
summary: "Goroutines, channels, select, and the mutex that guards a shared cache."
topics:
  - goroutines
  - channels
  - select
  - sync.RWMutex
  - context
minutes: 55
draft: false
---

Imagine the ORM is running inside a web server.

The server handles every request in its own goroutine, so a hundred requests can
be in flight at once. Each one queries the database through the ORM.

To build a query, the ORM needs to know a model's table and columns. Working that
out is slow (course 08 shows why), so the ORM works it out once and keeps the
answer in a map, keyed by type.

Now two requests arrive at the same moment, for a model nobody has queried yet.
Both look in the map. Both find nothing. Both write.

What happens?

By the end of this course, you'll be able to see that bug, prove it's there, and
build the lock that the ORM's real cache uses.

## Goroutines

A **goroutine** is a function running concurrently with the rest of your
program. You start one by putting `go` in front of a call.

To wait for goroutines to finish, you use a `sync.WaitGroup`. Here's the form
you'll see in most existing code:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	results := make([]int, 5)
	var wg sync.WaitGroup
	for i := range 5 {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results[i] = i * i
		}()
	}
	wg.Wait()
	fmt.Println(results)
}
```

```text
[0 1 4 9 16]
```

Let's understand what's happening:

- `wg.Add(1)` counts one more goroutine before it starts.
- `go func() { ... }()` starts it. `main` carries straight on without waiting.
- `defer wg.Done()` counts it off when it finishes, even if it panics.
- `wg.Wait()` blocks until the count is back to zero.
- Each goroutine writes a different element of `results`, so they never touch
  the same memory.

Forget the `Done` and `Wait` blocks forever. Since Go 1.25, `wg.Go` does all
three steps for you, and `go fix` will rewrite the old form. Run `go fix -diff
./...` on that program:

```text
--- /.../main.go (old)
+++ /.../main.go (new)
@@ -9,11 +9,9 @@
 	results := make([]int, 5)
 	var wg sync.WaitGroup
 	for i := range 5 {
-		wg.Add(1)
-		go func() {
-			defer wg.Done()
+		wg.Go(func() {
 			results[i] = i * i
-		}()
+		})
 	}
 	wg.Wait()
 	fmt.Println(results)
```

Prefer `wg.Go` in new code. The rest of this course uses it.

Notice that each goroutine saw its own `i`. Before Go 1.22, every iteration
shared one `i`, and this was a famous bug. If a tutorial tells you to write
`go func(i int) { ... }(i)`, the tutorial is out of date.

Goroutines are also cheap. Let's start a hundred thousand of them, each one
sleeping for a second:

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func main() {
	var before, after runtime.MemStats
	runtime.ReadMemStats(&before)

	var wg sync.WaitGroup
	for range 100_000 {
		wg.Go(func() { time.Sleep(time.Second) })
	}

	runtime.ReadMemStats(&after)
	fmt.Println("live goroutines:", runtime.NumGoroutine())
	fmt.Printf("stack memory:    %.1f MB\n", float64(after.StackInuse-before.StackInuse)/1e6)
	wg.Wait()
}
```

```text
live goroutines: 100001
stack memory:    205.4 MB
```

Look at the results. A hundred thousand goroutines plus `main`, at about 2 KB of
stack each. An operating-system thread usually reserves far more, often
megabytes. **That's why a Go server can afford one goroutine per request.**

## Understanding the problem

Now let's make goroutines share something. A thousand goroutines, each adding
one to the same counter:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	count := 0
	var wg sync.WaitGroup
	for range 1000 {
		wg.Go(func() {
			count++
		})
	}
	wg.Wait()
	fmt.Println("count =", count)
}
```

**Predict the output, then run it six times.**

```text
count = 948
count = 952
count = 968
count = 967
count = 951
count = 998
```

Never 1000. Never the same twice. And it never crashes: no error, no warning,
just a quietly wrong number. In production, that's a quietly wrong invoice.

Why?

`count++` isn't one step. It reads `count`, adds one, and writes the result
back. Two goroutines can both read 41, both write 42, and one increment is lost.

This is a **data race**: two goroutines touch the same memory at the same time,
and at least one of them writes.

We could hope it's rare. We could add a `time.Sleep` so the goroutines happen to
take turns. That only makes the bug rarer, and a rarer bug is harder to find.

And look again at the output. Nothing in it says there's a bug. You'd only
notice because you happen to know the answer should be 1000.

We need two things: a way to *see* a race, and a way to *prevent* one.

And that's where the race detector and the mutex come in.

## Step 1: Find the race

Run the same counter with one extra flag:

```bash
go run -race .
```

```text
==================
WARNING: DATA RACE
Read at 0x00c00019c038 by goroutine 7:
  main.main.func1()
      /.../main.go:13 +0x2c

Previous write at 0x00c00019c038 by goroutine 8:
  main.main.func1()
      /.../main.go:13 +0x3c

Goroutine 7 (running) created at:
  sync.(*WaitGroup).Go()
      /.../src/sync/waitgroup.go:238 +0x6c
...
==================
count = 868
Found 2 data race(s)
exit status 66
```

That's trimmed, and your addresses and goroutine numbers will differ.

Let's understand what's happening:

- One goroutine **read** `count` while another had just **written** it. That's
  the read-then-write of `count++`, caught in the act.
- Both point at line 13, the `count++`.
- It also says where each goroutine was started, so you can trace it back to
  your own code.
- The program exits with status 66, so a script or CI job knows it failed.

The race detector has essentially no false positives: if it reports something,
it's real. But it only sees code that actually runs, so it's only as good as
your tests. **Run your tests with `go test -race ./...`.** The ORM's own
`make test` does.

## Step 2: Break a map

Now let's go back to the question from the start. Here's a cache shaped like the
ORM's, with no protection at all:

```go
package main

import (
	"fmt"
	"sync"
)

type Registry struct {
	tables map[string]int
}

func (r *Registry) Set(k string, v int) { r.tables[k] = v }

func main() {
	r := &Registry{tables: map[string]int{}}
	var wg sync.WaitGroup
	for i := range 100 {
		wg.Go(func() {
			r.Set(fmt.Sprint("table", i), i)
		})
	}
	wg.Wait()
	fmt.Println("done, len =", len(r.tables))
}
```

Let's run it ten times, **without** `-race`. Here's the start of one run:

```text
fatal error: concurrent map writes

goroutine 114 [running]:
```

Nine runs out of ten crashed like that. The tenth printed `done, len = 100`, as
if nothing were wrong.

Go's maps check for concurrent writes and crash the program rather than corrupt
themselves. **That crash is the lucky outcome.** The counter got no such
warning; it just lied. Which failure you get depends on the type, so you can't
rely on noticing.

And notice that one clean run. A test that happens to pass proves nothing about
a race.

## Step 3: Add a lock

The fix is a **mutex**, short for "mutual exclusion": a lock that only one
goroutine can hold at a time. Everyone else waits their turn.

Let's add one to the registry, plus a `Get`:

```go
package main

import (
	"fmt"
	"sync"
)

type Registry struct {
	mu     sync.RWMutex
	tables map[string]int
}

func (r *Registry) Set(k string, v int) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.tables[k] = v
}

func (r *Registry) Get(k string) (int, bool) {
	r.mu.RLock()
	defer r.mu.RUnlock()
	v, ok := r.tables[k]
	return v, ok
}

func main() {
	r := &Registry{tables: map[string]int{}}
	var wg sync.WaitGroup
	for i := range 100 {
		wg.Go(func() {
			r.Set(fmt.Sprint("table", i), i)
			r.Get("table0")
		})
	}
	wg.Wait()
	fmt.Println("done, len =", len(r.tables))
}
```

Let's run it with `go run -race .`.

```text
done, len = 100
```

No crash and no race report, every time.

Let's understand what's happening:

- `Set` takes `Lock` before touching the map. While one goroutine holds it, every
  other `Lock` and `RLock` waits.
- `Get` takes `RLock`, a *read* lock. Any number of readers can hold it at once,
  but not while a writer holds `Lock`.
- `defer` releases the lock however the method returns.

**`sync.RWMutex` is two locks in one: `Lock` for one writer alone, `RLock` for
many readers together.** It's worth it when reads far outnumber writes, as in a
cache. Otherwise a plain `sync.Mutex`, which only has `Lock`, is simpler.

The counter needs exactly that plain mutex. Let's fix it:

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var mu sync.Mutex
	count := 0
	var wg sync.WaitGroup
	for range 1000 {
		wg.Go(func() {
			mu.Lock()
			defer mu.Unlock()
			count++
		})
	}
	wg.Wait()
	fmt.Println("count =", count)
}
```

Three runs under `-race`:

```text
count = 1000
count = 1000
count = 1000
```

Three rules worth keeping:

- **`defer` the unlock on the line after the lock.** An early return that skips
  `Unlock` leaves the lock held forever, and every other goroutine waits forever.
- **Never copy a struct that contains a mutex.** A copied mutex protects nothing.
  Add this function below `Get` and run `go vet .`:

  ```go
  func count(r Registry) int { return len(r.tables) }
  ```

  ```text
  main.go:26:14: count passes lock by value: m.Registry contains sync.RWMutex
  ```

  (`m` is the module name.) Take a `*Registry` instead.
- **Put the mutex directly above the fields it guards.** It's the only
  documentation of what the lock covers.

## Channels

A mutex protects data that goroutines share. A **channel** is the other tool: a
typed pipe that one goroutine sends a value into and another receives it from.

```go
package main

import "fmt"

func main() {
	ch := make(chan string)
	go func() { ch <- "sent" }()
	fmt.Println(<-ch)

	buffered := make(chan int, 3)
	buffered <- 1
	buffered <- 2
	fmt.Println(len(buffered), cap(buffered))
}
```

```text
sent
2 3
```

Let's understand what's happening:

- `make(chan string)` is **unbuffered**. A send waits until someone receives, so
  it's also a meeting point: `main` can't print until the goroutine has sent.
- `ch <- "sent"` sends; `<-ch` receives.
- `make(chan int, 3)` is **buffered**. It accepts up to 3 values with nobody
  receiving. `len` is how many are waiting, `cap` is the room.

**Your turn: deadlock on purpose.** Send on an unbuffered channel with nobody to
receive:

```go
package main

func main() {
	ch := make(chan int)
	ch <- 1
}
```

```text
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan send]:
main.main()
	/.../main.go:5 +0x34
exit status 2
```

The runtime noticed that every goroutine was blocked forever, and named the line
`main` was stuck on.

But it only fires when *all* of them are stuck. In a live server, one goroutine
stuck on a channel keeps waiting while everything else carries on. The process
looks healthy while stuck goroutines pile up. That's a **goroutine leak**.

Go 1.27 added a profile for exactly that. Let's leak three goroutines on a
channel nobody will ever send to, then ask for them:

```go
package main

import (
	"os"
	"runtime/pprof"
	"time"
)

func leak() {
	ch := make(chan int)
	for range 3 {
		go func() {
			<-ch // nobody will ever send
		}()
	}
}

func main() {
	leak()
	time.Sleep(100 * time.Millisecond)
	pprof.Lookup("goroutineleak").WriteTo(os.Stdout, 1)
}
```

```text
goroutineleak profile: total 3
3 @ 0x100cfff78 0x100c9b0b0 0x100c9ac34 0x100d535c4 0x100d06084
#	0x100d535c3	main.leak.func1+0x23	/.../main.go:13
```

Look at the results. Three leaks, and the exact line they're blocked on.

It works by asking the garbage collector which channels have become
unreachable. Once `leak` returns, no live code can reach `ch`, so nobody can
ever send on it, and the goroutines waiting there are provably stuck.

It can't catch everything. Move `ch` into a package-level variable and run it
again:

```text
goroutineleak profile: total 0
```

A global stays reachable, so that leak is invisible to it. Still, it turns a
whole class of invisible bug into a line number. A server serves the same data
at `/debug/pprof/goroutineleak`.

### Channels or mutexes?

The Go proverb is *"Don't communicate by sharing memory; share memory by
communicating."* It's good advice, and often over-applied.

A channel **hands a value from one goroutine to another**. A mutex **protects
shared state where it is**. A cache that many readers hit is shared state, so it
takes a mutex. Sending every read through a channel to one goroutine would be
slower and much harder to follow.

**Use whichever makes the code read more simply.**

## select and context

`select` waits on several channel operations at once and runs whichever is ready
first. Its most common job is a timeout, together with a `context.Context`.

A **context** carries a deadline or a cancellation signal for one call. Its
`Done()` method returns a channel that closes when time is up:

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

func slowQuery(ctx context.Context, d time.Duration) (string, error) {
	select {
	case <-time.After(d):
		return "rows", nil
	case <-ctx.Done():
		return "", ctx.Err()
	}
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 50*time.Millisecond)
	defer cancel()

	rows, err := slowQuery(ctx, 10*time.Millisecond)
	fmt.Println("fast query:", rows, err)

	_, err = slowQuery(ctx, time.Second)
	fmt.Println("slow query:", err)
	fmt.Println("deadline?", errors.Is(err, context.DeadlineExceeded))
}
```

```text
fast query: rows <nil>
slow query: context deadline exceeded
deadline? true
```

Let's understand what's happening:

- The context expires 50 ms after it's created.
- The fast query's 10 ms finished first, so `select` took the `time.After` case.
- The slow query would take a second, so `ctx.Done()` closed first, and
  `ctx.Err()` said why.
- `context.DeadlineExceeded` is a sentinel, checked with `errors.Is`. That's
  course 04, reused.

Two rules:

- **Always `defer cancel()`**, even when everything succeeds. It releases the
  context's timer straight away instead of when the deadline passes.
- **Pass it, never store it.** `ctx` is the first argument, named `ctx`, and
  never a struct field. It describes one call's lifetime, not an object's.

You've already seen this in the ORM's signatures: `All(ctx)`, `First(ctx)`,
`Exec(ctx)`. **Cancel the HTTP request, and the query it started stops too.**

## What have we built?

Let's take a step back. We started with two requests racing to fill the same
map. Here's what each piece does:

| Piece | Job |
|---|---|
| `go` / `wg.Go` | runs work concurrently, and waits for it |
| `go test -race` | proves a race is there, and names both lines |
| `sync.RWMutex` | one writer alone, or many readers together |
| `defer mu.Unlock()` | releases the lock on every path out |
| channels | hand values between goroutines |
| `select` + `context` | stop waiting when the caller gives up |

And the flow of a cache read looks like this:

**`Select[User](db)` → `RLock` → look up `User` in the map → `RUnlock` → build the
query**

That's the real ORM. Here's pebble's registry, from `pkg/registry`:

```go
var (
	mu     sync.RWMutex
	tables = map[reflect.Type]*schema.TableMetadata{}
	names  = map[string]*schema.TableMetadata{}
)
```

Two maps, one lock, with `mu` directly above what it guards. It isn't even a
struct: just package-level variables and functions, because there is only one
registry.

Every builder calls `GetOrRegister` to find its model. Here's how it starts:

```go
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
	// ...parse the struct and store it in both maps...
}
```

Let's understand what's happening:

- Almost every call is a model that's already registered. Those take only the
  read lock, so a hundred requests can look up `User` at the same time.
- A model seen for the first time takes the write lock to store it.
- It checks the map *again* after `Lock`. That's the race from the start of this
  course: two requests can both miss under the read lock, and the second one to
  get `Lock` must find the first one's entry instead of parsing again.

That's why it's an `RWMutex` and not a plain `Mutex`. Writes happen once per
model, the first time it's seen. Reads happen on every query, forever, and must
not wait for each other.

One important thing to remember: without that lock, the ORM would pass every
single-threaded test you wrote. The crash would come under load, in production.
**A race only shows up in a test that runs goroutines at the same time, under
`-race`.**

## Build something

Build the cache you'll need in course 11:

```go
type Cache[K comparable, V any] struct { /* ... */ }

func (c *Cache[K, V]) Get(key K) (V, bool)
func (c *Cache[K, V]) Set(key K, value V)
```

It's generic, from course 06.

**Write the unlocked version first.** Hammer it from a hundred goroutines in a
test, and run it both ways:

```bash
go test ./...
go test -race ./...
```

Then add the lock, and run `-race` again until it's clean.

<details>
<summary>Compare with yours</summary>

```go
type Cache[K comparable, V any] struct {
	mu    sync.RWMutex
	items map[K]V
}

func NewCache[K comparable, V any]() *Cache[K, V] {
	return &Cache[K, V]{items: make(map[K]V)}
}

func (c *Cache[K, V]) Get(key K) (V, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()
	v, ok := c.items[key]
	return v, ok
}

func (c *Cache[K, V]) Set(key K, value V) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.items[key] = value
}
```

```go
func TestCacheConcurrent(t *testing.T) {
	c := NewCache[int, string]()
	var wg sync.WaitGroup

	for i := range 100 {
		wg.Go(func() {
			c.Set(i, fmt.Sprint(i))
			c.Get(i % 10)
		})
	}
	wg.Wait()

	if v, ok := c.Get(7); !ok || v != "7" {
		t.Errorf("Get(7) = %q, %t", v, ok)
	}
}
```

Without the lock, plain `go test` crashed in 19 runs out of 20:

```text
fatal error: concurrent map writes
```

The twentieth passed. Under `-race` it failed every time, and named the lines
(trimmed):

```text
==================
WARNING: DATA RACE
Write at 0x00c0001145d0 by goroutine 11:
  runtime.mapaccess2_fast64()
      /.../src/internal/runtime/maps/runtime_fast64.go:22 +0x2ac
  m.(*Cache[go.shape.int,go.shape.string]).Set()
      /.../cache.go:17 +0xc8
  m.TestCacheConcurrent.func1()
      /.../cache_test.go:15 +0x2c

Previous write at 0x00c0001145d0 by goroutine 9:
...
FAIL	m	0.134s
FAIL
```

With the lock:

```text
=== RUN   TestCacheConcurrent
--- PASS: TestCacheConcurrent (0.00s)
PASS
ok  	m	1.235s
```

Let's understand the choices:

- `NewCache` exists because the zero value isn't usable. The map would be nil,
  and course 02 showed that writing to a nil map panics. When a type needs setup,
  give it a constructor.
- `K comparable` is required for the same reason as in course 06: map keys must
  be comparable.
- `go.shape.int` in the race report is how a generic type shows up at runtime;
  it's your `Cache[int, string]`.
- The test checks one key's final value, not timing or order. With a hundred
  goroutines racing, only the final state is predictable. A test that depends on
  timing fails one run in fifty, which is worse than no test.

</details>

## Concurrency you can see

Concurrency bugs have a reputation for being invisible.

But we made each one visible, one step at a time. A counter that quietly lost
increments. A race detector that named the line. A map that crashed, and a run
that didn't. A mutex, then a read-write mutex for a cache that's read far more
than it's written. Channels, a deadlock, a leak the profiler could point at, and
a context that stops waiting.

The ORM's registry is exactly those two maps and that one lock.

Before moving on, break it again. Delete the `RLock` from `Get` and run `-race`.
Copy a `Registry` by value and run `go vet`. Reading an error you caused on
purpose is the fastest way to understand one you didn't.

## Next

Reflection: how a program inspects a type it has never seen, reads the tags on
its fields, and builds a schema from them. It's the last tool before you start
building the ORM, and it's the slow work the registry above exists to cache.
