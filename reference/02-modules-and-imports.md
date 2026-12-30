# Modules and imports

A module is a named group of declarations. Modules let you split a program into parts that only share what they choose to, which is how Snake keeps its game rules apart from the code that draws the grid and reads the keys.

If you're coming from JavaScript or Python, the big difference is that a file isn't a module. A module is named by a line at the top of its files, so one module can span several files, and folders don't change anything.

## The root module

A file that doesn't say which module it's in belongs to the root module. That's where your program starts. The root module takes its name from the `name` under `[package]` in croft.toml, so Snake's is called `snake`. A project without a croft.toml has a root module called `main`.

## Header lines

You can declare any other module with a header line, `module <name>`, as the first line of each of its files below any comments. This is the start of Snake's `text_screen`:

```croft
// Draws each frame as lines of text, a character for each cell.
module text_screen

import { Tile } from snake

// ...
```

Module names are lowercase, with `_` between words. If you write `module Screen`, the compiler will give you an error with the name it should have:

```
error: module names are written in snake_case: `module screen`
```

Every file with the same header line is part of the same module, wherever it sits in the project, and they can see each other's declarations without importing anything.

## Exporting

Everything a module declares is private to it until you put `@export` on the line above:

```croft
@export
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

`@export` is a decorator: a line starting with `@` that says something about the declaration below it. A declaration can have several, as in `@export, @io`. Croft has seven:

| Decorator | What it says |
| --- | --- |
| `@export` | other modules can use it |
| `@io` | the function reaches outside its arguments ([Functions](09-functions.md)) |
| `@port` | the function has no body, and an adapter fills it ([Ports and adapters](16-ports-and-adapters.md)) |
| `@adapter(port)` | the function fills that port ([Ports and adapters](16-ports-and-adapters.md)) |
| `@task` | the function can run as a task of its own ([Tasks and channels](20-tasks-and-channels.md)) |
| `@extern` | C outside the program can call it ([Native C and @extern](23-native-c-and-extern.md)) |
| `@constraint` | the function is a constraint that types can use after `&` ([Constraints](07-constraints.md)) |

## Importing

A module brings in the names it needs from another module with `import { ... } from`. You import the [standard modules](17-standard-modules.md) the same way, with `std.` in front of their names:

```croft
import { Tile as Cell } from snake
import { max, min } from std.numbers
```

`as` gives an imported name an alias. You can also skip the import and write the module in front, as in `snake.Tile`. If you import a name the module doesn't export, `croft check` tells you:

```
error: module `snake` doesn't export `LAST_ROW`
```

Imports can't go round in a circle: `text_screen` imports from `snake`, so `snake` can't import from `text_screen`, directly or through other modules. That's what keeps Snake's game apart from the [ports](16-ports-and-adapters.md) the platform modules fill. A [package](24-packages.md)'s modules are imported with the package's name in front.
