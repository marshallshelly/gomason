---
title: "Values and types"
part: foundations
order: 2
summary: "Zero values, the difference between a string, a rune and a byte, and why slices are not arrays."
topics:
  - zero values
  - slices vs arrays
  - maps
  - strings, runes, bytes
minutes: 40
draft: false
---

Imagine the ORM has been handed a `User` to insert.

It reads each field to build the `INSERT`. `Name` is set. But nobody ever set
`Age`, or `Admin`, or `Tags`.

In most languages, that's where you'd find `null`, or `undefined`, or a crash.

So what's actually in a Go field that nobody set?

By the end of this course, you'll know, along with the four other surprises
that catch everyone new to Go's basic types: nil maps, string length, the slice
that changes behind your back, and map order.

Most of the code here is designed to make you guess wrong. Guess anyway, then
run it and find out why.

## Understanding the problem

In the `greet` module from course 01, replace `main.go` with this:

```go
package main

import "fmt"

type User struct {
	Name  string
	Age   int
	Admin bool
	Tags  []string
}

func main() {
	var u User
	fmt.Printf("%+v\n", u)
}
```

We declared `u` and never gave it a value. **Before you run it, what does it
print?** Write down your guess.

```bash
go run .
```

```text
{Name: Age:0 Admin:false Tags:[]}
```

No `null`, no `undefined`, no crash.

Why?

Go never hands you uninitialised memory. **Every type has a zero value, and a
declared variable always holds it.**

Here's the full list:

| Type | Zero value |
|---|---|
| numbers | `0` |
| strings | `""` |
| booleans | `false` |
| pointers, slices, maps, functions, interfaces | `nil` |
| structs | every field at its own zero value |

That's why `u` printed cleanly. `Name` is `""`, so there's nothing after
`Name:`.

## Nil slices and nil maps

`Tags` printed as `[]`, which looks like an empty slice. Let's poke at it. Add
these lines to the end of `main`:

```go
fmt.Println("nil?", u.Tags == nil, "len:", len(u.Tags))
u.Tags = append(u.Tags, "admin")
fmt.Println(u.Tags)
```

```text
{Name: Age:0 Admin:false Tags:[]}
nil? true len: 0
[admin]
```

Look at the results. `Tags` really is `nil`, its length is 0, and `append` on it
works fine.

Now let's try the same thing with a map. Replace `main` with:

```go
func main() {
	var m map[string]int
	fmt.Println("read:", m["missing"])
	m["id"] = 1
}
```

**Predict: which of those two lines fails?**

```text
read: 0
panic: assignment to entry in nil map
```

The program stops there, followed by a stack trace pointing at `main.go:8`, the
assignment.

Why?

Reading a nil map is fine and gives you the zero value. *Writing* to one panics,
because there's no map there to write into. `append` can allocate a new array
and hand it back to you, but `m["id"] = 1` has nowhere to put anything.

This is the most common crash for people new to Go. The fix is to make the map
before you use it:

```go
m := map[string]int{}
```

**A nil slice is usable, but a nil map is read-only.** You'll see this again in
course 07, where a cache type needs a constructor for exactly this reason.

## Strings are bytes

Let's measure a word. Replace the body of `main` with:

```go
s := "héllo"
fmt.Println(len(s))
```

It's a five-letter word. **Predict the number.**

```text
6
```

Six.

Why?

`len` on a string counts **bytes, not characters**. Go strings are UTF-8, and
`é` takes two bytes in UTF-8.

So indexing a string gives you a byte, not a letter. Let's try it:

```go
fmt.Println(s[1])
fmt.Println(string(s[1]))
```

```text
195
Ã
```

`195` is the first of `é`'s two bytes. Turned back into a string on its own,
it's nonsense.

To walk real characters, use `range` over the string:

```go
for i, r := range "hé" {
	fmt.Printf("index %d rune %q\n", i, r)
}
```

```text
index 0 rune 'h'
index 1 rune 'é'
```

Let's understand what's happening:

- `range` over a string yields **runes**. A rune is one Unicode character
  (a code point).
- `i` is the byte position where each rune starts. It jumps by however many
  bytes the previous rune took.
- A `rune` is another name for `int32`, and a `byte` is another name for
  `uint8`.

Mixing up the two is how you end up cutting someone's name in half.

**Your turn.** Write `CountChars(s string) int` that returns the number of
*characters*, so `CountChars("héllo")` is 5. Use a `range` loop with a counter.
Then find the standard library function that does the same thing.

<details>
<summary>Compare with yours</summary>

```go
func CountChars(s string) int {
	n := 0
	for range s {
		n++
	}
	return n
}

func main() {
	fmt.Println(CountChars("héllo"), utf8.RuneCountInString("héllo"))
}
```

```text
5 5
```

`utf8.RuneCountInString` from `unicode/utf8` gives the same answer. You didn't
need to write it, but now you know what it does.

</details>

## The trap under append

This is the one that catches everybody. Type it exactly:

```go
all := []string{"id", "email", "age"}
first := all[:2]
first = append(first, "OVERWRITTEN")
fmt.Println("all:  ", all)
fmt.Println("first:", first)
```

We only appended to `first`. **Predict both lines.** Most people expect `all`
to be untouched.

```text
all:   [id email OVERWRITTEN]
first: [id email OVERWRITTEN]
```

`append` overwrote `all[2]`.

Why?

A slice doesn't hold its elements. It's a small **view** onto an array: a
pointer, a length and a capacity. `all[:2]` is a new view onto the *same* array.

Let's check its length and capacity:

```go
fmt.Println(len(all[:2]), cap(all[:2]))
```

```text
2 3
```

Length 2, but capacity 3, because the array behind it still has room for a third
element. So `append` saw spare room and wrote into it, right on top of `"age"`.

Compare that with an **array**, whose size is part of its type. An array is a
plain value:

```go
a := [3]int{1, 2, 3}
b := a
b[0] = 99
fmt.Println(a, b)
```

```text
[1 2 3] [99 2 3]
```

`b := a` copied all three elements. Let's do the same with a slice:

```go
s := []int{1, 2, 3}
t := s
t[0] = 99
fmt.Println(s, t)
```

```text
[99 2 3] [99 2 3]
```

Both changed. **Copying a slice copies the view, not the data.**

**Your turn.** Make `first` independent, so that appending to it leaves `all`
alone. There are two fixes: `slices.Clone`, or the three-index slice
`all[:2:2]`, which caps the capacity at 2. Try both, and print `cap(first)` for
each.

<details>
<summary>Compare with yours</summary>

```go
all := []string{"id", "email", "age"}
first := slices.Clone(all[:2])
fmt.Println("Clone cap:", cap(first))
first = append(first, "OVERWRITTEN")
fmt.Println("all:", all)

all = []string{"id", "email", "age"}
first = all[:2:2]
fmt.Println("[:2:2] cap:", cap(first))
first = append(first, "OVERWRITTEN")
fmt.Println("all:", all)
```

```text
Clone cap: 2
all: [id email age]
[:2:2] cap: 2
all: [id email age]
```

Both work, for different reasons:

- `slices.Clone` copies the elements into a new array, so `first` shares
  nothing with `all`.
- `all[:2:2]` still points at `all`'s array, but with no spare room. The next
  `append` has to allocate a new array, so it never writes into `all`.

</details>

## Maps don't keep order

Let's build a map and loop over it:

```go
m := map[string]int{"id": 1, "email": 2, "age": 3, "city": 4}
for k := range m {
	fmt.Print(k, " ")
}
fmt.Println()
```

Run it eight times:

```text
id email age city
id email age city
city id email age
id email age city
id email age city
city id email age
city id email age
id email age city
```

Look at the results. **Mostly the same, sometimes rotated.**

Now give it twelve keys and run it five times:

```text
deleted email role active created id age city name zip phone updated
name zip deleted phone role active created updated id email age city
active created updated email age phone deleted id city name zip role
active updated id zip phone created deleted email age city name role
email age city name role created deleted id zip phone active updated
```

Different every run.

That gap is the trap. Go doesn't promise any order for maps, but small ones
happen to *look* stable. So a test written against a four-key map passes for
months, then fails the day someone adds more fields.

**Never depend on map order.** When you need an order, sort the keys:

```go
for _, k := range slices.Sorted(maps.Keys(m)) {
	fmt.Println(k, m[k])
}
```

```text
age 3
city 4
email 2
id 1
```

There's one more thing to know about maps. Since a missing key gives you the zero
value, how do you tell "missing" from "present, and zero"?

With the **comma-ok** form:

```go
count, ok := m["nope"]
fmt.Println(count, ok)
m["zero"] = 0
count, ok = m["zero"]
fmt.Println(count, ok)
```

```text
0 false
0 true
```

Same `0`, but `ok` tells them apart. You'll need that in course 08, where a
struct tag that's missing means something different from one that's empty.

## What have we built?

Let's take a step back. Each surprise in this course comes from one rule about
how a type stores its value.

| Type | Zero value | When you copy it |
|---|---|---|
| `int`, `bool`, `string` | `0`, `false`, `""` | the value is copied |
| array `[3]int` | three zeros | every element is copied |
| slice `[]string` | `nil`, but usable | only the view is copied; the array is shared |
| map `map[string]int` | `nil`, read-only | both names see the same map |
| struct | each field's zero value | each field is copied by its own rule |

And the append trap, as a flow:

**`all[:2]` → same array, room for one more → `append` → writes into `all[2]`**

The ORM depends on two of these rules directly.

The first is zero values. When pebble builds an `INSERT`, a field still at its
zero value is left out if its column has a default. Here's the check, in
`insertValues` in `pkg/builder/scanner.go`:

```go
if (col.Default != nil || col.Identity != nil || col.AutoIncrement) && field.IsZero() {
	continue
}
```

`IsZero` is reflection (course 08), but the idea is this course's: an unset
field and a zero field look the same.

The second is map order. `UpdateQuery.SetMap` takes a `map[string]any` of
columns to set, and sorts the keys before it uses them:

```go
func (q *UpdateQuery[T]) SetMap(values map[string]any) *UpdateQuery[T] {
	for _, column := range slices.Sorted(maps.Keys(values)) {
		q.Set(column, values[column])
	}
	return q
}
```

Without the sort, the same map could produce `SET email = $1, name = $2` on one
call and `SET name = $1, email = $2` on the next. Both are correct SQL, but the
database driver treats each new SQL text as a new statement to prepare.

One important thing to remember: a zero value can't say "I wasn't set". To
pebble, `Admin: false` and a field you forgot look identical, so a `bool` column
with `default(true)` can never store `false`. When "unset" and "zero" have to
mean different things, the field must be a pointer (`*bool`), whose zero value
is `nil`. `pebble generate` refuses to run while a model has that mistake in it.

## Build something

Add this function to your `greet` module as `columns.go`, with a test beside it:

```go
func ColumnNames(cols []string) string
```

It takes column names and returns them sorted and comma-separated, so
`["id", "email"]` becomes `"email, id"`. Two rules:

- it returns `""` for an empty or nil slice
- it must not change the caller's slice

That second rule is this whole course in one line. Write the test first: pass in
a slice, call the function, then check that the *original* slice is unchanged.
Watch it fail, then make it pass.

<details>
<summary>Compare with yours</summary>

```go
func ColumnNames(cols []string) string {
	if len(cols) == 0 {
		return ""
	}
	sorted := slices.Clone(cols)
	slices.Sort(sorted)
	return strings.Join(sorted, ", ")
}
```

```go
func TestColumnNames(t *testing.T) {
	input := []string{"id", "email"}
	if got := ColumnNames(input); got != "email, id" {
		t.Errorf("ColumnNames(%q) = %q, want %q", input, got, "email, id")
	}
	if input[0] != "id" {
		t.Errorf("ColumnNames modified its input: %v", input)
	}
	if got := ColumnNames(nil); got != "" {
		t.Errorf("ColumnNames(nil) = %q, want \"\"", got)
	}
}
```

```text
ok  	example.com/greet	0.226s
```

Let's understand what's happening:

- `len(cols) == 0` covers nil and empty together, because `len` of a nil slice
  is 0.
- `slices.Sort` sorts **in place**. Without `slices.Clone`, the function would
  quietly reorder the caller's slice.

Let's prove the test catches that. Change the clone to `sorted := cols`:

```text
--- FAIL: TestColumnNames (0.00s)
    columns_test.go:11: ColumnNames modified its input: [email id]
FAIL
FAIL	example.com/greet	0.223s
FAIL
```

It's the append trap again: two names, one array. A function that changes its
argument behind the caller's back is the kind of bug that takes a day to find,
and a three-line test finds it in a second.

</details>

## Values have rules

None of these surprises were random. We printed a variable nobody set, wrote to a
nil map, measured a string, appended to a slice and looped over a map. Each time,
the output followed from one rule about how that type holds its value.

Once you know the rules, you can predict the output instead of guessing.

Before moving on, change the code. Append twice to `all[:2]`, try `all[:2:3]`,
add a fifth key to the small map and run it again. Guessing first, then checking,
is how these rules stick.

## Next

Structs and methods. You'll give these values behaviour, and meet the
pointer-or-value receiver choice that trips up everyone coming from another
language. It's the same copying rules from this course, one level up.
