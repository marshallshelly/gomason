---
title: "Reflection and struct tags"
part: tools
order: 8
summary: "Read a type at runtime, pull values out of it, and parse the tags on its fields."
topics:
  - reflect.Type
  - reflect.Value
  - struct tags
  - performance costs
minutes: 60
draft: false
---

Imagine the database has just answered your first query.

It hands you back a row: a column called `email` with the value
`"ada@example.com"`. And you have a `User` struct with a field called `Email`.

The two obviously belong together. But `Select[T]` from course 06 was compiled
long before anyone wrote `User`. It has never seen that struct.

So how does it know that `email` goes into `Email`?

By the end of this course, you'll have written the answer: a few lines that look
at any struct while the program runs, read the tags on its fields, and fill it
in from a row.

## Understanding the problem

Let's try with the tools we already have. A type switch (course 05) can find out
what a value really is:

```go
package main

import "fmt"

type User struct{ Email string }
type Post struct{ Title string }

func setColumn(dst any, col string, val any) {
	switch d := dst.(type) {
	case *User:
		if col == "email" {
			d.Email = val.(string)
		}
	}
}

func main() {
	var u User
	var p Post
	setColumn(&u, "email", "ada@example.com")
	setColumn(&p, "title", "Hello")
	fmt.Printf("%+v %+v\n", u, p)
}
```

Let's run it.

```text
{Email:ada@example.com} {Title:}
```

Look at the results.

The user got its email. The post got nothing, and nobody told us.

Why?

A type switch can only name types that exist when the switch is compiled. The
ORM is a library: it's compiled once, and your models come later.

We could add `case *Post`. And `case *Comment`. And a `case` for every model
every user of the ORM will ever write.

That isn't a scalable solution.

We need code that can look at a type it has never seen and ask it questions:
what fields do you have, what are they called, what do their tags say?

And that's where reflection comes in.

## Type and Value

**Reflection** is a program inspecting its own values while it runs. Go's
`reflect` package gives you two views of any value:

- a `reflect.Type` describes the **shape**: the fields, their names, their tags.
- a `reflect.Value` holds the **data**: what's actually in those fields.

Let's give `User` some tags and look at it:

```go
package main

import (
	"fmt"
	"reflect"
)

type User struct {
	ID    string `po:"id,primaryKey,uuid"`
	Email string `po:"email,varchar(320),unique"`
	Age   int    `po:"age"`
	Temp  string
	notes string
}

func main() {
	u := User{ID: "u1", Email: "ada@example.com", Age: 36}
	t := reflect.TypeOf(u)
	v := reflect.ValueOf(u)
	fmt.Println(t, t.Kind(), t.NumField())
	fmt.Println(t.Field(1).Name, v.Field(1))
}
```

Before you run it: **how many fields will `NumField()` report?**

```text
main.User struct 5
Email ada@example.com
```

Five, including the unexported `notes`. Reflection sees everything.

Let's understand what's happening:

- `reflect.TypeOf(u)` gives us the type, `main.User`.
- `t.Kind()` says what sort of type it is: a struct.
- `t.Field(1)` describes the second field. `v.Field(1)` contains it.

Most reflection code holds both and walks them side by side. **The `Type` tells
you what a field is. The `Value` tells you what's in it.**

## Kind is not Type

One distinction causes more confusion than the rest of the package together.
Let's declare a named type and print both:

```go
type UserID string

func main() {
	var raw string = "x"
	var wrapped UserID = "x"
	fmt.Println(reflect.TypeOf(raw), reflect.TypeOf(raw).Kind())
	fmt.Println(reflect.TypeOf(wrapped), reflect.TypeOf(wrapped).Kind())
	fmt.Println(reflect.TypeOf(raw) == reflect.TypeOf(wrapped))
}
```

```text
string string
main.UserID string
false
```

Look at the results. Two different types, one kind.

**`Type` is what was declared. `Kind` is how it's built underneath.**

Use `Kind` when you care about layout: "is this a struct, a slice, a pointer?"
Compare `Type` when you care about identity: "is this exactly `time.Time`?" Get it
backwards and every `UserID` quietly turns into a plain string.

You've met this idea before. It's course 06's `~string`, seen from the runtime
side: "any type whose kind is string".

## Reading the tags

A **struct tag** is the string after a field's type. Go doesn't interpret it at
all; it just keeps it, so a program can read it back.

### Step 1: Walk the fields

```go
func main() {
	t := reflect.TypeFor[User]()
	for f := range t.Fields() {
		tag, ok := f.Tag.Lookup("po")
		fmt.Printf("%-6s exported=%-5t tag=%-28q found=%t\n",
			f.Name, f.IsExported(), tag, ok)
	}
}
```

```text
ID     exported=true  tag="id,primaryKey,uuid"         found=true
Email  exported=true  tag="email,varchar(320),unique"  found=true
Age    exported=true  tag="age"                        found=true
Temp   exported=true  tag=""                           found=false
notes  exported=false tag=""                           found=false
```

Let's understand what's happening:

- `reflect.TypeFor[User]()` gets the type without needing a value.
- `t.Fields()` is an iterator over the fields, added in Go 1.26. The older form,
  `for i := range t.NumField()` with `t.Field(i)`, does the same when you need
  the index.
- `f.Tag.Lookup("po")` finds the `po:"..."` part of the tag.
- `f.IsExported()` tells `Email` from `notes`. Unexported fields still appear,
  so you skip them yourself.

There's a second way to read a tag, `f.Tag.Get("po")`, which returns only the
string.

The difference matters. `Get` returns `""` both when the tag is missing and when
it's present but empty. **`Lookup`'s second result is the only way to tell "no
tag" from "an empty tag".**

### Step 2: Break the tags

A struct tag is a string literal, and nothing checks the `key:"value"` format
when you compile. Let's write three typos and one correct tag:

```go
package main

import (
	"fmt"
	"reflect"
)

type Bad struct {
	A string `po:'single quotes'`
	B string `po: "leading space"`
	C string `po:"ok" json:"c,omitempty"`
	D string `PO:"uppercase"`
}

func main() {
	for f := range reflect.TypeFor[Bad]().Fields() {
		tag, ok := f.Tag.Lookup("po")
		fmt.Printf("%s -> po=%-5q found=%t\n", f.Name, tag, ok)
	}
}
```

**Does this compile?**

```text
A -> po=""    found=false
B -> po=""    found=false
C -> po="ok"  found=true
D -> po=""    found=false
```

It compiles and runs. Three typos, zero errors. Those fields would simply vanish
from your schema.

Let's ask `go vet`:

```bash
go vet ./...
```

```text
main.go:9:2: struct field tag `po:'single quotes'` not compatible with reflect.StructTag.Get: bad syntax for struct tag value
main.go:10:2: struct field tag `po: "leading space"` not compatible with reflect.StructTag.Get: bad syntax for struct tag value
```

Vet catches two of the three. It can't catch `PO:`, because that's a perfectly
well-formed tag with a key nobody reads.

**Vet is a good safety net, not a complete one.** That's why course 10 checks
tags explicitly instead of trusting them.

## Writing values

Reading is the easy half. To fill a struct from a row, we have to write into it.

### Step 1: Make the value settable

A `reflect.Value` can only be written when it's **settable**. Before you run
this, predict all three lines:

```go
func main() {
	u := User{}
	fmt.Println(reflect.ValueOf(u).Field(0).CanSet())
	fmt.Println(reflect.ValueOf(&u).Elem().Field(0).CanSet())
	fmt.Println(reflect.ValueOf(&u).Elem().Field(4).CanSet()) // notes

	reflect.ValueOf(&u).Elem().Field(0).SetString("u1")
	fmt.Println(u.ID)
}
```

```text
false
true
false
u1
```

Look at the first line.

Why can't we set it?

`reflect.ValueOf(u)` receives a **copy** of `u`. That's course 03's
pass-by-value rule, and reflection can't opt out of it. Writing to the copy would
change nothing you could ever see, so the package refuses.

Pass a pointer instead, and step through it with `Elem()`. Now the field belongs
to the real `u`, and the write shows up in `u.ID`.

The third line is `notes`. Unexported fields are never settable, whatever you do.

### Step 2: Fill a struct from a row

Now let's build a `User` from nothing, which is exactly what reading a database
row means:

```go
func main() {
	row := map[string]any{"id": "u2", "email": "alan@go.dev", "age": 41}
	dst := reflect.New(reflect.TypeFor[User]()).Elem()

	for f := range dst.Type().Fields() {
		tag, ok := f.Tag.Lookup("po")
		if !ok {
			continue
		}
		col, _, _ := strings.Cut(tag, ",")
		if val, present := row[col]; present {
			dst.FieldByName(f.Name).Set(reflect.ValueOf(val))
		}
	}
	fmt.Printf("%+v\n", dst.Interface().(User))
}
```

```text
{ID:u2 Email:alan@go.dev Age:41 Temp: notes:}
```

Let's understand what's happening:

- `reflect.New(t)` creates a new, zeroed `User` and gives us a `Value` holding a
  `*User`.
- `.Elem()` steps into the `User` itself, which is settable because we reached
  it through a pointer.
- `strings.Cut(tag, ",")` takes everything before the first comma: the column
  name.
- `FieldByName` finds the field, and `Set` copies the row's value into it.
- `dst.Interface().(User)` turns the reflected value back into an ordinary
  `User`.

Notice that this code never mentions `Email` or `Age`. It would fill a `Post`
just as well.

**That's the core of an ORM's row scanner, in a dozen lines.**

## Your turn: collect the panics

Reflection moves type errors from compile time to run time. The compiler can't
check what you do with a `reflect.Value`, so mistakes become panics.

Let's trigger five of them on purpose. A small helper recovers from each one so
they all run in one go:

```go
func try(name string, f func()) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Printf("%-14s %v\n", name+":", r)
		}
	}()
	f()
}

func main() {
	u := User{}
	try("unexported", func() { _ = reflect.ValueOf(u).Field(4).Interface() })
	try("copy", func() { reflect.ValueOf(u).Field(0).SetString("x") })
	try("wrong kind", func() { reflect.ValueOf(&u).Elem().Field(0).SetInt(3) })
	try("out of range", func() { _ = reflect.ValueOf(u).Field(9) })
	try("wrong type", func() { reflect.ValueOf(&u).Elem().Field(2).Set(reflect.ValueOf(int64(41))) })
}
```

```text
unexported:    reflect.Value.Interface: cannot return value obtained from unexported field or method
copy:          reflect: reflect.Value.SetString using unaddressable value
wrong kind:    reflect: call of reflect.Value.SetInt on string Value
out of range:  reflect: Field index out of range
wrong type:    reflect.Set: value of type int64 is not assignable to type int
```

The first four have guards you already know: `IsExported`, `CanSet`, a `Kind`
check, a bounds check.

The last one deserves a closer look. PostgreSQL's `bigint` arrives as an
`int64`, and `Age` is an `int`. Our row scanner from Step 2 would panic on the
first real database row with a number in it.

**Reflection code that skips its guards is a crash waiting for the right row.**

## Benchmark it yourself

"Reflection is slow" is repeated so often that hardly anyone measures it. Let's
measure it.

First, let's put the tag reading from Step 1 into a function, plus a second one
that remembers each result:

```go
type Column struct {
	Field   string
	Name    string
	Options []string
}

func parse(t reflect.Type) []Column {
	var cols []Column
	for f := range t.Fields() {
		tag, ok := f.Tag.Lookup("po")
		if !ok || !f.IsExported() {
			continue
		}
		parts := strings.Split(tag, ",")
		cols = append(cols, Column{Field: f.Name, Name: parts[0], Options: parts[1:]})
	}
	return cols
}

var cache = map[reflect.Type][]Column{}

func cachedParse(t reflect.Type) []Column {
	if cols, ok := cache[t]; ok {
		return cols
	}
	cols := parse(t)
	cache[t] = cols
	return cols
}
```

Then let's write these benchmarks in a `_test.go` file next to it:

```go
var (
	m       = User{ID: "u1", Email: "ada@example.com", Age: 36}
	strSink string
	colSink []Column
)

func BenchmarkDirect(b *testing.B) {
	for b.Loop() {
		strSink = m.Email
	}
}

func BenchmarkReflectFieldIndex(b *testing.B) {
	v := reflect.ValueOf(m)
	for b.Loop() {
		strSink = v.Field(1).String()
	}
}

func BenchmarkReflectFieldByName(b *testing.B) {
	v := reflect.ValueOf(m)
	for b.Loop() {
		strSink = v.FieldByName("Email").String()
	}
}

func BenchmarkParseUncached(b *testing.B) {
	t := reflect.TypeFor[User]()
	for b.Loop() {
		colSink = parse(t)
	}
}

func BenchmarkParseCached(b *testing.B) {
	t := reflect.TypeFor[User]()
	for b.Loop() {
		colSink = cachedParse(t)
	}
}
```

Before you run them, **rank them from fastest to slowest.**

```bash
go test -bench=. -benchmem -run='^$' .
```

```text
BenchmarkDirect-11                	588763570	         1.873 ns/op	       0 B/op	       0 allocs/op
BenchmarkReflectFieldIndex-11     	555469513	         2.188 ns/op	       0 B/op	       0 allocs/op
BenchmarkReflectFieldByName-11    	50526847	        24.06 ns/op	       0 B/op	       0 allocs/op
BenchmarkParseUncached-11         	 3400177	       355.7 ns/op	     584 B/op	      10 allocs/op
BenchmarkParseCached-11           	143378425	         8.352 ns/op	       0 B/op	       0 allocs/op
```

These numbers come from one laptop. Yours will differ, but the ratios should look
much the same.

Look at the results. Two of them should surprise you.

`v.Field(1)` costs about the same as `m.Email`: 2.2 ns against 1.9 ns, with no
allocations. Once you hold a `reflect.Value` and a field index, reflection is
nearly free.

`FieldByName` is more than ten times slower. It searches the field names as
strings on every call. The cost isn't reflection, it's the **lookup**.

Reading every tag on the type costs 356 ns and 10 allocations. Cached, it's 8 ns
and none.

So the rule isn't "reflection is slow". It's this:

**Resolving a name is expensive. Using a resolved index is not. Resolve once,
cache it, and use the index from then on.**

It's the same habit as compiling a regular expression once instead of on every
call.

One trap while you write these. Let's change one sink to `any`:

```go
var anySink any

func BenchmarkDirectAnySink(b *testing.B) {
	for b.Loop() {
		anySink = m.Email
	}
}
```

```text
BenchmarkDirectAnySink-11         	169173230	         7.025 ns/op	      16 B/op	       1 allocs/op
```

Plain field access just became three times slower than reflection. Storing a
string in an `any` allocates, and that allocation is what you're timing now.

Benchmarks lie easily. Check `allocs/op` before you believe one.

## What have we built?

Let's take a step back. Every piece of an ORM's model reading is now on the
table.

| Piece | Job |
|---|---|
| `reflect.TypeOf` / `reflect.TypeFor[T]()` | gets a struct's shape |
| `Fields()` and `Tag.Lookup("po")` | lists the fields and their column names |
| `Kind()` | checks it's a struct, unwraps pointers |
| `reflect.New(t).Elem()` | creates a settable value to fill |
| a map keyed by `reflect.Type` | does the expensive part once per model |

And the flow looks like this:

**`reflect.TypeFor[User]()` → `Fields()` → `Tag.Get("po")` → columns → cached by `reflect.Type`**

Here's the start of pebble's real parser, from `pkg/schema/parser.go`:

```go
func Parse(modelType reflect.Type) (*TableMetadata, error) {
	// Dereference pointer types
	for modelType.Kind() == reflect.Pointer {
		modelType = modelType.Elem()
	}
	if modelType.Kind() != reflect.Struct {
		return nil, fmt.Errorf("model must be a struct, got %s", modelType.Kind())
	}
	// ...
	for _, field := range fields {
		// Skip unexported fields
		if !field.IsExported() {
			continue
		}
		// Get tag value
		tagValue := field.Tag.Get(StructTagKey)
		if tagValue == "" {
			// Skip fields without po tag
			continue
		}
		// Parse tag
		tagOpts, err := ParseTag(tagValue)
		// ...
	}
	// ...
}
```

You know every line of it now. The `Kind` loop unwraps `*User` to `User`. The
second `Kind` check returns an error instead of panicking. `IsExported` skips
`notes`. `StructTagKey` is the constant `"po"`.

It uses `Get`, not `Lookup`, so an empty tag counts as no tag at all. A tag
that's present but has no column name, like `po:",text"`, is rejected a few lines
later, in the shared tag code of `pkg/schema/tags.go`.

`Parse` has no cache of its own. The cache is the registry, a map keyed by
`reflect.Type`, so the 356 ns path runs once per model and every query after that
is a map lookup. Course 11 builds it, guarded by the `sync.RWMutex` from course
07.

## One important thing to remember

Our row scanner from Step 2 calls `FieldByName` for every column of every row,
and it panics when a value's type doesn't match the field exactly.

The real scanner, in `pkg/builder/scanner.go`, does neither.

It works out each column's field once per model and type with
`reflect.Type.FieldByName`, and caches that **field plan**:

```go
func fieldPlan(table *schema.TableMetadata, t reflect.Type) []fieldInfo {
	key := fieldPlanKey{table, t}
	if v, ok := fieldPlans.Load(key); ok {
		return v.([]fieldInfo)
	}
	// ...
	for i, col := range table.Columns {
		f, ok := t.FieldByName(col.GoField)
		// ...
	}
	fieldPlans.Store(key, plan)
	return plan
}
```

For each row it then hands pgx a pointer to each field, and pgx converts the
`int64` into the `int` itself. That pointer isn't built with
`reflect.Value.Addr().Interface()`, which turned out to be half the cost of a
row. Pebble builds it from the field's cached byte offset with `unsafe`, so a
plain struct scans with no allocations per row, and a test checks it stays that
way.

Same rule as the benchmark: **resolve once, then use what you resolved.**

## Build something

Write the function course 10 begins with:

```go
func Columns(v any) ([]string, error)
```

Given any struct, or a pointer to one, return the column names from its `po`
tags in field order. The name is everything before the first comma.

The edge cases are the exercise, so make each one a test:

- a pointer (`&User{}`) behaves like a value
- an unexported field is skipped, not panicked on
- a field with no `po` tag is skipped
- a field named `-` is skipped
- a non-struct (`42`, `"x"`) returns an error
- `Columns(nil)` returns an error instead of panicking

That last one will catch you if you only test the happy path.

<details>
<summary>Compare with yours</summary>

```go
func Columns(v any) ([]string, error) {
	t := reflect.TypeOf(v)
	for t != nil && t.Kind() == reflect.Pointer {
		t = t.Elem()
	}
	if t == nil || t.Kind() != reflect.Struct {
		return nil, fmt.Errorf("columns: want a struct, got %v", t)
	}

	var cols []string
	for f := range t.Fields() {
		if !f.IsExported() {
			continue
		}
		tag, ok := f.Tag.Lookup("po")
		if !ok {
			continue
		}
		name, _, _ := strings.Cut(tag, ",")
		if name == "" || name == "-" {
			continue
		}
		cols = append(cols, name)
	}
	return cols, nil
}
```

Let's understand what's happening:

- **The pointer unwrap is a loop, not an `if`.** `**User` is legal, and pebble's
  parser loops for the same reason.
- **`t == nil` is checked first.** `reflect.TypeOf(nil)` returns nil, and calling
  `Kind()` on a nil `Type` crashes.
- **`-` is skipped.** It's the ORM's way of saying "this field exists in Go but
  isn't a column". Relationship fields use it, as you'll see in course 10.

Let's delete the two `t == nil` and `t != nil` checks and run the tests again.
The output is long, so here are the lines that matter, trimmed:

```text
panic: runtime error: invalid memory address or nil pointer dereference [recovered, repanicked]
[signal SIGSEGV: segmentation violation code=0x2 addr=0xb8 pc=0x104a30198]
```

`42` and `"x"` still return their errors. `nil` takes the whole test binary
down.

Notice what the function returns: `[]string`, not `[]reflect.StructField`. The
caller gets plain data and never learns that reflection was involved. It's the
same instinct as course 06's generic signature: **reflection stays inside the
function, and only ordinary values come out.**

</details>

## Reflection isn't magic

When you first see an ORM fill a struct it has never heard of, it can look like
a trick.

But we got there one small step at a time. A type switch couldn't name types
that didn't exist yet. We asked a type for its shape, read its tags, made a value
settable, and filled it from a row. Then we measured it, and found the real cost
was looking names up, not reflection itself.

That's all the ORM's model reading is.

Before moving on, break things on purpose. Pass `u` instead of `&u` to the row
scanner, put an `int64` in the row map, or remove a `po` tag and watch the column
disappear. Each mistake you cause now is one you'll recognise later.

## Next

Testing. Reflection is the first thing in this course where the compiler stops
helping, so next come table-driven tests, coverage, and a fuzzer that finds a bug
you can't see.
