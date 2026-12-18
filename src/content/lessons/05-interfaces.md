---
title: "Interfaces"
part: tools
order: 5
summary: "Implicit satisfaction, small interfaces, and how to test database code without a database."
topics:
  - implicit interfaces
  - method sets
  - type assertions
  - the nil interface trap
minutes: 45
draft: false
---

Imagine the ORM can finally run a query.

Most of the time it runs on a connection pool. Sometimes it runs on a single
connection. And sometimes it has to run inside a transaction, so that two writes
succeed or fail together.

In pgx, those are three different types: `*pgxpool.Pool`, `*pgx.Conn` and
`pgx.Tx`.

And when you write tests, you'd rather not need a database at all.

So how can one query function accept all of them, including a fake that doesn't
exist yet?

By the end of this course, you'll have the exact shape that lets
`builder.Select[User](db)` take a pool, a connection or a transaction, with no
adapter in between.

## Understanding the problem

Let's start with two small stand-ins for pgx's types. Each one can run a query:

```go
package main

import "fmt"

type Pool struct{}

func (p *Pool) Query(sql string) string { return "pool ran: " + sql }

type Tx struct{}

func (t *Tx) Query(sql string) string { return "tx ran: " + sql }

func CountUsers(db *Pool) string {
	return db.Query("SELECT count(*) FROM users")
}

func main() {
	pool, tx := &Pool{}, &Tx{}
	fmt.Println(CountUsers(pool))
	fmt.Println(CountUsers(tx))
}
```

`Pool` and `Tx` both have a `Query` method with the same signature. **Does this
compile?**

```text
main.go:20:25: cannot use tx (variable of type *Tx) as *Pool value in argument to CountUsers
```

No.

Why?

`CountUsers` asks for a `*Pool`, and only a `*Pool` will do. It doesn't matter
that `Tx` has the very method `CountUsers` calls.

We could write `CountUsersTx`. And `CountUsersConn`. And a fourth copy for the
fake we test with.

But that's every function in the ORM, times four. And the copies drift: someone
fixes a bug in one and forgets the others.

Pebble really did have this once: a second family of `Tx`-prefixed builders
beside the normal ones. The two drifted apart, and the transaction versions
silently lost a feature.

That isn't a scalable solution.

What `CountUsers` actually needs isn't a `*Pool`. It needs *something with a
`Query` method*.

And that's where interfaces come in.

## Step 1: Describe what you need

An **interface** is a set of method signatures. A value of an interface type can
hold any type that has those methods.

Let's declare one and change `CountUsers` to accept it:

```go
type Querier interface {
	Query(sql string) string
}

func CountUsers(db Querier) string {
	return db.Query("SELECT count(*) FROM users")
}
```

Nothing else changes. Let's run it.

```text
pool ran: SELECT count(*) FROM users
tx ran: SELECT count(*) FROM users
```

Look at the results. One function, two types, and each one ran its own `Query`.

Let's understand what's happening:

- `Querier` lists one method: `Query(sql string) string`.
- `*Pool` has that method, so it satisfies `Querier`. So does `*Tx`.
- Neither type mentions `Querier` anywhere. There's no `implements` keyword in
  Go. The compiler checks the methods at the point where you pass the value.

That last point is the big one. In many languages a type has to opt in to an
interface. In Go, the code that *uses* the interface declares what it needs, and
any type that happens to fit, fits.

**So you can define an interface for a type you don't own, even one written
years before your interface existed.**

What if a type doesn't fit? Add a `Conn` whose method is called `Run`, just above
`main`, and pass it instead:

```go
type Conn struct{}

func (c *Conn) Run(sql string) string { return "conn ran: " + sql }

func main() {
	fmt.Println(CountUsers(&Conn{}))
}
```

**Does this compile?**

```text
main.go:26:25: cannot use &Conn{} (value of type *Conn) as Querier value in argument to CountUsers: *Conn does not implement Querier (missing method Query)
```

No, and the compiler names the missing method. The check is still made before
the program runs. It's just made against the methods, not against a name.

## Step 2: Watch the receiver

Let's try another interface, this time on a value type:

```go
package main

import "fmt"

type Describer interface {
	Describe() string
}

type Column struct {
	Name string
	Type string
}

func (c Column) Describe() string {
	return fmt.Sprintf("%s %s", c.Name, c.Type)
}

func main() {
	var d Describer = Column{Name: "email", Type: "varchar"}
	fmt.Println(d.Describe())
}
```

```text
email varchar
```

Now change the receiver to a pointer, and nothing else:

```go
func (c *Column) Describe() string {
	return fmt.Sprintf("%s %s", c.Name, c.Type)
}
```

The line `var d Describer = Column{...}` is unchanged. **Does this compile?**

```text
main.go:19:20: cannot use Column{…} (value of struct type Column) as Describer value in variable declaration: Column does not implement Describer (method Describe has pointer receiver)
```

No.

Why?

A method with a pointer receiver belongs to `*Column`, not to `Column`. That's
course 03's rule seen from another side: a method that may change its receiver
needs the real value, not a copy, so Go won't let a copy stand in for it.

The reverse is fine. A value-receiver method belongs to both `Column` and
`*Column`.

**A pointer receiver means only the pointer satisfies the interface.** Write
`var d Describer = &Column{...}` and it compiles.

In practice: if any method on your type has a pointer receiver, pass pointers
everywhere. That's why `Pool` and `Tx` above were passed as `&Pool{}` and
`&Tx{}`.

## Step 3: Keep it small

The most-used interface in Go has one method. It's `io.Writer`:

```go
type Writer interface {
	Write(p []byte) (n int, err error)
}
```

Let's write a function that takes one, and call it three different ways:

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"os"
	"strings"
)

func WriteSchema(w io.Writer, cols []string) error {
	for _, c := range cols {
		if _, err := fmt.Fprintf(w, "  %s\n", c); err != nil {
			return err
		}
	}
	return nil
}

func main() {
	cols := []string{"id", "email"}

	WriteSchema(os.Stdout, cols)

	var buf bytes.Buffer
	WriteSchema(&buf, cols)
	fmt.Printf("buffer captured %d bytes: %q\n", buf.Len(), buf.String())

	var sb strings.Builder
	WriteSchema(&sb, cols)
	fmt.Println("builder has", strings.Count(sb.String(), "\n"), "lines")
}
```

```text
  id
  email
buffer captured 13 bytes: "  id\n  email\n"
builder has 2 lines
```

Look at the results. One function wrote to the terminal, to an in-memory buffer,
and to a string builder. It would write to a file, a network connection or a
gzip stream just the same, and it knows about none of them.

The buffer version is a test in disguise. You called the real function and
captured its output, with no files and no mocking library.

Notice the direction, too. `WriteSchema` didn't have to anticipate
`bytes.Buffer`, and `bytes.Buffer` didn't have to anticipate `WriteSchema`.

Go has a proverb for this: *"The bigger the interface, the weaker the
abstraction."* A ten-method interface usually has exactly one implementation and
buys you nothing.

**Keep interfaces small: one or two methods is normal.**

## Asking what's inside

Sometimes you need the concrete value back out of an interface. A **type
assertion** does that, and a **type switch** handles several types at once:

```go
package main

import "fmt"

func literal(value any) string {
	switch v := value.(type) {
	case string:
		return fmt.Sprintf("%q", v)
	case int, int64:
		return fmt.Sprint(v)
	case nil:
		return "NULL"
	default:
		return fmt.Sprintf("unsupported: %T", v)
	}
}

func main() {
	for _, v := range []any{"ada", 42, int64(7), nil, 3.5} {
		fmt.Println(literal(v))
	}

	var x any = "email"
	if s, ok := x.(string); ok {
		fmt.Println("a string:", s)
	}
	n, ok := x.(int)
	fmt.Println(n, ok)
	fmt.Println(x.(int))
}
```

Let's run it.

```text
"ada"
42
7
NULL
unsupported: float64
a string: email
0 false
panic: interface conversion: interface {} is string, not int

goroutine 1 [running]:
main.main()
	/.../main.go:29 +0x1a8
exit status 2
```

Let's understand what's happening:

- `any` is the empty interface: no methods, so every type satisfies it.
- The type switch picks a case by the value's real type. Inside each case, `v`
  has that type.
- `%T` in the default case prints the type it didn't expect. That's what makes
  an "unsupported" error worth reading.
- `x.(string)` with `, ok` checks safely. `x.(int)` with `, ok` gives the zero
  value and `false`.
- `x.(int)` *without* `ok` panics when it's wrong. That's the last line.

**Always use the two-value form of a type assertion.**

That `literal` shape is how a library might turn a Go value into a SQL literal.
But reach for assertions sparingly. Needing the concrete type back usually means the
interface asks for the wrong thing.

## The nil that isn't nil

Here's a trap that catches almost everyone once. Type this exactly:

```go
package main

import "fmt"

type MyErr struct{}

func (e *MyErr) Error() string { return "boom" }

func mightFail() error {
	var p *MyErr // nil pointer
	return p     // returned as an error interface
}

func main() {
	err := mightFail()
	fmt.Println("err == nil?", err == nil)
	fmt.Println(err.Error())
}
```

`mightFail` returned a nil pointer. **Is `err == nil` true?**

```text
err == nil? false
boom
```

No. And `err.Error()` even ran.

Why?

An interface value is a **pair**: a type and a value. `err` holds *type `*MyErr`,
value nil*. The nil interface is *no type, no value*. A pair with a type in it
isn't nil, so `if err != nil` fires for a failure that never happened.

`Error()` ran because the method never touches its receiver. A real error type
usually does. Here's a more realistic one:

```go
package main

import "fmt"

type QueryError struct {
	SQL string
}

func (e *QueryError) Error() string { return "query failed: " + e.SQL }

func run(sql string) error {
	var qe *QueryError
	if sql == "" {
		qe = &QueryError{SQL: "(empty)"}
	}
	return qe
}

func main() {
	err := run("SELECT 1")
	if err != nil {
		fmt.Println("error:", err)
		fmt.Println(err.Error())
	}
}
```

The query was fine, so `qe` stayed nil. Let's run it.

```text
error: <nil>
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x2 addr=0x0 pc=0x1022b769c]

goroutine 1 [running]:
main.(*QueryError).Error(...)
	/.../main.go:9
main.main()
	/.../main.go:23 +0x5c
exit status 2
```

Look at the results. The program reported an error for a query that succeeded,
and the error printed as `<nil>`. `fmt` notices a nil pointer behind the
interface and prints `<nil>` rather than crashing. Calling `Error()` yourself
doesn't get that protection: `e.SQL` dereferences nil.

The fix is a habit, not a technique. **Never put a typed nil in an interface;
return the literal `nil`:**

```go
func run(sql string) error {
	if sql == "" {
		return &QueryError{SQL: "(empty)"}
	}
	return nil
}
```

## Accept interfaces, return structs

Here's the guideline that ties this course together.

**Accept interfaces** in parameters, so callers can pass whatever they have,
including a fake in a test.

**Return concrete types**, so callers get every method and aren't stuck with the
narrow view you happened to pick. Returning an interface also hides the nil trap
inside your API, where your callers can't see it coming.

And one more: **define an interface where it's used, not where it's
implemented.** The consumer knows what it needs. `CountUsers` declared
`Querier`; `Pool` never heard of it.

## What have we built?

Let's take a step back. That small `Querier` is the shape of the ORM's database
handle.

| Piece | Job |
|---|---|
| a small interface | describes only the methods the code calls |
| implicit satisfaction | lets types you don't own fit it, with no adapter |
| pointer receivers | decide whether `T` or `*T` satisfies it |
| accept an interface | lets callers pass a pool, a transaction or a fake |
| return a struct | gives callers the full concrete type back |

And the flow looks like this:

**`*pgxpool.Pool` / `*pgx.Conn` / `pgx.Tx` → `builder.DB` → `Select[User](db)` →
`*SelectQuery[User]`**

Here's the real interface, from pebble's `pkg/builder`:

```go
// DB is what a query runs on: a *pgxpool.Pool, a *pgx.Conn or a pgx.Tx, so the
// same builders work inside and outside a transaction.
type DB interface {
	Query(ctx context.Context, sql string, args ...any) (pgx.Rows, error)
	QueryRow(ctx context.Context, sql string, args ...any) pgx.Row
	Exec(ctx context.Context, sql string, args ...any) (pgconn.CommandTag, error)
	SendBatch(ctx context.Context, b *pgx.Batch) pgx.BatchResults
}

func Select[T any](db DB) *SelectQuery[T]
```

It's your `Querier` with four methods instead of one. pgx never mentions it, and
all three of pgx's types satisfy it anyway. A transaction is just
`builder.Select[User](tx)`. And `Select` accepts an interface and returns a
struct.

Those four method signatures are copied from pgx exactly, and that's
load-bearing. Satisfaction is all or nothing: pebble's `Exec` was once declared
to return `int64`, while `pgx.Tx`'s `Exec` returns a `pgconn.CommandTag`, so a
transaction didn't fit and needed that second family of builders. Matching pgx's signatures is what let
pebble delete it.

Pebble's tests lean on small fakes, too. `pgx.Rows` has ten methods, and
the scanner's test fake only wants two of them, so it embeds the interface to
fill in the rest:

```go
type fakeRows struct {
	pgx.Rows
	columns      []string
	row          []any
	descriptions int
}
```

`fakeRows` then defines `FieldDescriptions` and `Scan` itself. The embedded
`pgx.Rows` is nil, so calling any of the other eight panics with a nil pointer
dereference, which is exactly what you want from a fake: loud if the code under
test calls something unexpected.

One important thing to remember: a fake only proves your code calls the
interface the way you expect. It can't tell you whether the SQL is valid. Pebble
checks the SQL text by calling `ToSQL()` in unit tests, and runs its integration
tests against a real PostgreSQL in Docker. Interfaces make the first kind cheap;
they don't replace the second.

## Build something

Practise the exact shape that makes the ORM testable.

```go
type Fetcher interface {
	Fetch(id int) (string, error)
}

func Describe(f Fetcher, id int) string
```

`Describe` returns `"user: <name>"` on success and `"unknown user"` if `Fetch`
returns an error.

Then test it with a **fake**: a small struct in your test file that returns
whatever you tell it. No database, no network, no mocking library. If you find
yourself wanting one, the interface is too big.

<details>
<summary>Compare with yours</summary>

```go
func Describe(f Fetcher, id int) string {
	name, err := f.Fetch(id)
	if err != nil {
		return "unknown user"
	}
	return "user: " + name
}
```

```go
type fakeFetcher struct {
	name string
	err  error
}

func (f fakeFetcher) Fetch(int) (string, error) { return f.name, f.err }

func TestDescribe(t *testing.T) {
	tests := []struct {
		name    string
		fetcher Fetcher
		want    string
	}{
		{"success", fakeFetcher{name: "Ada"}, "user: Ada"},
		{"failure", fakeFetcher{err: errors.New("nope")}, "unknown user"},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if got := Describe(tt.fetcher, 1); got != tt.want {
				t.Errorf("Describe() = %q, want %q", got, tt.want)
			}
		})
	}
}
```

Let's run it with `go test -v`:

```text
=== RUN   TestDescribe
=== RUN   TestDescribe/success
=== RUN   TestDescribe/failure
--- PASS: TestDescribe (0.00s)
    --- PASS: TestDescribe/success (0.00s)
    --- PASS: TestDescribe/failure (0.00s)
PASS
ok  	m	0.191s
```

Let's understand the choices:

- The fake is six lines with no dependency. That's what a one-method interface
  buys you. The reason to keep interfaces small isn't elegance: a twenty-method
  interface makes this fake unwritable.
- `Fetch(int)` leaves the parameter unnamed because the fake ignores it. That's
  legal, and it tells the reader the argument doesn't matter here.
- `fakeFetcher` has a value receiver, so both `fakeFetcher{}` and
  `&fakeFetcher{}` satisfy `Fetcher`. That's the rule from step 2, chosen on
  purpose so the table can hold plain values.

</details>

## Interfaces are discovered, not declared

When you first see `func Select[T any](db DB)`, `DB` can look like something
pgx had to be built for.

But we got there one small step at a time. A function that accepted exactly one
type. A copy per type, which drifted. A one-method interface that every type with
the right method already satisfied. Then the pointer-receiver rule, small
interfaces, type assertions, and the nil that isn't nil.

`builder.DB` is just four methods pgx already had.

Before moving on, break it. Give `Tx.Query` a different return type and read the
error. Return a typed nil and watch `err != nil` fire. Reading an error you
caused on purpose is the fastest way to understand one you didn't.

## Next

Generics. Interfaces let one function serve many types that share methods.
Generics let one function serve many types that share nothing, and still hand
back a real typed result. It's what makes `Select[User]` return `[]User`.
