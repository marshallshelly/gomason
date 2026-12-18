---
title: "Errors"
part: foundations
order: 4
summary: "Errors are values. Sentinels, wrapping, errors.Is and errors.As, defer, and when to panic."
topics:
  - error interface
  - wrapping with %w
  - errors.Is and errors.As
  - defer
  - panic and recover
minutes: 45
draft: false
---

Imagine you're writing the handler for `GET /users/42`.

It asks the ORM for user 42, and the ORM hands back an error.

Sometimes that error means the user doesn't exist, and the right answer is a
404. Sometimes it means the database is down, and the right answer is a 500.

So how does the handler tell which one happened?

By the end of this course, you'll be able to ask an error what it is, through
any number of layers that added their own context on the way up.

## How Go reports failure

Go has no exceptions. A function that can fail returns an `error` as its last
value, and the caller checks it:

```go
user, err := FindUser(42)
if err != nil {
	// handle it, or return it
}
```

That's the whole model, and it's why Go code has so many `if err != nil` blocks.
The failure path is written down where you can see it.

An `error` is just an interface with one method, `Error() string`. Anything that
can describe itself as a string can be an error.

## Understanding the problem

Let's write the obvious version. `FindUser` fails with a message, and the caller
checks the message:

```go
package main

import (
	"errors"
	"fmt"
)

type User struct{ Name string }

func FindUser(id int) (*User, error) {
	return nil, errors.New("no rows found")
}

func main() {
	_, err := FindUser(42)
	if err != nil && err.Error() == "no rows found" {
		fmt.Println("404: no such user")
	} else if err != nil {
		fmt.Println("500:", err)
	}
}
```

Let's run it.

```text
404: no such user
```

It works. `errors.New` makes an error with a fixed message, and the handler
matches on that message.

Now someone adds a layer in between. `LoadProfile` calls `FindUser` and, like a
good citizen, says what it was doing when it failed:

```go
func LoadProfile(id int) (*User, error) {
	u, err := FindUser(id)
	if err != nil {
		return nil, fmt.Errorf("load profile %d: %v", id, err)
	}
	return u, nil
}
```

`fmt.Errorf` builds an error from a format string, like `fmt.Sprintf`. The
handler now calls `LoadProfile(42)` instead, and nothing else changes.

```text
500: load profile 42: no rows found
```

Look at the results. The user is still missing, but the handler now reports a
server error.

Why?

The handler compared strings, and the string changed. Adding context, which is
exactly what we want every layer to do, broke the check.

We could switch to `strings.Contains(err.Error(), "no rows found")`. Then someone
rewords the message to `"no rows"`. Or another layer happens to include the same
words for a different failure.

Every check becomes a guess about text that someone else controls.

That isn't a scalable solution.

Pebble learned this the hard way: its `First` once returned an error that only *said* "no rows found", so callers could only
string-match it.

We need errors that keep their identity, however much text gets added around
them.

And that's where sentinels and wrapping come in.

## Step 1: Give the error a name

A **sentinel** is a package-level error value that callers can compare against:

```go
var ErrNotFound = errors.New("not found")
```

Each call to `errors.New` makes a distinct value, so `ErrNotFound` is equal only
to itself. Let's return it and compare with `==`:

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNotFound = errors.New("not found")

type User struct{ Name string }

func FindUser(id int) (*User, error) {
	return nil, ErrNotFound
}

func LoadProfile(id int) (*User, error) {
	u, err := FindUser(id)
	if err != nil {
		return nil, fmt.Errorf("load profile %d: %v", id, err)
	}
	return u, nil
}

func main() {
	_, err := FindUser(42)
	fmt.Println(err == ErrNotFound)

	_, err = LoadProfile(42)
	fmt.Println(err == ErrNotFound)
}
```

```text
true
false
```

Look at the results. Straight from `FindUser`, the comparison works. Through
`LoadProfile`, it fails again.

Why?

`fmt.Errorf` with `%v` formats the old error into the new message and throws the
original away. What comes back is a brand-new error that merely contains the
same words.

A name alone isn't enough. The new error has to remember the old one.

## Step 2: Wrap with %w and ask errors.Is

Here are two versions of the same function. The only difference is one
character in the format string:

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNotFound = errors.New("not found")

func findV() error { return fmt.Errorf("query users: %v", ErrNotFound) }
func findW() error { return fmt.Errorf("query users: %w", ErrNotFound) }

func main() {
	v, w := findV(), findW()
	fmt.Println(v)
	fmt.Println(w)
	fmt.Println(errors.Is(v, ErrNotFound))
	fmt.Println(errors.Is(w, ErrNotFound))
}
```

**Predict all four lines before you run it.**

```text
query users: not found
query users: not found
false
true
```

Identical messages, opposite behaviour.

Let's understand what's happening:

- `%v` formats the error into a string. The original is gone.
- `%w` **wraps** it. The new error prints the same, but it keeps a reference to
  the old one, so the chain stays intact.
- `errors.Is` walks that chain, layer by layer, looking for `ErrNotFound`. Through
  `%v` there's no chain to walk.

Print the two errors and they look the same, which is why this bug survives code
review. It only shows up when someone's `errors.Is` check quietly stops matching.

**When you add context to an error, use `%w`, and check it with `errors.Is`,
never `==`.**

The standard library works the same way:

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

func main() {
	_, err := os.Open("/nope")
	fmt.Println(err)
	fmt.Println(errors.Is(err, os.ErrNotExist))
}
```

```text
open /nope: no such file or directory
true
```

The message says what was being opened. `errors.Is` still finds
`os.ErrNotExist` underneath.

## Adding context well

Now that wrapping works, here's the shape most Go functions take:

```go
func Load(id string) (*User, error) {
	row, err := db.Query(id)
	if err != nil {
		return nil, fmt.Errorf("load user %s: %w", id, err)
	}
	return row, nil
}
```

Three conventions worth copying:

- **The error is the last return value**, and on failure the other values are
  zero.
- **Messages are lowercase with no trailing punctuation**, because they get
  joined into longer ones: `load user 42: query: connection refused`.
- **Each layer adds what it knows** and nothing more. `Load` knows the user ID.
  It doesn't restate what the database layer already said.

## Step 3: Errors that carry data

Sometimes knowing *which* error isn't enough. You want details: which SQL
statement failed, say.

For that, define your own error type. It needs an `Error() string` method, and
an `Unwrap` method so the chain continues through it:

```go
package main

import (
	"errors"
	"fmt"
)

var ErrNotFound = errors.New("not found")

type QueryError struct {
	SQL string
	Err error
}

func (e *QueryError) Error() string { return fmt.Sprintf("query %q: %v", e.SQL, e.Err) }
func (e *QueryError) Unwrap() error { return e.Err }

func run(sql string) error {
	return &QueryError{SQL: sql, Err: ErrNotFound}
}

func LoadProfile(id int) error {
	if err := run("SELECT * FROM users WHERE id = $1"); err != nil {
		return fmt.Errorf("load profile %d: %w", id, err)
	}
	return nil
}

func main() {
	err := LoadProfile(42)
	fmt.Println(err)

	var qe *QueryError
	if errors.As(err, &qe) {
		fmt.Println("failing SQL:", qe.SQL)
	}
	fmt.Println("still not found?", errors.Is(err, ErrNotFound))
}
```

Let's run it.

```text
load profile 42: query "SELECT * FROM users WHERE id = $1": not found
failing SQL: SELECT * FROM users WHERE id = $1
still not found? true
```

Let's understand what's happening:

- `errors.As` walks the chain looking for an error of type `*QueryError`. When it
  finds one, it stores it in `qe`, so you can read its fields.
- The `QueryError` is one layer down, under `LoadProfile`'s wrapping, and
  `errors.As` still finds it.
- `Unwrap` returns the error inside, so `errors.Is` can keep walking past the
  `QueryError` and find `ErrNotFound` at the bottom.

**`errors.Is` asks "is this that error?"; `errors.As` asks "give me this error as
that type".**

## Your turn

Here's a function whose error handling looks fine:

```go
var ErrEmpty = errors.New("empty input")

func Parse(s string) (string, error) {
	if s == "" {
		return "", fmt.Errorf("parse: %v", ErrEmpty)
	}
	return s, nil
}
```

Write a test that asserts `errors.Is(err, ErrEmpty)` is true for `Parse("")`.
Course 09 covers testing properly; for now, a file ending in `_test.go` with a
`func TestParseEmpty(t *testing.T)` is all you need. Run `go test`.

```text
--- FAIL: TestParseEmpty (0.00s)
    parse_test.go:11: errors.Is(err, ErrEmpty) = false, err = parse: empty input
FAIL
FAIL	m	0.235s
FAIL
```

Now fix the function. The change is one character. Run it again:

```text
ok  	m	0.223s
```

Keep that test. It's the only thing that catches a `%w` quietly turning into a
`%v` during some later edit.

## defer

Errors often mean leaving a function early, and early exits are where cleanup
gets forgotten.

`defer` schedules a call to run when the surrounding function returns, however
it returns:

```go
f, err := os.Open(path)
if err != nil {
	return err
}
defer f.Close()
```

The cleanup sits right next to the thing it cleans up, so it can't be forgotten
down some branch you add later.

Two rules about `defer` catch people out. Let's meet them one at a time.

```go
package main

import "fmt"

func main() {
	for i := range 3 {
		defer fmt.Println("deferred", i)
	}
	fmt.Println("body done")
}
```

**Predict the output.**

```text
body done
deferred 2
deferred 1
deferred 0
```

Deferred calls run after the body, **last in, first out**. The last one
scheduled runs first, the way you'd unstack plates.

Now a harder one:

```go
package main

import "fmt"

func deferArgs() (result int) {
	x := 1
	defer fmt.Println("x was:", x)
	defer func() { result *= 2 }()
	x = 100
	return 5
}

func main() {
	fmt.Println("returned:", deferArgs())
}
```

**Predict both the printed `x` and the returned value.**

```text
x was: 1
returned: 10
```

Let's understand what's happening:

- **Arguments to a deferred call are evaluated immediately**, on the `defer`
  line. `x` was 1 then, so 1 is what prints. The later `x = 100` doesn't matter.
- **A deferred closure can change a named return value.** `return 5` sets
  `result` to 5 first, *then* the deferred calls run, and one of them doubles it.

Use that second rule sparingly. It's invisible at the call site, and nobody
reading `return 5` expects 10 to come out. But it has one job it's perfect for,
and that's next.

## panic and recover

A **panic** is Go's crash: it stops the normal flow, runs the deferred calls on
the way up, and kills the program. Here's one you met in course 02:

```go
package main

import "fmt"

func main() {
	var hits map[string]int
	hits["/users"]++
	fmt.Println("unreachable")
}
```

```text
panic: assignment to entry in nil map

goroutine 1 [running]:
main.main()
	/.../main.go:7 +0x34
exit status 2
```

The path is shortened here; yours will show the full one.

You'll also meet panics from out-of-range indexes and from reflection mistakes
(course 08). You should almost never *cause* one yourself.

**Panic for programmer error; return an error for everything else.**

Even then, be careful in a library. A malformed struct tag is arguably the
programmer's mistake, but a library that panics takes down its caller's whole
process. So the ORM returns an error even there, and lets the caller decide.

`recover` stops a panic. It only works inside a deferred function, and it's
meant for one kind of place: a boundary that must not die, like a server where
one bad request shouldn't kill every other request in flight.

```go
package main

import "fmt"

func handle(path string) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("handle %s: recovered: %v", path, r)
		}
	}()

	var hits map[string]int
	hits[path]++
	return nil
}

func main() {
	fmt.Println(handle("/users"))
	fmt.Println("server still running")
}
```

```text
handle /users: recovered: assignment to entry in nil map
server still running
```

Look at the results. The panic became an ordinary error, and the program kept
going.

It works because of both rules from the last section: `recover()` runs inside a
deferred function, and it assigns to the *named* return value `err`, which the
caller then receives.

## What have we built?

Let's take a step back. We started with a handler that could only guess at what
went wrong. Here's what each piece contributes:

| Piece | Job |
|---|---|
| `errors.New` sentinel | gives an error an identity callers can check |
| `fmt.Errorf` with `%w` | adds context without losing that identity |
| `errors.Is` | finds a sentinel anywhere in the chain |
| `errors.As` | finds an error of a given type, with its fields |
| `defer` | runs cleanup however the function exits |
| `recover` | turns a panic into an error at a boundary |

And the flow looks like this:

**`First(ctx)` → `pgx.ErrNoRows` → `fmt.Errorf("user %d: %w", id, err)` →
`errors.Is(err, pgx.ErrNoRows)` → 404**

That's the real ORM. Here is pebble's `First`, from `pkg/builder`:

```go
func (q *SelectQuery[T]) First(ctx context.Context) (*T, error) {
	q.Limit(1)
	results, err := q.All(ctx)
	if err != nil {
		return nil, err
	}
	if len(results) == 0 {
		return nil, pgx.ErrNoRows
	}
	return &results[0], nil
}
```

It returns pgx's own sentinel, unwrapped. That's the fix for the string-matching
problem from the start of this course: `errors.Is(err, pgx.ErrNoRows)` means the
same thing it does with plain pgx.

Pebble doesn't define an error type of its own. When the database rejects a
query, the builders return pgx's error as it is, so `errors.As` finds pgx's
`*pgconn.PgError` and its PostgreSQL error code. Here's how a caller uses both:

```go
func find(ctx context.Context, db builder.DB, id int) (*User, error) {
	user, err := builder.Select[User](db).Where(builder.Eq("id", id)).First(ctx)
	if errors.Is(err, pgx.ErrNoRows) {
		return nil, fmt.Errorf("user %d: %w", id, err)
	}
	return user, err
}

func create(ctx context.Context, db builder.DB, u User) error {
	_, err := builder.Insert[User](db).Values(u).Exec(ctx)
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) && pgErr.Code == "23505" {
		return fmt.Errorf("email %s is taken", u.Email)
	}
	return err
}
```

`23505` is PostgreSQL's code for a unique violation.

Where pebble adds context of its own, it wraps. The registry, for example,
reports a model it can't parse like this:

```go
return nil, fmt.Errorf("failed to parse model %s: %w", t.Name(), err)
```

One important thing to remember: **`errors.Is` only works if every layer between
the sentinel and the check used `%w`.** One `%v` anywhere in the chain cuts it,
the message still looks right, and nothing complains. That's why the tests in
this course assert on `errors.Is` and not just on the message.

## Build something

Write a parser for column definitions in the form `name:type`, like
`"email:varchar"`:

```go
func ParseColumn(s string) (Column, error)
```

- Define a sentinel `ErrMalformed` for input with no colon.
- On failure, return an error that **wraps** it and includes the bad input.
- Write a test asserting both that the message mentions the input **and** that
  `errors.Is(err, ErrMalformed)` is true.

That second assertion is the point of the whole course. It's what proves you
wrote `%w` and not `%v`.

<details>
<summary>Compare with yours</summary>

```go
type Column struct {
	Name string
	Type string
}

var ErrMalformed = errors.New("malformed column definition")

func ParseColumn(s string) (Column, error) {
	name, typ, found := strings.Cut(s, ":")
	if !found || name == "" || typ == "" {
		return Column{}, fmt.Errorf("parse %q: %w", s, ErrMalformed)
	}
	return Column{Name: name, Type: typ}, nil
}
```

```go
func TestParseColumnMalformed(t *testing.T) {
	for _, in := range []string{"nocolon", ":varchar", "email:"} {
		_, err := ParseColumn(in)
		if !errors.Is(err, ErrMalformed) {
			t.Errorf("ParseColumn(%q): errors.Is(err, ErrMalformed) = false, err = %v", in, err)
		}
		if err != nil && !strings.Contains(err.Error(), in) {
			t.Errorf("ParseColumn(%q): error should mention the input: %v", in, err)
		}
	}
}

func TestParseColumn(t *testing.T) {
	got, err := ParseColumn("email:varchar")
	if err != nil || got != (Column{Name: "email", Type: "varchar"}) {
		t.Errorf("ParseColumn = %+v, %v", got, err)
	}
}
```

Let's run it with `go test -v`:

```text
=== RUN   TestParseColumnMalformed
--- PASS: TestParseColumnMalformed (0.00s)
=== RUN   TestParseColumn
--- PASS: TestParseColumn (0.00s)
PASS
ok  	m	0.218s
```

Now change `%w` to `%v` and run it again:

```text
--- FAIL: TestParseColumnMalformed (0.00s)
    column_test.go:13: ParseColumn("nocolon"): errors.Is(err, ErrMalformed) = false, err = parse "nocolon": malformed column definition
    column_test.go:13: ParseColumn(":varchar"): errors.Is(err, ErrMalformed) = false, err = parse ":varchar": malformed column definition
    column_test.go:13: ParseColumn("email:"): errors.Is(err, ErrMalformed) = false, err = parse "email:": malformed column definition
FAIL
FAIL	m	0.226s
FAIL
```

Every message still mentions the input. Only the `errors.Is` check notices.

Let's understand the choices:

- `strings.Cut` returns the two halves and whether it found the separator. That
  says exactly what you mean, with no `strings.Split` and length check.
- The empty-half checks matter. `":varchar"` and `"email:"` both contain a colon,
  and neither is valid. Splitting on a delimiter almost always needs this, and
  it's the kind of edge case the fuzzer in course 09 finds in seconds.
- Returning `Column{}` rather than a pointer means there's no nil to dereference
  if a caller ignores the error. That's course 02's zero values earning their
  keep.

</details>

## Errors are just values

Go's error handling can look like a lot of `if err != nil` at first.

But we built it up one small step at a time. A string comparison that broke as
soon as anyone added context. A sentinel that gave the error a name. One
character, `%w`, that kept the name alive through every layer. Then `errors.As`
for errors with fields, `defer` for cleanup, and `recover` for the rare boundary
that must survive a panic.

None of it is special syntax. An error is a value, and you ask it questions.

Before moving on, break things on purpose. Swap a `%w` for a `%v` and watch the
test fail. Compare a wrapped error with `==`. Reading an error you caused is the
fastest way to understand one you didn't.

## Next

Interfaces: how Go does polymorphism without inheritance, and the trick that lets
you test database code without a database.
