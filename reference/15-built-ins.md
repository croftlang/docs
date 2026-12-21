# Built-ins

These functions and methods are in every program, with no import. Anything else from the standard library comes from a [standard module](17-standard-modules.md).

Every method is called with brackets, even one that takes nothing, such as `body.length()`. Only fields are read without them, such as `snake.body`.

## Functions

`Some` wraps a value in an [`Option`](11-options.md), and `None` is an empty one, for when there's nothing to give back. Snake's food is `Some(spot)` while it's on the grid and `None` once it's been eaten:

```croft
fn is_food(food: Option<Position>, position: Position): Bool {
  match food {
    Some(spot) -> spot == position
    None -> false
  }
}
```

`Ok` is the `Result` of something that worked, with its value inside, and `Err` the `Result` of something that failed, with the [error](10-errors.md) inside. Snake's `move` gives back one or the other:

```croft
@export
fn move(snake: Snake): Result<Snake, Crash> {
  let from = head(snake)
  let next = next_to(from, snake.heading) or HitWall { at: from }
  let kept = tail_kept(snake)

  if kept.contains(next) {
    Err(HitSelf { at: next })
  }

  Ok(Snake { body: [next] + kept, heading: snake.heading, growing: max(snake.growing - 1, 0) })
}
```

`Range` and `Length` are the built-in [constraints](07-constraints.md). `Range(low, high)` keeps a number between `low` and `high`, including both ends, and `Length(low, high)` does the same for how many items a list has or how many bytes a string has. `Length(4)` means exactly 4. They're written after `&` on a type:

```croft
@export
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction
  growing: Int & Range(0, 9)
}
```

`debug` and `debug_stop` show a value while the program runs, which [Looking at a value](#looking-at-a-value) covers.

## Looking at a value

`debug(value)` writes a value to the error output and gives it back, so it can go around any expression without changing what the program does. It works in any function, pure or `@io`. Here it shows where the snake's head lands on each step:

```croft
@export
fn tick(game: Game): Result<Game, Crash> {
  let moved = move(game.snake)?

  if is_food(game.food, debug(head(moved))) {
    Ok({ ..game, snake: grow(moved), food: None, score: game.score + 1 })
  }

  Ok({ ..game, snake: moved })
}
```

Each value is written after its file, line and expression, as it would be written in Croft. One that doesn't fit in 80 characters puts each part on a line of its own:

```
snake/game.croft:35: head(moved) = Position { column: 3, row: 2 }
snake/game.croft:35: head(moved) = Position { column: 4, row: 2 }
```

`debug_stop(value)` writes the value the same way, then stops the program with exit code 1.

When the compiler works out a value to check a constraint, `debug` gives back what it's given and writes nothing. A target with [`debug = false`](19-project-file.md#debugging) can't be built while the program calls either one. A function of the program's own named `debug` is called instead of the built-in.

## Strings and numbers

How to write a string, with values in braces or over several lines, is in [Body expressions](12-body-expressions.md). Strings have these methods:

```croft
fn label(name: String): String {
  let size = name.length() // how many bytes it has
  let blank = name.is_empty() // true when it has none
  "Player " + name // joins two strings into one
}
```

`length` counts bytes. A string literal holds ASCII only, one byte a character, but a string read from outside, such as a line from `read_line`, is UTF-8, where a letter outside ASCII counts 2 to 4.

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

A whole number past 32 bits is a mistake, as [Numbers](13-numbers.md#float) explains.

`format` writes a number or a string as format codes say, the same codes a string's braces take, listed in [Body expressions](12-body-expressions.md). It works on `Int`, `Float`, `Decimal` and `String`. The codes have to be a string written in the call, since the compiler works out how long the text can be from them:

```croft
fn shown(fuel: Float, codes: String): String {
  fuel.format(codes)
}
```

```
error: `format` takes its codes as a string written in the call, such as `format(".2")`, so the compiler can work out how long the text can be.
```

## Lists

Here's what each list method gives for the snake Snake starts with, whose `body` is `[Position { column: 2, row: 2 }, Position { column: 1, row: 2 }]`:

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

`first`, `last`, `get` and `index_of` give an `Option`, since the list might not have what they're after. `get` and `index_of` count from 0.

These give back a new list and leave the old one as it was:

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
}
```

To put one item at the front, make it a list first, as `[other] + body` does. Snake's `move` builds its new body that way, `[next] + kept`.

`insert` takes a place from 0 to the list's length. A place known to be below 0 is a `croft check` error, and so is one at or past the most items the list's `Length` allows, since the list would need to be full for the place to be at its end, and then there's no room for one more:

```croft
fn add_last(stops: List<Int> & Length(0, 10)): List<Int> {
  stops.insert(10, 0)
}
```

```
error: `insert` needs a place from 0 to the list's length, with room for one more item, so from 0 to 9 with `Length(0, 10)`, found 10
```

`set` takes a place from 0 to one less than the length. A place known to be below 0, past the end of a list whose length is known, or at or past the most items its `Length` allows is an error, through calls to functions as well. The place can be known from constants, arithmetic, or a name with a `Range`, such as a loop's counter:

```croft
fn reroute(stops: List<Int> & Length(0, 10), at: Int): List<Int> {
  stops.set(at, 0)
}

fn last_stop(stops: List<Int> & Length(0, 10)): List<Int> {
  reroute(stops, 10)
}
```

```
error: `reroute(..., 10)` works out `stops.set(10, 0)`, where `set` needs a place from 0 to one less than the list's length, so from 0 to 9 with `Length(0, 10)`, found 10
```

`get` at such a place is fine: it gives `None`. A place only known while the program runs stops `insert` or `set` when it's out of reach.

## Lambdas

These methods take a lambda, `p -> ...`, and call it with each item in turn:

```croft
fn counted(snake: Snake) {
  let body = snake.body

  let left = body.filter(p -> p.column < 2) // the items it says true to
  let columns = body.map(p -> p.column) // [2, 1], what it gives for each
  let found = body.find(p -> p.row == 2) // Some of the first it says true to
  let level = body.all(p -> p.row == 2) // true, as it says true to every one
  let edge = body.any(p -> p.column == 9) // false, as it says true to none
  let moved = body.count(p -> p.column > 0) // 2, how many it says true to
  let total = body.sum(p -> p.column) // 3, the whole numbers added up
  let leftmost = body.min_by(p -> p.column) // Some(Position { column: 1, row: 2 })
  let rightmost = body.max_by(p -> p.column) // Some(Position { column: 2, row: 2 })
}
```

An empty list counts as `true` for `all` and `false` for `any`, and gives `None` from `find`, `min_by` and `max_by`.

`fold` builds a total from each item in turn. Its lambda takes two parameters, the total so far and the item, and gives back the next total. The total starts as the first argument:

```croft
fn columns_added(snake: Snake): Int {
  snake.body.fold(0, (total, p) -> total + p.column)
}
```

A `fold` that builds a list, map or set needs a `Length` on where it goes, since nothing else says how many items it can get. [Sizes and Length](18-sizes-and-length.md) shows how.

`split` cuts a list into groups at each item its lambda gives back `true` for, and drops those items. Every group is kept, empty ones too, so a list with nothing to split at comes back whole, as one group:

```croft
fn jobs(): List<List<String>> {
  ["pack", "and", "ship"].split(w -> w == "and") // [["pack"], ["ship"]]
}
```

## Sorting

`sort` puts numbers in order by size, and strings byte by byte. `sort_by` puts items in order of the whole number the lambda gives for each one, and items with the same number stay in the order they were in:

```croft
fn ordered(snake: Snake) {
  let numbers = [3, 1, 2].sort() // [1, 2, 3]
  let by_column = snake.body.sort_by(p -> p.column) // the cell in column 1 first
}
```

## Options

What an option is for, and when to use each of these, is in [Options](11-options.md):

```croft
fn food_column(game: Game): Int {
  let there = game.food.is_some() // true when it holds a value
  let eaten = game.food.is_none() // true when it's None
  let column = game.food.map(spot -> spot.column) // the value inside changed, or None
  column.unwrap_or(0) // the value, or 0 when it's None
}
```

## Results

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
