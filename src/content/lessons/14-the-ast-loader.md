---
title: "The AST loader"
part: orm
order: 14
summary: "Read struct tags out of source files with go/ast — no compilation required."
topics:
  - go/ast
  - go/parser
  - file walking
minutes: 60
draft: false
---

Imagine you're halfway through a refactor.

One model has a field whose type you haven't written yet. Another file imports a
package you're about to create. Nothing compiles, and that's fine, because
you're not done.

Then you run `pebble generate` to see what migration your changes would need.

It has to work. But everything we've built so far reads tags through reflection
(course 08), and reflection needs a `reflect.Type`. A type only exists once the
code compiles.

So how does a tool read your structs when your structs don't build?

By the end of this course, you'll have a second reader for the same tags, one
that works on source text, and a test that keeps the two readers in agreement.

## Understanding the problem

Here's a model file in the middle of that refactor:

```go
package models

import "nonexistent/package/that/does/not/exist"

// table_name: users
type User struct {
	ID    string `po:"id,primaryKey,uuid"`
	Email string `po:"email,varchar(320),unique"`
	Owner undefinedType
}

func (u User) Broken() {
	return "this is not even valid Go semantics"
}
```

It has a missing import, an undefined type, and a function that returns a value
from a signature with no return value.

Let's try to build it.

The compiler stops at the first line: that import path isn't in the standard
library or in any module. Remove the import and it moves on to the next two
problems:

```text
models/models.go:8:8: undefined: undefinedType
models/models.go:12:9: too many return values
	have (string)
	want ()
```

Why?

Building means type-checking, and type-checking needs every name resolved. Until
the file is correct Go, there is no `User` type for reflection to look at.

There's a second problem too, and it doesn't go away when the code is fixed. The
`pebble` binary was compiled months ago. It can't import a package you wrote this
morning, so reflection can never see your models from inside the CLI.

We could ask users to fix their code before generating. We could even generate a
small program that imports their models, compile it, and run it. Both still need
the models to compile, which is exactly what we can't count on.

What we need is a way to read the structure of the file without compiling it.

And that's where `go/parser` comes in.

## Parsing without compiling

The standard library can parse Go source into a tree, the same tree `gofmt` and
`go vet` work on. It's called the **AST**, the abstract syntax tree: one node per
declaration, type, field and expression in the file.

Let's parse that broken file:

```go
fset := token.NewFileSet()
node, err := parser.ParseFile(fset, "models/models.go", nil, parser.ParseComments)
fmt.Println("parse error:", err)
fmt.Println("package name:", node.Name.Name)
```

Three things in that file stopped the compiler. **Does this parse?**

```text
parse error: <nil>
package name: models
```

Yes, with no error at all.

Why?

`go/parser` only checks **syntax**: are these tokens arranged as grammatical Go?
It doesn't resolve imports, look up `undefinedType`, or check a single return
statement. Type checking lives in another package, `go/types`, and we're not
going to use it.

**Syntactically valid is a much lower bar than compilable, and it's all you need
to find a struct and read its tags.**

## Walking to the tags

The structs are a few levels down the tree. Let's go and get them.

### Step 1: Find the struct declarations

A file is a list of declarations. A `type` declaration is an `*ast.GenDecl` with
`Tok == token.TYPE`. Each of its specs is an `*ast.TypeSpec`, and the ones we
care about have an `*ast.StructType` as their type:

```go
for _, d := range node.Decls {
	gd, ok := d.(*ast.GenDecl)
	if !ok || gd.Tok != token.TYPE {
		continue
	}
	for _, spec := range gd.Specs {
		ts := spec.(*ast.TypeSpec)
		st, ok := ts.Type.(*ast.StructType)
		if !ok {
			continue
		}
		fmt.Printf("struct %s, doc=%q\n", ts.Name.Name, strings.TrimSpace(gd.Doc.Text()))
		for _, f := range st.Fields.List {
			raw := ""
			if f.Tag != nil {
				raw = f.Tag.Value
			}
			fmt.Printf("  %-6s raw=%s\n", f.Names[0].Name, raw)
		}
	}
}
```

Let's run it.

```text
struct User, doc="table_name: users"
  ID     raw=`po:"id,primaryKey,uuid"`
  Email  raw=`po:"email,varchar(320),unique"`
  Owner  raw=
```

Look at the results. We found the struct, its doc comment and every field's tag,
from a file that doesn't compile.

Let's understand what's happening:

- Each `.(type)` assertion steps one level down and skips anything that isn't
  what we want. It's course 05's type assertions, applied to a tree.
- `gd.Doc` is the comment above the declaration. That's where `// table_name:`
  and the other table-level directives live, and it's only filled in because we
  passed `parser.ParseComments`.
- `f.Tag` is nil for a field with no tag, like `Owner`.
- `f.Names` is a slice, because `A, B string` is one field with two names.

That last point is about to matter.

### Step 2: Handle embedded fields

Models often share columns through an embedded struct. Let's add one:

```go
// table_name: users
type User struct {
	Timestamps
	ID    string `po:"id,primaryKey,uuid"`
}
```

Same walker. **Does it still work?**

```text
struct User, doc="table_name: users"
panic: runtime error: index out of range [0] with length 0
```

No.

Why?

An embedded field has no name of its own, so `f.Names` is empty and
`f.Names[0]` panics. Guarding the index stops the panic, but then we have a bigger
problem: the AST only shows us the word `Timestamps`. Its fields are somewhere
else, maybe in another file.

Reflection never had this problem. It sees an embedded struct's fields however it
was declared. The AST has to go and find the declaration.

So the real loader parses **every** file before it builds any table, and keeps
the struct declarations in a map per directory, which is per package:

```go
// Parse every file first: an embedded struct may be declared in another
// file of the same package (directory).
fset := token.NewFileSet()
nodes := make([]*ast.File, len(filesToParse))
pkgs := map[string]map[string]*structDecl{}
for i, file := range filesToParse {
	node, err := parser.ParseFile(fset, file, nil, parser.ParseComments)
	// ...
	dir := filepath.Dir(file)
	// ...
	for name, st := range structTypes(node) {
		pkgs[dir][name] = &structDecl{st: st, imports: imports}
	}
}
```

Then `flattenFields` replaces each untagged embedded field with the fields of the
struct it names, recursively, in declaration order. Let's give it two files in
one directory:

```go
// base.go
type Timestamps struct {
	CreatedAt time.Time `po:"created_at,timestamptz,notNull"`
	UpdatedAt time.Time `po:"updated_at,timestamptz,notNull"`
}

// user.go
// table_name: users
type User struct {
	ID    string `po:"id,primaryKey,uuid"`
	Email string `po:"email,varchar(320),unique"`
	Timestamps
}
```

And run the real loader over that directory, printing each table it registers:

```go
n, err := loader.LoadModelsFromPath(os.Args[1], func(t *schema.TableMetadata) error {
	fmt.Printf("table %q\n", t.Name)
	for _, c := range t.Columns {
		fmt.Printf("  %-11s %s\n", c.Name, c.SQLType)
	}
	return nil
})
fmt.Println("registered:", n, "error:", err)
```

```text
table "users"
  id          uuid
  email       varchar(320)
  created_at  timestamptz
  updated_at  timestamptz
registered: 1 error: <nil>
```

The columns from the other file are there, and `Timestamps` itself isn't
registered as a table, because it's embedded in another struct.

An embed from another package would mean loading that package too:

```go
import "example.com/app/base"

// table_name: posts
type Post struct {
	ID int64 `po:"id,primaryKey,bigint"`
	base.Model
}
```

The loader stops instead:

```text
registered: 0 error: failed to load models from testdata/foreign/post.go: struct Post embeds base.Model from another package; pebble generate reads source and cannot see its columns, so declare it in this package
```

**When the source can't show you something, fail loudly. Silently losing the
columns would be far worse.**

## What is in `f.Tag.Value`?

We have the raw tag. Now we need the `po` part of it. Let's compare with what
reflection sees, on a slightly unusual struct:

```go
type Odd struct {
	A string `po:"a,primaryKey"`
	B string "po:\"b,varchar(10)\""
}
```

Field `B` is legal Go. A struct tag may be *any* string literal, and `gofmt`
leaves it alone.

Here's reflection, which is the ground truth:

```go
fmt.Println("reflection:")
t := reflect.TypeFor[Odd]()
for f := range t.Fields() {
	fmt.Printf("  %s -> po=%q\n", f.Name, f.Tag.Get("po"))
}
```

```text
reflection:
  A -> po="a,primaryKey"
  B -> po="b,varchar(10)"
```

And here's the obvious AST version. The tag in the walker's output was wrapped in
backticks, so let's strip them and hand the rest to `reflect.StructTag`, the
standard library's own tag parser:

```go
fmt.Println("AST, strings.Trim(raw, \"`\"):")
for _, f := range st.Fields.List {
	tag := reflect.StructTag(strings.Trim(f.Tag.Value, "`"))
	fmt.Printf("  %s -> po=%q\n", f.Names[0].Name, tag.Get("po"))
}
```

**What does the AST see for `B`?**

```text
AST, strings.Trim(raw, "`"):
  A -> po="a,primaryKey"
  B -> po=""
```

Nothing.

Why? Let's print the raw values, `f.Tag.Value` as it is:

```text
AST, raw literal:
  A -> `po:"a,primaryKey"`
  B -> "po:\"b,varchar(10)\""
```

`f.Tag.Value` is the **source literal, delimiters included**. For `A` that means
backticks. For `B` it means double quotes and backslash escapes, and trimming
backticks does nothing to those.

That one field matters more than it looks. A tag the loader can't read is a
column that doesn't exist, so `b` would be missing from every migration while the
running app used it normally.

We could add a second rule for double quotes, and then handle the escapes
ourselves. But Go already has a function that understands every string literal
form, `strconv.Unquote`:

```go
fmt.Println("AST, strconv.Unquote(raw):")
for _, f := range st.Fields.List {
	s, _ := strconv.Unquote(f.Tag.Value)
	fmt.Printf("  %s -> po=%q\n", f.Names[0].Name, reflect.StructTag(s).Get("po"))
}
```

```text
AST, strconv.Unquote(raw):
  A -> po="a,primaryKey"
  B -> po="b,varchar(10)"
```

Now both readers agree.

The real loader does exactly this in `unquoteTag`:

```go
func unquoteTag(lit string) string {
	if unquoted, err := strconv.Unquote(lit); err == nil {
		return unquoted
	}
	return strings.Trim(lit, "`")
}
```

Here's the real loader on the `Odd` struct, with the same printing program as
before:

```text
table "odd"
  a           text
  b           varchar(10)
registered: 1 error: <nil>
```

Both columns. It wasn't always so: pebble's loader used to trim backticks, and
`b` silently vanished from generated migrations. Nobody writes tags that way on
purpose, which is exactly why the bug survived. **A struct tag is a string
literal, so read it with the function that reads string literals.**

## What the AST can't know

Reflection gives you a `reflect.Type`: identity, kind, underlying type, the lot.
The AST gives you **names**. Sometimes a name tells you the type, and sometimes
it doesn't.

The loader needs to know whether a field's Go type can hold "nothing": a pointer,
or a `database/sql` type like `sql.NullString`. A pointer is visible in the
syntax. A `sql.NullString` is just a qualified name, so the obvious check looks
at the name:

```go
func astNullable(expr ast.Expr) bool {
	switch t := expr.(type) {
	case *ast.StarExpr:
		return true
	case *ast.SelectorExpr:
		if x, ok := t.X.(*ast.Ident); ok && x.Name == "sql" && strings.HasPrefix(t.Sel.Name, "Null") {
			return true
		}
	}
	return false
}
```

Now let's import the same package twice, once under an alias:

```go
import (
	"database/sql"
	stdsql "database/sql"
)

type T struct {
	A sql.NullString
	B stdsql.NullString
	C *string
}
```

`A` and `B` are the identical type. **What does `astNullable` say?**

```text
A  nullable=true
B  nullable=false
C  nullable=true
```

It says they're different.

Why?

The function matched the *qualifier*, the word before the dot, not the package.
`stdsql` isn't `sql`, so the check fails.

We could add `stdsql` to the check. And `dbsql`. And whatever the next team calls
it. How many aliases are there?

The parser already knows the answer. `node.Imports` lists every import in the
file with its path and its local name:

```go
for _, imp := range node.Imports {
	name := "(none)"
	if imp.Name != nil {
		name = imp.Name.Name
	}
	fmt.Printf("import %s, local name %s\n", imp.Path.Value, name)
}
```

```text
import "database/sql", local name (none)
import "database/sql", local name stdsql
```

So instead of matching a name, build the set of names `database/sql` is reachable
under, per file, and check the qualifier against that. Here's the real loader:

```go
func astNullable(expr ast.Expr, imports sqlImports) bool {
	switch t := expr.(type) {
	case *ast.StarExpr:
		return true
	case *ast.Ident:
		return imports.dot && sqlNullTypes[t.Name]
	case *ast.SelectorExpr:
		x, ok := t.X.(*ast.Ident)
		if !ok || !strings.HasPrefix(t.Sel.Name, "Null") {
			return false
		}
		if len(imports.qualifiers) == 0 {
			return x.Name == "sql"
		}
		return imports.qualifiers[x.Name]
	}
	return false
}
```

Let's understand what's happening:

- `sqlImports` comes from `sqlPkgImports`, which walks `node.Imports` and records
  every local name for `database/sql`, plus whether it was dot-imported. A blank
  import (`_`) adds nothing, because it puts no names in scope.
- A qualified name only has to start with `Null`. The qualifier already proves
  the package.
- A dot-imported `NullString` arrives as a bare identifier, so that path checks
  the exact eight names in `sqlNullTypes`. A prefix check there would also match
  a user's own `Nullish` type.

Here's the real loader on the same struct, with `po` tags added and a plain
`string` field `D` for contrast:

```text
a  GoNullable=true
b  GoNullable=true
c  GoNullable=true
d  GoNullable=false
```

Look at the results. `a` and `b` agree now.

Does it matter? This fact feeds pebble's zero-default check. A plain `bool` with
`default(true)` can never store `false`, because INSERT leaves a zero field out
and the default wins. So `pebble generate` refuses that model:

```text
these columns can't store their Go zero value, because INSERT leaves a zero field out and the default is stored instead; make each field a pointer:
  settings.notify (field Notify, default true)
```

A `stdsql.NullBool` field with the same default is fine, because it can say
"set to false". The real loader sees that and generates the table:

```sql
CREATE TABLE IF NOT EXISTS settings (
    id bigint NOT NULL PRIMARY KEY,
    notify boolean DEFAULT true
);
```

With the name-matching version, that correct model would have been rejected.

**The AST tells you what a thing is called. When you need to know what it is,
find the declaration that gives the name its meaning.**

## What have we built?

Let's take a step back. We now have a second reader for the same tags.

| Piece | Job |
|---|---|
| `parser.ParseFile(..., parser.ParseComments)` | turns source into a tree, no compiling |
| the `GenDecl` → `TypeSpec` → `StructType` walk | finds every struct and its doc comment |
| a map of structs per directory | resolves embedded structs from other files |
| `strconv.Unquote` | reads a tag whatever literal form it uses |
| `node.Imports` | turns a qualifier back into a package |

And the flow looks like this:

**`*.go` files → `parser.ParseFile` → `*ast.File` → struct fields → `unquoteTag` → `schema.ParseTag` → `schema.BuildColumn` → `*TableMetadata` → `register`**

Here's the real entry point from pebble's `pkg/loader`:

```go
func LoadModelsFromPath(path string, register func(*schema.TableMetadata) error) (int, error)
```

It takes a file or a directory, and calls `register` once per table. The CLI
passes `registry.RegisterMetadata`; a test can pass a function that collects the
tables into a slice.

## Two readers, one grammar

Now we have reflection reading tags at runtime and `go/ast` reading them in the
CLI. That's two implementations of one set of rules, and two implementations
drift.

They did, as course 10 told. For several releases the AST path silently dropped
`index`, `enum(...)` and `generated(...)`, so the CLI generated migrations with
no indexes at all.

The fix was to give the tag exactly one interpretation, and let the two paths
differ only in how they gather facts about the Go type:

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

Reflection fills that in from a `reflect.StructField`. The AST fills it in from
an `ast.Expr`, with `astTypeName`, `astNullable` and `astInferPGType`. Then both
call the same `schema.BuildColumn`:

```go
fm := schema.FieldMeta{
	GoField:      fieldName.Name,
	TypeName:     astTypeName(field.Type),
	Nullable:     astNullable(field.Type, field.imports),
	InferredType: astInferPGType(field.Type),
	Position:     position,
}
column := schema.BuildColumn(opts, fm)
```

**Adding a tag option means editing one function, and both readers get it.**

## The test that keeps them honest

Course 09 promised a test would save you here. It runs both readers over the same
model and asserts the output is identical. The AST side reads this source:

```go
const paritySource = `package models

import "uuid"

type MemRole string

// table_name: memberships
type Membership struct {
	ID        int64   ` + "`po:\"id,primaryKey,identityAlways\"`" + `
	OrgID     int     ` + "`po:\"org_id,integer,notNull,fk:orgs(id),onDelete:CASCADE,index\"`" + `
	Email     string  ` + "`po:\"email,varchar(320),unique,notNull\"`" + `
	// ...
}
`
```

The test writes it to a `t.TempDir()` (course 09), runs `LoadModelsFromPath` over
it, registers the same struct declared normally in the test file through the
reflection registry, and compares columns, keys, indexes, constraints and enums.

What makes it valuable is that it checks the two paths **against each other**,
not against a hand-written expectation. Nobody keeps a list of what the metadata
should be. Add a tag option to one path and the test fails until the other agrees.

But look at how `paritySource` builds its tags: string concatenation, producing
**backticks every time**. And it never imports `database/sql`, aliased or not.

So it could never have caught the two bugs in this course. The double-quoted tag
and the aliased import both lived in the gap between "the paths agree on this
model" and "the paths agree on all valid Go".

That's why pebble now has `tag_literal_parity_test.go` beside it, with one model
per case: a double-quoted tag, a struct whose tags are *all* double-quoted, an
aliased `database/sql`, a dot import, a dot import next to a user's own
`NullString`-like type, and a blank import. Each still compares the AST against
reflection.

**A parity test proves the paths agree on the inputs you gave it. When you find a
bug, add its input.**

One important thing to remember: the AST works from names, so a few things stay
out of its reach. An embed from another package is an error, as we saw. A field
whose type is named `UUID` infers SQL `uuid` on both paths precisely because
matching the name is all the AST can do. And an outer field with the same Go name
as an embedded one isn't detected on either path. When the loader can't know, it
either fails loudly or matches reflection's behaviour exactly; it never guesses
differently.

## Build something

Write the loader's core:

```go
func LoadModels(path string) ([]*TableMetadata, error)
```

Parse every `.go` file under `path` with `parser.ParseComments`, find each struct,
read its `po` tags, read its `// table_name:` doc comment, and return metadata in
the same shape course 10's parser produces.

Use `strconv.Unquote` on `f.Tag.Value`, not `strings.Trim`.

Then write the parity test, because it's the point of the exercise:

1. Build a source string with a model in it. Write it to `t.TempDir()`.
2. Run your AST loader over the file.
3. Register the **same struct**, declared normally in your test file, through
   course 11's reflection registry.
4. Assert the two sets of metadata are equal.

Then make it fail on purpose: add a tag option to one path only. And add one
model with a double-quoted tag, so you know the test covers it.

```bash
go test -race ./...
```

<details>
<summary>Compare with yours</summary>

```go
func tagValue(f *ast.Field) string {
	if f.Tag == nil {
		return ""
	}
	unquoted, err := strconv.Unquote(f.Tag.Value)
	if err != nil {
		return strings.Trim(f.Tag.Value, "`") // malformed literal; do what we can
	}
	return reflect.StructTag(unquoted).Get("po")
}
```

**`reflect.StructTag` works on a string from the AST.** The type is just a string
with a `Get` method, so you can use the standard library's own tag parser on text
that never came from a real struct. There's no reason to write a second one.

**The `Unquote` error falls back rather than failing.** A tag literal that won't
unquote is a syntax error the compiler will report far better than you can, and
refusing to generate a migration over it is worse than generating one. Pebble's
`unquoteTag` makes the same choice.

Two things about comparing metadata in the parity test:

**Compare field by field, not with `reflect.DeepEqual` on the whole struct.**
`TableMetadata` carries a `GoType reflect.Type` that the AST path can't possibly
fill in, so `DeepEqual` fails for a reason that isn't a bug. Clear the fields
only one path can know, then compare the rest. Pebble's `assertColumnsEqual` sets
`GoType` to nil on both sides and then uses `DeepEqual` per column.

**Sort before comparing anything that might come from a map.** Map iteration
order isn't fixed (course 02). A parity test that fails one run in twenty teaches
people to re-run it.

</details>

## The AST isn't magic

When you first see `*ast.GenDecl`, `*ast.TypeSpec` and `*ast.SelectorExpr`, the
`go/ast` package can look like compiler internals.

But we got there one small step at a time. We tried to compile, and saw why a CLI
can't. We parsed instead, walked three levels down to the fields, and found the
embedded structs. We read tags with `strconv.Unquote`, turned qualifiers back into
packages with `node.Imports`, and pinned the two readers together with a test.

That's all the loader is.

Before moving on, break it. Write a tag in double quotes, alias `database/sql`,
embed a struct from another file, then from another package. Watch what your
loader does with each, and what pebble's does.

## Next

The last course. Metadata from either reader, a live database, and the question
the whole ORM has been building toward: what's the difference between them, and
what SQL closes it? Introspect, diff, plan, generate.
