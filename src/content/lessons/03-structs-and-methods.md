---
title: "Structs and methods"
part: foundations
order: 3
summary: "Model data with structs, hang behaviour off it with methods, and pick the right receiver."
topics:
  - structs
  - methods
  - pointer vs value receivers
  - composition
minutes: 45
draft: false
---

Imagine you want the ORM to count how many queries it has run.

You write a tiny counter type with an `Inc` method. You call it three times, then
print the count.

It says zero.

No error from the compiler. No warning from `go vet`. Just the wrong number.

Where did the three increments go?

By the end of this course, you'll know, and you'll know the rule that stops it
happening. It's the one decision here you'll still get wrong at least once in
real code, so we're going to trigger it on purpose, right now, while it's easy to
recognise.

## Understanding the problem

Open your `greet` module and put this in `main.go`:

```go
package main

import "fmt"

type Counter struct {
	n int
}

func (c Counter) Inc() {
	c.n++
}

func main() {
	c := Counter{}
	c.Inc()
	c.Inc()
	c.Inc()
	fmt.Println(c.n)
}
```

`type Counter struct` declares a **struct**: a type made of named fields. Here
there's just one, `n`.

Three calls to `Inc`. **Predict the number before you run it.**

```bash
go run .
```

```text
0
```

Not three. Not a crash. Zero. And `go vet ./...` prints nothing at all.

Why?

That `(c Counter)` before the function name is the **receiver**. It makes `Inc`
a **method** on `Counter`: a function you call with a dot, as `c.Inc()`.

But a receiver is just a parameter in an unusual position, so the usual rule
applies: **Go passes it by value.** Each call got its own copy of the counter,
incremented the copy, and threw it away.

It's course 02's copying rule. A struct is copied field by field, and so is a
receiver.

## Pointer receivers

Let's change one character. Add a `*`:

```go
func (c *Counter) Inc() {
	c.n++
}
```

```text
3
```

That's a **pointer receiver**. `Inc` now gets the address of the counter instead
of a copy, so `c.n++` changes the original.

Notice what we didn't have to change. The calls are still `c.Inc()`, not
`(&c).Inc()`.

Let's understand what's happening:

- When you call a pointer method on a variable, Go takes its address for you.
- When you call a value method on a pointer, Go follows the pointer for you.
- So the call looks exactly the same either way.

That's convenient, and it's also why the bug above is so easy to ship. **Nothing
at the call site tells you whether a method works on a copy.**

### Choosing a receiver

Ask these questions, in order:

1. **Does the method change the receiver?** Then it must be a pointer. There's
   no choice.
2. **Is the struct large, or does it contain a mutex?** Use a pointer. Copying a
   large struct is wasteful, and copying a mutex is a bug.
3. **Otherwise, be consistent.** If any method on the type needs a pointer, give
   them all pointers. Mixed receivers confuse readers, and they behave
   differently with interfaces in course 05.

Rule 2 is the one `go vet` can check for you. A **mutex** is a lock that stops
two parts of a program changing the same data at once (course 07). Let's give a
type one and a value receiver:

```go
package main

import (
	"fmt"
	"sync"
)

type Table struct {
	mu      sync.Mutex
	Name    string
	Columns []string
}

func (t Table) ColumnNames() []string {
	return t.Columns
}

func main() {
	var t Table
	fmt.Println(t.ColumnNames())
}
```

It runs. But let's vet it:

```text
main.go:14:9: ColumnNames passes lock by value: example.com/greet.Table contains sync.Mutex
```

Each call would lock its own copy of the mutex, which protects nothing.

In practice, most types end up with pointer receivers. Value receivers are for
small things that never change once made: a point, a duration, a wrapper around
a string.

## Your turn: fix a query chain

Here's a method chain that loses data. It's the start of a query builder. Type it
and run it:

```go
type Query struct {
	table string
	where []string
}

func (q Query) Where(cond string) Query {
	q.where = append(q.where, cond)
	return q
}

func main() {
	q := Query{table: "users"}
	q.Where("age > 18")
	q.Where("active = true")
	fmt.Println(q.where)
}
```

```text
[]
```

Both conditions vanished.

Fix it so both conditions land. There are **two** different fixes: one changes
the call site, the other changes the receiver. Find both, then decide which one
the ORM should use, given that you want to write
`Select[User](db).Where(...).Limit(10)` as one chain.

<details>
<summary>Compare with yours</summary>

The call-site fix keeps the value receiver and keeps what `Where` returns:

```go
q := Query{table: "users"}
q = q.Where("age > 18")
q = q.Where("active = true")
fmt.Println(q.where)
```

```text
[age > 18 active = true]
```

The receiver fix uses a pointer, and returns it so calls can chain:

```go
func (q *Query) Where(cond string) *Query {
	q.where = append(q.where, cond)
	return q
}
```

```go
q := &Query{table: "users"}
q.Where("age > 18").Where("active = true")
fmt.Println(q.where)
```

```text
[age > 18 active = true]
```

Both work. The ORM uses the second.

Why?

With the pointer, every method in the chain changes one shared query and hands
back the same pointer. With value receivers, every caller would have to remember
to reassign, and anyone who forgot would get a query that runs fine and returns
the wrong rows, exactly like `Counter.Inc`.

</details>

## Composition, not inheritance

Now let's give a model some shared fields. Most tables need an ID and a creation
time, and we don't want to type them into every struct.

In many languages, you'd reach for a base class and `extends`. Go has neither.

Instead, you **embed** a type: you declare it inside a struct with no field
name.

```go
type Model struct {
	ID      int
	Created string
}

func (m Model) Describe() string { return fmt.Sprintf("Model(%d)", m.ID) }

type User struct {
	Model
	Email string
}
```

Let's make a user: `u := User{Model: Model{ID: 1}, Email: "ada@example.com"}`.

**Predict which of these compile:** `u.ID`, `u.Model.ID`, `u.Describe()`.

```text
u.ID         = 1
u.Model.ID   = 1
u.Describe() = Model(1)
```

All three.

The embedded type's fields and methods are **promoted**: you can reach them
directly on the outer type. The long form `u.Model.ID` still works, because
promotion is a shortcut, not a merge.

### Step 1: Override a method

This looks like inheritance. Let's push on it. Here's a type that declares its
own `Describe`:

```go
type Admin struct {
	Model
	Email string
}

func (a Admin) Describe() string { return fmt.Sprintf("Admin(%d)", a.ID) }
```

With `a := Admin{Model: Model{ID: 2}}`:

```text
a.Describe()       = Admin(2)
a.Model.Describe() = Model(2)
```

`Admin`'s own `Describe` wins, and `Model`'s is still there underneath. So far,
it acts like an override.

### Step 2: Call it from the inside

Now let's give `Model` a method that calls `Describe` itself:

```go
func (m Model) Summary() string { return "I am " + m.Describe() }
```

We call `a.Summary()` on our admin. An inheritance language would print
`I am Admin(2)`. **What does Go print?**

```text
I am Model(2)
```

`Model`'s `Describe`, not `Admin`'s.

Why?

`Summary` belongs to `Model`, and its receiver is a `Model`. **The embedded type
has no idea it's been embedded.** There's no base class reaching into a subclass,
and no `super`. When you want one piece of code to call different behaviour for
different types, you use an interface, and that's course 05.

So use embedding for what it is: sharing a common set of fields, or borrowing an
implementation. When the relationship is "has a" rather than "is basically a",
use a named field instead (`Owner Model`).

### Step 3: Ask reflection

Here's a prediction that matters later. `User` embeds a `Model` with two fields,
plus its own `Email`.

**How many fields does Go see on `User` at runtime?** Let's ask it, using
reflection (course 08). Don't worry about the syntax for now:

```go
t := reflect.TypeOf(User{})
fmt.Println(t.NumField())
for f := range t.Fields() {
	fmt.Printf("  %s (%v) anonymous=%t\n", f.Name, f.Type, f.Anonymous)
}
```

```text
2
  Model (main.Model) anonymous=true
  Email (string) anonymous=false
```

**Two, not three.** Promotion is a convenience the compiler gives you. At
runtime there's one field called `Model`, marked `Anonymous`, with its own
fields inside it.

That leaves the ORM a real decision, and course 10 makes it. If someone embeds a
`Model` that holds `ID`, is `ID` a column? Something has to walk into the
embedded struct to find out, and now you know why.

## Structs compare with ==

Let's compare two columns:

```go
type Column struct {
	Name string
	Type string
}

func main() {
	a := Column{Name: "email", Type: "text"}
	b := Column{Name: "email", Type: "text"}
	fmt.Println(a == b)

	seen := map[Column]bool{a: true}
	fmt.Println(seen[b])
}
```

```text
true
true
```

Look at the results. `==` compares field by field, with no method to write. And
because `Column` supports `==`, it also works as a **map key**.

Now let's add a slice field:

```go
package main

import "fmt"

type Tagged struct {
	Name string
	Tags []string
}

func main() {
	a := Tagged{Name: "Ada"}
	b := Tagged{Name: "Ada"}
	fmt.Println(a == b)
}
```

**Predict: runtime panic, or compile error?**

```text
main.go:13:14: invalid operation: a == b (struct containing []string cannot be compared)
```

A compile error, caught before you ship.

Why?

**A struct is comparable only if every one of its fields is.** Slices, maps and
functions aren't, so a struct holding one isn't either. That's the same
`comparable` constraint you'll meet in course 06, and it's why any map key has
to be made of comparable parts.

## What have we built?

Let's take a step back. Every piece of this course is something the ORM's query
builder relies on.

| Piece | Job |
|---|---|
| struct | groups a query's state: table, conditions, limit |
| value receiver | works on a copy; fine for small types that never change |
| pointer receiver | changes the original; needed by anything that builds up state |
| method returning the pointer | lets calls chain without losing anything |
| embedding | shares fields and methods, without inheritance |

And a chain of pointer methods looks like this:

**`Select[User](db)` → `*SelectQuery[User]` → `.Where(...)` → same pointer → `.Limit(10)` → same pointer**

Here are the real methods from pebble's `pkg/builder`:

```go
func (q *SelectQuery[T]) Where(condition Condition) *SelectQuery[T] {
	q.where = append(q.where, condition)
	return q
}

func (q *SelectQuery[T]) Limit(limit int) *SelectQuery[T] {
	q.limit = &limit
	return q
}
```

It's the same shape as your `Query` fix: a pointer receiver that changes the
query and returns it. Don't worry about the `[T]` yet; that's course 06.

One important thing to remember: a pointer chain shares one object, so reusing a
half-built query shares its state too. Let's build two queries from one start,
using our pointer `Query`:

```go
adults := (&Query{table: "users"}).Where("age > 18")
admins := adults.Where("admin = true")
active := adults.Where("active = true")
fmt.Println(admins.where)
fmt.Println(active.where)
```

```text
[age > 18 admin = true active = true]
[age > 18 admin = true active = true]
```

`adults`, `admins` and `active` are all the same pointer, so every condition
landed in one query. Pebble's builder works the same way, so start each query
from its own `Select`.

## Build something

Start the type the whole ORM is built around. In your `greet` module:

```go
type Column struct {
	Name string
	Type string
}

type Table struct {
	Name    string
	Columns []Column
}
```

Write two methods and a test:

- `AddColumn(name, typ string)` appends a column
- `ColumnNames() []string` returns just the names, in order

**Write the test first.** Add two columns, then check that `ColumnNames()`
returns both. If your test reports no columns after adding two, you've
reproduced the bug from the top of this course. Don't guess at the fix: read the
receiver.

<details>
<summary>Compare with yours</summary>

```go
func TestColumnNames(t *testing.T) {
	var users Table
	users.AddColumn("id", "integer")
	users.AddColumn("email", "text")
	got := users.ColumnNames()
	want := []string{"id", "email"}
	if !slices.Equal(got, want) {
		t.Errorf("ColumnNames() = %q, want %q", got, want)
	}
}
```

If `AddColumn` has a value receiver, here's what you get:

```text
--- FAIL: TestColumnNames (0.00s)
    table_test.go:15: ColumnNames() = [], want ["id" "email"]
FAIL
FAIL	example.com/greet	0.222s
FAIL
```

It's `Counter.Inc` again. Here's the fix:

```go
func (t *Table) AddColumn(name, typ string) {
	t.Columns = append(t.Columns, Column{Name: name, Type: typ})
}

func (t *Table) ColumnNames() []string {
	names := make([]string, 0, len(t.Columns))
	for _, c := range t.Columns {
		names = append(names, c.Name)
	}
	return names
}
```

```text
ok  	example.com/greet	0.219s
```

Let's understand what's happening:

- `AddColumn` changes the table, so it takes a pointer. That's rule 1, with no
  choice.
- `ColumnNames` only reads, so a value receiver would work. By rule 3 it gets a
  pointer anyway, to match. If `Table` ever gains a mutex, the way course 11's
  registry guards its maps with one, a value receiver becomes the vet error you
  saw earlier.
- `make([]string, 0, len(t.Columns))` sets the capacity up front, so `append`
  never has to grow the array. That's course 02's slice internals, put to use.

</details>

## A copy or the original

Every surprise in this course came from one question: does this code have a copy,
or the original?

A value receiver gets a copy, so `Inc` counted nothing. A pointer receiver gets
the original, so the query chain kept its conditions, and so did every query
that reused it. An embedded `Model` keeps its own methods, which is why `Summary`
never saw `Admin`.

Before moving on, change the code. Mix a value and a pointer receiver on
`Counter`, embed `*Model` instead of `Model`, add a map field to `Column` and
compare two of them. Read every error you cause.

## Next

Errors. Go has no exceptions: a failure is a value you return, check and wrap.
It's the convention that shapes every function signature from here on.
