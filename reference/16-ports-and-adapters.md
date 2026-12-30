# Ports and adapters

Ports and adapters are one of the core mechanics of the Croft language. They're how your program reaches the outside world: calling native C or assembly, querying a database or connecting to an external API.

## Declaring a port

A port is a function with `@port` above it and no body. Snake's are in `snake/ports.croft`:

```croft
// Draws one frame at a time: clear, draw, then show.
@export, @port
fn clear()

@export, @port
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile)

@export, @port
fn score(points: Int & Range(0, 999))

@export, @port
fn show()

// Says how the game ended, with the final score.
@export, @port
fn over(message: String & Length(0, 40), points: Int & Range(0, 999))

// A key pressed since the last frame.
@export
enum Key { Nothing, Up, Down, Left, Right, Quit }

@export, @port
fn pressed(): Key
```

You can think of a port as a contract: it declares what an adapter needs to implement. This is similar to how interfaces work in other languages, such as PHP or TypeScript.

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

Without `@io`, `croft check` will throw a compiler error as follows:

```
error: `draw` calls `clear`, a port, so it needs `@io`
```

A function that calls an `@io` function needs `@io` too, so the mark spreads out from the ports to everything that reaches them. Everything else is a pure function, which [Functions](09-functions.md) explains.

## Filling a port

An adapter is a function that declares a `@adapter` decorator above it, naming which port it fills. It must take the port's parameters and return what the port expects.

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

The `native` keyword allows you to call a C function, and only an adapter can do it, so every call to C goes through a port. `native: "terminal.c"` after the port names the C file that holds the function, and a target builds that file when it takes the adapter. The function is plain C, declared in a header beside it, `terminal.h`. [Native C and @extern](23-native-c-and-extern.md) covers how the C side looks.

An adapter doesn't have to call C, though. You can write one in plain Croft, which is handy for tests. Snake's test target reads its keys from a list, kept in a module `let mut` so each call takes the next one:

```croft
module scripted_controls

import { Key } from snake

let mut keys: List<Key> & Length(0, 16) = [
  Key.Nothing, Key.Nothing, Key.Down, Key.Left, Key.Up
]

@adapter(snake.pressed)
fn pressed(): Key {
  let next = keys.first().unwrap_or(Key.Quit)
  keys = keys.drop(1)
  next
}
```

A module `let mut` is the one place your program can keep a value between calls, and only `@io` functions and adapters can read or change it.

An adapter's parameters and result have the port's types, and `croft check` names the one that doesn't:

```
error: `points` is `Int` in port function `snake.score`, found `String`
```

Constraints on a port's parameters belong to the port, so every adapter that fills it follows them too. An adapter can either leave the constraints out or write exactly the same ones as the port. If it writes different ones, the compiler will throw an error, since an adapter can't change what its port promises:

```
error: `high` is `Int & AtLeast(low)` in port function `std.random.between`, found `Int & Range(0, 99)`: an adapter keeps its port's constraints, so leave them out or write the port's
```

An exported program's size is dictated by the adapters it actually uses. If nothing in your program can reach a port, its adapter's C is left out, so it doesn't add to the final size of the program.

## Choosing adapters for a target

You can define which adapters fill which ports for a target in [croft.toml](19-project-file.md):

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

### Wildcard adapters

A `*` declared in the last part of a key stands for any text in the names of that module's ports, and the `*` in the adapter's name stands for the same. So `engine."screen_*" = "engine.desktop_screen_*"` fills `engine.screen_clear` with `engine.desktop_screen_clear`, and every other `engine` port whose name starts with `screen_` in the same way.

_The TOML standard doesn't allow a `*` in a bare key, so that part goes in quotes._

## The same program everywhere

Since a program only reaches the outside world through ports, moving it to another target means writing new adapters and nothing else. A ZX Spectrum target would take its adapters from a module that draws cells with the Spectrum's own C and one that reads its keyboard. See this example:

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

## Rules on a port's parameters

A port's parameters can have constraints, as any function's can, and a constraint can read the parameters before it. `std.random`'s `between` keeps `high` at or above `low`:

```croft
@export, @port
fn between(low: Int, high: Int & AtLeast(low)): Int
```

Every caller then must stick to that, regardless of which adapter fills the port. If it's broken by known arguments, it's an error from `croft check`:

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

If the arguments aren't known until the program runs, the check happens when the port is called instead, and the program stops if it's broken.

A port can't fail with a constraint's `or`, so if yours can fail, have it return a `Result`, as `std.files`'s `read` does. See [Errors](10-errors.md) for more information.

## What a port returns

A port's result is made by the adapter on the other side, out of the compiler's sight. So a result that holds a string, `Bytes`, list, map or set needs to declare its `Length`:

```croft
@export, @port
fn name(): String
```

```
error: the result of port `name` needs a `Length` wherever its type holds a `String`, `Bytes`, list, map or set, since the compiler can't see where a port's results come from: write `fn name(): String & Length(0, 32)`
```

The same is true for each item inside a parameter, such as the strings in `names: List<String & Length(0, 8)>`. See [Sizes and Length](18-sizes-and-length.md) for more information.

## Standard ports

The standard library's ports are declared in the same way, in its modules, and imported like any other function: `import { between } from std.random`. Each of them has a standard adapter for the type of machine the target builds for. See [Standard modules](17-standard-modules.md) for more information on standard ports.

You can also fill a standard port with an adapter of your own. This one prints nothing, so a test only sees what the game draws:

```croft
module quiet

@adapter(std.console.print)
fn print(text: String) {}
```

The test target names it like any other adapter:

```toml
[target.test.adapters]
std.console.print = "quiet.print"
```

### Modules that keep state

Some standard adapter modules keep state that their adapters share. `std.stdio_files` keeps the files it has open, for example, so a target has to take all of `std.files`'s ports from it or none of them. If you override just one, the compiler will tell you what to write instead:

```
error: target `test` fills `std.files.write` with `recorded.write` but `std.files.read` with `std.stdio_files.read`. `std.stdio_files` keeps state that its adapters share, so its ports come from it together or not at all: to fill them all from `recorded`, write `std.files."*" = "recorded.*"` under `[target.test.adapters]`
```
