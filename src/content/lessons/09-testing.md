---
title: "Testing"
part: tools
order: 9
summary: "Table-driven tests, helpers, benchmarks, and testing code that talks to a database."
topics:
  - go test
  - table-driven tests
  - t.Helper
  - fuzzing
  - testcontainers
minutes: 60
draft: false
---

Imagine you've just written the ORM's tag parser.

It takes `email,varchar(320),unique` and splits it into a column name and its
options. You try it on a few tags, and the output looks right.

Next week you'll change it. And the week after. Course 08 showed how reflection
code fails: not when it compiles, but when the wrong input finally arrives.

So how will you know it still works?

By the end of this course, you'll have a parser with **100% test coverage** that
still crashes on a three-character input. You'll try to find that input by hand,
and then a fuzzer will find it in a fraction of a second.

## Understanding the problem

Here's the parser. Let's check it the way most of us start, by printing a few
results:

```go
package main

import (
	"fmt"
	"strings"
)

type Tag struct {
	Name    string
	Options map[string]string
}

func Parse(s string) (*Tag, error) {
	parts := strings.Split(s, ",")
	t := &Tag{Name: parts[0], Options: map[string]string{}}
	for _, opt := range parts[1:] {
		if i := strings.Index(opt, "("); i != -1 {
			t.Options[opt[:i]] = opt[i+1 : len(opt)-1]
			continue
		}
		t.Options[opt] = ""
	}
	return t, nil
}

func main() {
	for _, s := range []string{"email", "id,primaryKey", "email,varchar(320),unique"} {
		tag, _ := Parse(s)
		fmt.Println(tag.Name, tag.Options)
	}
}
```

Let's run it.

```text
email map[]
id map[primaryKey:]
email map[unique: varchar:320]
```

Look at the results. All three look right.

But "look right" to whom?

The program printed some text, and you decided it was correct. The program itself
has no idea what correct means. Change `Parse` tomorrow, and nothing tells you if
the third line changed.

We could re-run it after every change and read the output again. And again for
every function. And again for every function the ORM will have.

That isn't a scalable solution.

We need checks that know the right answer themselves, and that run every time,
in a second, with one command.

And that's where `go test` comes in.

## The shape of a test

Testing is built into Go's toolchain. There's no framework to install, no
assertion library and no config file.

Let's move the parser into its own package. In your `greet` module, make a
directory called `tags`, put `Parse` and `Tag` in `tags/tags.go` with `package
tags` at the top, and delete `main`.

A **test** is a function whose name starts with `Test`, in a file whose name ends
in `_test.go`. Let's write one in `tags/tags_test.go`:

```go
package tags

import "testing"

func TestParseName(t *testing.T) {
	got, err := Parse("email,unique")
	if err != nil {
		t.Fatalf("Parse() error = %v", err)
	}
	if got.Name != "emial" {
		t.Errorf("Name = %q, want %q", got.Name, "emial")
	}
}
```

The `want` is misspelled on purpose. Let's run it:

```bash
go test ./...
```

```text
--- FAIL: TestParseName (0.00s)
    tags_test.go:11: Name = "email", want "emial"
FAIL
FAIL	example.com/greet/tags	0.231s
FAIL
```

Look at the results.

There's no `assertEqual`. You write an ordinary `if`, and the failure message is
whatever you wrote.

That's why the convention is to always print **got and want**, in that order,
with `%q` so empty strings and stray spaces are visible. A test that only says
"failed" costs you the debugging session it was meant to save.

There are two ways to fail:

- `t.Errorf` marks the test as failed and carries on.
- `t.Fatalf` marks it as failed and stops it.

**Use `Fatalf` when carrying on is meaningless, and `Errorf` for everything
else.** Here, a nil `got` would crash the next line, so the error check is fatal.
Independent checks use `Errorf`, so one run reports all of them.

Fix the spelling and let's move on.

## Building the tests

One test for one input is a start. A parser needs dozens.

### Step 1: Turn the cases into a table

Writing a new function for every input would mean copying the same checks each
time. Instead, let's make the cases data and write the checks once. This is
called a **table-driven test**:

```go
package tags

import (
	"maps"
	"testing"
)

func TestParse(t *testing.T) {
	tests := []struct {
		name string
		tag  string
		want Tag
	}{
		{"name only", "email", Tag{Name: "email", Options: map[string]string{}}},
		{"boolean option", "id,primaryKey",
			Tag{Name: "id", Options: map[string]string{"primaryKey": ""}}},
		{"parenthesised", "email,varchar(320),unique",
			Tag{Name: "email", Options: map[string]string{"varchar": "320", "unique": ""}}},
		{"relationship", "-,hasMany",
			Tag{Name: "-", Options: map[string]string{"hasMany": ""}}},
		{"nested parens", "created_at,default(NOW())",
			Tag{Name: "created_at", Options: map[string]string{"default": "NOW()"}}},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := Parse(tt.tag)
			if err != nil {
				t.Fatalf("Parse(%q) error = %v", tt.tag, err)
			}
			if got.Name != tt.want.Name {
				t.Errorf("Name = %q, want %q", got.Name, tt.want.Name)
			}
			if !maps.Equal(got.Options, tt.want.Options) {
				t.Errorf("Options = %v, want %v", got.Options, tt.want.Options)
			}
		})
	}
}
```

Let's run it with `-v`, which lists every test:

```bash
go test -v ./...
```

```text
=== RUN   TestParse
=== RUN   TestParse/name_only
=== RUN   TestParse/boolean_option
=== RUN   TestParse/parenthesised
=== RUN   TestParse/relationship
=== RUN   TestParse/nested_parens
--- PASS: TestParse (0.00s)
    --- PASS: TestParse/name_only (0.00s)
    --- PASS: TestParse/boolean_option (0.00s)
    --- PASS: TestParse/parenthesised (0.00s)
    --- PASS: TestParse/relationship (0.00s)
    --- PASS: TestParse/nested_parens (0.00s)
PASS
ok  	example.com/greet/tags	0.238s
```

Let's understand what's happening:

- `tests` is a slice of anonymous structs: one row per case, with a name, an
  input and the expected result.
- `t.Run` runs each row as a **subtest** with its own name and its own
  `*testing.T`. A failure tells you exactly which input broke.
- `maps.Equal` compares the option maps, since `==` doesn't work on maps.

You can run one row on its own. Spaces in the name become underscores:

```bash
go test -v -run 'TestParse/nested_parens' ./tags
```

```text
=== RUN   TestParse
=== RUN   TestParse/nested_parens
--- PASS: TestParse (0.00s)
    --- PASS: TestParse/nested_parens (0.00s)
PASS
ok  	example.com/greet/tags	0.126s
```

**Adding a case is now one line of data.** When a bug turns up, the fix comes with
a new row, and that row stays forever as a regression test.

### Step 2: Extract a helper

Sooner or later, you'll pull a repeated check into a function of its own. Let's
write it twice, once with `t.Helper()` and once without, and make both fail:

```go
package tags

import "testing"

func assertNameNoHelper(t *testing.T, tag, want string) {
	got, err := Parse(tag)
	if err != nil {
		t.Fatalf("Parse(%q) error = %v", tag, err)
	}
	if got.Name != want {
		t.Errorf("Parse(%q).Name = %q, want %q", tag, got.Name, want)
	}
}

func assertName(t *testing.T, tag, want string) {
	t.Helper()
	got, err := Parse(tag)
	if err != nil {
		t.Fatalf("Parse(%q) error = %v", tag, err)
	}
	if got.Name != want {
		t.Errorf("Parse(%q).Name = %q, want %q", tag, got.Name, want)
	}
}

func TestWithoutHelper(t *testing.T) {
	assertNameNoHelper(t, "id,primaryKey", "id")
	assertNameNoHelper(t, "email,unique", "WRONG")
}

func TestWithHelper(t *testing.T) {
	assertName(t, "id,primaryKey", "id")
	assertName(t, "email,unique", "WRONG")
}
```

```text
--- FAIL: TestWithoutHelper (0.00s)
    helper_test.go:11: Parse("email,unique").Name = "email", want "WRONG"
--- FAIL: TestWithHelper (0.00s)
    helper_test.go:33: Parse("email,unique").Name = "email", want "WRONG"
FAIL
FAIL	example.com/greet/tags	0.230s
FAIL
```

Look at the line numbers.

Line 11 is inside the helper. Every caller that fails reports that same line, so
it tells you nothing. Line 33 is the call that actually failed.

**`t.Helper()` makes a failure point at the caller, not at the helper.**

Two more built-ins are worth knowing for anything that touches the disk:

- `t.TempDir()` creates a directory just for this test and deletes it when the
  test ends.
- `t.Cleanup(func() { ... })` registers teardown that runs when the test ends.
  Unlike `defer`, it works from inside a helper, so a helper that opens a
  database can also close it.

Course 14 uses both.

## Coverage says you're done

Go can tell you which lines your tests ran. That's called **coverage**:

```bash
go test -cover ./...
```

```text
ok  	example.com/greet/tags	0.229s	coverage: 100.0% of statements
```

100%. Five cases, all passing, every statement run.

Now find the bug. `Parse` crashes on some inputs. **Spend two minutes trying to
find one by hand** before you read on. Hint: look at the line that slices out
the value between the parentheses.

Why didn't coverage find it?

Coverage measures **which lines ran**, not **which inputs you tried**. Every line
of a parser can run while the interesting inputs go untested.

Coverage is good at the opposite question: what has no test at all? As a target
it's weak, because a test that checks nothing still counts.

## Let a fuzzer find it

A **fuzz test** states a property that must hold for every input, and Go invents
the inputs. Let's write one in `tags/fuzz_test.go`:

```go
package tags

import "testing"

func FuzzParse(f *testing.F) {
	f.Add("email")
	f.Add("id,primaryKey")
	f.Add("email,varchar(320),unique")

	f.Fuzz(func(t *testing.T, s string) {
		tag, err := Parse(s)
		if err != nil {
			return
		}
		if tag.Name == "" && s != "" {
			t.Errorf("Parse(%q) produced an empty name", s)
		}
	})
}
```

Let's understand what's happening:

- `f.Add` gives the fuzzer a few real inputs to start from, called the **seed
  corpus**. It changes them to make new ones.
- `f.Fuzz` is the property. Ours is deliberately weak: if `Parse` didn't return
  an error, the name must not be empty.
- There's a second property you get for free: **it must not panic.**

### Step 1: Run the fuzzer

```bash
cd tags
go test -fuzz=FuzzParse -fuzztime=30s
```

```text
fuzz: elapsed: 0s, gathering baseline coverage: 0/3 completed
fuzz: elapsed: 0s, gathering baseline coverage: 3/3 completed, now fuzzing with 11 workers
fuzz: elapsed: 0s, execs: 75 (3021/sec), new interesting: 1 (total: 4)
--- FAIL: FuzzParse (0.03s)
    --- FAIL: FuzzParse (0.00s)
        fuzz_test.go:16: Parse(",0") produced an empty name
    
    Failing input written to testdata/fuzz/FuzzParse/90d84a768f112867
    To re-run:
    go test -run=FuzzParse/90d84a768f112867
FAIL
exit status 1
FAIL	example.com/greet/tags	0.239s
```

The fuzzer is random, so your input and counts will differ. This run took 75
attempts.

Look at the results. A tag that starts with a comma parses to an empty column
name. Further down the ORM, that would become a query for a column called `""`.

### Step 2: Reject an empty name

Let's return an error when there's no name:

```go
func Parse(s string) (*Tag, error) {
	parts := strings.Split(s, ",")
	if parts[0] == "" {
		return nil, errors.New("tag has no column name")
	}
	// ...the rest is unchanged...
}
```

Now let's run the fuzzer again. This is the start of the output, trimmed:

```text
--- FAIL: FuzzParse (0.04s)
    --- FAIL: FuzzParse (0.00s)
        testing.go:2078: panic: runtime error: slice bounds out of range [1:0]
            goroutine 114 [running]:
            ...
            example.com/greet/tags.Parse({0x4d4abe888b65?, 0x2?})
            	.../tags/tags.go:21 +0x3e0
            ...
    Failing input written to testdata/fuzz/FuzzParse/9718a8a790e1adf7
    To re-run:
    go test -run=FuzzParse/9718a8a790e1adf7
```

There it is: a panic, in a function with 100% coverage.

Let's open the file it wrote:

```text
go test fuzz v1
string("0,(")
```

Three characters. An option with an opening parenthesis and no closing one.

Why does it crash?

For the option `"("`, `i` is 0 and `len(opt)-1` is 0, so `opt[i+1 : len(opt)-1]`
asks for `opt[1:0]`. A slice can't end before it starts.

Now notice what the fuzzer did. **It wrote every failing input into `testdata/`,
and from then on, plain `go test` replays them.** Commit that directory, and the
crash becomes a permanent regression test that costs nothing to keep.

### Step 3: Fix it the way the ORM does

Pebble's tag parser has the same line, and it guards it: an option with a `(`
must end with `)`, or the tag is malformed. Here it is in `pkg/schema/tags.go`:

```go
case parenIdx != -1:
	// Parenthesised format key(value), e.g. varchar(255), default(NOW()).
	if !strings.HasSuffix(opt, ")") {
		return nil, fmt.Errorf("invalid option format: %s", opt)
	}
	opts.Options[opt[:parenIdx]] = opt[parenIdx+1 : len(opt)-1]
```

Let's add the same check to our loop:

```go
if i := strings.Index(opt, "("); i != -1 {
	if !strings.HasSuffix(opt, ")") {
		return nil, fmt.Errorf("invalid option format: %s", opt)
	}
	t.Options[opt[:i]] = opt[i+1 : len(opt)-1]
	continue
}
```

First, plain `go test -v`. Look at the end of the output:

```text
--- PASS: FuzzParse (0.00s)
    --- PASS: FuzzParse/seed#0 (0.00s)
    --- PASS: FuzzParse/seed#1 (0.00s)
    --- PASS: FuzzParse/seed#2 (0.00s)
    --- PASS: FuzzParse/90d84a768f112867 (0.00s)
    --- PASS: FuzzParse/9718a8a790e1adf7 (0.00s)
PASS
```

Without `-fuzz`, a fuzz test is an ordinary test. It runs the seeds and both
saved crashers, and they pass now.

Then the fuzzer, for the full 30 seconds. Here are its last lines:

```text
fuzz: elapsed: 30s, execs: 16643801 (672186/sec), new interesting: 14 (total: 20)
fuzz: elapsed: 30s, execs: 16643801 (0/sec), new interesting: 14 (total: 20)
PASS
ok  	example.com/greet/tags	30.318s
```

More than 16 million inputs, and none of them broke it.

### Step 4: Check coverage again

Let's look at coverage once more, first with only the table test:

```bash
go test -cover -run 'TestParse$' .
```

```text
ok  	example.com/greet/tags	0.113s	coverage: 83.3% of statements
```

**The code got more correct, and coverage went down.** Correct code has error
branches, and our five original rows never reach them. Anyone managing to a
coverage number would call that a regression.

Now the whole package, fuzz corpus included:

```bash
go test -cover .
```

```text
ok  	example.com/greet/tags	0.227s	coverage: 100.0% of statements
```

Back to 100%, because the two saved crashers run straight into those error
branches. Better still, add a table row for each, so the error cases are
written down where the next reader will look.

Fuzzing isn't for everything. It fits code that takes untrusted or loosely
structured input and must never crash: parsers, decoders, anything that splits a
string on delimiters.

That's exactly what you'll write in course 10.

## Testing code that needs a database

Most of the ORM can be tested with no database at all, and that's by design. Every
query builder has this method:

```go
func (q *SelectQuery[T]) ToSQL() (string, []any, error)
```

Building the SQL is kept apart from running it. Quoting, placeholder numbering
and join ordering are an ordinary function from a query to a string, which a
table-driven test can check in microseconds.

**If testing something needs a database, that's often a sign the logic and the
I/O are tangled.** Pulling them apart usually improves both.

Some things really do need PostgreSQL. Two tools keep those tests out of your
fast loop.

The first is `testing.Short()`, which lets a test opt out when you pass `-short`.
Let's try it in `tags/short_test.go`:

```go
package tags

import "testing"

func TestSlowThing(t *testing.T) {
	if testing.Short() {
		t.Skip("skipping: needs a database")
	}
}
```

```bash
go test -v -short -run TestSlowThing .
```

```text
=== RUN   TestSlowThing
    short_test.go:7: skipping: needs a database
--- SKIP: TestSlowThing (0.00s)
PASS
ok  	example.com/greet/tags	0.230s
```

The second is a **build tag**: `//go:build integration` as the very first line of
the file, above `package`. Without `-tags=integration`, the compiler doesn't see
the file at all. That beats `Short()` when the file imports heavy dependencies
your other tests don't need.

For those tests, the ORM uses [testcontainers](https://golang.testcontainers.org/),
which starts a real PostgreSQL container for the run and throws it away after.
It's slower than a mock, and worth it. A mock of PostgreSQL tests your beliefs
about PostgreSQL, and the migration bugs you'll meet in course 15 live in the gap
between those beliefs and the real thing.

## What have we built?

Let's take a step back. That's the whole testing toolkit the ORM uses.

| Piece | Job |
|---|---|
| `TestXxx(t *testing.T)` | checks a result against the answer it knows |
| a table with `t.Run` | one row per case, each a named subtest |
| `t.Helper()` | points a failure at the caller |
| `-cover` | shows which lines no test reaches |
| `FuzzXxx` and `testdata/` | finds inputs you didn't think of, and keeps them |
| `-short` and build tags | keep slow tests out of the fast loop |

And the flow looks like this:

**`go test` → `TestParse` → `t.Run` per row → `FuzzParse` replays `testdata/` → `-race` / `-short` / `-tags=integration`**

Here's how pebble runs its tests, from its `Makefile`:

```make
test:
	@echo "Running all tests..."
	@go test -v -race ./...

test-unit:
	@echo "Running unit tests..."
	@go test -v -race -short ./...
```

`-race` is course 07's race detector, on every run, because the metadata cache
is read from every goroutine. The integration tests sit in files tagged
`//go:build integration` and run with `go test -tags=integration -v ./...`.

Two of pebble's tests are worth a look.

The first is in `pkg/loader/parity_test.go`. Pebble reads struct tags in two
ways: by reflection at run time (course 08), and by parsing source files with
`go/ast` for the command-line tool, which can't import your models. Two readers
of one set of rules will drift apart, so `TestParserLoaderParity` runs both on
the same models and checks they agree. It tests the two against **each other**,
not against an answer written by hand. When you write the AST loader in course
14, that's the test that will save you.

The second is in `pkg/builder/scanner_test.go`, and it guards the speed from
course 08:

```go
// After the first row, a plain struct scans with no allocation of its own.
func TestRowScannerDoesNotAllocatePerRow(t *testing.T) {
	rows := &fakeRows{columns: []string{"id", "name", "created_by"}}
	scanner := newRowScanner(scanTable)
	var m scanModel
	if err := scanner.scan(rows, &m); err != nil {
		t.Fatal(err)
	}
	if n := testing.AllocsPerRun(100, func() {
		if err := scanner.scan(rows, &m); err != nil {
			t.Fatal(err)
		}
	}); n != 0 {
		t.Errorf("%v allocations per row", n)
	}
}
```

`testing.AllocsPerRun` runs a function many times and reports the average number
of allocations. A benchmark tells you how fast something is today. This test
fails the day it gets slower.

## One important thing to remember

A test only checks what you told it to check.

Our fuzz property only said "no empty name, no panic". It would happily pass a
`Parse` that dropped every option on the floor. Coverage counted lines, not
inputs. A mock checks your beliefs, not the database.

Each tool answers one question. **Know which question you asked.**

## Build something

Take the `Columns` function from course 08 and give it the full treatment:

1. **Turn its tests into a table** with `t.Run` subtests.
2. **Add a `t.Helper()` assertion** for "these columns, in this order".
3. **Write a fuzz test.** The fuzzer can't generate a struct, so you'll need a
   target that takes a `string`. Pull the tag splitting out into its own
   function.
4. **Check coverage before and after** you handle the error cases, and watch the
   number move.

```bash
go test -cover ./...
go test -fuzz=Fuzz -fuzztime=30s
```

Commit any `testdata/` files the fuzzer writes.

<details>
<summary>Compare with yours</summary>

```go
func splitTag(tag string) (name string, opts []string) {
	parts := strings.Split(tag, ",")
	return parts[0], parts[1:]
}

func assertColumns(t *testing.T, v any, want []string) {
	t.Helper()
	got, err := Columns(v)
	if err != nil {
		t.Fatalf("Columns(%T) error = %v", v, err)
	}
	if !slices.Equal(got, want) {
		t.Errorf("Columns(%T) = %v, want %v", v, got, want)
	}
}

func TestColumns(t *testing.T) {
	type Rel struct {
		ID    int      `po:"id"`
		Posts []string `po:"-,hasMany"`
	}
	tests := []struct {
		name string
		v    any
		want []string
	}{
		{"value", User{}, []string{"id", "email", "age"}},
		{"pointer", &User{}, []string{"id", "email", "age"}},
		{"dash skipped", Rel{}, []string{"id"}},
		{"no tags", struct{ A int }{}, nil},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			assertColumns(t, tt.v, tt.want)
		})
	}
}

func TestColumnsErrors(t *testing.T) {
	for _, input := range []any{42, "x", nil, []User{}} {
		t.Run(fmt.Sprintf("%T", input), func(t *testing.T) {
			if _, err := Columns(input); err == nil {
				t.Errorf("Columns(%v) should error", input)
			}
		})
	}
}

func FuzzSplitTag(f *testing.F) {
	f.Add("email,varchar(320),unique")
	f.Fuzz(func(t *testing.T, tag string) {
		name, opts := splitTag(tag)
		if strings.Contains(name, ",") {
			t.Errorf("splitTag(%q) name %q contains a comma", tag, name)
		}
		if got := strings.Join(append([]string{name}, opts...), ","); got != tag {
			t.Errorf("splitTag(%q) lost data: rejoined %q", tag, got)
		}
	})
}
```

`Columns` itself now calls `name, _ := splitTag(tag)` where it used
`strings.Cut`. Let's run the tests:

```bash
go test -v -run Columns .
```

```text
--- PASS: TestColumns (0.00s)
    --- PASS: TestColumns/value (0.00s)
    --- PASS: TestColumns/pointer (0.00s)
    --- PASS: TestColumns/dash_skipped (0.00s)
    --- PASS: TestColumns/no_tags (0.00s)
--- PASS: TestColumnsErrors (0.00s)
    --- PASS: TestColumnsErrors/int (0.00s)
    --- PASS: TestColumnsErrors/string (0.00s)
    --- PASS: TestColumnsErrors/<nil> (0.00s)
    --- PASS: TestColumnsErrors/[]main.User (0.00s)
```

Let's understand what's happening:

- **The error cases are a separate test.** The success cases share a helper and
  a `want`; the error cases share neither. Forcing both into one table needs a
  `wantErr bool` and a branch at the top of the loop, which is where a table
  stops being clearer than two tests.
- **`fmt.Sprintf("%T", input)` names each subtest after its type**, so a failure
  reads `TestColumnsErrors/int` instead of a bare number.
- **The fuzz property is a round trip.** Joining the pieces back together must
  give the original tag, so `splitTag` can't lose or invent anything.

`splitTag` taking a `string` is what made fuzzing possible at all. `Columns`
takes an `any`, and the fuzzer can only generate basic types such as strings,
byte slices and numbers.

**Code that's easy to fuzz and code that's well factored turn out to be the same
code.**

</details>

## Tests aren't ceremony

When you first see a package with more test code than real code, it can look like
paperwork.

But we got there one small step at a time. Printing results only worked while
someone was reading them. A test knew the answer itself. A table made each new
case one line. A helper pointed at the right line. Coverage looked finished, and
a fuzzer showed it wasn't, then left the proof behind in `testdata/`.

That's all a test suite is: the answers you know, written down where the machine
can check them.

Before moving on, break `Parse` on purpose. Remove the `HasSuffix` check and run
plain `go test`, with no `-fuzz`. The crasher in `testdata/` should catch it
straight away.

## Next

That's the last of the language. From here, every course builds the ORM itself,
starting where it starts: turning a struct tag into a column definition, with
course 08's reflection and this course's tests.
