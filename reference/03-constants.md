# Constants

A constant is a named value that's fixed when the program is compiled. You give a number or a string a name once, and every place that uses it says what it means.

## Declaring constants

You declare a constant with the `const` keyword, and its name is in UPPER_SNAKE_CASE. Snake's grid is ten cells across and six down:

```croft
const COLUMNS: Int = 10
const ROWS: Int = 6
const LAST_COLUMN: Int = COLUMNS - 1
const LAST_ROW: Int = ROWS - 1
```

A constant can be worked out from other constants, in any order, and can hold any value the compiler can work out, such as a string, a list or a [struct](04-structs.md). It's private to its module unless you put [`@export`](02-modules-and-imports.md#exporting) above it.

## Using constants

You can use a constant anywhere an expression can go, including the arguments of a [constraint](07-constraints.md):

```croft
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

## Constraints on constants

A constant can have constraints after its type, joined with `&`, just like a field. Since the compiler already knows the value, `croft check` tells you straight away when it breaks one. If you make `COLUMNS` 48, you'll see:

```croft
const COLUMNS: Int & Range(4, 40) = 48
```

```
error: `COLUMNS` is `48`, which breaks `Range(4, 40)`
```

## Setting a constant for a target

A target can give an exported constant a value of its own in croft.toml, under `[target.<name>.constants]`. Your code doesn't change, and every other target keeps the value in the code:

```toml
[target.small.constants]
COLUMNS = 8
ROWS = 4
```

You can set `Int`, `Bool` and `String` constants this way. `croft check` checks your program again with each target's values, and if you try to set one the module doesn't export, you'll see:

```
error: [target.small.constants] sets `LAST_ROW`, but `snake` doesn't export `LAST_ROW`, so croft.toml can't change it
```

See [Sizes and Length](18-sizes-and-length.md) for the sizes a target sets, and [Packages](24-packages.md) for setting a package's constants.
