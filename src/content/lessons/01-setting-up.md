---
title: "Setting up Go"
part: foundations
order: 1
summary: "Install Go, start a module, and learn the six CLI commands you will actually use."
topics:
  - go mod init
  - go run
  - go build
  - go test
  - gofmt
  - go vet
minutes: 30
draft: false
---

Imagine you're about to start the ORM.

You make a folder, open an editor, and write your first Go file. Then you run it,
and Go refuses before it has looked at a single line of your code.

What does Go need from you before it will build a project?

Less than you'd think. By the end of this course, you'll have a Go module on
your disk with a passing test in it, and you'll know the six commands you'll use
every day.

Everything after this course builds on that folder, so do it now rather than
reading ahead. You need a terminal and a text editor. That's the whole setup.

## Install Go

Grab it from [go.dev/dl](https://go.dev/dl/), or use a package manager:

```bash
brew install go
```

Let's check it worked:

```bash
go version
```

```text
go version go1.27.5 darwin/arm64
```

**You need Go 1.27 or newer for this course.** Course 06 uses generic methods and
course 07 uses a goroutine leak profile, and both arrived in 1.27.

If the command isn't found, your shell can't see Go's `bin` directory. The
install page has the fix for your platform.

## Understanding the problem

Let's make a folder and put a program in it:

```bash
mkdir greet && cd greet
```

Create `main.go`:

```go
package main

import "fmt"

func Greet(name string) string {
	return fmt.Sprintf("Hello, %s!", name)
}

func main() {
	fmt.Println(Greet("Ada"))
}
```

Let's run it:

```bash
go run .
```

```text
go: go.mod file not found in current directory or any parent directory; see 'go help modules'
```

It doesn't run.

Why?

The `.` asks Go to build the *package* in this directory, and a package has to
belong to a **module**: a folder with a `go.mod` file in it. We don't have one
yet.

We could get around it with `go run main.go`, which builds one file on its own.
That works today. But tests, a second file and dependencies all need the module,
so we'd only be putting it off.

Let's make one.

## Step 1: Start a module

```bash
go mod init example.com/greet
```

```text
go: creating new go.mod: module example.com/greet
```

**Before you look, what do you think is in `go.mod`?** Most build tools write a
manifest with a version, a name, a licence and a scripts block.

```bash
cat go.mod
```

```text
module example.com/greet

go 1.27.5
```

Two lines.

Let's understand what's happening:

- `example.com/greet` is the **module path**: the prefix other code would use to
  import yours.
- `go 1.27.5` records the Go version the module was written for. Go checks your
  code against it, as we'll see in step 6.
- Nothing on the internet was contacted, and nothing was downloaded.

If you plan to publish, use the real location (`github.com/yourname/greet`).
Otherwise `example.com/anything` is fine.

Keep this folder. The courses that follow keep adding files to it.

## Step 2: Run it

Let's try again:

```bash
go run .
```

```text
Hello, Ada!
```

Look at the results. `go run .` compiled the package and ran it, and left no
binary behind. You'll type that `.` constantly. It means "this directory".

`package main` plus a `func main()` is what makes a package a program you can
run. Any other package name makes a library instead.

## Step 3: Break it on purpose

Go's compiler is stricter than you might expect, and its error messages are
good. Let's find out how strict.

Add this function to the end of `main.go`:

```go
func broken() {
	var n int = "hello"
	unused := 5
}
```

There are two obvious problems. **Predict how many errors you get.** Is the
unused variable one of them?

```text
main.go:14:6: declared and not used: n
main.go:14:14: cannot use "hello" (untyped string constant) as int value in variable declaration
main.go:15:2: declared and not used: unused
```

Three.

Each line gives the file, the line and the column, then the problem. `n` counts
twice: once for the wrong type, and once because nothing ever reads it.

**An unused local variable is a compile error in Go, not a warning.** So is an
unused import. Coming from almost any other language, this feels harsh for about
a week. Then you notice you've stopped collecting dead code.

Delete `broken` before moving on.

## Step 4: Test it

Go has a test runner built in, so there's no framework to install. Create
`greet_test.go`:

```go
package main

import "testing"

func TestGreet(t *testing.T) {
	got := Greet("Ada")
	want := "Hi, Ada!"
	if got != want {
		t.Errorf("Greet(%q) = %q, want %q", "Ada", got, want)
	}
}
```

That `want` is wrong on purpose. Let's run it and read the failure before we fix
it, because you'll be reading these for the rest of the course:

```bash
go test ./...
```

```text
--- FAIL: TestGreet (0.00s)
    greet_test.go:9: Greet("Ada") = "Hello, Ada!", want "Hi, Ada!"
FAIL
FAIL	example.com/greet	0.212s
FAIL
```

Look at the second line. It's exactly what we wrote in `t.Errorf`, with the file
and line in front.

Go ships no assertion library. The convention is to print **got, then want**,
using `%q` so empty strings and stray spaces are visible.

`./...` means "this directory and everything below it". Now change `want` to
`"Hello, Ada!"` and run it again:

```text
ok  	example.com/greet	0.200s
```

Red, then green. You'll repeat that loop in every course from here on.

## Step 5: Format it

Go has no style debate. Let's mangle the spacing in `Greet`: spaces inside the
parentheses, no indent, no space after the comma:

```go
func Greet( name string ) string {
return fmt.Sprintf("Hello, %s!",name)
}
```

First, ask which files are badly formatted:

```bash
gofmt -l .
```

```text
main.go
```

Then let it fix them:

```bash
gofmt -w .
```

```go
func Greet(name string) string {
	return fmt.Sprintf("Hello, %s!", name)
}
```

`-l` lists the files that would change, and `-w` rewrites them in place.

Indentation is tabs. Nobody picked that, and nobody can change it, which is the
point. **Every Go codebase you ever open is formatted the same way.** Set your
editor to run `gofmt` on save and forget about it.

## Step 6: Vet it

Let's add a mistake to `main`:

```go
fmt.Printf("%d\n", "not a number")
```

`%d` expects a number, and we passed a string. **Does `go run .` fail?**

```text
Hello, Ada!
%!d(string=not a number)
```

No. It compiles, runs, and prints garbage.

Why?

`Printf` takes its arguments as `...any`, so as far as the compiler is
concerned, a string is as good as anything else. This is what `go vet` is for:

```bash
go vet ./...
```

```text
main.go:11:14: fmt.Printf format %d has arg "not a number" of wrong type string
```

**Vet catches code that compiles but is probably wrong.** Format strings,
unreachable code, mutexes copied by value, lost context cancellations. It's
fast, and it almost never complains about correct code.

`go test` runs a small, high-confidence part of vet on its own. The format check
is in that part, so `go test ./...` now refuses to run at all:

```text
# [example.com/greet]
main.go:11:14: fmt.Printf format %d has arg "not a number" of wrong type string
FAIL	example.com/greet [build failed]
FAIL
```

Run the full `go vet` before you commit anyway. Then remove the bad `Printf`
line.

Vet also holds you to the version in `go.mod`. Let's see it in a separate
module whose `go.mod` says `go 1.23`, with a `main.go` that calls two functions
that arrived later:

```go
package main

import (
	"fmt"
	"reflect"
	"sync"
)

type User struct{ Name string }

func main() {
	for f := range reflect.TypeFor[User]().Fields() {
		fmt.Println(f.Name)
	}
	var wg sync.WaitGroup
	wg.Go(func() {})
	wg.Wait()
}
```

`go build` and `go run .` are both happy. `go vet` isn't:

```text
main.go:12:41: reflect.(Type).Fields requires go1.26 or later (module is go1.23)
main.go:16:5: sync.(*WaitGroup).Go requires go1.25 or later (module is go1.23)
```

The build succeeds because your installed Go has both functions. But anyone
building with the Go 1.23 that `go.mod` promises would get an error. That's the
`stdversion` check, and `go test` runs it too. It stops you from shipping code
that only builds on your machine.

## Step 7: Build it

To ship a real program:

```bash
go build -o greet .
./greet
```

```text
Hello, Ada!
```

That's one self-contained file of about 2 MB, with the Go runtime inside. No
interpreter, no `node_modules`. Copy it to another machine with the same
operating system and processor type, and it runs.

## What have we built?

Let's take a step back. That small folder already has the whole toolchain
working in it.

| Command | What it does |
| --- | --- |
| `go mod init <path>` | starts a module |
| `go run .` | compiles and runs the current package |
| `go test ./...` | runs every test in the tree |
| `gofmt -w .` | formats code in place |
| `go vet ./...` | reports likely mistakes |
| `go build -o <name> .` | produces a standalone program |

And the loop you'll use in every course looks like this:

**write a test → `go test ./...` (red) → write the code → `go test ./...` (green) → `gofmt -l .` → `go vet ./...`**

The ORM uses exactly these commands. Its `go.mod` starts the same way yours
does:

```text
module github.com/marshallshelly/pebble-orm

go 1.27.0
```

And its `Makefile` is mostly the commands from the table, with a flag or two:

```makefile
build:
	@go build -o bin/pebble ./cmd/pebble

test:
	@go test -v -race ./...

fmt:
	@gofmt -s -w .
	@goimports -w .
```

`-race` turns on the race detector, which you'll meet in course 07.

Two more commands for later: `go get` adds a dependency (course 13, when we add
pgx), and `go doc` prints documentation in your terminal. Try `go doc
fmt.Printf` now.

One important thing to remember: none of these commands is optional polish. A
vet warning or a `gofmt -l` line is cheap to fix today and expensive to find in
course 09.

## Build something

Make `Greet("")` return `"Hello, stranger!"` instead of `"Hello, !"`.

Write the test **first** and watch it fail. Then fix the function and watch it
pass:

```bash
go test ./...   # red
go test ./...   # green
```

Then run `gofmt -l .` and `go vet ./...` over your work.

<details>
<summary>Compare with yours</summary>

```go
func TestGreetEmpty(t *testing.T) {
	got := Greet("")
	want := "Hello, stranger!"
	if got != want {
		t.Errorf("Greet(%q) = %q, want %q", "", got, want)
	}
}
```

Before the fix, it fails the way we'd hope:

```text
--- FAIL: TestGreetEmpty (0.00s)
    greet_test.go:17: Greet("") = "Hello, !", want "Hello, stranger!"
FAIL
FAIL	example.com/greet	0.235s
FAIL
```

Then the fix:

```go
func Greet(name string) string {
	if name == "" {
		return "Hello, stranger!"
	}
	return fmt.Sprintf("Hello, %s!", name)
}
```

```text
ok  	example.com/greet	0.246s
```

`gofmt -l .` and `go vet ./...` both print nothing, which is what "clean" looks
like.

Look at the two tests side by side. They're the same five lines with different
values. Course 09 replaces both with one table-driven test, the style you'll see
throughout real Go code.

</details>

## A folder and one file

Setting up Go turned out to be small. A folder, a two-line `go.mod`, and a
handful of commands that all ship with Go.

We tried to run code without a module and saw why Go wants one. Then we broke
the compiler, failed a test, mangled the formatting and fooled `Printf`, and
each time a built-in tool told us exactly what was wrong.

Before moving on, break things again on purpose. Add an unused import. Delete a
closing brace. Misspell `Println`. Reading an error you caused is the fastest
way to understand the one you didn't.

## Next

Go's type system, starting with the fact that there's no `null`, and what
happens instead when you declare a variable and never set it.
