# Project file

croft.toml sits beside your .croft files and describes the build: the program's name, the packages it uses, and the targets it builds for. If you've used Cargo.toml in Rust, it plays the same part. Each target says which adapters fill its ports, how its C is built and how much memory it has, so your code never has to mention a particular machine.

## An example

Snake's croft.toml has its package, then two targets:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop]

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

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

Each `[target.<name>]` table is a machine you build for. Package and target names can use ASCII letters, digits, `_` and `-`, and can't start with `-`.

## What a target can say

- `[target.<name>.adapters]`, the adapter that fills each port, see [The adapters table](#the-adapters-table)
- `include_folders` and `library_folders`, where to find the C libraries its adapters link, see [Native C and @extern](23-native-c-and-extern.md#c-libraries)
- `main`, where the program starts, when it isn't the root module's `main`
- `machine`, the name of the machine it builds for, such as `"spectrum"`
- `[target.<name>.constants]`, its own values for exported constants, see [Sizes and Length](18-sizes-and-length.md#sizes-a-target-sets)
- `tasks`, how many [tasks](20-tasks-and-channels.md) can run at once, 16 by default
- `[target.<name>.server]`, a server's timeouts, sizes and processes, see [Serving HTTP](21-serving-http.md#settings)
- `optimise`, whether to build [for speed or for size](#speed-or-size)
- `debug`, whether [`debug`](#debugging) is allowed
- `error_short_codes`, whether a failed check prints a [short code](#short-codes)
- `cc`, `memory` and `stack`, to [measure the program](#will-it-fit) and check it fits
- `pointer_size`, `alignment` and `struct_alignment`, how [`croft size`](#sizes-for-croft-size) lays out memory
- `max_length`, [the most a value holds](#the-most-a-value-holds)

## The adapters table

A target's `[target.<name>.adapters]` table has a line for each port it fills. The key is the port's full name, written as a TOML dotted key, and the value is the adapter function's full name in quotes:

```toml
[target.test.adapters]
snake.pressed = "scripted_controls.pressed"
```

Every port the target reaches needs a line, apart from the standard library's. You can fill many of a module's ports in one line with a `*`, which stands for the same text on both sides. The key's last part needs quotes, since TOML doesn't allow a bare `*`:

```toml
[target.test.adapters]
snake."*" = "text_screen.*"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

A line that names one port wins over a line with a `*`. [Ports and adapters](16-ports-and-adapters.md) covers wildcards in more detail.

The standard library's ports don't need a line, because each target gets standard adapters for the machine its `cc` builds for:

- the machine Croft runs on (no `cc`, or a desktop compiler): `std.stdio_files`, `std.system_clock`, `std.system_random`, `std.curl_http` and `std.socket_server`
- WASI: `std.stdio_files`, `std.system_clock` and `std.system_random`
- any other machine, such as the ZX Spectrum or the Atari ST: `std.stdio_files`, `std.system_clock` and `std.seeded_random`

`std.console`'s ports have adapters built into every target. You can still swap any standard adapter for another, as Snake's desktop target does for `std.random.between`.

## Where a program starts

A program starts at `fn main()` in its root module. You can start a target somewhere else by setting `main` to a function's full name. That function takes no parameters and counts as `@io` without you writing it.

```toml
[target.rules]
main = "rules.run"
```

## Without a project file

You don't need a croft.toml. Without one, the root module is called `main` and the program has a single `desktop` target that only uses the standard adapters. That's enough for a program that prints, reads lines, uses files or asks the time. If your program declares a port of its own, the compiler will give you an error, since there's nothing to fill it:

```
error: target `desktop` doesn't say what fills port `main.roll`: add a line such as `main.roll = "<module>.<adapter>"` under `[target.desktop.adapters]`
  note: there's no croft.toml, so the program has one `desktop` target that starts at `main` and fills standard ports with the standard adapters; add a croft.toml to change that
```

## Which files it reads

A project is every .croft file in its folder and the folders below it. Croft skips folders whose names start with `.`, along with `target` (where it writes its C) and `node_modules`. A folder with its own croft.toml is a separate project, so Croft leaves that out too. That's how a package can keep [example programs](24-packages.md) inside it.

## Packages

`[dependencies]` lists the packages your program uses, each by a folder or by a git repository and a version:

```toml
[package]
name = "ferries"
version = "0.1.0"

[dependencies]
tariffs = { path = "../tariffs" }
```

The name on the left must match the `name` in the package's own croft.toml. See [Packages](24-packages.md) for more information.

## Picking a target

When croft.toml has one target, `croft compile`, `croft run` and `croft size` use it. With more than one, you pick with `--target`, as in `croft run . --target test`. `croft check` checks every target unless you name one. A name that isn't in croft.toml is an error that lists the ones that are:

```
error: croft.toml has no target `amiga`; it has `desktop`, `test`
```

## Runtime checks

Every target checks the [constraints](07-constraints.md) the compiler couldn't prove while the program runs. A broken one stops the program with a message, and so do arithmetic past 32 bits, dividing by zero and text too long for where it goes. You can't turn these checks off.

### Short codes

On a small machine the messages can take more room than the checks. If you set `error_short_codes = true`, the target prints a short code instead, followed by the name the message starts with:

```toml
[target.desktop]
error_short_codes = true
```

A broken constraint on a function `weight`'s parameter then stops the program with `E2 weight`, and the build writes each code's full message to `errors.txt` beside the C in `target/croft/<target>`:

```
E1 there are more arguments than a list can hold
E2 weight: crates must satisfy Range(1, 40)
```

The codes can change when the program does, so read them from the `errors.txt` of the build that printed them.

## Speed or size

By default Croft builds with the C compiler's usual balance of fast and small. You can set `optimise = "speed"` for faster code, which is usually bigger, or `optimise = "size"` for smaller code that may run a little slower:

```toml
[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc"
optimise = "size"
```

With GCC and Clang, `"speed"` builds with `-O3`, `"size"` with `-Os`, and no setting with `-O2`. With z88dk, `"speed"` builds with `-SO3` and `"size"` adds `--opt-code-size`.

## Debugging

[`debug` and `debug_stop`](15-built-ins.md#looking-at-a-value) work on every target. Setting `debug = false` stops a target building while the program still calls either one, so a release can't go out with one left in:

```toml
[target.test]
debug = false
```

With a `debug` left in Snake's `tick`, `croft check` points to the call:

```
./snake/game.croft:35:25: error: `debug` is turned off for target `test`: take it out, or remove `debug = false` from `[target.test]`
   |
35 |   if is_food(game.food, debug(head(moved))) {
   |                         ^
```

## The most a value holds

`max_length` is the most a string, `Bytes`, list, map or set can hold on a target, so it's also the largest `Length` you can ask for there. If you leave it out, it's 2147483647 for no `cc`, `cc`, `gcc`, `clang` and the 32-bit and 64-bit cross-compilers Croft knows, and 65535 for `zcc`, `sdcc`, `m68k-` compilers and any compiler Croft doesn't know.

A `Length` above the target's `max_length` is an error. With `max_length = 50` on Snake's test target:

```
error: `Length(1, MOST_CELLS)` is more than target `test`'s `max_length` (50): use a smaller `Length`, or raise `max_length` under `[target.test]` in croft.toml
```

## Sizes for croft size

[`croft size`](18-sizes-and-length.md#croft-size) and the editor lay out memory the way the target's C compiler would, worked out from the first word of `cc`. You can override that with three settings:

- `pointer_size`, the bytes a pointer takes: 2, 4 or 8
- `alignment`, the most bytes a value is aligned to: 1, 2, 4 or 8
- `struct_alignment`, the least bytes a struct is aligned to: 1, 2, 4 or 8

```toml
[target.atari_st]
pointer_size = 4
alignment = 2
struct_alignment = 2
```

They only change what `croft size` and the editor report, not the C that Croft writes.

## Will it fit?

`croft size` adds up the program's code, static data and deepest stack. Three settings tell it how to measure and what the program has to fit in:

- `cc`, the command that builds C for this target. `croft size` builds with it to measure the code and static data.
- `memory`, the bytes free for the program. `croft size` fails when the program doesn't fit, so a CI job can catch it.
- `stack`, the bytes the stack can take, 1048576 (1 MiB) by default.

```toml
[target.atari_st]
cc = "m68k-atari-mint-gcc"
memory = 400000

[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc"
memory = 32000
stack = 2048
```

No Croft function calls itself, so the compiler can work out the deepest chain of calls. If it takes more than `stack`, you'll get an error before the program is built. With `stack = 1024` on Snake's test target:

```
error: the deepest stack on `test` takes at least 1506 bytes, 482 more than its stack of 1024: `main` > `snake_main` > `snake_tick` > `snake_move` > `snake_tail_kept` > `croft_clear_unused` > `croft_clear`, where `snake_main` alone takes 557. Make the values in `snake_main` smaller, such as with a shorter `Length`, or raise `stack` under `[target.test]` in croft.toml
```

The estimate doesn't count return addresses or saved registers, so set `stack` a little below what the machine really has.

### Large values

On a target whose `max_length` is above 65535, Croft keeps any value over 64 KiB in static storage instead of on the stack. Copying one is an error:

```
error: this copies `weights`, which takes 400004 bytes. Target `desktop` doesn't copy a value over 64 KiB, since a copy needs as much room again. Use `weights` itself, or give it a smaller `Length`
```

## Where the C is named

croft.toml doesn't list C files, assembly files or libraries. Each adapter names its own, as in `@adapter(snake.clear, native: "terminal.c")`, and a target only says where its C libraries are installed, with `include_folders` and `library_folders`. See [Native C and @extern](23-native-c-and-extern.md) for more information.
