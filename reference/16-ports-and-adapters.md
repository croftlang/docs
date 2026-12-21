# Ports and adapters

A program that only works things out can't do much on its own. It needs keys pressed, a screen to draw on, a file to read or the time of day. Croft keeps every one of those at the edge of the program, behind a port: a function the program calls, with no body, whose body is filled in for each target by an adapter.

Snake's rules, in its `snake` module, never say what machine they run on. They call ports to draw a cell and to read a key, and each target in croft.toml lists the modules whose adapters fill them. The same game runs in a terminal, from a script in a test, or on any machine someone writes adapters for, without a line of the game changing.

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

@adapter(snake.clear)
fn clear() {
  native text_clear()
}

@adapter(snake.tile)
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile) {
  native text_tile(column, row, tile)
}

@adapter(snake.score)
fn score(points: Int & Range(0, 999)) {
  native text_score(points)
}

@adapter(snake.show)
fn show() {
  native text_show()
}

@adapter(snake.over)
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native text_over(message, points)
}
```

`native` calls a C function, and only an adapter can use it, so every call to C goes through a port. [Native C and @extern](23-native-c-and-extern.md) covers how the C side looks.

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

Each target in [croft.toml](19-project-file.md) lists the modules whose adapters it uses, under `adapters`. Snake has two targets:

```toml
[package]
name = "snake"
version = "0.1.0"

# Played in a terminal: w, a, s and d turn the snake, q stops, and Enter
# moves it on a step.
[target.desktop]
native = ["platform/terminal.c"]
adapters = ["text_screen", "keyboard_controls", "std.seeded_random"]

# Played through from a script with food in fixed places, so every run
# prints the same frames.
[target.test]
native = ["platform/terminal.c"]
adapters = ["text_screen", "scripted_controls", "fixed_random"]
```

Both draw with `text_screen`. The desktop target reads real keys with `keyboard_controls` and puts food at random with `std.seeded_random`, an adapter module from the [standard library](17-standard-modules.md#stdrandom). The test target plays a fixed route with `scripted_controls` and puts food in fixed places with `fixed_random`.

Every port the program reaches needs exactly one adapter among the modules a target lists. `croft check` names the port and the target when one has none:

```
error: target `test` has no adapter for port `std.random.between`: list a module with an `@adapter(std.random.between)` function in its `adapters`
```

or two:

```
error: port `snake.pressed` has more than one adapter on target `test`: `scripted_controls.pressed` and `keyboard_controls.pressed`
```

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

Since the game only reaches the world through its ports, moving it to another machine means writing adapters there and nothing else. A ZX Spectrum target would list a module whose adapters draw cells with the Spectrum's own C, and read its keyboard, beside the targets Snake already has:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop]
native = ["platform/terminal.c"]
adapters = ["text_screen", "keyboard_controls", "std.seeded_random"]

[target.test]
native = ["platform/terminal.c"]
adapters = ["text_screen", "scripted_controls", "fixed_random"]

[target.spectrum]
machine = "spectrum"
native = ["platform/spectrum.c"]
adapters = ["spectrum_screen", "spectrum_keys", "std.seeded_random"]
```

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

A port's parameters borrow what they're given, as any function's do, so a string or list parameter needs no `Length`. One written there is checked like any other constraint, as `over` does for its message.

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

The standard library's ports are declared the same way, in its modules, and imported like any other function: `import { between } from std.random`. Each one is filled by an adapter module the target lists, such as `std.seeded_random` or `std.stdio_files`. [Standard modules](17-standard-modules.md) lists them.

`std.console`'s ports, for printing and reading lines, are the exception: every target fills them itself, so croft.toml lists no adapter for them. A module the target lists can still fill one, as a test target's can to keep what's printed:

```croft
// Prints nothing, so a test only sees what the game draws.
module quiet

@adapter(std.console.print)
fn print(text: String) {}
```
