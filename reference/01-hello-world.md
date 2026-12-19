# Hello world

Every language starts here, and Croft isn't going to be the one that breaks tradition. This page gets a program running, so you know your setup works before reading anything else.

## The program

A Croft program starts at its [domain](29-domain.md). This one prints a line through the built-in Console port, and that's all.

```croft
domain Program {
  calls { Console }
} = Console.print("Hello, World")
```

Save it as `hello.croft`. It needs no croft.toml, so you can run it straight away on the `desktop` target:

```sh
croft run hello.croft
```

## Adding a context

Real code lives in [contexts](02-contexts.md). Here the greeting moves into one, which exports `greet` so the domain can import it.

```croft
context Greeter {
  export { greet }

  fn greet(): String = "Hello, World"
}

domain Program {
  contexts { Greeter }
  import { greet } from Greeter
  calls { Console }
} = Console.print(greet()) // prints Hello, World
```

The domain lists the contexts it's made of, imports what it needs from them, and names the ports it calls.

## Source files

Source files end in `.croft`. On machines whose file names are limited to 8.3, they can end in `.cro` instead, and a project can mix the two.

The compiler reads either ending in capitals too, as in `CARGO.CRO`.

Without a croft.toml, the program runs on the `desktop` target. Add one to name adapters, add targets or set the program's name. The [project file](30-project-file.md) explains how.

## Comments

A comment starts with `//` and runs to the end of the line, or starts with `/*` and runs to the first `*/`. A `/* */` comment can sit in the middle of a line, as in `greet` below, or run over several lines.

```croft
// The greetings the program knows.
context Greeter {
  export { greet }

  /*
   * Says hello to someone by name.
   * Everyone gets the same greeting.
   */
  fn greet(/* who to greet */ name: String): String = "Hello, {name}"
}
```

Block comments don't nest, just as in C. A `/*` inside one is only text, and the first `*/` ends it. A `/*` with no `*/` after it is an error at the `/*`:

```
error: this comment starts here and never ends: close it with `*/`
```

A `*/` outside a comment is an error too. Inside a string, `//` and `/*` are just text.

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
croft lsp                            # the language server, for editors
```

`croft check` also checks what each target in croft.toml asks of the program, such as [`debug = false`](30-project-file.md#debugging) and the room for its [stack](30-project-file.md#room-for-the-stack), so you don't find out only when you build for it. `croft check . --target spectrum_48k` checks just that one.

`croft lsp` is the language server the editor extensions use. It gives you the errors `croft check` does as you type. The ones that need the program's C for every target, such as a stack too deep for one of them, show when you open or save a file. It also gives you hover, go to definition, completion, what a call takes while you type its arguments, and formatting. Hovering over a built-in method, such as `fold` or `split`, shows what it takes and what it does. Hovering over a `let`, a parameter, a field or a function shows how much it holds on each target in `croft.toml`, the bytes it takes, and where that size comes from: your `Length`, its value, or the target's default such as `strings_length`.

## A bigger program

The logistics fixture is a larger program to try it on. It is a small cargo shipping system, after the one in Eric Evans' _Domain-Driven Design_.

```sh
croft check tests/fixtures/logistics
croft compile tests/fixtures/logistics --target desktop
```
