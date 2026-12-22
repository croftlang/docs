# Structs

A struct is a type made of named fields. Snake keeps a cell of the grid, the snake and the game in play as structs.

## Declaring a struct

Each field has a name and a type, and can have [constraints](07-constraints.md) after an `&`. A comment directly above a struct or a field documents it.

```croft
// A cell of the grid, counted from the top left.
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

A field can hold another struct, an [enum](05-enums.md), a list or an [option](11-options.md). Snake's game holds the snake, the food and the score:

```croft
struct Game {
  snake: Snake
  // Where the food is, or None while there's none on the grid.
  food: Option<Position>
  score: Int & Range(0, 999)
}
```

Fields can share a line, with a comma between them. That's the rule for every list in Croft: items on the same line are separated by commas, and inside braces a new line separates them too.

```croft
struct Position { column: Int & Range(0, 9), row: Int & Range(0, 5) }
```

## Fields that hold text or lists

A struct can be made anywhere in the program, so the compiler can't see every value a field will hold. A field that holds a string, `Bytes`, list, map or set says how long it can be with a `Length`, and the struct keeps that much room for it. The snake's body can be as long as the grid has cells:

```croft
// The snake, head first.
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction
  // Cells still to grow by. The tail stays put while this is above 0.
  growing: Int & Range(0, 9)
}
```

Leave the `Length` out and `croft check` shows where it goes:

```
error: field `body` of `Snake` needs a `Length` wherever its type holds a `String`, `Bytes`, list, map or set, since a value keeps room for the most each of its fields can hold: write `body: List<Position> & Length(0, 16)`
```

The number in the suggestion is only an example, so pick the most the field can really hold. [Sizes and Length](18-sizes-and-length.md) says where else a `Length` is needed, and why it isn't needed anywhere else.

## Making one

Make a struct with its type name and a value for each field, in braces:

```croft
fn new_game(): Game {
  Game {
    snake: start(),
    food: Some(Position { column: 6, row: 2 }),
    score: 0
  }
}
```

A bare name gives the field of that name its value, so `Position { column, row }` means `Position { column: column, row: row }`:

```croft
// The cell one step from `position`, or None past the edge of the grid.
fn next_to(position: Position, direction: Direction): Option<Position> {
  let column = position.column + across(direction)
  let row = position.row + down(direction)

  if column < 0 || column > LAST_COLUMN || row < 0 || row > LAST_ROW {
    None
  }

  Some(Position { column, row })
}
```

Leaving out a field is an error, `` `Game` needs a value for `score` ``, unless it has a [starting value](#starting-values).

## When a field's rule is broken

Each value a struct is made with must keep its field's constraints. When the compiler knows the value, breaking one is an error from `croft check`. Put the food off the grid, at column 12, and it says:

```
error: `Position` is given `12` for `column`, which breaks `Range(0, LAST_COLUMN)`
```

When the value is only known while the program runs, such as a number worked out from what a player typed, it's checked then. A broken one stops the program with exit code 1 and a message on standard error naming the rule:

```
Position: column must satisfy Range(0, LAST_COLUMN)
```

That happens on every target, and there's no setting that turns it off. [Constraints](07-constraints.md) says more about when each is checked.

## Reading fields

A field is read with a `.` and its name, as in `game.score`, and at any depth, as in `game.snake.heading`.

Two structs are equal when their fields are equal, so `==` compares them field by field. Snake finds the head this way:

```croft
fn tile_at(game: Game, position: Position): Tile {
  if head(game.snake) == position {
    Tile.Head
  }

  if game.snake.body.contains(position) {
    Tile.Body
  }

  if is_food(game.food, position) {
    Tile.Food
  }

  Tile.Empty
}
```

## Copies

A struct is copied wherever it goes, so a function given one can't change the caller's. To change some of its fields, make a copy: braces with `..` and the struct to copy first, then the fields that are different. The original stays as it was.

```croft
fn steer(game: Game, direction: Direction): Game {
  { ..game, snake: turn(game.snake, direction) }
}
```

A bare name works here too, so `{ ..snake, heading }` means `{ ..snake, heading: heading }`. A copy is an expression like any other, so it can go anywhere a value can, as in `Ok({ ..game, snake: moved })`.

Its fields change all at once, so the struct's constraints and invariants are checked once, on the copy. The `..` comes first, and only once:

```
error: in a copy, the spread comes first, before the fields it changes: `{ ..game, ... }`
```

Naming a field twice is an error too, `` `score` is named twice in this copy ``.

A `let mut` can also change one field at a time, as in `game.score = 0`. [Body expressions](12-body-expressions.md) shows how.

## Starting values

A field can have a starting value, written after its type and constraints. A struct made without that field holds it.

```croft
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction = Direction.Right
  growing: Int & Range(0, 9) = 0
}

fn start(): Snake {
  Snake { body: [Position { column: 2, row: 2 }, Position { column: 1, row: 2 }] }
}
```

A starting value is worked out on its own, so it can name constants and variants but not the other fields. When it breaks the field's constraints, it's an error from `croft check`:

```croft
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction = Direction.Right
  // error: `Snake` starts with `10` for `growing`, which breaks `Range(0, 9)`
  growing: Int & Range(0, 9) = 10
}
```

An [error](10-errors.md)'s fields can have starting values too. An [enum](05-enums.md) variant's fields can't, since they're given like arguments.

## A struct can't hold itself

Croft keeps each struct whole inside the one holding it, so every type needs a known size, and one that holds itself never ends. That goes for a struct inside a list or an option too, and for two structs that hold each other. It's an error from `croft check`:

```croft
// error: struct `Route` holds itself, so it has no known size, and every type needs one; hold an index into a list instead of `Route`, such as `stops: List<Int>`
struct Route {
  stops: List<Route> & Length(0, 4)
}
```

Keep the structs in one list instead, and hold their places in it.

## Invariants

An invariant is a [constraint](07-constraints.md) on a struct as a whole, which can relate its fields. Every struct made, or copied, must keep it.

```croft
@constraint
fn TopLeftFirst(area: Area): Bool {
  area.from.column <= area.to.column && area.from.row <= area.to.row
}

// A part of the grid, such as where food may land.
struct Area {
  from: Position
  to: Position

  invariant TopLeftFirst
}
```

Making a struct can't fail, so an invariant has no `or`. When the compiler knows one is broken, it's an error from `croft check`:

```
error: `Area { from: Position { column: 5, row: 0 }, to: Position { column: 2, row: 3 } }` breaks `Area`'s invariant `TopLeftFirst`
```

Otherwise a broken one stops the program with a message naming it: `Area must satisfy TopLeftFirst`.
