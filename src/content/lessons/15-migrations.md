---
title: "Migrations: introspect, diff, plan"
part: orm
order: 15
summary: "Read the live schema, diff it against your structs, and emit ordered SQL both ways."
topics:
  - information_schema
  - diffing
  - topological sort
  - idempotency
minutes: 100
draft: false
---

Imagine you've just added a column to a model.

Your structs say one thing. The production database says another. Somewhere
between them is the exact SQL that turns one into the other, and you'd like a
tool to write it for you, along with the SQL that undoes it.

That's a migration generator. And unlike everything we've built so far, you can't
check it by reading its output once.

It's judged by one property:

> **Generate, apply, then generate again. The second run must produce nothing.**

By the end of this course, you'll have built the pipeline that does that, and
you'll have met the ways the second run fails to be empty.

## The pipeline

There are five stages, and the shape matters more than the code:

```
introspect  →  diff  →  plan  →  generate  →  execute
```

- **Introspect** reads the live database into the same `TableMetadata` your
  structs produce (course 10).
- **Diff** compares the two and lists the changes.
- **Plan** turns the changes into ordered SQL, up and down.
- **Generate** writes the `.up.sql` and `.down.sql` files.
- **Execute** applies them under a lock.

The most important decision is the first one. Introspection produces **the same
type** as the parser and the AST loader. Two sources, one representation, so the
diff is a plain function over two values of one type. You can test it with no
database at all, the way course 12 tested `ToSQL`.

## Understanding the problem

Let's start with a table the way a real schema looks: a functional index, a
partial index and a CHECK.

```sql
CREATE TABLE users (id int primary key, email varchar(320), status text, read boolean default false);
CREATE INDEX idx_lower_email ON users (lower(email));
CREATE INDEX idx_unread ON users (read) WHERE read = false;
ALTER TABLE users ADD CONSTRAINT users_status_check CHECK (status IN ('free','premium'));
```

The obvious differ reads these definitions back from the database and compares
them with what the models say, as strings. If they match, nothing changed.

Let's apply the SQL and ask PostgreSQL what it stored. **Do you get back what you
wrote?**

```text
CREATE INDEX idx_lower_email ON public.users USING btree (lower((email)::text))
CREATE INDEX idx_unread      ON public.users USING btree (read) WHERE (read = false)
CHECK ((status = ANY (ARRAY['free'::text, 'premium'::text])))
```

No. Not one of the three survived intact.

- `lower(email)` became `lower((email)::text)`. A cast appeared, because `email`
  is a `varchar` and `lower` takes `text`. Declare the column `text` and the cast
  doesn't appear.
- `WHERE read = false` gained parentheses.
- `IN ('free','premium')` was rewritten as `= ANY (ARRAY[...])`, with casts, and
  wrapped twice.

Why?

PostgreSQL doesn't store your SQL. It parses it into a tree, throws your text
away, and prints new text from the tree when you ask. The meaning is identical;
the text is unrecognisable.

So the string-comparing differ reports a change on every run. It drops and
recreates every functional index, every partial index and every CHECK, forever.
The second `generate` is never empty.

We could ask people to write their tags the way PostgreSQL prints them. But that
depends on the column type, as `lower(email)` showed, and on the server version.
Nobody can write `(((kind)::text = ANY ((ARRAY['a'::character varying])::text[])))`
by hand and get it right.

We can't make PostgreSQL give our text back. So we stop comparing text, and start
comparing a **canonical form**: both sides rewritten into one shape where equal
meaning gives equal strings.

## Step 1: Canonicalize index SQL

Here's pebble's normalizer for index expressions and partial-index predicates:

```go
func normalizeIndexSQL(s string) string {
	s = reIndexCast.ReplaceAllString(s, "")
	s = strings.NewReplacer("(", " ", ")", " ").Replace(s)
	return strings.ToLower(strings.Join(strings.Fields(s), " "))
}
```

It strips casts, turns **every** parenthesis into a space, collapses whitespace,
and lowercases. Let's run it on both sides of the two indexes:

```go
pairs := [][2]string{
	{"lower(email)", "lower((email)::text)"},
	{"read = false", "(read = false)"},
}
for _, p := range pairs {
	a, b := normalizeIndexSQL(p[0]), normalizeIndexSQL(p[1])
	fmt.Printf("%-22q -> %q\n%-22q -> %q   equal=%v\n", p[0], a, p[1], b, a == b)
}
```

```text
"lower(email)"         -> "lower email"
"lower((email)::text)" -> "lower email"   equal=true
"read = false"         -> "read = false"
"(read = false)"       -> "read = false"   equal=true
```

Look at the results. The authored and stored forms now compare equal.

Notice that a parenthesis becomes a **space**, not nothing. Let's see why.
`deleteParens` is the same function with `""` in place of `" "`. We'll compare a
partial index `WHERE not(archived)` with a different one on a boolean column
called `notarchived`:

```go
x, y := "not(archived)", "notarchived"
fmt.Printf("delete:  %q vs %q  equal=%v\n", deleteParens(x), deleteParens(y), deleteParens(x) == deleteParens(y))
fmt.Printf("space:   %q vs %q  equal=%v\n", normalizeIndexSQL(x), normalizeIndexSQL(y), normalizeIndexSQL(x) == normalizeIndexSQL(y))
```

```text
delete:  "notarchived" vs "notarchived"  equal=true
space:   "not archived" vs "notarchived"  equal=false
```

Deleting the parenthesis glued two words into one identifier. A space keeps them
apart, and the whitespace collapse tidies up after it.

Removing parentheses does cost something, though:

```go
p, q := "a AND (b OR c)", "(a AND b) OR c"
fmt.Printf("%q vs %q  equal=%v\n", normalizeIndexSQL(p), normalizeIndexSQL(q), normalizeIndexSQL(p) == normalizeIndexSQL(q))
```

```text
"a and b or c" vs "a and b or c"  equal=true
```

Those two predicates mean different things, and they compare equal. That's a
real loss of precision, accepted on purpose, because the alternative is
phantom-diffing every functional and partial index in every schema. **Write a
trade-off like that down where the next person will find it**, because it looks
like a bug until you know why. Pebble's is in the comment above
`normalizeIndexSQL`.

One detail bites everyone who writes the cast pattern. Types can be more than one
word, so the regex must try `character varying` before a single word:

```go
naive := regexp.MustCompile(`(?i)::\s*(?:[a-z_][a-z0-9_]*|character varying)`)
fmt.Printf("%q\n", naive.ReplaceAllString("(email)::character varying", ""))
fmt.Printf("%q\n", reIndexCast.ReplaceAllString("(email)::character varying", ""))
```

```text
"(email) varying"
"(email)"
```

The naive pattern strips `::character` and leaves the word `varying` behind.
Pebble's `reIndexCast` lists the multi-word types first: `character varying`,
`bit varying`, `double precision` and the `time`/`timestamp` forms.

## Step 2: Compare the body, not just the name

Normalizing makes the second `generate` empty. Now let's make sure the first one
isn't. Take that CHECK and add a value to it in the struct tag:

```go
Status string `po:"status,text,notNull,check(status IN ('free','premium','trial'))"`
```

A CHECK has a name, `users_status_check`, so the obvious differ pairs them by
name:

```go
type Check struct{ Name, Expr string }

func diffChecks(code, db []Check) (added, dropped []string) {
	inDB := map[string]bool{}
	for _, c := range db {
		inDB[c.Name] = true
	}
	inCode := map[string]bool{}
	for _, c := range code {
		inCode[c.Name] = true
		if !inDB[c.Name] {
			added = append(added, c.Name)
		}
	}
	for _, c := range db {
		if !inCode[c.Name] {
			dropped = append(dropped, c.Name)
		}
	}
	return added, dropped
}
```

Let's diff the old CHECK against the new one:

```go
db := []Check{{"users_status_check", "(status IN ('free','premium'))"}}
code := []Check{{"users_status_check", "(status IN ('free','premium','trial'))"}}

added, dropped := diffChecks(code, db)
fmt.Println("added:", added, "dropped:", dropped)
```

**What does it report?**

```text
added: [] dropped: []
```

Nothing.

Why?

The name is on both sides, so the differ stops looking. The new value never
reaches the database, and the first sign is an insert failing in production.

And every empty-diff test still passes. A differ that never compares a CHECK's
body *can't* phantom-diff one. **The name tells you which two things to compare;
it doesn't prove they're the same.**

So compare the body as well. When it differs, the constraint goes into the diff
as both a drop and an add.

That means CHECK bodies need a canonical form too, and the index normalizer isn't
enough. Here's what PostgreSQL 18 stores for some ordinary CHECKs, with the
leading `CHECK` removed (`kind` and `e` are `varchar`, `n` is `integer`). These
pairs are real `pg_get_constraintdef` output, kept in pebble's
`check_diff_test.go`:

```text
kind IN ('a','b')     (((kind)::text = ANY ((ARRAY['a'::character varying, 'b'::character varying])::text[])))
kind IN ('only')      (((kind)::text = 'only'::text))
n BETWEEN 1 AND 5     (((n >= 1) AND (n <= 5)))
e LIKE '%@%'          (((e)::text ~~ '%@%'::text))
n != 0                ((n <> 0))
n > -1                ((n > '-1'::integer))
```

A one-element `IN` becomes `=`, not `= ANY`. `BETWEEN` becomes two comparisons.
`LIKE` becomes the operator `~~`, `!=` becomes `<>`, and a negative number gets
quoted and cast.

Pebble's `normalizeCheckSQL` undoes each of those rewrites on top of what
`normalizeIndexSQL` does. Let's run both normalizers over the pairs:

```go
for _, p := range pairs {
	fmt.Printf("%-20s index-normalizer equal=%-5v check-normalizer equal=%v\n", p[0],
		normalizeIndexSQL(p[0]) == normalizeIndexSQL(p[1]),
		normalizeCheckSQL(p[0]) == normalizeCheckSQL(p[1]))
}
```

```text
(kind IN ('a','b'))  index-normalizer equal=false check-normalizer equal=true
(kind IN ('only'))   index-normalizer equal=false check-normalizer equal=true
(n BETWEEN 1 AND 5)  index-normalizer equal=false check-normalizer equal=true
(e LIKE '%@%')       index-normalizer equal=false check-normalizer equal=true
(n != 0)             index-normalizer equal=false check-normalizer equal=true
(n > -1)             index-normalizer equal=false check-normalizer equal=true
```

Every one of these is a phantom diff against a live database until the normalizer
handles it.

One trap applies to all of them. The index normalizer lowercases the whole
string, and a CHECK is full of string literals. Here `lowerEverything` is just
`normalizeIndexSQL`:

```go
a, b := `(status IN ('Active'))`, `(status IN ('active'))`
fmt.Println("lowercase everything:  equal =", lowerEverything(a) == lowerEverything(b))
fmt.Println("literals set aside:    equal =", normalizeCheckSQL(a) == normalizeCheckSQL(b))
```

```text
lowercase everything:  equal = true
literals set aside:    equal = false
```

Lowercase everything and `'Active'` versus `'active'` compares equal, which is
the bug we started this step with in a smaller form. `normalizeCheckSQL` pulls
every `'...'` out first, normalizes what's left, and compares the literals
exactly.

Here's the real thing. We generate a migration for the original model, change the
tag to add `'trial'`, and generate again:

```sql
-- up
ALTER TABLE users DROP CONSTRAINT IF EXISTS users_status_check;

ALTER TABLE users ADD CONSTRAINT users_status_check CHECK (status IN ('free','premium','trial'));
```

```sql
-- down
ALTER TABLE users DROP CONSTRAINT IF EXISTS users_status_check;

ALTER TABLE users ADD CONSTRAINT users_status_check CHECK (status IN ('free','premium'));
```

The drop comes first, and the down migration puts the old body back.

## Step 3: Match the names the server shortened

Here's a bug that passes every unit test and only shows up on a big schema.
The obvious way to name a foreign key is this:

```go
Name: fmt.Sprintf("fk_%s_%s_%s", tableName, columnName, refTable)
```

That's a reasonable name. Now apply it to a table called
`client_schedule_blocks`, with a column `generation_id` that references
`client_schedule_generations`, and count the bytes:

```text
fk_client_schedule_blocks_generation_id_client_schedule_generations   67 bytes
```

**PostgreSQL truncates every identifier to 63 bytes**, `NAMEDATALEN - 1`, and it
does it silently. The server stores
`fk_client_schedule_blocks_generation_id_client_schedule_generat`.

Why does that matter?

The code's name never matches the stored one, so the differ emits a
`DROP CONSTRAINT` and an `ADD CONSTRAINT` on every `generate`, forever.

Your turn: write a `TruncateIdent` that caps a name the way the server does.
Then check it against the server, not against your reasoning:

```sql
ALTER TABLE t ADD CONSTRAINT "<a 71-character name>" CHECK (id > 0);
SELECT conname, octet_length(conname) FROM pg_constraint WHERE conrelid = 't'::regclass;
```

Try it with a multi-byte name, too: 71 Greek characters, say. A plain 63-byte
slice is wrong, and the server will show you why.

<details>
<summary>Compare with yours</summary>

Here's pebble's, from `pkg/schema`:

```go
func TruncateIdent(name string) string {
	if len(name) <= MaxIdentifierLen {
		return name
	}
	cut := MaxIdentifierLen
	for cut > 0 && !utf8.RuneStart(name[cut]) {
		cut--
	}
	return name[:cut]
}
```

`MaxIdentifierLen` is 63. Let's run it on four names:

```go
func show(label, name string) {
	cut := schema.TruncateIdent(name)
	fmt.Printf("%-16s %3d bytes -> %2d bytes, %2d chars\n",
		label, len(name), len(cut), utf8.RuneCountInString(cut))
}
```

```text
ASCII             67 bytes -> 63 bytes, 63 chars
Greek (2-byte)   142 bytes -> 62 bytes, 31 chars
CJK (3-byte)     120 bytes -> 63 bytes, 21 chars
emoji (4-byte)   120 bytes -> 60 bytes, 15 chars
```

Look at the Greek name: 62 bytes, not 63. PostgreSQL truncates to at most 63
bytes but **backs off to a character boundary**, because 32 two-byte characters
would be 64. `utf8.RuneStart` finds that boundary. Pebble's tests checked these
results against PostgreSQL 18 for 2-, 3- and 4-byte characters.

Truncation can make two long names collide. That's fine, and it's worth seeing
why: the server would have collided identically, and it says so clearly, with a
`constraint "..." for relation "..." already exists` error. Matching the server
exactly means you inherit its error messages instead of inventing new failures.

</details>

With truncation in place, pebble generates the name the server will keep:

```sql
CREATE TABLE IF NOT EXISTS client_schedule_blocks (
    id bigint NOT NULL PRIMARY KEY,
    generation_id bigint NOT NULL,
    CONSTRAINT fk_client_schedule_blocks_generation_id_client_schedule_generat FOREIGN KEY (generation_id) REFERENCES client_schedule_generations (id) ON DELETE CASCADE
);
```

### Now fix the other side

Truncating the names you generate fixes the comparison against a live database.
Then someone upgrades, runs `generate` without a database, and the same drop and
add come back.

Why?

Offline, `generate` rebuilds the current schema by replaying the old `*.up.sql`
files. Those were written before the fix, so they spell the full 67-byte name.
The models now produce the 63-byte one. The server holds the 63-byte one too,
because it cut the name when that old migration ran. Two of the three agree, and
the differ is looking at the third.

It's worse than noise. The `ADD` uses a name the server already holds, so the
generated migration doesn't even apply.

A name comparison has two inputs, and we fixed one. **Compare names the way the
server stores them.** Pebble's differ keys every foreign key, index and CHECK
name through one function:

```go
func identKey(name string) string {
	return schema.TruncateIdent(strings.ToLower(name))
}
```

The offline replay matches `DROP CONSTRAINT` and `DROP INDEX` names the same way.
Let's write a migration by hand that spells the full name, as old pebble did, and
generate against it:

```text
✓ ✓ No schema changes detected. Models are already in sync.
```

Fix the comparison, not the inputs, and every input is covered, including one you
haven't met yet.

## Step 4: Put the statements in order

The planner has to emit statements in an order the database will accept. Let's
declare `posts` before `authors`:

```go
// table_name: posts
type Post struct {
	ID       int64 `po:"id,primaryKey,bigint"`
	AuthorID int64 `po:"author_id,bigint,notNull,fk:authors(id)"`
}

// table_name: authors
type Author struct {
	ID int64 `po:"id,primaryKey,bigint"`
}
```

Creating `posts` first would fail: PostgreSQL refuses a `REFERENCES authors(id)`
while `authors` doesn't exist. So pebble sorts the new tables **topologically**:
every table comes after the tables it references.

```sql
CREATE TABLE IF NOT EXISTS authors (
    id bigint NOT NULL PRIMARY KEY
);

CREATE TABLE IF NOT EXISTS posts (
    id bigint NOT NULL PRIMARY KEY,
    author_id bigint NOT NULL,
    CONSTRAINT fk_posts_author_id_authors FOREIGN KEY (author_id) REFERENCES authors (id)
);
```

And the down migration drops them the other way round:

```sql
DROP TABLE IF EXISTS "posts";

DROP TABLE IF EXISTS "authors";
```

The rest of the up order follows the same logic: whatever another statement needs
comes first.

1. Extensions, because a type or an index may need one.
2. Enum types, then new enum values.
3. Domains, because a domain's base type may be an enum.
4. New tables, sorted by their foreign keys, each followed by its indexes.
5. Changes to existing tables.
6. Dropped tables, dependents first.
7. Dropped domains, then dropped enum types, once nothing uses them.

The down migration is that list in exact reverse, except that extensions are
never dropped: a database carries extensions pebble doesn't manage. Pebble keeps each step's undo
statements in its own slice and joins them at the end:

```go
downStatements := slices.Concat(restoreEnums, restoreDomains, restoreTables, undoAlters, dropTables, dropDomains, enumNotes, dropEnums)
```

A new kind of step needs its own slice in that list, or a table can be restored
before the types it uses.

### Drops before adds

There's one more ordering rule. A **modified** index shows up in the diff as both
a drop and an add, with the same name and a new definition. Let's change an
index into a partial one, from the first directive to the second:

```go
// index: idx_unread ON (user_id)
// index: idx_unread ON (user_id) WHERE read = false
```

```sql
-- up
DROP INDEX IF EXISTS idx_unread;

CREATE INDEX IF NOT EXISTS idx_unread ON notifications (user_id) WHERE read = false;
```

```sql
-- down
DROP INDEX IF EXISTS idx_unread;

CREATE INDEX IF NOT EXISTS idx_unread ON notifications (user_id);
```

Drops before adds in the up migration. In the down migration, the mirror: drop
what was added, then recreate what was dropped.

Why does the order matter?

Emit the add first and `CREATE INDEX IF NOT EXISTS` finds the old index and does
nothing. Then the drop removes it, and you're left with no index at all. The
migration applies cleanly, and the schema is wrong.

The same rule applies to every object that can be replaced in place. When pebble
learned to replace a changed CHECK, the planner was still emitting constraint adds
before drops. `ADD CONSTRAINT` has no `IF NOT EXISTS`, so the add failed on a name
that already existed.

The order had never been wrong before, because a constraint had never appeared on
both sides. **Adding a new kind of change can break an ordering that used to be
safe.**

## Step 5: One constraint, two doors

A column can be made unique two ways: with the tag, which lets PostgreSQL name the
constraint, or with a table directive, which names it yourself:

```go
// table_name: invoices
// unique: uq_invoices_seq (seq)
type Invoice struct {
	ID     int    `po:"id,primaryKey,integer"`
	Number string `po:"number,varchar(40),notNull,unique"`
	Seq    *int   `po:"seq,integer"`
}
```

A tag-unique column gets `UNIQUE` written inline in `CREATE TABLE`, so its
constraint mustn't be declared a second time. The first version of the planner
encoded that like this:

```go
case schema.UniqueConstraint:
	if len(constraint.Columns) > 1 {
		parts = append(parts, fmt.Sprintf("    CONSTRAINT %s UNIQUE (%s)", ...))
	}
```

**What happens to `uq_invoices_seq`?**

It has one column, so `CREATE TABLE` skipped it. The `ALTER TABLE` path wrote it
correctly, so every later `generate` "added" it again, forever.

Why?

Read the condition as an assumption. "Skip every one-column UNIQUE" was true when
the tag was the only way to get one. The directive opened a second door, and the
rule was still checking the constraint's *shape* instead of *where it came from*.

The fix asks the real question: is this the constraint the column's own `UNIQUE`
already creates? Here's pebble's planner:

```go
func inlineUnique(table *schema.TableMetadata, c schema.ConstraintMetadata) bool {
	if len(c.Columns) != 1 || c.Name != schema.ColumnUniqueName(table.Name, c.Columns[0]) {
		return false
	}
	for _, col := range table.Columns {
		if col.Name == c.Columns[0] {
			return col.Unique
		}
	}
	return false
}
```

One column, the tag's default name (`invoices_number_key`), and the column flagged
unique. Everything else is declared by name:

```sql
CREATE TABLE IF NOT EXISTS invoices (
    id integer NOT NULL PRIMARY KEY,
    number varchar(40) NOT NULL UNIQUE,
    seq integer,
    CONSTRAINT uq_invoices_seq UNIQUE (seq)
);
```

Generate again, and the second run is empty:

```text
✓ ✓ No schema changes detected. Models are already in sync.
```

That forced a second, quieter fix. Replaying `ADD CONSTRAINT uq_x UNIQUE (seq)`
offline used to set `seq`'s unique flag, so one boolean meant two things: "the tag
is on" to the parser, "some one-column UNIQUE exists" to the replay. Under the new
rule, a flagged `seq` gets an extra unnamed inline `UNIQUE`, and the name `uq_x` is
lost whenever the table is recreated. The flag now means exactly one thing, the
tag's default-named constraint, and every reader agrees.

**Whenever two code paths emit the same object, test both.** The diff path had
been right all along. Only a migration generated from nothing goes through
`CREATE TABLE`, and that's the migration nobody regenerates.

## The test that is the only real test

Most of this course can't be caught by unit tests. Every bug above passes a
hand-written expectation, because the expectation was written by the same person
who wrote the bug.

The test that works is the round trip:

1. Generate from your models into an empty directory.
2. Apply it to a real database.
3. **Generate again. Assert the output is empty.**
4. Change one thing. **Assert the generate isn't empty**, apply it, then generate
   again and assert empty.

Step 3 needs no expected output. The assertion is just "nothing", which nobody
can accidentally write to match a bug. Step 4 is its partner: a differ that never
looks passes step 3, and only a real change catches it. Do step 4 once for every
kind of object, including a CHECK, a default and an index predicate, not just a
column.

Run it on a schema big enough to contain the inputs you didn't think of. Four of
the bugs in this course were found that way, on a real schema of 79 tables
with 87 foreign keys, 102 indexes and a domain. Two needed a table name long
enough to overflow 63 bytes. One needed a column called `checked_on`, a name that
begins with `CHECK`, so the offline replay mistook it for a constraint clause and
silently dropped it. No hand-written fixture was ever going to contain either.

That schema then passed the round trip and still had two bugs. Both turned up when
its team added one value to a CHECK. The CHECK change was missing, because the
round trip had never changed a CHECK. The drop-and-add pairs were bogus, because
every migration it replayed had been written by the fixed generator, and none
spelled a long name in full. **A round trip only tests the history you give it,
so replay real, old migrations, not just ones your current code wrote.**

It also only tests the shapes your schema contains. The same schema passed again,
then gained its first one-column `// unique:` directive, and the next baseline
silently left it out. Nothing about the test was wrong; the input hadn't existed
yet. When you add a feature, add one model that uses it to the round-trip fixture.

And there's a second round trip that's easy to forget: the **offline** path.
`pebble generate` with no `--db` replays your existing `*.up.sql` files with
`ReconstructSchemaFromMigrations` to rebuild the baseline. That's another reader of
your schema, a fourth after reflection, the AST loader and the introspector. It
drifts the way they do, and the fix has the same shape: one round-trip assertion
per reader.

## Applying it safely

The executor has its own set of things to get right.

**Hold a lock.** Two deploys running `migrate up` at once would both see the same
pending migration. A session-scoped advisory lock makes the second one wait.
Session-scoped means it belongs to **one connection** for its whole life, so
pebble takes a connection out of the pool and keeps it:

```go
conn, err := e.pool.Acquire(ctx)
if err != nil {
	return fmt.Errorf("failed to acquire connection for migration lock: %w", err)
}
if _, err := conn.Exec(ctx, "SELECT pg_advisory_lock($1)", e.lockID); err != nil {
	conn.Release()
	return fmt.Errorf("failed to acquire migration lock: %w", err)
}
e.lockConn = conn
```

The default `lockID` is `1234567890`. Issue the lock and the unlock through the
pool instead and they can land on different connections: the unlock reports that
the lock wasn't held, and the lock stays stuck on an idle connection. Pebble
shipped that bug; the fix was this dedicated `lockConn`.

**Split statements properly.** A migration file holds many statements, and the
obvious way to split it is on `;`. Let's try that on a trigger function and an
insert:

```go
const up = `CREATE FUNCTION touch() RETURNS trigger AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END
$$ LANGUAGE plpgsql;

INSERT INTO notes (body) VALUES ('a; b');`

for i, stmt := range strings.Split(up, ";") {
	fmt.Printf("%d: %q\n", i+1, strings.TrimSpace(stmt))
}
```

```text
1: "CREATE FUNCTION touch() RETURNS trigger AS $$\nBEGIN\n  NEW.updated_at = now()"
2: "RETURN NEW"
3: "END\n$$ LANGUAGE plpgsql"
4: "INSERT INTO notes (body) VALUES ('a"
5: "b')"
6: ""
```

Two statements became six pieces, none of which runs. Pebble's
`splitSQLStatements` tracks whether it's inside a `'...'` literal or a `$$` or
`$tag$` body, and only splits outside them:

```text
1: "CREATE FUNCTION touch() RETURNS trigger AS $$\nBEGIN\n  NEW.updated_at = now();\n  RETURN NEW;\nEND\n$$ LANGUAGE plpgsql"
2: "INSERT INTO notes (body) VALUES ('a; b')"
```

**Know what can't be transactional.** Most migrations run inside a transaction,
so a failure rolls everything back. `CREATE INDEX CONCURRENTLY` can't: PostgreSQL
rejects it inside a transaction block. So the executor looks for it, and applies
that one migration statement by statement instead:

```go
func hasNonTransactionalStmt(statements []string) bool {
	for _, stmt := range statements {
		u := strings.ToUpper(stmt)
		if (strings.Contains(u, "CREATE") || strings.Contains(u, "DROP")) &&
			strings.Contains(u, "INDEX") && strings.Contains(u, "CONCURRENTLY") {
			return true
		}
	}
	return false
}
```

That migration **isn't atomic**: a failure halfway leaves the earlier statements
applied, and the migration is recorded as failed. There's no way around it, so
the right move is to document it rather than pretend.

**Give every migration its own version.** Versions are 14-digit timestamps, one
second apart at best, and migrations are keyed by version. Two `generate` runs in
the same second used to write two files with one version, and the second file was
never applied. `NextVersion` now skips any version already on disk by walking the
clock forward a second at a time, which keeps the format and keeps sorted order
equal to apply order.

## What have we built?

Let's take a step back. That's the whole pipeline.

| Piece | Job |
|---|---|
| introspector | reads the live database into `TableMetadata` |
| `ReconstructSchemaFromMigrations` | rebuilds the same thing offline from `*.up.sql` |
| differ | pairs objects by a stable key, compares canonical forms |
| `normalizeIndexSQL`, `normalizeCheckSQL`, `identKey` | turn the server's text and names back into yours |
| planner | orders statements so each one's dependencies exist, and mirrors them for down |
| generator | writes `{version}_{name}.up.sql` and `.down.sql` with a fresh version |
| executor | applies them under an advisory lock, in a transaction where it can |

And the flow looks like this:

**models → `loader` → `TableMetadata` + database → `Introspector` → `TableMetadata` → `Differ.Compare` → `*SchemaDiff` → `Planner.GenerateMigration` → up and down SQL → `Generator` → files → `Executor.Apply`**

Here are the real signatures from pebble's `pkg/migration`:

```go
func (i *Introspector) IntrospectSchema(ctx context.Context) (map[string]*schema.TableMetadata, error)
func ReconstructSchemaFromMigrations(dir string) (map[string]*schema.TableMetadata, error)

func (d *Differ) Compare(codeSchema, dbSchema map[string]*schema.TableMetadata) *SchemaDiff
func (p *Planner) GenerateMigration(diff *SchemaDiff) (upSQL, downSQL string)

func (g *Generator) Generate(name string, diff *SchemaDiff) (*MigrationFile, error)
func (e *Executor) Apply(ctx context.Context, migration Migration, dryRun bool) error
```

`Compare` is the pure function in the middle: two maps in, one diff out. It also
sorts every slice of the diff before returning it (`sortDiff`), because Go's maps
have no order and the same two schemas must always produce the same migration.

One important thing to remember: the differ doesn't detect renames. Columns and
tables are paired by name, so a renamed field looks like one column dropped and
another added. Let's rename `Name` to `FullName`:

```sql
ALTER TABLE users ADD COLUMN full_name text NOT NULL;

ALTER TABLE users DROP COLUMN IF EXISTS name;
```

That migration loses every name in the table. A rename is written by hand, with
`pebble generate --empty` and an `ALTER TABLE ... RENAME COLUMN`, and the offline
replay understands it so later generates stay empty. The planner has a second
limit: when foreign keys form a cycle (`a` references `b`, `b` references `a`),
the sort falls back to plain name order, and the first `CREATE TABLE` references a table
that doesn't exist yet. The fix you'd build is to create both tables without the
cycle's foreign key and add it afterwards with `ALTER TABLE ... ADD CONSTRAINT`.

## Build something

Write the diff, which is the part that needs no database:

```go
func Diff(code, db map[string]*TableMetadata) SchemaDiff
```

`SchemaDiff` carries tables added and dropped, and per table, columns added,
dropped and modified, plus indexes and constraints. Pure function, two maps in,
one value out.

Then write the tests that matter, which are the ones asserting **nothing**:

| case | assertion |
|---|---|
| identical schemas | `Diff` is empty |
| the same partial index, one side parenthesised | empty |
| the same CHECK, one side rewritten as `= ANY (ARRAY[...])` | empty |
| an FK named in full on one side and truncated to 63 bytes on the other | empty |
| a column genuinely added | exactly one `ColumnsAdded` |
| the same CHECK name with a value added to its `IN` list | one drop and one add |
| a CHECK literal changed from `'Active'` to `'active'` | one drop and one add |

The first four are phantom-diff tests. Write them before the canonicalizer and
watch all four fail. The last three are their partners: write them, comment out
the body comparison, and watch the CHECK ones pass with an empty diff they should
have failed.

Then one test the diff alone can't cover, because it goes through the planner:
plan a table with a tag-unique column and a one-column `// unique:` directive from
nothing, replay that SQL, and assert the diff against the models is empty. It
fails if `CREATE TABLE` drops either constraint, or declares the tag's twice.

If you have Docker, do the full round trip too. It's twenty lines, and it's worth
more than every other test in this course combined.

<details>
<summary>Compare with yours</summary>

The shape that matters is that the diff never compares raw text. A version of
yours might look like this:

```go
func sameIndex(code, db IndexMetadata) bool {
	return slices.Equal(code.Columns, db.Columns) &&
		normalizeIndexSQL(code.Expression) == normalizeIndexSQL(db.Expression) &&
		normalizeIndexSQL(code.Where) == normalizeIndexSQL(db.Where)
}
```

Pebble's `isSameIndex` does the same with the expression and predicate, and also
compares uniqueness, the index method (an empty one counts as `btree`), `INCLUDE`
columns and column ordering.

**Normalize both sides, always.** It's tempting to normalize only the database
side, since that's the one being rewritten. Don't: the authored side has its own
variation, such as whitespace, case and parentheses someone typed by hand, and a
one-sided normalizer is a phantom diff waiting for the first person who formats
their tag differently.

**Pair by a stable key, then compare the body.** UNIQUE is keyed by its columns,
in order, because its name is often generated by the database. A CHECK is keyed
by name, because its columns can't be known from the stored text without parsing
SQL. Every name goes through `identKey` before it becomes a key. But a key only
says which two things to compare. If the key is all you check, editing a CHECK
under the same name is invisible.

**Decide by identity, not by shape.** "One column" is a shape; "the constraint the
tag creates" is an identity. The planner's `inlineUnique`, shown in Step 5, skips
a UNIQUE in `CREATE TABLE` only when it's the second.

**You need both kinds of test.** A test asserting a specific change passes against
a differ that reports everything. A test asserting *nothing* passes against a
differ that never looks. Each catches the failure the other can't.

</details>

## The ORM isn't magic

When you first run `pebble generate` and a correct migration appears, it can look
like the tool understands your database.

But we got there one small step at a time, across fifteen courses. You started at
`go mod init` with no Go. You learned types, structs, errors and interfaces, then
generics, concurrency, reflection and testing, each one just before the ORM
needed it. Then you built a tag parser, a concurrent metadata cache, a generic
query builder that writes parameterised SQL, a pgx execution layer, a second tag
reader built on `go/ast`, and a migration pipeline that diffs your structs
against a live database.

That's all the ORM is.

The habit worth keeping is the one the last six courses kept coming back to:
**the interesting bugs aren't the ones that crash.** They're the quiet
disagreements: two readers of one grammar, two representations of one schema, a
name the database silently shortened. You find them by making the system tell
you about itself. Run it twice and assert nothing changed. Benchmark the thing
everyone repeats. Generate the SQL and read it.

So build things with it, and break them on purpose. Rename a column, change a
CHECK, add a cycle, give a table a 70-character name, and watch what your
generator does. Every one of those experiments teaches more than reading a
working migration.

## Where to go next

The ORM you built this on is open source, and every bug in these courses is real
and in its history. Go find the next one.
