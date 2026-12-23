# Modules and imports

A module is a named group of declarations. Snake keeps the game in one module and the code that draws it and reads the keys in others, so the game never needs to know whether it's drawn in a terminal or on a Spectrum.

## The root module

A file that doesn't say which module it's in belongs to the root module. That's where the program starts: its `main` is the root module's `main`.

The root module is named after the package, the `name` under `[package]` in croft.toml. Snake's is called `snake`:

```toml
[package]
name = "snake"
version = "0.1.0"
```

A project without a croft.toml has a root module called `main`.

Snake's game is all in its root module, spread over five files in a folder called `snake`. None of them has a header line, so they're all part of `snake`. This is how `grid.croft` starts:

```croft
// The grid the snake moves on, and the ways it can move across it.

@export
const COLUMNS: Int & Range(4, 40) = 10
@export
const ROWS: Int & Range(4, 24) = 6
const LAST_COLUMN: Int = COLUMNS - 1
const LAST_ROW: Int = ROWS - 1

// A cell of the grid, counted from the top left.
@export
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}

@export
enum Direction { Up, Down, Left, Right }
```

## Header lines

Any other module is named by a header line, the first line of each of its files below any comments: `module text_screen`. Everything below it, to the end of the file, belongs to that module. This is Snake's `text_screen`, which draws each frame as lines of text:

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

Its functions are [adapters](16-ports-and-adapters.md), which fill the ports the game draws with.

A module's name is lowercase, with `_` between words. `module Screen` is an error that shows the name it should have:

```
error: module names are written in snake_case: `module screen`
```

Every file with the same header line is part of the same module, wherever it sits in the project. Folders are only for you, so `text_screen` could live in `platform/`, `screen/` or beside the game's files. The files of one module see each other's declarations, and whatever any of them imports, without importing anything from each other.

## Exporting

Everything a module declares is private to it until it has `@export` on the line above:

```croft
@export
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

`Position` can be used by every module, while `LAST_COLUMN` and `LAST_ROW` in `grid.croft` above stay inside `snake`. `@export` is a decorator, a line starting with `@` that says something about the declaration below it. A declaration can have several decorators on the lines above it, and those sharing a line have commas between them, as in `@export, @io`. Croft has seven, and the chapters that use them describe each one:

| Decorator | What it says |
| --- | --- |
| `@export` | other modules may use it |
| `@io` | the function reaches outside its arguments ([Functions](09-functions.md)) |
| `@port` | the function has no body, and an adapter fills it ([Ports and adapters](16-ports-and-adapters.md)) |
| `@adapter(port)` | the function fills that port ([Ports and adapters](16-ports-and-adapters.md)) |
| `@task` | the function can run as a task of its own ([Tasks and channels](20-tasks-and-channels.md)) |
| `@extern` | C outside the program may call it ([Native C and @extern](23-native-c-and-extern.md)) |
| `@constraint` | the checker calls the function on values whose type names it after `&` ([Constraints](07-constraints.md#declaring-a-constraint)) |

Any other name after `@` is an error that lists these.

Everything with parameters that gets called is a function written with `fn`, and a decorator above it says when, where or by whom it's called. A keyword makes something that isn't a function: a `struct`, an `error`, an `enum`, a `const`, a `module`, a `channel` or a `signature`. A type that holds functions is a named signature, written with the `signature` keyword ([Named signatures](22-named-signatures.md)), since it's a type and the function passed in for it is what's called. It takes `@export` and `@io` above it like a function does.

## Importing

Another module brings in the names it needs with `import { ... } from`. `text_screen` above imports `Tile` from the root module, by the package's name:

```croft
import { Tile } from snake
```

The [standard modules](17-standard-modules.md) are imported the same way, with `std.` in front of their names. Snake's `snake.croft` imports two functions from `std.numbers`:

```croft
import { max, min } from std.numbers
```

Importing a name the module doesn't export is an error:

```
error: module `snake` doesn't export `LAST_ROW`
```

When another name reads better, give one an alias with `as`. The alias takes the place of its own name, so the name it had isn't known in the importing module:

```croft
import { Tile as Cell } from snake
```

An alias can be in any case, and is used just like the name itself. A standard module's built-in method can take one too. After this import, `text.padded(3, "0")` pads `text` with zeros to three characters, and `pad_left` is known by its alias:

```croft
import { pad_left as padded } from std.text
```

`croft fmt` puts a file's imports in order: the one-line ones first, shortest to longest, then any that run over several lines.

## Writing the module in front

A name can also be written with its module in front, as in `snake.Tile` or `std.time.Date`. It needs no import, as long as the module exports the name, so `text_screen` could leave out its import and write the type in full:

```croft
@adapter(snake.tile, native: "terminal.c")
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: snake.Tile) {
  native text_tile(column, row, tile)
}
```

`@adapter(snake.tile, native: "terminal.c")` names the port the same way.

## No circles

Imports can't go round in a circle. `text_screen` imports from `snake`, so `snake` can't import from `text_screen`, directly or through other modules. The error names each module on the way round:

```
error: modules can't import from each other in a cycle: `snake` imports from `text_screen`, which imports from `snake`
```

That's what keeps Snake's game apart from the machine it runs on. The game declares the [ports](16-ports-and-adapters.md) it needs, the platform modules import from the game to fill them, and nothing in the game names a platform module.

A [package](24-packages.md)'s modules are imported in the same way, with the package's name in front.
