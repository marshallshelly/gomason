---
title: "Generics"
part: tools
order: 6
summary: "Type parameters and constraints, and the difference between []any and []User."
topics:
  - type parameters
  - constraints
  - type inference
  - when not to use generics
minutes: 45
draft: false
---

Imagine you've finished the ORM's first query function.

You call it, and it gives you back every user in the database.

But when you try to use them, the compiler refuses. It doesn't know they're
users. As far as it's concerned, you got back a list of *something*.

So you add a type assertion. Then another one. Then one on every call, in every
handler, for every model.

There has to be a better way.

And there is. By the end of this course, you'll have built the exact shape that
lets `Select[User](db)` hand you back a `[]User` instead of a `[]any`.

## Understanding the problem

Let's start small. Here's a function that returns the first item of a list:

```go
func FirstAny(items []any) any {
	if len(items) == 0 {
		return nil
	}
	return items[0]
}
```

It takes `[]any`, so it accepts a list of anything. Let's use it:

```go
func main() {
	names := []any{"Ada", "Alan"}
	got := FirstAny(names)
	fmt.Println(got + "!")
}
```

**Does this compile?**

```text
main.go:15:14: invalid operation: got + "!" (mismatched types any and string)
```

No.

Why?

At runtime, `got` really is the string `"Ada"`. But the function's signature
says it returns `any`, so that's all the compiler knows. You can't add `"!"` to
"anything".

We could fix it with an assertion: `got.(string) + "!"`. That works, until
someone passes a list of numbers and the assertion panics while the program is
running, where the compiler can't help.

We could also write `FirstString`, `FirstInt`, `FirstUser`. Each is the same five
lines with a different type.

But how many would we need? One per model? The ORM will have dozens.

That isn't a scalable solution.

We need a way to write the function once and still let the caller keep their
type.

And that's where type parameters come in.

## Type parameters

A **type parameter** is a placeholder for a type, filled in by the caller. You
declare it in square brackets before the normal parameters:

```go
func First[T any](items []T) (T, bool) {
	if len(items) == 0 {
		var zero T
		return zero, false
	}
	return items[0], true
}
```

Let's call it with three different types:

```go
func main() {
	name, _ := First([]string{"Ada", "Alan"})
	n, _ := First([]int{3, 4})
	_, ok := First([]float64{})
	fmt.Println(name+"!", n, ok)
}
```

```text
Ada! 3 false
```

Look at the results.

`name + "!"` compiles now, with no assertion anywhere. The compiler knew `name`
was a string because we passed it a `[]string`.

Let's understand what's happening:

- `[T any]` declares a type parameter named `T`.
- `items []T` and the `T` in the return type all mean "whatever type the caller
  used".
- When we pass a `[]string`, `T` becomes `string` for that call. When we pass a
  `[]int`, it becomes `int`.
- `any` is the **constraint**: the rule for which types are allowed. `any`
  means every type is.

One line deserves a closer look: `var zero T`.

We can't `return nil`, because `T` might be `int`, and an `int` can't be nil.
But every Go type has a zero value (course 02), so declaring a variable of type
`T` always gives us one. **`var zero T` is how a generic function returns
"nothing".**

## Constraints

`any` allows every type. That sounds generous, but it means you can do almost
nothing with the value. You can't compare two `any`s with `==`, and you can't add
them.

A constraint works the other way round: it **narrows which types may be passed,
which widens what you may do with them.**

Let's see two of them.

### Step 1: Allow `==` with `comparable`

```go
func Contains[T comparable](items []T, want T) bool {
	for _, v := range items {
		if v == want {
			return true
		}
	}
	return false
}
```

`comparable` allows any type that supports `==`: numbers, strings, pointers, and
structs made of those. A slice can't be compared, so `Contains` won't accept a
`[][]string`, and the compiler says so before the program runs.

### Step 2: Allow `+` with a type set

To add values, we need to promise the compiler that every allowed type supports
`+`. We do that by listing them:

```go
type Number interface {
	int | float64
}

func Sum[T Number](items []T) T {
	var total T
	for _, v := range items {
		total += v
	}
	return total
}
```

`int | float64` is a **type set**: `T` must be one of these.

Now let's try it with a type of our own:

```go
type Celsius float64

func main() {
	fmt.Println(Sum([]Celsius{20, 2}))
}
```

`Celsius` is a `float64` underneath. **Does this compile?**

```text
main.go:20:17: Celsius does not satisfy Number (possibly missing ~ for float64 in Number)
```

No, and the compiler tells us the fix.

Why did it fail?

`int | float64` means exactly those two types and nothing else. `Celsius` has
the same *underlying* type as `float64`, but it's a different type.

Let's add the tilde the error suggests:

```go
type Number interface {
	~int | ~float64
}
```

```text
22
```

`~float64` means "any type whose underlying type is `float64`", which includes
`Celsius`.

Go code declares named types all the time: `type UserID int`, `type Celsius
float64`. **So in a type set, you almost always want the tilde.**

Here's what each constraint lets you do:

| Constraint | Allows | Lets you use |
|---|---|---|
| `any` | every type | assignment, passing it on |
| `comparable` | types that support `==` | `==`, `!=`, map keys |
| `~int \| ~float64` | those types and named types built on them | `+`, `-`, `<`, … |

## Type inference

You may have noticed we never wrote `First[string](...)`. Go worked out `T` from
the argument. This is called **type inference**.

It needs something to infer *from*, though. Let's write a function whose
arguments don't mention `T`:

```go
func Empty[T any]() []T { return nil }

func main() { _ = Empty() }
```

**Does this compile?**

```text
main.go:5:24: in call to Empty, cannot infer T (declared at ./main.go:3:12)
```

No. There are no arguments, so there's nothing to infer `T` from.

The fix is to name the type yourself: `Empty[User]()`.

Hold on to that shape. `Select[User](db)` looks the same, for the same reason:
`db` tells Go nothing about which model you want, so you always name it.

## Building the query shape

Now let's build the pattern the ORM uses.

### Step 1: Try the API we'd like

The neatest API would be a method on the database handle:

```go
type DB struct{}

func (db *DB) Select[T any]() []T { return nil }

type User struct{ Name string }

func main() {
	db := &DB{}
	fmt.Printf("%T\n", db.Select[User]())
}
```

**Does this compile?** The answer depends on your Go version.

On Go 1.27, it does:

```text
[]main.User
```

Go 1.27 added **generic methods**: a method may now declare type parameters of
its own. Before that, it was a syntax error. If your `go.mod` names an earlier
version, the compiler tells you exactly what to change:

```text
main.go:5:22: generic method requires go1.27 or later (-lang was set to go1.26; check go.mod)
```

One restriction remains, and it matters for an ORM. An interface method still
can't have type parameters:

```go
type Querier interface {
	Select[T any]() []T
}
```

```text
main.go:4:8: interface method must have no type parameters
```

So a method like `db.Select[User]()` only works on a concrete type you own. Keep
that in mind; we'll come back to it.

### Step 2: Put the type parameter on a struct

This version works on every Go version, and it's what the ORM actually ships.
The type parameter lives on a struct, and a plain function creates it.

Your turn: write a `Query[T]` struct, a `Select[T]` function that returns a
`*Query[T]`, a `Limit` method that can be chained, and an `All` method that
returns `[]T`.

<details>
<summary>Compare with yours</summary>

```go
type Query[T any] struct {
	db    *DB
	limit int
}

func Select[T any](db *DB) *Query[T] {
	return &Query[T]{db: db}
}

func (q *Query[T]) Limit(n int) *Query[T] {
	q.limit = n
	return q
}

func (q *Query[T]) All() []T {
	return make([]T, 0, q.limit)
}
```

Let's run it:

```go
users := Select[User](db).Limit(10).All()
fmt.Printf("%T with room for %d\n", users, cap(users))
```

```text
[]main.User with room for 10
```

Let's understand what's happening:

- `Select[User](db)` fills in `T` once and returns a `*Query[User]`.
- From then on, every method can use `T` freely. `Limit` returns `*Query[T]`, so
  the chain keeps its type.
- `All` returns `[]T`, which is `[]User` here.
- The methods use pointer receivers (course 03). With value receivers, `Limit`
  would change a copy and the limit would be lost.

</details>

## What have we built?

Let's take a step back. That small `Query[T]` is the skeleton of the ORM's query
builder.

| Piece | Job |
|---|---|
| `Select[T any](db)` | fixes the model type once, at the start |
| `Query[T]` struct | carries `T` through the whole chain |
| methods returning `*Query[T]` | let you chain clauses without losing the type |
| `All` returning `[]T` | hands back real, typed results |

And the flow looks like this:

**`Select[User](db)` → `*SelectQuery[User]` → `.Where(...)` → `.All(ctx)` → `[]User`**

Here are the real signatures from pebble's `pkg/builder`:

```go
func Select[T any](db DB) *SelectQuery[T]

func (q *SelectQuery[T]) Where(condition Condition) *SelectQuery[T]
func (q *SelectQuery[T]) All(ctx context.Context) ([]T, error)
```

It's the same shape as yours. `DB` is an interface that pgx's pool, connection
and transaction all satisfy, so one builder works inside and outside a
transaction.

So why doesn't the ORM use `db.Select[User]()`, now that Go 1.27 allows it?

Because `db` is pgx's own pool or transaction. The ORM can't add methods to a
type it doesn't own, so that form would need a wrapper around every connection.
The plain function needs nothing.

The ORM does use a generic method in one place: where a query has to turn into a
query for a *different* type. `Into` reads rows into a smaller struct:

```go
func (q *SelectQuery[T]) Into[U any]() *SelectQuery[U] {
	p := SelectQuery[U](*q)
	// ...select only the columns U has...
	return &p
}

cards, err := builder.Select[User](db).Where(...).Into[UserCard]().All(ctx)
```

`SelectQuery[U](*q)` is an ordinary type conversion. It compiles because no
field of `SelectQuery` mentions `T`, so a `SelectQuery[User]` and a
`SelectQuery[UserCard]` have the same fields.

One important thing to remember: generics don't remove reflection from the ORM.
Something still has to match database columns to struct fields, and that's
course 08. What generics do is keep that work *inside* the ORM, so every caller
gets a `[]User` and never sees an `any`.

## When not to use generics

Generics are easy to overuse. A few rules of thumb:

- **One concrete type? Don't.** Write the function for `User`. Making it generic
  later is mechanical.
- **Two or three near-copies? Probably still don't.** Duplicated code is easy to
  read. A clever constraint isn't.
- **Different behaviour per type? Use an interface** (course 05). Generics are
  for code that's *identical* for every type.
- **Do use them** for containers and type-independent helpers: a slice helper, a
  cache, a result set.

The real test is this: **who pays if the type is lost?** If the answer is "every
caller, forever", generics earn their place. That's exactly the ORM's case.

## Build something

Write two helpers you'll genuinely reuse:

```go
func Keys[K comparable, V any](m map[K]V) []K
func Filter[T any](items []T, keep func(T) bool) []T
```

Then answer this, with a test: `Keys` never compares anything, so why must `K` be
`comparable`? And why can `V` be `any`?

Map order isn't fixed (course 02), so sort the keys before you compare them.

<details>
<summary>Compare with yours</summary>

```go
func Keys[K comparable, V any](m map[K]V) []K {
	out := make([]K, 0, len(m))
	for k := range m {
		out = append(out, k)
	}
	return out
}

func Filter[T any](items []T, keep func(T) bool) []T {
	out := make([]T, 0, len(items))
	for _, v := range items {
		if keep(v) {
			out = append(out, v)
		}
	}
	return out
}
```

Let's see what happens if we loosen `K` to `any`:

```text
main.go:5:31: invalid map key type K (missing comparable constraint)
```

**`K` must be `comparable` because Go requires every map key to be.** `Keys`
never uses `==` itself, but `map[K]V` does, so `K` has to allow it.

`V` can be `any` because `Keys` never touches the values. Constrain only what you
use: a tighter constraint just turns callers away for no reason.

Now look at what the standard library already has, and read the signatures
carefully. `maps.Keys` returns an **iterator**, not a slice, so you combine it
with `slices.Sorted`:

```go
keys := slices.Sorted(maps.Keys(m))
```

And `slices.DeleteFunc` is `Filter` turned around: it removes the items that
match, in place.

The point isn't "don't write helpers". It's: check the standard library first,
then read its signature, because close isn't the same as equivalent.

</details>

## Generics aren't magic

When you first see `func Select[T any](db DB) *SelectQuery[T]`, the brackets can
make it look like advanced machinery.

But we got there one small step at a time. We started with a function that
forgot its types. We tried assertions and copies, and saw why neither scales. We
added a type parameter, constrained it, let Go infer it, and finally carried it
through a chain of methods.

That's all `Select[User]` is.

Before moving on, change the code. Pass a `[]Celsius` to `Contains`, remove the
tilde again, try to call `Empty()` without a type. Reading an error message you
caused on purpose is the fastest way to understand one you didn't.

## Next

Concurrency. Goroutines, channels, and the mutex that will guard the ORM's
metadata cache, plus the race detector that finds bugs you can't see.
