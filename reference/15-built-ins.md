# Built-ins

Built-ins are the functions and methods you can use in any program without an import. Everything else in the standard library lives in a [standard module](17-standard-modules.md).

You call every method with brackets, even one that takes no arguments, such as `body.length()`. Only fields are read without them, such as `snake.body`.

## Functions

`Some` wraps a value in an [`Option`](11-options.md), and `None` is an empty one. If you're used to `null`, an `Option` is the type-checked version: the compiler won't let you use the value until you've checked it's there. Snake's food is `Some(spot)` while it's on the grid and `None` once it's been eaten:

```croft
fn is_food(food: Option<Position>, position: Position): Bool {
  match food {
    Some(spot) -> spot == position
    None -> false
  }
}
```

`Ok` and `Err` build a `Result`: `Ok` holds the value when something worked, and `Err` holds the [error](10-errors.md) when it failed. Snake's `move` returns one or the other:

```croft
Err(HitSelf { at: next }) // the snake ran into itself
Ok(Snake { body: [next] + kept, heading: snake.heading, growing: max(snake.growing - 1, 0) })
```

`Range` and `Length` are the built-in [constraints](07-constraints.md), written after `&` on a type. `Range(low, high)` keeps a number from `low` to `high`, both included. `Length(low, high)` does the same for the items in a list or the bytes in a string, and `Length(4)` means exactly 4:

```croft
body: List<Position> & Length(1, MOST_CELLS)
growing: Int & Range(0, 9)
```

## Looking at a value

`debug(value)` writes a value to the error output and returns it unchanged, so you can wrap it around any expression, in pure and `@io` functions alike. Here it shows where the snake's head lands on each step:

```croft
@export
fn tick(game: Game): Result<Game, Crash> {
  let moved = move(game.snake)?

  if is_food(game.food, debug(head(moved))) {
    // ...
  }

  Ok({ ..game, snake: moved })
}
```

Each line shows the file, the line number and the expression, then the value as you'd write it in Croft:

```
snake/game.croft:35: head(moved) = Position { column: 3, row: 2 }
```

`debug_stop(value)` writes the value the same way, then stops the program with exit code 1. You can't build a target with [`debug = false`](19-project-file.md#debugging) while the program still calls either one.

## Strings and numbers

[Body expressions](12-body-expressions.md) shows how to write strings, including values in braces and text over several lines. Strings have these methods:

```croft
fn label(name: String): String {
  let size = name.length() // how many bytes it has; a letter outside ASCII takes 2 to 4
  let blank = name.is_empty() // true when it has none
  "Player " + name // joins two strings into one
}
```

Numbers have these:

```croft
fn shown(points: Int, fuel: Float): String {
  let text = points.to_string() // its digits, with a `-` in front if it's below zero
  let same = points.to_float() // the same number as a `Float`
  let nearest = fuel.round() // the nearest whole number, an `Int`; a half rounds to the even one
  let below = fuel.floor() // the largest whole number that isn't above it, an `Int`
  fuel.format(".2") // "182.46" for 182.456
}
```

`format` writes an `Int`, `Float`, `Decimal` or `String` using the same format codes as a string's braces, listed in [Body expressions](12-body-expressions.md). You have to write the codes as a string in the call, such as `format(".2")`, so the compiler can work out how long the text can be.

## Lists

Here's what each list method returns for the snake Snake starts with, whose `body` is `[Position { column: 2, row: 2 }, Position { column: 1, row: 2 }]`:

```croft
fn tour(snake: Snake) {
  let body = snake.body
  let other = Position { column: 5, row: 5 }

  let cells = body.length() // 2
  let none = body.is_empty() // false
  let front = body.first() // Some(Position { column: 2, row: 2 })
  let back = body.last() // Some(Position { column: 1, row: 2 })
  let past = body.get(5) // None, since there's no place 5
  let there = body.contains(other) // false
  let place = body.index_of(Position { column: 1, row: 2 }) // Some(1)
}
```

`first`, `last`, `get` and `index_of` return an `Option`, since the list might not have what you're after. `get` and `index_of` count from 0.

These return a new list and leave the old one as it was:

```croft
fn changed(snake: Snake) {
  let body = snake.body
  let other = Position { column: 5, row: 5 }

  let longer = body.add(other) // other on the end
  let rest = body.drop(1) // without the first item
  let front = body.take(1) // only the first item
  let backwards = body.reverse() // back to front
  let joined = [other] + body // other first, then the body
  let ahead = body.insert(0, other) // other at place 0, the rest one place later
  let swapped = body.set(0, other) // other in place of the item at place 0
  let once = [3, 1, 3].unique() // [3, 1], the first of each
  let numbers = [3, 1, 2].sort() // [1, 2, 3]; strings sort byte by byte
}
```

`insert` takes a place from 0 to the list's length, and `set` a place from 0 to one less than the length. A place the list can't reach is an error from `croft check` when it's known, and stops the program when it isn't.

## Lambdas

These methods take a lambda, `p -> ...`, and call it with each item in turn:

```croft
fn counted(snake: Snake) {
  let body = snake.body

  let left = body.filter(p -> p.column < 2) // the items it says true to
  let columns = body.map(p -> p.column) // [2, 1], what it returns for each
  let found = body.find(p -> p.row == 2) // Some of the first it says true to
  let level = body.all(p -> p.row == 2) // true, as it says true to every one
  let edge = body.any(p -> p.column == 9) // false, as it says true to none
  let moved = body.count(p -> p.column > 0) // 2, how many it says true to
  let total = body.sum(p -> p.column) // 3, the whole numbers added up
  let leftmost = body.min_by(p -> p.column) // Some(Position { column: 1, row: 2 })
  let rightmost = body.max_by(p -> p.column) // Some(Position { column: 2, row: 2 })
  let by_column = body.sort_by(p -> p.column) // the cell in column 1 first
}
```

On an empty list, `all` returns `true`, `any` returns `false`, and `find`, `min_by` and `max_by` return `None`. `sort_by` keeps items with the same number in their order.

`fold` builds a total from each item in turn, like `reduce` in JavaScript. The first argument is the starting total, and the lambda takes the total so far and the item, and returns the next total. A `fold` that builds a list, map or set needs a `Length` on the result: see [Sizes and Length](18-sizes-and-length.md).

```croft
fn columns_added(snake: Snake): Int {
  snake.body.fold(0, (total, p) -> total + p.column)
}
```

`split` cuts a list into groups at each item the lambda returns `true` for, and drops those items. Empty groups are kept, so a list with nothing to split at comes back whole, as one group:

```croft
fn jobs(): List<List<String>> {
  ["pack", "and", "ship"].split(w -> w == "and") // [["pack"], ["ship"]]
}
```

## Options and results

[Options](11-options.md) explains when to use each of these, and [Errors](10-errors.md) does the same for `Result`:

```croft
fn food_column(game: Game): Int {
  let there = game.food.is_some() // true when it holds a value
  let eaten = game.food.is_none() // true when it's None
  let column = game.food.map(spot -> spot.column) // the value inside changed, or None
  column.unwrap_or(0) // the value, or 0 when it's None
}
```

```croft
fn after(game: Game): Int {
  let next = tick(game)
  let worked = next.is_ok() // true when it worked
  let failed = next.is_err() // true when it failed
  let score = next.map(g -> g.score) // the value changed, or the failure as it was
  let stopped = next.map_err(e -> Stopped) // a different error if it failed
  score.unwrap_or(0) // the value, or 0 when it failed
}

error Stopped
```
