---
title: "From struct tags to a schema"
part: orm
order: 10
summary: "Parse `po:\"id,primaryKey\"` into typed metadata, including the options that a naive comma split shatters."
topics:
  - reflection
  - parsing
  - table-driven tests
minutes: 55
draft: false
---

Imagine you've written your first model.

```go
type Product struct {
	ID    string  `po:"id,primaryKey,uuid"`
	Price float64 `po:"price,numeric(10,2)"`
}
```

In course 08, `f.Tag.Lookup("po")` handed you back `"price,numeric(10,2)"`, and
then it stopped. Go has no idea what's inside those quotes. That part is yours to
interpret.

But the ORM can't create a table from a string. It needs a column: a name, a
type, whether it can be null.

So how do you turn `"price,numeric(10,2)"` into a column?

By the end of this course, you'll have a parser that does exactly that, and
you'll know why the real ORM keeps only one of them.

## Understanding the problem

The tag looks like a comma-separated list. So let's split it on commas. In your
`greet` module:

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	for _, tag := range []string{
		"id,primaryKey,uuid",
		"price,numeric(10,2)",
		"status,enum(pending,active,completed)",
		"created_at,default(now())",
	} {
		fmt.Printf("%-38s -> %q\n", tag, strings.Split(tag, ","))
	}
}
```

**Which of the four survive?** Decide before you run it.

```text
id,primaryKey,uuid                     -> ["id" "primaryKey" "uuid"]
price,numeric(10,2)                    -> ["price" "numeric(10" "2)"]
status,enum(pending,active,completed)  -> ["status" "enum(pending" "active" "completed)"]
created_at,default(now())              -> ["created_at" "default(now())"]
```

Look at the results.

Two work. Two shatter into pieces that mean nothing.

Why?

`numeric(10,2)` is a precision and a scale. `enum(pending,active,completed)` is a
list of values. Both carry a comma that belongs to the option, not to the tag.

Notice what didn't break. `default(now())` has nested parentheses and comes
through fine, because there's no comma in it. So would `check(age >= 0 AND age <
150)`. If those were the only options you tested, you would ship this.

**Only a comma inside parentheses breaks the split.**

We could ban commas inside options. Write `numeric(10;2)`. And `enum(pending|active)`.
And then `check(status IN ('a', 'b'))`, which is SQL, and SQL has its own commas
that we can't change.

That isn't a scalable solution.

We need a split that knows when it's inside parentheses.

And that's where a depth counter comes in.

## Step 1: Split at depth zero

The idea is simple. Count how deep you are in parentheses: `(` adds one, `)`
takes one away. Only split on a comma when the count is zero.

```go
func splitTag(tag string) []string {
	var parts []string
	var cur strings.Builder
	depth := 0
	for _, ch := range tag {
		switch {
		case ch == '(':
			depth++
			cur.WriteRune(ch)
		case ch == ')':
			depth--
			cur.WriteRune(ch)
		case ch == ',' && depth == 0:
			parts = append(parts, strings.TrimSpace(cur.String()))
			cur.Reset()
		default:
			cur.WriteRune(ch)
		}
	}
	return append(parts, strings.TrimSpace(cur.String()))
}
```

Let's run it with the same loop, over the tags that broke plus one with SQL
inside:

```text
price,numeric(10,2)                    -> ["price" "numeric(10,2)"]
status,enum(pending,active,completed)  -> ["status" "enum(pending,active,completed)"]
status,check(status IN ('a', 'b'))     -> ["status" "check(status IN ('a', 'b'))"]
```

Look at the results. Every option comes through whole.

Let's understand what's happening:

- `depth` tracks how many parentheses are open at the current character.
- A comma at depth zero ends a part. A comma at any other depth is just a
  character, so it's written into the current part.
- `strings.Builder` collects each part. Course 02 explained why: `+=` in a loop
  allocates a new string on every iteration.
- `TrimSpace` lets you write `"id, primaryKey"` with a space and still get
  `"primaryKey"`.

Notice what this is *not*. It isn't a tokenizer, and it doesn't understand
quotes. The comma in `IN ('a', 'b')` survives only because it also happens to sit
inside parentheses.

**For this grammar, counting parentheses is enough, and stopping there is the
right call.** A tag parser that grows a full lexer has usually lost an argument
about the tag format that it should have won.

## Step 2: Break the counter

The counter has a hole.

**Your turn.** Find an input where an option is silently swallowed. Not an error,
just gone.

Here's one:

```go
fmt.Printf("%q\n", splitTag("id,foo)bar,notNull"))
```

**Does this return an error?**

```text
["id" "foo)bar,notNull"]
```

No. It returns two parts, and `notNull` has disappeared into the second one.

Why?

The stray `)` drives `depth` to -1. From then on, every comma looks like it's
inside parentheses, so the rest of the tag collapses into one blob.

**Your column is now nullable, and nothing told you.**

Decide what you want here, and write the test first. Clamping the depth at zero
and rejecting a negative depth outright are both reasonable. The real ORM's
`splitTag` has the same hole. No valid tag ever reaches it, which is an argument
for validating the options you get back, not for trusting the splitter.

## Step 3: Read each option

After the first part, which is always the column name, every option has one of
three shapes:

```text
primaryKey        bare flag
varchar(320)      key(value)
onDelete:CASCADE  key:value
```

Splitting each one into a key and a value looks like ten minutes of work. Here
are two ways to do it:

```go
// A: look for the paren first.
func cutA(opt string) (string, string) {
	if i := strings.Index(opt, "("); i != -1 {
		return opt[:i], opt[i+1 : len(opt)-1]
	}
	if k, v, ok := strings.Cut(opt, ":"); ok {
		return k, v
	}
	return opt, ""
}

// B: look for the colon first, unless a paren comes before it.
func cutB(opt string) (string, string) {
	paren, colon := strings.Index(opt, "("), strings.Index(opt, ":")
	if colon != -1 && (paren == -1 || colon < paren) {
		return opt[:colon], opt[colon+1:]
	}
	if paren != -1 {
		return opt[:paren], opt[paren+1 : len(opt)-1]
	}
	return opt, ""
}
```

**What does each one return for `fk:users(id)`?** Commit to an answer, then
let's run both over the whole option vocabulary:

```text
primaryKey        A=(primaryKey, )         B=(primaryKey, )
varchar(320)      A=(varchar, 320)         B=(varchar, 320)
numeric(10,2)     A=(numeric, 10,2)        B=(numeric, 10,2)
onDelete:CASCADE  A=(onDelete, CASCADE)    B=(onDelete, CASCADE)
default(now())    A=(default, now())       B=(default, now())
fk:users(id)      A=(fk:users, id)         B=(fk, users(id))
```

Look at the results.

Five of the six agree. The sixth is a foreign key, and version A turns it into an
option named `fk:users` that nothing will ever look up.

There's no error and no panic. The column simply has no foreign key, and your
migration is missing its `REFERENCES` clause.

That was a real bug in this ORM, fixed in v1.18.0. It survived because the tests
covered `varchar(320)`, `default(now())` and `onDelete:CASCADE`, and every one of
those passes under both versions.

**A colon before a paren wins, because the value may contain parentheses but the
key never does.**

## Step 4: Add the Go type

A tag is only half a column. The other half is the Go type it's attached to.

Let's give the real ORM a model and see how it merges the two. In a scratch module
that requires `github.com/marshallshelly/pebble-orm`:

```go
package main

import (
	"fmt"
	"reflect"

	"github.com/marshallshelly/pebble-orm/pkg/schema"
)

type Product struct {
	ID    string   `po:"id,primaryKey,uuid"`
	Name  string   `po:"name,varchar(200),notNull"`
	Price float64  `po:"price"`
	Cost  float64  `po:"cost,numeric(10,2)"`
	Notes *string  `po:"notes"`
	Tags  []string `po:"tags"`
}

func main() {
	table, err := schema.Parse(reflect.TypeFor[Product]())
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println("table:", table.Name)
	for _, c := range table.Columns {
		fmt.Printf("  %-6s %-16s nullable=%t\n", c.Name, c.SQLType, c.Nullable)
	}
}
```

Let's run it.

```text
table: product
  id     uuid             nullable=false
  name   varchar(200)     nullable=false
  price  double precision nullable=true
  cost   numeric(10,2)    nullable=true
  notes  text             nullable=true
  tags   text[]           nullable=true
```

Look at the results.

Let's understand what's happening:

- `cost` names its type in the tag, so the tag wins: `numeric(10,2)`.
- `price` names no type, so the Go type fills it in. A `float64` becomes `double
  precision`. If you meant money, say `numeric` in the tag.
- `Notes` is a `*string` and `Tags` is a `[]string`, so they become `text` and
  `text[]`.
- Nullability comes from the tag alone. `id` and `name` are `NOT NULL` because
  their tags say `primaryKey` and `notNull`. `notes` is nullable, but so is
  `price`, which isn't a pointer.
- The table is called `product`: the struct name in snake_case. A
  `// table_name: products` comment above the struct, or
  `schema.RegisterTableName`, overrides it.

A pointer doesn't make a column nullable. It only tells the ORM that `nil` means
"not set".

**A column is the tag and the Go type merged: the tag wins where it's explicit,
and the Go type fills in the rest.**

## Step 5: Walk into embedded structs

Course 03 left you a question. If `User` embeds a `Model` that holds `ID`, is
`ID` a column?

This ORM answers the way Go itself does. The compiler promotes `Model`'s fields
to `User`, so the parser walks into an untagged embedded struct and takes its
columns in place, in declaration order.

Let's try three ways of embedding:

```go
type Model struct {
	ID        int64     `po:"id,primaryKey,bigserial"`
	CreatedAt time.Time `po:"created_at,notNull,default(now())"`
}

type User struct {
	Model
	Email string `po:"email,notNull,unique"`
}

type Account struct {
	*Model
	Name string `po:"name"`
}

type Audit struct {
	Model `po:"model,jsonb"`
	Note  string `po:"note"`
}

func show(t reflect.Type) {
	table, err := schema.Parse(t)
	if err != nil {
		fmt.Printf("%s: %v\n", t.Name(), err)
		return
	}
	fmt.Printf("%s:", t.Name())
	for _, c := range table.Columns {
		fmt.Printf(" %s", c.Name)
	}
	fmt.Println()
}

func main() {
	show(reflect.TypeFor[User]())
	show(reflect.TypeFor[Account]())
	show(reflect.TypeFor[Audit]())
}
```

```text
User: id created_at email
Account: embed Model by value, not as a pointer: its columns are read and written through it
Audit: model note
```

Look at the results.

- `User` gets `Model`'s two columns first, then its own.
- `Account` embeds a pointer, and that's an error. An insert reads every column
  through that pointer, and a nil one would panic.
- `Audit` tags its embedded field, so the tag wins: `Model` is one `jsonb` column
  called `model`.

Reading and writing need nothing extra. `FieldByName("ID")` already finds a
promoted field, which you saw in course 08.

For many releases the parser simply skipped embedded fields. A model built on a
shared base struct lost every base column, and nothing said so: the table was
created, just without them. **Refusing a case loudly is better than guessing at
it quietly.**

## What have we built?

Let's take a step back. Each step above is one piece of the ORM's tag interpreter.

| Piece | Job |
|---|---|
| `splitTag` | splits the tag on commas at depth zero |
| `ParseTag` | takes the first part as the name, then reads each option as a flag, `key(value)` or `key:value`, colon first |
| `IsColumnTag` | decides whether the field is a column at all: `-` and relationships aren't |
| `FieldMeta` | the facts that come from the Go type: name, nullability, inferred SQL type |
| `BuildColumn` | merges the parsed tag with the `FieldMeta` into a column |

And the flow looks like this:

**`po:"price,numeric(10,2)"` → `splitTag` → `ParseTag` → `*TagOptions` + `FieldMeta` → `BuildColumn` → `ColumnMetadata`**

The real interpreter lives in pebble's `pkg/schema/tags.go`, and its opening
comment explains why it's one file:

```go
// This file holds the single interpretation of a `po:` struct tag, shared by
// the reflection parser (pkg/schema/parser.go) and the AST loader
// (pkg/loader/loader.go). Both extract Go-type facts differently — one via
// reflect, one from the AST — but funnel them through FieldMeta and the
// functions here so a tag means exactly one thing regardless of entry point.
```

Two things read your tags. At runtime, reflection reads them (course 08). When
you run `pebble generate`, `go/ast` reads them from your source files, which
don't even need to compile (course 14).

Two implementations of one grammar will drift, and these did. For several
versions the AST path silently dropped `index`, `enum(...)` and `generated(...)`,
so the CLI generated migrations with no indexes at all.

The fix was to give the tag exactly one interpretation, and let the two paths
differ only in how they gather the Go-type facts:

```go
type FieldMeta struct {
	GoField      string // Go struct field name
	TypeName     string // base Go type name (pointer/slice deref'd), for enum type naming
	Nullable     bool   // Go type is a pointer or a sql.Null* type
	InferredType string // PostgreSQL type inferred from the Go type ("" if unknown)
	IsJSONBHint  bool   // Go type implies JSONB (e.g. map[string]any)
	Position     int
}
```

`BuildColumn(opts, fm)` then makes every decision you saw in step 4. It starts
like this:

```go
// SQL type: explicit tag type wins, then Go-type inference, then text.
if sqlType := opts.GetSQLType(); sqlType != "" {
	column.SQLType = sqlType
} else if fm.InferredType != "" {
	column.SQLType = fm.InferredType
} else {
	column.SQLType = "text"
}

// The tag decides the column's nullability. A pointer or sql.Null* field
// only says nil can mean "not set", which INSERT turns into the default.
column.Nullable = !opts.Has("notNull") && !opts.Has("primaryKey")
column.GoNullable = fm.Nullable
```

And `ParseTag` reads options with the same rule you found in step 3:

```go
switch {
case colonIdx != -1 && (parenIdx == -1 || colonIdx < parenIdx):
	// Colon format key:value. The value may itself contain parens,
	// e.g. fk:users(id) — so a colon before the paren wins.
	opts.Options[opt[:colonIdx]] = opt[colonIdx+1:]
case parenIdx != -1:
	// Parenthesised format key(value), e.g. varchar(255), default(NOW()).
	if !strings.HasSuffix(opt, ")") {
		return nil, fmt.Errorf("invalid option format: %s", opt)
	}
	opts.Options[opt[:parenIdx]] = opt[parenIdx+1 : len(opt)-1]
default:
	// Boolean option.
	opts.Options[opt] = ""
}
```

A test in `pkg/loader` runs both paths over the same models and asserts they
produce identical metadata, so they can't quietly drift apart again.

One important thing to remember: a tag describes the column, not what Go can put
in it.

Course 02 showed that every Go type has a zero value. The ORM leaves a zero field
out of an `INSERT` when its column has a default, so the database fills it in.
That's what you want for an `ID` or a `created_at`. For a `bool` with
`default(true)`, it means you can never store `false`:

```go
type Member struct {
	ID       int64 `po:"id,primaryKey,bigserial"`
	IsActive bool  `po:"is_active,notNull,default(true)"`
}

func main() {
	table, _ := schema.Parse(reflect.TypeFor[Member]())
	err := schema.CheckZeroDefaults(map[string]*schema.TableMetadata{table.Name: table})
	fmt.Println(err)
}
```

```text
these columns can't store their Go zero value, because INSERT leaves a zero field out and the default is stored instead; make each field a pointer:
  member.is_active (field IsActive, default true)
```

`pebble generate` and `pebble diff` run this check and refuse to continue. With a
`*bool`, `nil` means "use the default" and `false` means `false`.

## Build something

Write the parser this course has been circling:

```go
type Tag struct {
	Name    string
	Options map[string]string
}

func ParseTag(tag string) (*Tag, error)
```

The rules: split at depth zero, colon before paren, the first part is the column
name. Reject an empty name and an option with an unclosed paren.

Write these table cases **before** the parser:

| tag | why it's there |
|---|---|
| `id,primaryKey` | the easy one |
| `price,numeric(10,2)` | a comma inside parens |
| `status,enum(a,b,c)` | a value list |
| `org_id,fk:orgs(id),onDelete:CASCADE` | colon before paren, twice |
| `created_at,default(NOW())` | nested parens |
| `-,hasMany,foreignKey(user_id)` | a relationship field |

Then add the error cases (`""`, `",primaryKey"`, `"id,varchar(320"`) and a fuzz
test in course 09's shape: *if it didn't return an error, the column name must
not be empty.*

```bash
go test ./...
go test -fuzz=FuzzParseTag -fuzztime=30s
```

<details>
<summary>Compare with yours</summary>

```go
func ParseTag(tag string) (*Tag, error) {
	parts := splitTag(tag)
	if parts[0] == "" {
		return nil, fmt.Errorf("tag %q: empty column name", tag)
	}
	t := &Tag{Name: parts[0], Options: map[string]string{}}
	for _, opt := range parts[1:] {
		if opt == "" {
			continue
		}
		paren := strings.Index(opt, "(")
		colon := strings.Index(opt, ":")
		switch {
		case colon != -1 && (paren == -1 || colon < paren):
			t.Options[opt[:colon]] = opt[colon+1:]
		case paren != -1:
			if !strings.HasSuffix(opt, ")") {
				return nil, fmt.Errorf("tag %q: option %q is missing a closing paren", tag, opt)
			}
			t.Options[opt[:paren]] = opt[paren+1 : len(opt)-1]
		default:
			t.Options[opt] = ""
		}
	}
	return t, nil
}

func FuzzParseTag(f *testing.F) {
	f.Add("id,primaryKey")
	f.Add("price,numeric(10,2)")
	f.Add("org_id,fk:orgs(id),onDelete:CASCADE")
	f.Fuzz(func(t *testing.T, tag string) {
		got, err := ParseTag(tag)
		if err == nil && got.Name == "" {
			t.Errorf("ParseTag(%q): no error and no column name", tag)
		}
	})
}
```

Let's run it:

```text
$ go test ./...
ok  	m	0.221s
$ go test -fuzz=FuzzParseTag -fuzztime=30s
...
fuzz: elapsed: 30s, execs: 9154954 (247052/sec), new interesting: 268 (total: 271)
fuzz: elapsed: 31s, execs: 9154954 (0/sec), new interesting: 268 (total: 271)
PASS
ok  	m	31.278s
```

Let's understand what's happening:

- `Options` is a `map[string]string`, and a bare flag maps to `""`. **So asking
  "is `primaryKey` set?" is a comma-ok lookup, not a search.** That's course 02's
  difference between "missing" and "present but empty", doing real work.
  Keeping flags in a separate `[]string` would force every caller to know which
  kind each option is.
- The `opt == ""` skip handles a trailing or doubled comma. `"id,"` is sloppy,
  not wrong, and rejecting it buys nothing.
- Errors carry the whole tag, not just the option. The message fires far from the
  struct it came from, so `tag "price,numeric(10,2"` is the difference between
  finding the field and searching for it. The real ORM gets the same effect by
  wrapping the error with the field name.
- The fuzzer ran about nine million inputs in thirty seconds and found nothing.
  That's the outcome you want. It earns its place for the same reason as in
  course 09: this parser takes whatever a developer typed.

Notice what the fuzz invariant can't see: `"id,foo)bar,notNull"` parses without
an error. If you chose to reject a negative depth in step 2, add that input as a
table case.

</details>

## A tag is just a string

When you first see `po:"org_id,fk:orgs(id),onDelete:CASCADE"`, it can look like
the ORM understands it by magic.

But we built it one step at a time. We split on commas and watched two options
shatter. We counted parentheses, found the hole in the counter, and picked the
rule that keeps a foreign key whole. Then we merged the tag with the Go type and
walked into embedded structs.

That's all a schema is: every field's tag, read once and merged with its type.

Before moving on, break your parser on purpose. Put the paren check before the
colon check, and watch the `fk:orgs(id)` case fail:

```text
--- FAIL: TestParseTag/org_id,fk:orgs(id),onDelete:CASCADE (0.00s)
    tags_test.go:28: got "org_id" map[fk:orgs:id onDelete:CASCADE], want "org_id" map[fk:orgs(id) onDelete:CASCADE]
```

A test you've seen fail is one you can trust.

## Next

The registry. Your parser now runs on every field of every model, and it isn't
cheap. Course 11 makes sure it runs **once per model**: a map keyed by
`reflect.Type`, behind the `sync.RWMutex` from course 07.
