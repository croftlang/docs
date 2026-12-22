# Functions

A function is named code written with `fn`. It takes parameters, gives back a result, and unless it says otherwise, does nothing else.

## A simple function

A function has a signature, then a body in braces. The body's last line is what the function gives back. A comment directly above a function documents it.

```croft
// The cell at the front of the snake.
fn head(snake: Snake): Position {
  snake.body.first().unwrap_or(Position { column: 0, row: 0 })
}
```

There's no `=` before the body. An old body written with one is an error that shows the new form:

```
error: a body goes in braces straight after the signature, with no `=`: `fn head(...): Position { ... }`
```

A return type can carry [constraints](07-constraints.md), as a field can. Snake's `across` gives the step a direction takes across the grid, which is never more than one cell:

```croft
fn across(direction: Direction): Int & Range(-1, 1) {
  match direction {
    Direction.Left -> -1
    Direction.Right -> 1
    _ -> 0
  }
}
```

The compiler checks the result against them, while it compiles when it can, and otherwise as the function gives it back.

With no return type, a function gives back `Unit`, which is nothing much. A function that only draws is one of those.

A return type needs no `Length`. What a function gives back is as long as the longest value its body can give, which the compiler works out, as [Sizes and Length](18-sizes-and-length.md) explains.

## The body

A body is a block of lines, run in order. A `let` names a value along the way, and a guard, an `if` with no `else`, gives back its value early when its condition holds:

```croft
// The body behind the new head. The last cell moves away, unless the
// snake is growing.
fn tail_kept(snake: Snake): List<Position> {
  if snake.growing > 0 {
    snake.body
  }

  snake.body.take(snake.body.length() - 1)
}
```

[Body expressions](12-body-expressions.md) describes everything a body can hold.

## Calling a function

A function in the same module is called by its name, as `tail_kept(snake)`. Another module imports it, or writes it with its module in front, as in `snake.head(game.snake)`, as long as it has `@export` above it. [Modules and imports](02-modules-and-imports.md) explains both.

A call gives its arguments in the order of the parameters, or names every one of them, in any order:

```croft
fn place(column: Int & Range(0, LAST_COLUMN), row: Int & Range(0, LAST_ROW)): Position {
  Position { column, row }
}

fn corners(): List<Position> {
  [place(0, 0), place(row: LAST_ROW, column: LAST_COLUMN)]
}
```

A call can't mix the two. `place(0, row: 1)` stops with:

```
error: name every argument to `place` or none of them: `place(column: 0, row: 1)`
```

A bare name counts as named in a call that names its other arguments, where it stands for the argument of that name, so `place(column, row: 0)` means `place(column: column, row: 0)`. On its own, as in `place(column, row)`, a bare name is given by place.

A [constraint](07-constraints.md)'s arguments follow the same rule, and their names leave out the value it checks: `Range(low: 0, high: 99)`.

## Pure by default

A function is pure unless it says otherwise. It gives back the same result for the same arguments, and changes nothing outside itself. Snake's `tick`, `steer` and `move` are all pure: each works out a new game from the old one, and nothing changes until `main` keeps the new game.

Because of that, the compiler can run a pure function while it compiles, when it knows the arguments, to check a constraint on what it gives back.

## `@io`

A function that reaches the world outside its arguments has `@io` on the line above it. It calls a [port](16-ports-and-adapters.md), reads or changes a module's `let mut`, uses a channel or `spawn`s a [task](20-tasks-and-channels.md), directly or through anything it calls. Snake's `draw` calls the ports that draw the grid, so it's marked:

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

Leave `@io` out and `croft check` names the first call on the way that needs it:

```
error: `draw` calls `clear`, a port, so it needs `@io`
```

The same goes for a function that calls an `@io` one:

```
error: `redraw` calls `draw`, which is `@io`, so it needs `@io` too
```

So an `@io` function can call pure ones, but a pure one can't call an `@io` one. `main` counts as `@io` without writing it, and so do adapters and tasks.

## Decorators

`@io` is one of the decorators a function can have above it. They go on the lines above the `fn`, and several on one line have commas between them, as fields do. `croft fmt` puts them in the order `@export`, `@extern`, `@constraint`, `@port`, `@adapter`, `@task`, `@io`:

```croft
@export, @port
fn pressed(): Key
```

- `@export` lets other modules use the function. See [Modules and imports](02-modules-and-imports.md#exporting).
- `@io` says it reaches outside its arguments, as above.
- `@port` says it has no body, and an adapter fills it on each target. `@adapter(snake.pressed)` marks a function that fills `pressed`. See [Ports and adapters](16-ports-and-adapters.md).
- `@task` lets it run beside the function that started it. See [Tasks and channels](20-tasks-and-channels.md).
- `@extern` lets C outside the program call it. See [Native C and @extern](23-native-c-and-extern.md).
- `@constraint` makes it a constraint, which a type uses after `&` and the checker calls on each value. See [Constraints](07-constraints.md#declaring-a-constraint).

A function with no body must have `@port` above it. A type that holds functions has no body either, and it's written with `signature` in place of `fn`, as in `signature Controls(game: Game, key: Key): Game`. See [Named signatures](22-named-signatures.md).

## No calling itself

A function can't call itself, directly or through other functions or constraint functions. Each call needs room on the stack until it ends, and a call that can come back round to where it started needs room no one can work out. Without one, every program's stack has a known size, which is how [`croft size`](19-project-file.md) can tell you whether a program fits the machine.

So this doesn't compile:

```croft
// error: function `total` calls itself, so the stack it needs has no known size, and every program's stack needs one; use a loop instead
fn total(lengths: List<Int>): Int {
  if lengths.is_empty() {
    0
  }

  lengths.first().unwrap_or(0) + total(lengths.drop(1))
}
```

A list method does the same work:

```croft
fn total(lengths: List<Int>): Int {
  lengths.sum(length -> length)
}
```

For work a list method can't do, any function can [loop](14-loops.md). Functions that call each other get the same error, naming each step:

```
error: function `ahead` goes round in a circle: `ahead` calls `behind`, which calls `ahead`, so the stack they need has no known size, and every program's stack needs one; use a loop in one of them instead
```
