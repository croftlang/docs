# Hello world

This chapter gets a small program running, so you know your setup works before you read anything else. If you haven't got the `croft` command yet, [install](https://croftlang.com/install) it first.

## The program

A Croft program starts at `main`. This one imports `print` from the standard module `std.console` and prints a single line:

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

Save it as `hello.croft` and run it:

```sh
croft run hello.croft
```

A function's body goes in braces, and its last line is what it returns. The braces in `"Hello, {name}"` put the value of `name` into the string. `print` reaches outside the program, so only some functions can call it, and `main` is one of them. [Functions](09-functions.md) explains which others can. Once your program grows, you can split it into [modules](02-modules-and-imports.md).

## Source files

Source files end in `.croft`, or `.cro` on machines that limit file names to 8.3. A single file runs on the `desktop` target without a croft.toml. You'll add one when you want to name the program, add targets or choose which adapters fill its ports. See [The project file](19-project-file.md) for more information.

## Comments

A `//` comment runs to the end of the line, and a `/*` comment runs to the next `*/`. Block comments don't nest, just as in C. If you forget to close one, the compiler will give you an error pointing to the `/*`:

```
error: this comment starts here and never ends: close it with `*/`
```

## The croft command

The `croft` command works on a project folder or a single file. Add `--target <name>` to work on just one target, and see [Packages](24-packages.md) for `croft add`:

```sh
croft check .                        # check the program on every target
croft compile .                      # check and compile to C
croft run .                          # check, compile and run the C
croft size . --target spectrum_48k   # memory the program, its types and functions take
croft fmt .                          # lay out the source files in the Croft style
croft add <git address>              # add a package to croft.toml
croft lsp                            # the language server, for editors
```

## A bigger program

The examples in this reference come from Snake, a small game where a snake moves round a grid, eating food and growing. You'll find it in the compiler's repository at [`tests/fixtures/snake`](https://github.com/croftlang/lang/tree/main/tests/fixtures/snake). Its `test` target plays a fixed route, so `croft run tests/fixtures/snake --target test` prints the same frames every time.
