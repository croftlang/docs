# Ports and adapters

A program that only works things out can't do much on its own. It needs keys pressed, a screen to draw on, a file to read or the time of day. Croft keeps every one of those at the edge of the program, behind a port: a function the program calls, with no body, whose body is filled in for each target by an adapter.

Snake's rules, in its `snake` module, never say what machine they run on. They call ports to draw a cell and to read a key, and each target in croft.toml says which adapter fills each one. The same game runs in a terminal, from a script in a test, or on any machine someone writes adapters for, without a line of the game changing.

## Declaring a port

A port is a function with `@port` above it and no body. Snake's are in `snake/ports.croft`:

```croft
// Draws one frame at a time: clear, draw, then show.
@export
@port
fn clear()

@export
@port
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile)

@export
@port
fn score(points: Int & Range(0, 999))

@export
@port
fn show()

// Says how the game ended, with the final score.
@export
@port
fn over(message: String & Length(0, 40), points: Int & Range(0, 999))

// A key pressed since the last frame.
@export
enum Key { Nothing, Up, Down, Left, Right, Quit }

@export
@port
fn pressed(): Key
```

A port with no return type gives back `Unit`, as a function does. A port needs `@export` before an adapter in another module can fill it, and adapters usually do sit in a module of their own.

Ports say what the game needs in its own terms. `tile` says which cell and what's in it, a `Tile`, never which pixels or colours, so a machine with a text screen and one with sprites can both draw it their own way.

## Calling a port

A port is called like any other function, but only from a function marked `@io`. Snake's `draw` calls `clear`, `tile`, `score` and `show`:

```croft
@io
fn draw(game: Game) {
  clear()

  loop (let row: Int & Range(0, 23)) {
    loop (let column: Int & Range(0, 39)) {
      if row < ROWS && column < COLUMNS {
        tile(column, row, tile_at(game, Position { column, row }))
      }
    }
  }

  score(game.score)
  show()
}
```

Without `@io`, `croft check` names the first port call on the way:

```
error: `draw` calls `clear`, a port, so it needs `@io`
```

A function that calls an `@io` function needs `@io` too, so the mark spreads out from the ports to everything that reaches them. Everything else is pure, which [Functions](09-functions.md) explains. Snake's `tick`, `move` and `steer` are pure: they work out a new game from the old one, and only `main`, `draw` and `with_food` reach the outside. `main` counts as `@io` without writing it, and so does every adapter.

## Filling a port

An adapter is a function with `@adapter` above it, naming the port it fills. It takes the port's parameters and gives back what the port does. Snake's terminal screen is the `text_screen` module, which hands each call to C:

```croft
// Draws each frame as lines of text, a character for each cell.
module text_screen

import { Tile } from snake

@adapter(snake.clear, native: "terminal.c")
fn clear() {
  native text_clear()
}

@adapter(snake.tile, native: "terminal.c")
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile) {
  native text_tile(column, row, tile)
}

@adapter(snake.score, native: "terminal.c")
fn score(points: Int & Range(0, 999)) {
  native text_score(points)
}

@adapter(snake.show, native: "terminal.c")
fn show() {
  native text_show()
}

@adapter(snake.over, native: "terminal.c")
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native text_over(message, points)
}
```

`native` calls a C function, and only an adapter can use it, so every call to C goes through a port. `native: "terminal.c"` after the port names the C file that holds the function, and a target builds that file when it takes the adapter. The function is plain C, declared in a header beside it, `terminal.h`. [Native C and @extern](23-native-c-and-extern.md) covers how the C side looks.

An adapter's parameters and result have the port's types, and `croft check` names the one that doesn't:

```
error: `points` is `Int` in port function `snake.score`, found `String`
```

The constraints on a port's parameters belong to the port, and every caller keeps them, whatever adapter fills it. So an adapter either leaves them out, as Snake's `fixed_random` does below, or writes exactly the port's, as `over` does above. Any other constraint is an error, since an adapter can't change what its port promises:

```
error: `high` is `Int & AtLeast(low)` in port function `std.random.between`, found `Int & Range(0, 99)`: an adapter keeps its port's constraints, so leave them out or write the port's
```

A program only pays for the adapters it calls. When nothing in the program can reach a port, its adapter's C is left out.

## Choosing adapters for a target

Each target in [croft.toml](19-project-file.md) has a table of adapters, `[target.<name>.adapters]`, that says which adapter fills each port there. Snake has two targets:

```toml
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

Both draw with `text_screen`. The desktop target reads real keys with `keyboard_controls` and puts food at random with `std.seeded_random`, an adapter module from the [standard library](17-standard-modules.md#stdrandom). The test target plays a fixed route with `scripted_controls` and puts food in fixed places with `fixed_random`.

Each line names a port in full on the left and the adapter function that fills it in full on the right. The left side is a TOML dotted key, so `snake.pressed` is the port `pressed` in the module `snake`, and `std.random.between` is `between` in `std.random`.

The adapter's own `@adapter(...)` has to name the same port as its line. `croft check` says when it doesn't:

```
error: target `test` fills `snake.clear` with `text_screen.show`, but that adapter fills `snake.show`
```

Every port the target reaches needs a line, unless it's one of the [standard ports](#standard-ports), which have adapters of their own by default. `croft check` names the port and the target when one has none, and gives the line to add:

```
error: target `test` doesn't say what fills port `snake.pressed`: add a line such as `snake.pressed = "<module>.<adapter>"` under `[target.test.adapters]`
```

When the program has only one adapter for that port, the line it gives names it. A port the target never reaches needs no line, and a line for one is allowed.

The old way of choosing adapters, a list of modules under `adapters`, is an error. It gives the table to write instead, worked out from the modules the list named:

```
error: `adapters = [...]` was removed from Croft: a target names the adapter that fills each port in a table of its own. Delete this line and add this table:

[target.test.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

### Many ports in one line

A `*` in the last part of a key stands for any text in the names of that module's ports, and the `*` in the adapter's name stands for the same text. So `engine."screen_*" = "engine.desktop_screen_*"` fills `engine.screen_clear` with `engine.desktop_screen_clear`, and every other `engine` port whose name starts with `screen_` the same way. TOML doesn't allow a `*` in a bare key, so that part goes in quotes.

Snake's screen adapters have the same names as its ports, so one line fills all five on the test target:

```toml
[target.test.adapters]
snake."*" = "text_screen.*"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

`snake."*"` matches `pressed` too, but a line that names one port wins over a line with a `*`, so the keys still come from `scripted_controls`. Without the `snake.pressed` line, the `*` gives `pressed` an adapter that doesn't exist, since every port a `*` matches needs its adapter:

```
error: target `test` fills `snake.pressed` with `text_screen.pressed` through `snake."*" = "text_screen.*"`, but `text_screen` has no adapter called `pressed`
```

A `*` that matches no port at all is an error, since it's most likely spelled wrong. With `snake."draw_*" = "text_screen.draw_*"` in Snake's table:

```
error: `snake."draw_*"` under `[target.test.adapters]` matches no port in `snake`: check its spelling against the module's `@port` functions
```

Two lines with a `*` can't both match the same port, since neither would be the one that wins. Adding `snake."s*" = "text_screen.s*"` beside `snake."*"` gives:

```
error: `snake."*" = "text_screen.*"` and `snake."s*" = "text_screen.s*"` under `[target.test.adapters]` both match port `snake.score`: give it a line of its own, which wins over both, or change one of them so they don't overlap
```

### Modules that keep state

When a module of adapters has a module `let mut`, all of its adapters share it, so a target takes every port the module fills from it or none of them. Two standard adapter modules are the same, since their C keeps what they have open: `std.stdio_files` keeps the open files, and `std.socket_server` keeps the connections.

So a target can't fill only `std.files.write` with an adapter of its own while the rest of `std.files` comes from `std.stdio_files`. With `std.files.write = "recorded.write"` in a test target's table, `croft check` gives the line that swaps them all:

```
error: target `test` fills `std.files.write` with `recorded.write` but `std.files.read` with `std.stdio_files.read`. `std.stdio_files` keeps state that its adapters share, so its ports come from it together or not at all: to fill them all from `recorded`, write `std.files."*" = "recorded.*"` under `[target.test.adapters]`
```

Every `std.files` port then needs an adapter in `recorded`.

## Adapters written in Croft

An adapter doesn't have to call C. Snake's test target reads its keys from a list, kept in a module `let mut` so each call takes the next one:

```croft
// A route round the grid that eats two pieces of food, then turns back
// into itself.
module scripted_controls

import { Key } from snake

let mut keys: List<Key> & Length(0, 16) = [
  Key.Nothing, Key.Nothing, Key.Nothing, Key.Nothing,
  Key.Down, Key.Down, Key.Left, Key.Left, Key.Left, Key.Up, Key.Right,
  Key.Down
]

@adapter(snake.pressed)
fn pressed(): Key {
  let next = keys.first().unwrap_or(Key.Quit)
  keys = keys.drop(1)
  next
}
```

A module `let mut` is the one place a program keeps a value between calls. It's given its value when the program starts, and only `@io` functions and adapters can read or change it. It can't be exported, so another module changes it by calling a function in its own module.

`fixed_random` fills a port of the standard library, `std.random`'s `between`, the same way. It gives back the numbers in its list in turn, so the food lands in the same places every run:

```croft
// Gives back the numbers in `numbers` in turn, so food lands in the same
// places every run.
module fixed_random

let mut numbers: List<Int> & Length(0, 8) = [3, 4, 0, 0, 8, 5]

@adapter(std.random.between)
fn between(low: Int, high: Int): Int {
  let next = numbers.first().unwrap_or(low)
  numbers = numbers.drop(1) + [next]

  if next < low || next > high {
    low
  }

  next
}
```

The port is `fn between(low: Int, high: Int & AtLeast(low)): Int`. The adapter leaves off `AtLeast(low)`, since every caller has already kept it.

So `croft run . --target test` plays the same game every time, and a test can compare what it prints. It ends like this:

```
Score 2
*.........
..........
..........
...o@.....
...oooo...
..........

Hit itself. Final score 2
```

## The same game everywhere

Since the game only reaches the world through its ports, moving it to another machine means writing adapters there and nothing else. A ZX Spectrum target would take its adapters from a module that draws cells with the Spectrum's own C and one that reads its keyboard, beside the targets Snake already has:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop.adapters]
snake."*" = "text_screen.*"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

[target.test.adapters]
snake."*" = "text_screen.*"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"

[target.spectrum]
machine = "spectrum"
cc = "zcc +zx -compiler=sdcc"

[target.spectrum.adapters]
snake."*" = "spectrum_screen.*"
snake.pressed = "spectrum_keys.pressed"
```

The Spectrum's adapters name their own C, as in `@adapter(snake.clear, native: "spectrum.c")`, so the Spectrum target builds `spectrum.c` and the other two never see it. The Spectrum has no random numbers of its own to give, so `std.random` takes `std.seeded_random` there by default, and the target needs no line for it.


`croft check` checks the program for every target at once, so a port that one of them leaves unfilled shows up straight away, whichever target you happen to be running.

## Rules on a port's parameters

A port's parameters can have constraints, as any function's can, and a constraint can read the parameters before it. `std.random`'s `between` keeps `high` at or above `low`:

```croft
@export
@port
fn between(low: Int, high: Int & AtLeast(low)): Int
```

Every caller keeps it, whatever adapter fills the port. Broken by known arguments, it's an error from `croft check`:

```croft
import { between } from std.random

@io
fn roll(): Int {
  between(6, 1)
}
```

```
error: `between` is given `1` for `high`, which breaks `AtLeast(low)`, with `low` given `6`
```

Otherwise the program stops when the port is called. The message names the port and uses its names for the parameters, whatever the adapter calls them: `between: high must satisfy AtLeast(low)`.

A port's parameters borrow what they're given, as any function's do, so a string or list parameter needs no `Length`. One written there is checked like any other constraint. `over` has one on its message because its adapter passes the message to C, and Croft copies it into room that long first.

A port has nowhere to fail with a constraint's `or`, so a port that can fail gives back a `Result`, as `std.files`'s `read` does.

## What a port gives back

A port's result is made by the adapter on the other side, out of the compiler's sight. So a result that holds a string, `Bytes`, list, map or set says its `Length`:

```croft
@export
@port
fn name(): String
```

```
error: the result of port `name` needs a `Length` wherever its type holds a `String`, `Bytes`, list, map or set, since the compiler can't see where a port's results come from: write `fn name(): String & Length(0, 32)`
```

So does each item inside a parameter, such as the strings in `names: List<String & Length(0, 8)>`, since the adapter may keep them. [Sizes and Length](18-sizes-and-length.md) has the whole rule.

## Standard ports

The standard library's ports are declared the same way, in its modules, and imported like any other function: `import { between } from std.random`. Each one has a standard adapter for the kind of machine the target builds for, so a target needs no line for it. [Standard modules](17-standard-modules.md) lists them.

A line in the table fills a standard port with another adapter instead, as Snake's targets do for `std.random.between`. Once the program reaches one port of a standard module, its default adapter module fills all of that module's ports, so a line that swaps one of `std.files`'s has to swap them all, as [Modules that keep state](#modules-that-keep-state) shows.

`std.console`'s ports, for printing and reading lines, have adapters built into every target, so they need no line either. A line can still fill one with an adapter of the program's own, as a test target's can to keep what's printed:

```croft
// Prints nothing, so a test only sees what the game draws.
module quiet

@adapter(std.console.print)
fn print(text: String) {}
```

The test target names it like any other adapter:

```toml
[target.test.adapters]
std.console.print = "quiet.print"
```
