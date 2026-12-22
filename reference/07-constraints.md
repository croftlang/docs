# Constraints

A constraint is a rule a value must keep. You attach it to a type with `&`, and the compiler holds every value of that type to it: when it can work the value out, a broken rule is an error from `croft check`, and otherwise the program checks it while it runs.

## Attaching a constraint

`&` after a type attaches a constraint to it. The rule goes wherever a type is written: on a field, a parameter, a result, a `let`, a constant, a loop counter, or a type inside angle brackets.

```croft
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

So a `Position` can never be off the grid. Make one at column 12 on a grid ten cells across and `croft check` says:

```
error: `Position` is given `12` for `column`, which breaks `Range(0, LAST_COLUMN)`
```

Several constraints chain with more `&`s, and the value must keep each of them:

```croft
fn half(steps: Int & Range(0, 98) & Even): Int {
  steps / 2
}
```

Between two values, rather than after a type, `&` is still the bit operator, as in `bits & 0x0F`.

## Range and Length

Two constraints are built in. `Range(low, high)` limits a number, both ends included, and `Length(low, high)` limits how many items a list holds or how many bytes a string holds. `Length` with one argument means exactly that long, so `Length(4)` is exactly 4.

```croft
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction
  // Cells still to grow by. The tail stays put while this is above 0.
  growing: Int & Range(0, 9)
}
```

A `Length` counts bytes, as `length()` does, so `é` takes two. A string, `Bytes`, list, map or set holds at most its target's `max_length`, and a `Length` can't ask for more than that. The [project file](19-project-file.md) gives each machine's.

`Range` also limits a `Float` or a `Decimal`, with bounds of its own type or whole numbers.

The compiler uses both to decide how much memory a value takes. `growing` above is kept in one byte, and arithmetic on it is worked out in 16 bits where that's enough. A `Length` says how much room a field's list or string is kept in, as [Sizes and Length](18-sizes-and-length.md) explains.

## Inside angle brackets

A constraint inside the brackets of a type applies to every item, key or value of that type, and to the value inside a `Some` or an `Ok`:

```croft
struct Snake {
  body: List<Position & OnGrid> & Length(1, MOST_CELLS)
  heading: Direction
  growing: Int & Range(0, 9)
}
```

There, every cell of the body is on the grid, and the `&` after the `>` is about the list itself. Maps and options work the same way: `Map<String & Length(0, 64), Int & Range(0, 9)>`, `Option<Int & Range(1, 99)>`. A `Length` inside the brackets sizes those items, so each takes no more room than it allows.

A `Result`'s error type takes none, since each error is checked by its own fields where it's made.

## Declaring a constraint

Besides `Range` and `Length`, a constraint is a function with `@constraint` above it. Its first parameter is the value being checked, and it gives back a `Bool` that's `true` when the value keeps the rule:

```croft
// The cell is on the grid this game is played on.
@constraint
fn OnGrid(position: Position): Bool {
  position.column < COLUMNS && position.row < ROWS
}
```

It's used by its name after `&`, with the first argument left out, since that's the value it's attached to: `position: Position & OnGrid`. It can only go on a value of its first parameter's type.

Any parameters after the first are settings, given where it's used:

```croft
@constraint
fn Even(number: Int): Bool {
  number % 2 == 0
}

@constraint
fn Inside(position: Position, columns: Int, rows: Int): Bool {
  Range(position.column, 0, columns - 1) && Range(position.row, 0, rows - 1)
}

fn corner(position: Position & Inside(4, 4)): Position {
  position
}
```

`Inside` calls `Range` as a function, with the value it checks as the first argument. Any constraint can be called that way from another.

A constraint function is an ordinary pure function too, so any body can call it with all its arguments, the value first:

```croft
@constraint
fn AtLeast(value: Int, low: Int): Bool {
  value >= low
}

fn passed(score: Int): String {
  if AtLeast(score, 10) {
    "passed"
  }

  "try again"
}
```

Its name is written in PascalCase, since it's used in types beside `Range` and `Length`. Every other function's name is in snake_case, and the compiler says which a name should be:

```
error: constraint function `at_least` should be written in PascalCase, since it's used in types beside `Range` and `Length`
```

Its body is pure. The compiler runs a constraint to check the values it already knows, so it can't be `@io`, and it can't call a port or a function that's `@io`, read or change a module's `let mut`, or use a channel:

```
error: `@io` can't go on constraint function `Loud`: the compiler runs a constraint to check the values it already knows, so its body must be pure
```

For the same reason it can't be a `@port`, an `@adapter`, a `@task` or `@extern`. `@export` shares it with other modules, as it does any function, and another module imports it by name: `import { AtLeast } from std.numbers`. It gives back a `Bool` and nothing else:

```
error: constraint function `Even` gives back `Int`, but a constraint gives back a `Bool`, which is true when the value keeps the rule: write `fn Even(number: Int): Bool { ... }` with `@constraint` on the line above
```

A constraint's arguments are given by place or all by name, as a function's are, and their names leave out the value it checks: `Range(low: 0, high: 99)`.

A constraint reads a string or a list where it is, so its parameter takes one of any length, and needs no `Length` of its own. A `Length` written on that parameter is checked like any other constraint.

## Reading other parameters

A parameter's constraints can read the parameters before it. `std.random` keeps `between`'s `high` at or above its `low` with `std.numbers`'s `AtLeast`:

```croft
@export
@port
fn between(low: Int, high: Int & AtLeast(low)): Int
```

And a bar drawn along a row of the grid can't run off its end:

```croft
fn bar(column: Int & Range(0, LAST_COLUMN), width: Int & Range(1, COLUMNS - column)): Int {
  column + width
}
```

A call that breaks one says what the parameter it reads was given:

```
error: `bar` is given `3` for `width`, which breaks `Range(1, COLUMNS - column)`, with `column` given `8`
```

A constraint can't read a parameter that comes later:

```
error: `Range(low, high)` on `middle` reads `low`, which comes after it: a parameter's constraints read only the parameters before it, so put `low` first
```

A field's, a result's or a `let`'s constraints can read constants, but not parameters.

## When constraints are checked

The compiler works out every constraint it can. Wherever a value is known when the program is compiled, a broken constraint is an error from `croft check`, and editors show it as you type.

A value is known when it's:

- a literal or a constant
- a list of known values
- a struct made from known values, or a single-value type made from one, and its fields or its `.value`
- arithmetic or `length()` on known values
- a `let` that nothing in the body changes
- what a pure function gives back for known arguments

That holds for arguments to functions, for the fields of a struct or a copy, for a struct's invariants when all its fields are known, for the variants of an enum, for what a function gives back, and for what a `let` with constraints starts as or is given later.

```croft
fn main() {
  // error: `half` is given `7` for `steps`, which breaks `Even`
  let middle = half(7)
}
```

A call a function makes in its own body is followed too, when the arguments it was given make that call's arguments known. A constraint broken there is an error at the call that led to it:

```croft
fn inner(steps: Int & Range(0, 10)): Int {
  steps
}

fn outer(steps: Int): Int {
  inner(steps + 1)
}

fn main() {
  // error: `outer(10)` calls `inner(11)`, whose `steps` breaks `Range(0, 10)`
  let reached = outer(10)
}
```

Some values are only known while the program runs, such as a key the player pressed or a number from a [port](16-ports-and-adapters.md). These are checked when they reach the constraint. A broken one stops the program with exit code 1 and a message on standard error naming it, such as `half: steps must satisfy Range(0, 98)`.

That happens on every target, and there's no setting that turns it off. A known value that keeps its constraints costs nothing while the program runs: when every call to a function gives a parameter values the compiler has worked out and found keep its constraints, the function doesn't check them again. It's the same for a result: a function that gives back a value the compiler has worked out, such as `WIDTH - 8` for an `Int & Range(0, 255)`, doesn't check it. A copy that gives a field a known value, as in `{ ..spot, x: WIDTH - 8 }`, and a call such as `exit(0)` don't check it either.

On a ZX Spectrum, a Commodore 64 or a Plus/4, the message is printed through the machine's own ROM rather than the C library's standard output, so a program doesn't need that just to say why it stopped. It appears where `print` would print. A Spectrum program that prints nothing through `std.console` or `debug` also leaves out z88dk's own console, which saves about 1.6 KB, and the ROM prints the message in 32 columns. If your [native C](23-native-c-and-extern.md) prints through z88dk's console, see there how to keep it.

## Failing with an error

A constraint on a parameter can end with `or` and an [error](10-errors.md). Breaking it is then a failure the program expects. The call fails with that error, and the caller [handles it](10-errors.md#handling-a-failure) like any other.

```croft
error OffGrid { column: Int }

fn column_at(column: Int & Range(0, LAST_COLUMN) or OffGrid { column }): Result<Int, OffGrid> {
  Ok(column)
}
```

The error can use the parameter's value, as `OffGrid { column }` does. So `croft check` accepts a call it knows will fail, such as `column_at(12)`, and the call gives back `Err(OffGrid { column: 12 })`. A constraint with `or` is always checked while the program runs.

The `or` belongs to the constraint just before it, so in `Int & Range(0, LAST_COLUMN) or OffGrid { column } & Even`, only a broken `Range` fails with `OffGrid`, and an odd column is still a mistake. A constraint inside a parameter's angle brackets can have one too: `steps: List<Int & Even or OddStep>`.

Only a parameter's constraints can have `or`. A field, a result, a `let`, a loop counter or a constant has nowhere to fail, so its constraints must hold, and so must a struct's invariants:

```
error: only a parameter's constraint can fail with an error: a field is part of a value that is always made, so `Range(0, 9)` must hold
```

## Invariants

A constraint can also relate the fields of a whole struct. Inside the struct it becomes an [invariant](04-structs.md#invariants), and every struct made or copied must keep it.
