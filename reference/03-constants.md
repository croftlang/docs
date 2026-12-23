# Constants

A constant is a named value fixed when the program is compiled. Give a number or a string a name once, and every use of it says what it means.

## Declaring constants

Constant names are in UPPER_SNAKE_CASE. Snake's grid is ten cells across and six down, and the snake can grow to fill it:

```croft
const COLUMNS: Int = 10
const ROWS: Int = 6
const LAST_COLUMN: Int = COLUMNS - 1
const LAST_ROW: Int = ROWS - 1

// The longest the snake can grow: every cell of the grid.
const MOST_CELLS: Int = COLUMNS * ROWS

// How many cells the snake grows by for each piece of food.
const GROWTH: Int = 2
```

A constant can be worked out from others, as `LAST_COLUMN` and `MOST_CELLS` are, in any order. It can hold any value the compiler can work out, such as a string, a list or a [struct](04-structs.md):

```croft
const TITLE: String = "Snake"
const SPEEDS: List<Int> = [1, 2, 4]
const START: Position = Position { column: 2, row: 2 }
```

A constant is private to its module unless it has [`@export`](02-modules-and-imports.md#exporting) above it.

## Using constants

A constant can be used anywhere an expression can. That includes the arguments of a [constraint](07-constraints.md), so a `Position` can never be off the grid:

```croft
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

## Constraints on constants

A constant can take [constraints](07-constraints.md) after its type, joined with `&`, as a field does. Snake's grid can be from 4 to 40 cells across and from 4 to 24 down:

```croft
@export
const COLUMNS: Int & Range(4, 40) = 10
@export
const ROWS: Int & Range(4, 24) = 6
```

A constant's value is known when the program is compiled, so `croft check` tells you when it breaks one. Make the grid 48 cells across and it says:

```
error: `COLUMNS` is `48`, which breaks `Range(4, 40)`
```

A string, `Bytes` or list constant is as long as its value, so it needs no `Length`. A `Length` written on one is checked against its value like any other constraint:

```croft
// error: `GREETING` is `"Welcome to Snake"`, which breaks `Length(0, 10)`
const GREETING: String & Length(0, 10) = "Welcome to Snake"
```

## Setting a constant for a target

A target can give an exported constant a value of its own in croft.toml, under `[target.<name>.constants]`. The code is unchanged, and every other target keeps its value. This target plays Snake on a grid eight cells across and four down:

```toml
[target.small]
native = ["platform/terminal.c"]

[target.small.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"

[target.small.constants]
COLUMNS = 8
ROWS = 4
```

On `small`, `COLUMNS` is 8, and `LAST_COLUMN`, worked out from it, is 7. On every other target they're 10 and 9. So `croft run . --target small` plays the same route on the smaller grid, where it hits the wall sooner:

```
Score 1
...*....
........
.....oo.
......@.

Hit the wall. Final score 1
```

Only a constant its module exports can be set. A constant a module keeps to itself might hold something up inside it, so croft.toml can't change it:

```
error: [target.small.constants] sets `LAST_ROW`, but `snake` doesn't export `LAST_ROW`, so croft.toml can't change it
```

A constant of the program's own is written as its bare name, `COLUMNS`. When two of its modules export a constant with that name, `croft check` asks which one you mean, such as `"snake.COLUMNS"`. A [package](24-packages.md)'s constant is written with its package and module in front, as the program's code names it: `"air.screen.COLUMNS"`. A name with dots goes in quotes, so TOML doesn't read the dots as tables. A name that isn't an exported constant is an error, with the nearest one if there is one:

```
error: [target.small.constants] sets `COLUMS`, but no module exports a constant by that name. Did you mean `COLUMNS`?
```

croft.toml can set `Int`, `Bool` and `String` constants, with a whole number, `true` or `false`, or text.

`croft check` checks the program again for each target that sets constants, so every constraint that reads them is checked against that target's values. Each value has to keep the constant's own constraints:

```
error: [target.small.constants] sets `ROWS` to 2, but `ROWS` must satisfy `Range(4, 24)`
```

A value that only breaks a rule on one target says which, and what the constants it reads are there. Snake's first piece of food is at column 6, which is on a grid ten cells across. Make the grid six across and `croft check` says:

```
error: on target `small`, `Position` is given `6` for `column`, which breaks `Range(0, LAST_COLUMN)`, and `LAST_COLUMN` is 5 there
```

Each target is checked with its own values only, so a target can raise a constant past the code's value as well as lower it, and the code's value is checked only on the targets that don't set it.

The C gets the target's values too, so [native C](23-native-c-and-extern.md) reading `snake_COLUMNS` from `program.h` sees 8 on `small`. Hovering over a constant in your editor shows the value in the code and what each target sets it to.
