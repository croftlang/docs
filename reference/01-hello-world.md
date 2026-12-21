# Hello world

Every language starts here, and Croft isn't going to be the one that breaks tradition. This page gets a program running, so you know your setup works before reading anything else.

## The program

A Croft program starts at `main`. This one prints a line with `print`, which it imports from the standard module `std.console`, and that's all.

```croft
import { print } from std.console

fn main() {
  print("Hello, World")
}
```

Save it as `hello.croft`. It needs no croft.toml, so you can run it straight away on the `desktop` target:

```sh
croft run hello.croft
```

`print` reaches outside the program to write a line, so only some functions may call it. `main` is one of them, and [Functions](09-functions.md) explains which others can.

## Adding a function

Here the greeting moves into a function of its own. `main` calls it, and the comment above it documents it.

```croft
import { print } from std.console

fn main() {
  print(greet("World"))
}

// Says hello to someone by name.
fn greet(name: String): String {
  "Hello, {name}"
}
```

A function's body goes in braces, and its last line is what it gives back. The braces in `"Hello, {name}"` write the value of `name` into the text.

Both functions are in the program's root module, the one every file without a `module` line belongs to. A bigger program splits its code into [modules](02-modules-and-imports.md).

## Source files

Source files end in `.croft`. On machines whose file names are limited to 8.3, they can end in `.cro` instead, and a project can mix the two.

The compiler reads either ending in capitals too, as in `SNAKE.CRO`.

Without a croft.toml, the program runs on the `desktop` target. Add one to name the program, add targets or list the modules that fill its ports. The [project file](19-project-file.md) explains how.

## Comments

A comment starts with `//` and runs to the end of the line, or starts with `/*` and runs to the first `*/`. A `/* */` comment can sit in the middle of a line, as in `greet` below, or run over several lines.

```croft
import { print } from std.console

/*
 * Says hello to someone by name.
 * Everyone gets the same greeting.
 */
fn greet(/* who to greet */ name: String): String {
  "Hello, {name}"
}

fn main() {
  print(greet("World")) // prints Hello, World
}
```

Block comments don't nest, just as in C. A `/*` inside one is only text, and the first `*/` ends it. A `/*` with no `*/` after it is an error at the `/*`:

```
error: this comment starts here and never ends: close it with `*/`
```

A `*/` outside a comment is an error too:

```
error: this `*/` doesn't close anything, since no `/*` comment is open here
```

Inside a string, `//` and `/*` are just text.

A `/* */` comment can go anywhere a space can. One that runs over several lines counts as a line break, the same as the line breaks inside it would. `croft fmt` keeps every comment where it is, with its text exactly as you wrote it.

A comment directly above a declaration, with no blank line between them, documents it, and editors show it when you hover over the name. Either kind of comment works. A comment at the end of a line of code belongs to that line, so it doesn't document the declaration below it. When a block comment has a column of stars down its left side, as above, the doc is shown without them.

## The croft command

The `croft` command checks, compiles, runs, measures and lays out a project, a folder or a single file. If you haven't got it yet, [install](https://croftlang.com/install) it first.

```sh
croft check .                        # check the program on every target
croft compile .                      # check and compile to C
croft run .                          # check, compile and run the C
croft size . --target spectrum_48k   # memory the program, its types and functions take
croft fmt .                          # lay out the source files in the Croft style
croft add <git address>              # add a package to croft.toml
croft lsp                            # the language server, for editors
```

`croft check` also checks what each target in croft.toml asks of the program, such as `debug = false` and the room for its stack, so you don't find out only when you build for it. `croft check . --target spectrum_48k` checks just that one. The [project file](19-project-file.md) describes both settings, and [Packages](24-packages.md) describes `croft add`.

`croft lsp` is the language server the editor extensions use. It gives you the errors `croft check` does as you type. The ones that need the program's C for every target, such as a stack too deep for one of them, show when you open or save a file. It also gives you hover, go to definition, completion, what a call takes while you type its arguments, and formatting. Hovering over a built-in method, such as `fold` or `split`, shows what it takes and what it does. Hovering over a `let`, a parameter, a field or a function shows how much it holds on each target in `croft.toml`, the bytes it takes, and where that size comes from: your `Length`, or the values it can hold.

## A bigger program

The examples in this reference come from Snake, a small game where a snake moves round a grid, eating food and growing until it hits a wall or itself. It's in the compiler's repository at [`tests/fixtures/snake`](https://github.com/croftlang/lang/tree/main/tests/fixtures/snake), and its `test` target plays a fixed route, so every run prints the same frames:

```sh
croft run tests/fixtures/snake --target test
```

Each frame is the score and the grid, with `@` for the head, `o` for the body and `*` for the food:

```
Score 1
..........
..........
.....oo...
......@...
...*......
..........
```

The run ends when the snake turns back into itself, with `Hit itself. Final score 2`. Its `desktop` target is the same game played in a terminal: w, a, s and d turn the snake, q stops, and Enter moves it on a step.
