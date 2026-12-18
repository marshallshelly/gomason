---
title: "The query builder"
part: orm
order: 12
summary: "Write Select[T] with a fluent API, and make it testable by separating SQL from execution."
topics:
  - generics
  - fluent APIs
  - method chaining
  - SQL placeholders
minutes: 70
draft: false
---

Imagine you've finished the registry.

Give it a model and it hands back the table name and the columns (course 11).
You also have the generic shape from course 06: `Select[User](db)` that returns
something typed.

Now you want them to meet. You want to write `Select[User](r).Limit(10)` and get
SQL out of it.

But here's the question. How do you test a query builder without starting a
database every time you run the tests?

By the end of this course, you'll have a builder whose every test runs in
microseconds, and you'll have met the two bugs that shipped in the real one: a
numbering bug, and a search box that could read every row in a table.

## Step 1: A query that builds itself

Let's start with the smallest builder that does something. It uses course 11's
registry to find the table and its columns:

```go
type SelectQuery[T any] struct {
	table   string
	columns []string
	limit   int
}

func Select[T any](r *Registry) *SelectQuery[T] {
	meta, _ := r.GetOrRegister(*new(T))
	return &SelectQuery[T]{table: meta.Name, columns: meta.Columns}
}

func (q *SelectQuery[T]) Limit(n int) *SelectQuery[T] {
	q.limit = n
	return q
}

func (q *SelectQuery[T]) ToSQL() (string, []any, error) {
	sql := "SELECT " + strings.Join(q.columns, ", ") + " FROM " + q.table
	if q.limit > 0 {
		sql += fmt.Sprintf(" LIMIT %d", q.limit)
	}
	return sql, nil, nil
}
```

Let's run it:

```go
sql, _, _ := Select[User](r).Limit(10).ToSQL()
fmt.Println(sql)
```

```text
SELECT id, email FROM user LIMIT 10
```

Look at the results. One line of Go, one line of SQL, and no database anywhere.

Let's understand what's happening:

- `Select[T any]` is a package function. `r` tells Go nothing about which model
  you want, so you always name it: `Select[User]` (course 06).
- `Limit` has a pointer receiver and returns `q`, so each call in the chain adds
  to the same query instead of changing a copy (course 03).
- The columns come from the registry, so building a query costs a map lookup,
  not a walk over struct tags (course 11).
- `ToSQL` returns `(string, []any, error)`: the SQL, the values for its
  placeholders, and anything that went wrong.

That last signature is the decision this whole course rests on. There's no
`ctx`, no connection, and nothing to mock.

**Building the SQL is a separate step from running it.**

Keep an eye on that `FROM user`, though. We'll come back to it.

## Understanding the problem

A real query needs conditions, and conditions need values.

We never paste a value into the SQL text. We write a **placeholder**, `$1`, and
pass the value next to the SQL. Postgres puts the two together.

Here's a helper that builds conditions and numbers their placeholders:

```go
func buildConditions(conds []Condition) (string, []any) {
	var parts []string
	var args []any
	for i, c := range conds {
		parts = append(parts, fmt.Sprintf("%s %s $%d", c.Column, c.Op, i+1))
		args = append(args, c.Value)
	}
	return strings.Join(parts, " AND "), args
}
```

Let's use it twice, once for `WHERE` and once for `HAVING`:

```go
whereSQL, whereArgs := buildConditions([]Condition{{"age", ">", 18}})
havingSQL, havingArgs := buildConditions([]Condition{{"COUNT(*)", ">", 1}})

sql := "SELECT role, COUNT(*) FROM emp WHERE " + whereSQL +
	" GROUP BY role HAVING " + havingSQL
args := append(whereArgs, havingArgs...)

fmt.Println(sql)
fmt.Println("args:", args)
```

**Predict the SQL. Will Postgres accept it?**

```text
SELECT role, COUNT(*) FROM emp WHERE age > $1 GROUP BY role HAVING COUNT(*) > $1
args: [18 1]
```

Look at the two placeholders. Both are `$1`.

Send that to Postgres through pgx and it never runs. pgx asks the server how
many parameters the statement has, gets one, and compares that with the two
arguments you passed:

```text
expected 1 arguments, got 2
```

Why?

Each call to `buildConditions` starts counting at 1. It has no idea that another
clause already used `$1`.

Notice how quietly this fails. It's not a syntax error, and the message says
nothing about `HAVING`. It only appears when a query has two clauses with
values, so every test with a single `WHERE` passes.

That's exactly why it shipped. The real ORM had this bug for several releases
before v1.17.4 fixed it.

We could start `HAVING` at 2. That works until the `WHERE` has two conditions.
We could count by hand in every builder. How many clauses can hold a value?
Joins, `WHERE`, `HAVING`, subqueries.

That isn't a scalable solution.

The number can't belong to one clause. It has to flow through the whole
statement.

## Step 2: Thread the number through

Let's tell the helper where to start, and number each placeholder from the
arguments it has bound so far:

```go
func buildConditionsFrom(conds []Condition, start int) (string, []any) {
	var parts []string
	var args []any
	for _, c := range conds {
		args = append(args, c.Value)
		parts = append(parts, fmt.Sprintf("%s %s $%d", c.Column, c.Op, start+len(args)-1))
	}
	return strings.Join(parts, " AND "), args
}
```

Then advance after each clause:

```go
paramNum := 1

whereSQL, whereArgs := buildConditionsFrom(where, paramNum)
paramNum += len(whereArgs)

havingSQL, havingArgs := buildConditionsFrom(having, paramNum)
paramNum += len(havingArgs)
```

```text
SELECT role, COUNT(*) FROM emp WHERE age > $1 GROUP BY role HAVING COUNT(*) > $2
args: [18 1]
```

Look at the results. `$1` for the age, `$2` for the count, and two arguments to
match.

Two rules come out of this, and both are easy to get wrong.

First, **advance by the number of arguments, not the number of conditions.**
They're usually the same. But `IS NULL` is one condition and binds nothing. An
empty `IN` list becomes `FALSE` and binds nothing either. Count arguments.

Second, the order of clauses is the order of parameters. The number has to flow
in the order the placeholders appear in the finished string: joins, then
`WHERE`, then `HAVING`.

Get the order wrong and the SQL is valid, the count is right, and the values are
bound to the wrong columns. Nothing errors at all, which makes it the worst
failure in this course.

## Step 3: Renumber the fragments you didn't write

Some clauses arrive as raw SQL that already has placeholders in it. A join
condition is the usual one:

```go
q.InnerJoin("orders", "orders.user_id = users.id AND orders.total > $1", 100)
```

That `$1` was written for the fragment on its own, not for the finished
statement. If the fragment lands after two other parameters, it has to become
`$3`.

Your turn: write `shiftPlaceholders(sql string, offset int) string`, which adds
`offset` to every `$n` in a string. Then test it: `a > $1 AND b < $2` shifted by
2 must become `a > $3 AND b < $4`.

The trap is in the obvious version. Here it is:

```go
func shiftLoop(sql string, offset int) string {
	for i := 1; i <= 10; i++ {
		sql = strings.ReplaceAll(sql, "$"+strconv.Itoa(i), "$"+strconv.Itoa(i+offset))
	}
	return sql
}
```

**Predict what it does to `a > $1 AND b < $2` shifted by 2.** It isn't `$3`
and `$4`.

<details>
<summary>Compare with yours</summary>

Here's the version the ORM ships:

```go
var placeholderRe = regexp.MustCompile(`\$(\d+)`)

func shiftPlaceholders(sql string, offset int) string {
	if offset == 0 {
		return sql
	}
	return placeholderRe.ReplaceAllStringFunc(sql, func(m string) string {
		n, _ := strconv.Atoi(m[1:])
		return "$" + strconv.Itoa(n+offset)
	})
}
```

Let's run both on two fragments:

```text
a > $1 AND b < $2  regex: a > $3 AND b < $4    loop: a > $11 AND b < $12
a = $1 OR z = $11  regex: a = $3 OR z = $13    loop: a = $11 OR z = $111
```

Look at the loop column. It's wrong in two different ways.

Let's understand what's happening:

- The loop re-matches its own output. The pass for `i=1` writes `$3`, then the
  pass for `i=3` turns that into `$5`, and so on up to the end of the loop.
- `$1` is a prefix of `$11`, so `ReplaceAll` changes a two-digit placeholder
  from the inside.
- The regex avoids both. `\d+` takes all the digits, so `$11` is one match, and
  `ReplaceAllStringFunc` only ever reads the original string.
- The `offset == 0` check just skips the regex in the common case, a fragment
  at the very start.

</details>

## Step 4: Keep values out of the SQL string

Some conditions need the value inside a function call, not next to an operator.
Full-text search is the usual one:

```sql
to_tsvector(body) @@ to_tsquery(<the search terms>)
```

The tempting version builds the text directly. Let's feed it what someone might
type into a search box:

```go
column := "body"
userInput := "go') OR true --"
sql := fmt.Sprintf("SELECT COUNT(*) FROM doc WHERE to_tsvector(%s) @@ to_tsquery('%s')", column, userInput)
fmt.Println(sql)
```

```text
SELECT COUNT(*) FROM doc WHERE to_tsvector(body) @@ to_tsquery('go') OR true --')
```

Read it the way Postgres will.

The quote in the input closed the string. `OR true` replaced the filter. `--`
turned the rest of the line into a comment. Run that against a table and every
row comes back, through a search box.

That's what the real ORM did in v1.17.0. It was fixed in v1.17.1.

Why did it happen?

Because the value became part of the SQL text. Once it's text, it can be code.

The fix is a placeholder, even inside a function call. The ORM's `Condition` has
a `ValueSQL` template that wraps the placeholder:

```go
Condition{Column: "to_tsvector(body)", Operator: "@@", Value: userInput, ValueSQL: "to_tsquery(%s)"}
```

That's exactly what pebble's `TSMatch` helper builds. Let's ask the real builder
for the SQL. `ToSQL` never touches the database, so a nil `DB` is fine:

```go
builder.Select[Doc](nil).Where(builder.TSMatch("body", "go') OR true --")).ToSQL()
```

```text
SELECT * FROM doc WHERE to_tsvector(body) @@ to_tsquery($1)
args: [go') OR true --]
```

Look at the results. The SQL has no quote to escape, because it has no literal.
The whole input travels as one value, and Postgres just reports that it isn't a
valid search query.

**A value never becomes text in your SQL string.** If you reach for `%s` with
user data, the answer is a placeholder and a template, not better escaping.

## Step 5: Quote reserved words

Go back to the SQL from Step 1:

```text
SELECT id, email FROM user LIMIT 10
```

**Does this run?**

No. Postgres stops with a syntax error at `user`.

Why?

`user` is a **reserved word**: part of SQL's own grammar, so Postgres won't read
it as a name. So are `order`, `group`, `desc` and roughly a hundred others, and
plenty of them are perfectly good names for a table or a column.

A reserved word works as a name once it's in double quotes. So should we quote
every identifier?

No. A quoted name is case-sensitive and an unquoted one isn't, so quoting
everything changes which table `Users` means and breaks existing schemas.

The ORM keeps the list of reserved words and quotes only those, everywhere it
writes a name. Here's the real builder with a `User` model:

```go
builder.Select[User](nil).Where(builder.Eq("email", "ada@example.com")).ToSQL()
```

```text
SELECT * FROM "user" WHERE email = $1
args: [ada@example.com]
```

`"user"` is quoted. `email` isn't, because it doesn't need to be.

## What have we built?

Let's take a step back. Our small builder already has the shape of the real one.

| Piece | Job |
|---|---|
| `Select[T any](...)` | fixes the model type and finds its table |
| methods returning `*SelectQuery[T]` | add clauses without losing the type |
| `ToSQL()` | turns the query into SQL and arguments, with no I/O |
| a running parameter number | numbers placeholders across every clause |
| `shiftPlaceholders` | renumbers raw fragments written from `$1` |
| `ValueSQL` | keeps a value bound even inside a function call |
| reserved-word quoting | lets a table be called `user` |

And the flow looks like this:

**`Select[User](db)` → `*SelectQuery[User]` → `.Where(...)` → `.ToSQL()` → `(sql, args, err)`**

Here's the heart of the real `buildSelectSQL`, from pebble's
`pkg/builder/exec.go`:

```go
var sql strings.Builder
var args []any
paramNum := 1
// ...
for _, join := range s.joins {
	// ...
	sql.WriteString(shiftPlaceholders(join.Condition, paramNum-1))
	for _, arg := range join.Args {
		args = append(args, arg)
		paramNum++
	}
}

if len(s.where) > 0 {
	sql.WriteString(" WHERE ")
	var err error
	if args, err = writeConditions(&sql, args, 0, s.where); err != nil {
		return "", nil, fmt.Errorf("failed to build WHERE clause: %w", err)
	}
}
// ... GROUP BY, then HAVING the same way ...
```

And here's how a condition writes its placeholder, in `pkg/builder/where.go`:

```go
func bind(sql *strings.Builder, args []any, offset int, value any) []any {
	args = append(args, value)
	var buf [20]byte
	sql.WriteByte('$')
	sql.Write(strconv.AppendInt(buf[:0], int64(offset+len(args)), 10))
	return args
}
```

Let's understand what's happening:

- The joins are shifted by `paramNum-1`, so a join's `$1` follows every argument
  before it.
- `WHERE` and `HAVING` don't keep a counter at all. They receive `args` so far,
  and `bind` numbers each new placeholder `len(args)`. **The running number is
  the argument list itself**, so it can't drift from it.
- A condition that binds nothing, like `IS NULL`, appends nothing, so the next
  number is still right.

Here it is end to end, with a join, a `WHERE` and a `HAVING`:

```go
builder.Select[Customer](nil).
	InnerJoin("orders", "orders.customer_id = customer.id AND orders.total > $1", 100).
	Where(builder.Gt("age", 18)).
	GroupBy("customer.id").
	Having(builder.Gt("COUNT(*)", 5)).
	ToSQL()
```

```text
SELECT customer.* FROM customer INNER JOIN orders ON orders.customer_id = customer.id AND orders.total > $1 WHERE age > $2 GROUP BY customer.id HAVING COUNT(*) > $3
args: [100 18 5]
```

Look at the results. Three placeholders, three arguments, in the same order. And
with a join, the builder selects `customer.*`, not `*`, so the joined table's
columns can't land in the model.

Every builder goes through the same `buildSelectSQL`, whether the query runs on
a pool or inside a transaction. It wasn't always so. There used to be a second
copy of each builder for transactions, and the copies drifted: the transaction
path quietly lost `LATERAL` joins for several releases, because a fix landed in
one copy and not the other. Two implementations of one grammar is the same trap
as course 10's two tag readers, with the same answer. Course 13 shows how one
interface made the second copy unnecessary.

One important thing to remember: our builder gives every `IN` value its own
placeholder, so `IN ($1, $2, $3)`. The real one binds the whole list as one
typed array:

```go
builder.Select[Customer](nil).
	Where(builder.In("role", "admin", "staff", "owner")).
	Where(builder.IsNull("role")).
	Where(builder.Gt("age", 18)).
	ToSQL()
```

```text
SELECT * FROM customer WHERE role = ANY($1) AND role IS NULL AND age > $2
args: [[admin staff owner] 18]
```

Look at the results. `IN` is one condition and one argument, a `[]string`.
`IS NULL` binds nothing, so the age is `$2`.

Why bother? With one placeholder per value, a list of 3 and a list of 4 are
different SQL texts, and pgx prepares each text separately. One array means one
statement whatever the length, and no ceiling at Postgres's 65,535 parameters.
An empty list still has an answer:

```text
SELECT * FROM customer WHERE FALSE AND age > $1
args: [18]
```

`IN ()` would be a syntax error, so the empty list becomes `FALSE` and binds
nothing.

## Build something

Extend your builder until this produces correct SQL and correct arguments:

```go
sql, args, err := Select[User](r).
	Where(Gt("age", 18)).
	Where(Like("email", "%@example.com")).
	OrderByDesc("created_at").
	Limit(10).
	ToSQL()
```

Then make these table cases pass. Each one catches a bug from this course:

| Case | What it catches |
|---|---|
| `Where` and `Having`, both with values | numbering that restarts |
| `IN` with three values | advancing by conditions, not arguments |
| `IS NULL` followed by another condition | advancing when nothing was bound |
| a join fragment containing `$1` | raw fragments that weren't shifted |
| a table called `user` | unquoted reserved words |

Every one of these is a `ToSQL()` test. No database, no container, no `ctx`.

<details>
<summary>Compare with yours</summary>

The part that matters is the signature, not the string building:

```go
func (q *SelectQuery[T]) ToSQL() (string, []any, error) {
```

Let's understand what's happening:

- **Return the error.** It's tempting to panic on an unknown operator, since a
  bad operator is a programmer's mistake. But this is a library, and course
  04's rule applies: a library that panics takes its caller's process down.
- **Check the arguments as well as the SQL.** A test that compares only the
  string passes while values are bound to the wrong columns, the one failure
  in this course that produces no error at all.
- **Keep `ctx` out of `ToSQL`.** Once it takes a context it looks like it does
  I/O, and the next person will put a query in it. Course 13 adds execution as
  a separate method that calls this one.

Here's a numbering case to check yours against, with two joins that each start
at `$1`. This is the real builder's output:

```go
builder.Select[Customer](nil).
	InnerJoin("orders", "orders.customer_id = customer.id AND orders.total > $1", 100).
	InnerJoin("refunds", "refunds.order_id = orders.id AND refunds.amount > $1", 20).
	Where(builder.Gt("age", 18)).
	ToSQL()
```

```text
SELECT customer.* FROM customer INNER JOIN orders ON orders.customer_id = customer.id AND orders.total > $1 INNER JOIN refunds ON refunds.order_id = orders.id AND refunds.amount > $2 WHERE age > $3
args: [100 20 18]
```

The first join keeps `$1`, because nothing comes before it. The second join's
`$1` becomes `$2`, and the `WHERE` gets `$3`.

</details>

## A builder is just strings with rules

When you first see `Select[User](db).Where(...).Having(...)`, it can look like a
lot of machinery.

But we got there one rule at a time. We built SQL without running it. We watched
two clauses both claim `$1`, and threaded one number through the statement. We
renumbered fragments without re-matching our own output, kept user input out of
the SQL text, and quoted only the words that need it.

That's all a query builder is.

Before moving on, break it on purpose. Restart the numbering in `HAVING`, swap
the regex for the loop, put `%s` back in the search query. Then watch which of
your tests catch it.

## Next

A string and a list of arguments, with no idea how to reach a database. Course
13 connects them to PostgreSQL through pgx: the pool, scanning rows back into
`[]T`, transactions, preloads, and why this ORM skips `database/sql` entirely.
