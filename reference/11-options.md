# Options

An `Option` is a value that might not be there. Croft has no `null`, so when something can be missing, its type says so: an `Option<Position>` is either `Some(position)` or `None`.

That means you can't forget the empty case. The compiler won't let you use an `Option<Position>` as if it were a `Position` until you've said what happens when it's `None`.

## Making one

A function that doesn't always have an answer gives back an `Option`. Wrap the answer in `Some`, and give back `None` when there isn't one. One step from a cell can take the snake off the grid:

```croft
// The cell one step from `position`, or None past the edge of the grid.
@export
fn next_to(position: Position, direction: Direction): Option<Position> {
  let column = position.column + across(direction)
  let row = position.row + down(direction)

  if column < 0 || column > LAST_COLUMN || row < 0 || row > LAST_ROW {
    None
  }

  Some(Position { column, row })
}
```

## Optional fields

A field that doesn't always have a value is an option too. Once the snake eats the food, there's none on the grid until more lands:

```croft
@export
struct Game {
  snake: Snake
  // Where the food is, or None while there's none on the grid.
  food: Option<Position>
  score: Int & Range(0, 999)
}
```

Fill it in with `Some` or `None` when you make the struct, as in `Some(Position { column: 6, row: 2 })`, or in a copy, as in `{ ..game, food: None }`.

## Where they come from

You'll also meet options coming back from [built-ins](15-built-ins.md) that might not find anything:

```croft
snake.body.first() // None when the list is empty
snake.body.get(2) // None past the end
snake.body.find(cell -> cell.row == 0) // None when nothing matches
```

A few in the [standard modules](17-standard-modules.md) do the same, such as `to_int`, which is `None` when the text isn't a number.

## Getting the value out

An option has to be opened before you can use what's inside. Try to use it as the value and the compiler stops you:

```croft
fn head_column(snake: Snake): Int {
  // error: `Option<Position>` has no field `column`
  snake.body.first().column
}
```

`match` handles both cases, and binds the value inside `Some`:

```croft
fn is_food(food: Option<Position>, position: Position): Bool {
  match food {
    Some(spot) -> spot == position
    None -> false
  }
}
```

A pattern can go inside `Some` as well, as in `Some(Position { row: 0, .. })` for food on the top row.

`unwrap_or` gives the value, or a fallback when it's `None`. Use it when there's a sensible default, as Snake does for a body that's never empty:

```croft
@export
fn head(snake: Snake): Position {
  snake.body.first().unwrap_or(Position { column: 0, row: 0 })
}
```

`map` changes the value inside and keeps it an option, so you can carry on without opening it yet. With no food on the grid, this still gives `None`:

```croft
fn food_row(game: Game): Option<Int> {
  game.food.map(spot -> spot.row)
}
```

`is_some` and `is_none` just ask which one it is. Snake only drops new food when there's none:

```croft
if game.food.is_some() {
  game
}
```

## When empty is a failure

Sometimes a missing value means something's gone wrong. In a body that gives back a `Result`, `or` takes the value out of the option, or fails with the error you name when it's `None`. Snake's `move` turns a step off the grid into a crash this way, as [Errors](10-errors.md#failing-with-a-specific-error-using-or) shows:

```croft
let next = next_to(from, snake.heading) or HitWall { at: from }
```

`?` only works on a `Result`, so it can't do this for you:

```croft
fn first_cell(snake: Snake): Result<Position, HitWall> {
  // error: `?` needs a `Result`, found `Option<Position>`
  let cell = snake.body.first()?
  Ok(cell)
}
```
