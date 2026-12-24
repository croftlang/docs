# Project file

croft.toml sits beside the .croft files, like Cargo.toml in Rust. It holds what's about the build rather than the program: its name, the packages it uses, and for each target the adapters that fill its ports, the C it builds with and how much memory it has. The code never has to mention a particular machine.

## An example

Snake's croft.toml has its package, then two targets:

```toml
# Snake: the example game the compiler's tests, the glossary and the docs
# use. The game is in snake/, and the modules in platform/ fill its ports.
# Each target's adapters table says which adapter fills each port there,
# and a target builds the C its adapters name, platform/terminal.c here.

[package]
name = "snake"
version = "0.1.0"

# Played in a terminal: w, a, s and d turn the snake, q stops, and Enter
# moves it on a step.
[target.desktop]

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"

# Food comes from the xorshift generator in `std.seeded_random`, in
# place of the random numbers a desktop takes from its system by default.
std.random.between = "std.seeded_random.between"

# Played through from a script with food in fixed places, so every run
# prints the same frames.
[target.test]

[target.test.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

`[package]` gives the program's `name` and `version`. The name is also the name of its [root module](02-modules-and-imports.md), so Snake's other modules import from it with `import { Key } from snake`.

Each `[target.<name>]` table is a machine to build for. Snake's each have a `[target.<name>.adapters]` table saying which [adapter](16-ports-and-adapters.md) fills each of the game's ports. The C a target builds isn't listed here, since each adapter names its own, and a target builds the C of the adapters it takes.

The package name and each target name are made of ASCII letters, digits, `_` and `-`, and don't start with `-`. They end up in file names and on the command line that builds the C, so `croft check` reports any other name.

## What a target can say

- `[target.<name>.adapters]`, the adapter that fills each port, [The adapters table](#the-adapters-table)
- `include_folders` and `library_folders`, where to find the C libraries its adapters link, [Native C and @extern](23-native-c-and-extern.md#c-libraries)
- `main`, where the program starts, when it isn't the root module's `main`
- `machine`, the name of the machine it builds for, such as `"spectrum"`
- `[target.<name>.constants]`, values of its own for exported constants, [Sizes and Length](18-sizes-and-length.md#sizes-a-target-sets)
- `tasks`, how many [tasks](20-tasks-and-channels.md) can run at once, 16 unless it says
- `[target.<name>.server]`, a server's timeouts, sizes and processes, [Serving HTTP](21-serving-http.md#settings)
- `optimise`, whether to build [for speed or for size](#speed-or-size)
- `debug`, whether [`debug`](#debugging) is allowed
- `error_short_codes`, whether a failed check prints a [short code](#short-codes)
- `cc`, `memory` and `stack`, to [measure the program](#will-it-fit) and check it fits
- `pointer_size`, `alignment` and `struct_alignment`, how [`croft size`](#sizes-for-croft-size) lays out memory
- `max_length`, [the most a value holds](#the-most-a-value-holds)

Some settings ask more of the program on their target, such as `debug = false`, `stack` and `max_length`. `croft check` checks them on every target, and each error names the target it's for.

## The adapters table

A target's `[target.<name>.adapters]` table has a line for each port it fills. The key is the port's full name, its module and then the port, written as a TOML dotted key. The value is the full name of the adapter function that fills it, in quotes:

```toml
[target.test.adapters]
snake.pressed = "scripted_controls.pressed"
```

The adapter's own `@adapter(...)` has to name that port. Every port the target reaches needs a line, apart from the standard ones, and a port it never reaches needs none.

The last part of a key can hold one `*`, which stands for any text in the names of that module's ports. The adapter's last part then holds one too, standing for the same text, and the key's part goes in quotes, since TOML doesn't allow a `*` in a bare key:

```toml
[target.test.adapters]
snake."*" = "text_screen.*"
snake.pressed = "scripted_controls.pressed"
```

That fills `snake.clear` with `text_screen.clear`, and each of Snake's other ports with the `text_screen` adapter of the same name. `snake.pressed` matches the `*` as well, but a line naming one port wins over a line with a `*`.

Every port a `*` matches needs its adapter, whether the target reaches it or not. A `*` that matches no port is an error, and so are two lines with a `*` that match the same port, since neither would win. [Many ports in one line](16-ports-and-adapters.md#many-ports-in-one-line) shows each error.

The standard library's ports need no line, since each one has a standard adapter for the kind of machine the target's `cc` builds for. A target for the machine Croft runs on, which is what a target with no `cc` builds for, takes `std.stdio_files`, `std.system_clock`, `std.system_random`, `std.curl_http` and `std.socket_server`. A target for WASI takes `std.stdio_files`, `std.system_clock` and `std.system_random`, and one for any other machine, such as the ZX Spectrum or the Atari ST, takes `std.stdio_files`, `std.system_clock` and `std.seeded_random`.

Once the program reaches one port of a standard module, its default fills all of that module's ports, and a line in the table fills a port with another adapter instead. Snake's desktop target fills `std.random.between` from `std.seeded_random`:

```toml
[target.desktop.adapters]
std.random.between = "std.seeded_random.between"
```

`std.console`'s ports have adapters built into every target, so they need no line either, though a line can fill one with an adapter of the program's own.

A module whose adapters share a module `let mut` fills all of its ports on a target or none of them, and so do `std.stdio_files` and `std.socket_server`, whose C keeps the files and connections they have open. A line that fills one of their ports from another module is an error that gives the line to swap them all, as [Modules that keep state](16-ports-and-adapters.md#modules-that-keep-state) shows.

The old list of modules under `adapters` is an error at that line. It gives the table to write instead:

```
error: `adapters = [...]` was removed from Croft: a target names the adapter that fills each port in a table of its own. Delete this line and add this table:

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"
```

A list that only named standard adapter modules the target has by default just has to go:

```
error: `adapters = [...]` was removed from Croft, and the standard adapters it lists are the ones target `desktop` uses by default: delete this line
```

## Where a program starts

A program starts at `fn main()` in its root module. A target can start somewhere else by naming a function, with its module in front, under `main`. It takes no parameters, counts as `@io` without writing it, and doesn't need `@export`, since it's where the program starts rather than a caller.

This module plays a step of Snake's rules with no screen or keys:

```croft
// Plays a few steps of Snake's rules, with no screen or keys.
module rules

import { print } from std.console
import { Direction, new_game, steer, tick } from snake

fn run() {
  let game = steer(new_game(), Direction.Down)

  match tick(game) {
    Ok(next) -> print("Moved, with a score of {next.score}")
    Err(crash) -> print("Crashed")
  }
}
```

A third target starts there:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

[target.test.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"

# Checks the game's rules on their own.
[target.rules]
main = "rules.run"
```

It reaches no ports, so it needs no adapters table and no C. `croft run . --target rules` prints `Moved, with a score of 0`.

## Without a project file

A project doesn't need one. Without croft.toml, the program's root module is called `main`, and it runs `main` on one `desktop` target whose adapters table is empty. A program that calls a port of its own then has nothing to fill it, and `croft check` says so:

```
error: target `desktop` doesn't say what fills port `main.roll`: add a line such as `main.roll = "<module>.<adapter>"` under `[target.desktop.adapters]`
  note: there's no croft.toml, so the program has one `desktop` target that starts at `main` and fills standard ports with the standard adapters; add a croft.toml to change that
```

The standard ports need no line, so a program that only prints, reads lines, uses files or asks the time runs with no croft.toml at all.

## Which files it reads

A project is every .croft file in its folder and the folders inside it. Folders whose names start with `.` are left out, and so are folders called `target`, where croft writes its C, and `node_modules`, which holds JavaScript packages.

A folder inside it that has a croft.toml of its own is a project of its own, so croft leaves that folder and everything in it out, as Cargo does with a package kept inside another. That's how a package can keep [example programs](24-packages.md) in its own folder.

## Packages

`[dependencies]` lists the packages a program uses, each by a folder or by a git repository and a version:

```toml
[package]
name = "ferries"
version = "0.1.0"

[dependencies]
tariffs = { path = "../tariffs" }
```

The name on the left must be the `name` in the package's own croft.toml. [Packages](24-packages.md) covers writing one, fetching one with git, and choosing and updating versions.

## Picking a target

When croft.toml has only one target, `croft compile`, `croft run` and `croft size` use it without `--target`. With more than one, they need it: `croft run . --target test`.

`croft check` checks every target unless you name one with `--target`. A name croft.toml doesn't have is an error listing the ones it does:

```
error: croft.toml has no target `amiga`; it has `desktop`, `test`
```

## Runtime checks

Every target checks, while the program runs, the [constraints](07-constraints.md) without `or` that the compiler couldn't work out. When one is broken, the program stops with a message. So do arithmetic past 32 bits, dividing by zero, and text too long for where it goes. There's no setting that turns this off, so a rule you've written always holds. A target that still has the old `checks = false` is an error at that line:

```
error: `checks` under `[target.test]` has been removed: Croft always checks its constraints at run time where it can't at compile time, so delete this line
```

### Short codes

Each message is kept in the program as text, and on a small machine the messages can take more room than the checks. A target that sets `error_short_codes = true` prints a short code instead, followed by the name the message starts with:

```toml
[package]
name = "freight"
version = "0.1.0"

[target.desktop]
error_short_codes = true
```

```croft
import { arguments, print } from std.console

fn weight(crates: Int & Range(1, 40)): Int {
  crates * 25
}

fn main() {
  print("{weight(arguments().length() * 50)}")
}
```

Given an argument, this program stops with:

```
E2 weight
```

The build writes every message the program can stop with into `errors.txt`, beside the C in `target/croft/<target>`, one line for each code:

```
E1 there are more arguments than a list can hold
E2 weight: crates must satisfy Range(1, 40)
```

Every message the checks in Croft's own C can stop with has a code. Native C keeps its own messages. The codes are numbered in the order the messages come in the C, so a change to the program can change them: read them in the `errors.txt` of the build that printed them.

## Speed or size

Croft builds each target's C with the C compiler's usual optimisations, which give a balance of fast and small code. `optimise` asks for one over the other. `"speed"` is for a desktop program that does heavy work: its code runs faster, though the program usually gets bigger. `"size"` is for a small machine where every byte counts: the program gets smaller, though it may run a little slower:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop]
optimise = "speed"

[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc"
optimise = "size"
```

With GCC and Clang, `"speed"` builds with `-O3` and `"size"` with `-Os`, where a target without `optimise` gets `-O2`. z88dk has options of its own: `"speed"` builds with `-SO3`, its most thorough tidying of the finished code, and `"size"` adds `--opt-code-size` to that. A target without `optimise` gets neither, and z88dk uses whatever its `cc` says.

Here's what each one did to a few programs:

- An n-body simulation on a Mac took 0.56 seconds with `"speed"`, where it took 1.06 seconds without `optimise`. With `"size"` its code was a quarter smaller and it took 1.16 seconds.
- On the Atari ST, `"size"` made two test programs' own code 13% and 11% smaller than `-O2`. The C library is most of an ST program, so the whole program shrank by about 1%.
- On the Z80, `"size"` made three test programs 0.3% to 2% smaller, z88dk's own library included, though they ran up to 5% slower. On the Z80, neither setting changes much.

When a target sets `optimise`, `croft size` builds with the same options, so it measures the program you'll run. Anything but `"speed"` or `"size"` is an error:

```
error: `optimise` is "fast" under `[target.test]`, but it's "speed" for faster code or "size" for smaller code
```

## Debugging

[`debug` and `debug_stop`](15-built-ins.md#looking-at-a-value) work on every target. `debug = false` stops a target being built while the program calls either one, so a release can't go out with one left in. With Snake's test target set that way:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

[target.test]
debug = false

[target.test.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

and a `debug` left in `tick`, `croft check` reports it once for each target that turns it off, at the call:

```
./snake/game.croft:35:25: error: `debug` is turned off for target `test`: take it out, or remove `debug = false` from `[target.test]`
   |
35 |   if is_food(game.food, debug(head(moved))) {
   |                         ^
```

The program still builds for `desktop`, which allows it, and `croft check . --target desktop` passes.

## The most a value holds

`max_length` is the most a string, `Bytes`, list, map or set can hold on a target, so it's also the most any `Length` can ask for there. When you leave it out, it comes from the target's compiler, the first word of `cc`, as the [layout](#sizes-for-croft-size) does:

- No `cc`, or `cc`, `gcc` or `clang`, or a 32-bit or 64-bit cross-compiler Croft knows, such as `x86_64-w64-mingw32-gcc`: 2147483647, the largest `Int`.
- `zcc` or `sdcc`, any compiler starting with `m68k-`, or a compiler Croft doesn't know: 65535.

You can set it yourself, from 1 to 2147483647, on any target. It decides how much room each length takes: with a `max_length` of 65535 or less, the C keeps every length in 2 bytes, and past 65535 it takes 4. That's why the Spectrum and the ST keep 65535 unless you say otherwise.

A `Length` that asks for more than a target's `max_length` is an error on that target, at the `Length`. With `max_length = 50` on Snake's test target, the body's 60 cells are too many:

```
error: `Length(1, MOST_CELLS)` is more than target `test`'s `max_length` (50): use a smaller `Length`, or raise `max_length` under `[target.test]` in croft.toml
```

## Sizes for croft size

[`croft size`](18-sizes-and-length.md#croft-size) reports how much memory each type and function takes, and hovering in the editor shows the same sizes. Both lay things out the way the target's C compiler does. Croft works that out from the compiler's name, the first word of `cc`, without running it:

- No `cc`, or `cc`, `gcc` or `clang`: as on the machine running Croft. On a 64-bit Mac, Linux or Windows, that's 8-byte pointers, values aligned to 8 bytes, and no padding in a struct.
- `m68k-atari-mint-gcc`, or any compiler starting with `m68k-`: 4-byte pointers, values aligned to 2 bytes, and structs to 2, as on the Atari ST.
- `zcc` or `sdcc`: 2-byte pointers and no padding, as on the Z80.
- A cross-compiler named for its machine, such as `x86_64-w64-mingw32-gcc` or `aarch64-linux-gnu-gcc`: that machine's layout.

A compiler Croft doesn't know is laid out as a Z80. Three settings change the layout, and each one you write wins over the compiler's:

- `pointer_size`: the bytes a pointer takes, 2, 4 or 8.
- `alignment`: the most bytes a value is aligned to, 1, 2, 4 or 8.
- `struct_alignment`: the least bytes a struct is aligned to, 1, 2, 4 or 8.

```toml
[package]
name = "snake"
version = "0.1.0"

[target.atari_st]
pointer_size = 4
alignment = 2
struct_alignment = 2
```

These settings only change what `croft size` and the editor report. The C that Croft writes is the same.

## Will it fit?

`croft size` starts with the whole program: its code, its static data and its deepest stack, added up. Three settings tell it how to measure and what the program has to fit in:

- `cc`: the command that builds C for this target. `croft size` builds the program with it and reads back the code and static data, C library included. A target's `optimise` is added for you.
- `memory`: the bytes free for the program on this target. `croft size` shows how many are left, or how far over the program is, and fails when it doesn't fit, so a CI job can catch it.
- `stack`: the bytes the program's stack may take, 1 MiB (1048576) unless it says.

```toml
[package]
name = "snake"
version = "0.1.0"

[target.atari_st]
cc = "m68k-atari-mint-gcc"
memory = 400000

[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc"
memory = 32000
stack = 2048
```

For a GCC or Clang build, `croft size` uses the `size` tool beside the compiler, so `m68k-atari-mint-gcc` needs `m68k-atari-mint-size`. For z88dk it reads the map file `zcc` writes. `cc` runs in the shell from the generated C's folder, so z88dk can run through Docker too.

No function calls itself, so the deepest stack is always a chain of calls that ends. `croft check`, `croft compile`, `croft run` and `croft size` work it out, and when it's over `stack` they stop before the program is built, rather than let it crash when it runs out. The error names the chain and the function on it whose own variables take the most, which is where a shorter `Length` helps most. With `stack = 1024` on Snake's test target:

```
error: the deepest stack on `test` takes at least 1509 bytes, 485 more than its stack of 1024: `main` > `snake_main` > `snake_tick` > `snake_move` > `snake_tail_kept` > `croft_clear_unused` > `croft_clear`, where `snake_main` alone takes 560. Make the values in `snake_main` smaller, such as with a shorter `Length`, or raise `stack` under `[target.test]` in croft.toml
```

The names are the C functions Croft writes: `snake_tick` is `tick` in the `snake` module. The estimate doesn't count return addresses and saved registers, so set `stack` a little below what the machine really has. The editor shows this error when you open or save a file, since it needs the program's C.

### Large values

On a target whose `max_length` is past 65535, a value bigger than 64 KiB is kept in static storage instead of on the stack. You don't write anything for it. This program keeps three lists of 100,000 `Int`s, 400,004 bytes each:

```croft
import { print } from std.console

const MOST_CONTAINERS: Int = 100000

// The weight of each container on a voyage, in tonnes.
fn weights(containers: Int & Range(1, MOST_CONTAINERS)): List<Int> & Length(0, MOST_CONTAINERS) {
  let mut weights: List<Int> & Length(0, MOST_CONTAINERS) = []

  loop (let i: Int & Range(1, containers)) {
    weights = weights + [10 + i % 20]
  }

  weights
}

fn main() {
  let weights = weights(MOST_CONTAINERS)
  let heavy = weights.filter(tonnes -> tonnes > 25)
  let light = weights.filter(tonnes -> tonnes <= 25)
  print("{heavy.length()} of {weights.length()} containers are heavy, and {light.length()} are light")
}
```

On the stack they'd take 1.2 MB, more than the default stack. `croft size` counts them under static data and lists them:

```
Largest static values        Function     Bytes
`heavy` at main.croft:18     main_main   400004
`light` at main.croft:19     main_main   400004
`weights` at main.croft:17   main_main   400004
Lengths on this target are 32 bits, so a value over 64 KiB is kept in static storage instead of on the stack. Static data counts these, and the stack doesn't.
```

A copy of a value that large needs as much room again, and nothing in the source shows it, so it's an error. Most of the time Croft doesn't copy: a `let` a function gives back at its end is made straight where its caller keeps it, and `weights = weights + [40]` adds to the list where it is. A copy that's left is an error at its line:

```croft
import { print } from std.console

const MOST_CONTAINERS: Int = 100000

// The weight of each container on a voyage, in tonnes.
fn weights(containers: Int & Range(1, MOST_CONTAINERS)): List<Int> & Length(0, MOST_CONTAINERS) {
  let mut weights: List<Int> & Length(0, MOST_CONTAINERS) = []

  loop (let i: Int & Range(1, containers)) {
    weights = weights + [10 + i % 20]
  }

  weights
}

fn main() {
  let mut weights: List<Int> & Length(0, MOST_CONTAINERS) = weights(MOST_CONTAINERS)
  let before = weights
  weights = weights + [40]
  print("{before.length()} containers became {weights.length()}")
}
```

```
error: this copies `weights`, which takes 400004 bytes. Target `desktop` doesn't copy a value over 64 KiB, since a copy needs as much room again. Use `weights` itself, or give it a smaller `Length`
```

Here `let count = weights.length()`, before the assignment, keeps all that `main` needs in 4 bytes. On a Spectrum or an ST, where lengths take 2 bytes, every value stays on the stack, and values are copied as before.

## Where the C is named

croft.toml doesn't list C files, assembly files or C libraries. Each adapter names its own in its decorator, as in `@adapter(snake.clear, native: "terminal.c")`, and a target builds the C of the adapters it takes, which [Naming the C](23-native-c-and-extern.md#naming-the-c) covers. An adapter names its assembly files the same way, with `assembly:`, which [Naming the assembly](23-native-c-and-extern.md#naming-the-assembly) covers. A target still says where its C libraries are installed, with `include_folders` and `library_folders`, since that depends on the machine that builds the program.

A target's old `native` and `libraries` settings are errors that show the line to write, built from your own files:

```
error: `native` and `libraries` don't go under `[target.desktop]` any more: an adapter names its own C, and a target builds the C of the adapters it takes. Put each file on the adapters that call its natives, such as `@adapter(snake.clear, native: ["terminal.c"])` above `fn clear` in `platform/text_screen.croft`, since a path is read from the folder of the adapter's file.
```

So are the old `[adapter.<name>]` tables, and the tables for each machine inside them, in a program or a package. [Where C used to go](23-native-c-and-extern.md#where-c-used-to-go) shows each message.
