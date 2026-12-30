# Structs

A struct is a type made of named fields, and it's how you group values that belong together. Snake keeps a cell of the grid, the snake and the game in play as structs.

If you've used records in Java or C#, or object types in TypeScript, structs will feel familiar. The main difference is that a struct is a value: it's copied wherever it goes, so nothing else can change the one you're holding.

## Declaring a struct

Each field has a name and a type, and can have [constraints](07-constraints.md) after an `&`. A field can hold another struct, an [enum](05-enums.md), a list or an [option](11-options.md). A comment directly above a struct or a field documents it. A struct can't hold itself, directly or through a list, an option or another struct, because every type needs a known size, so keep the structs in one list and hold their places in it instead.

```croft
// A cell of the grid, counted from the top left.
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

## Fields that hold text or lists

A field that holds a string, `Bytes`, list, map or set has to declare how long it can be with a `Length`, as in `body: List<Position> & Length(1, MOST_CELLS)`, and the struct keeps that much room for it. If you leave the `Length` out, `croft check` shows you where it goes:

```
error: field `body` of `Snake` needs a `Length` wherever its type holds a `String`, `Bytes`, list, map or set, since a value keeps room for the most each of its fields can hold: write `body: List<Position> & Length(0, 16)`
```

See [Sizes and Length](18-sizes-and-length.md) for more information.

## Making one

To make a struct, write its type name and a value for each field in braces. When a value already has the field's name, you can write the name on its own, so `Position { column, row }` is the same as `Position { column: column, row: row }`.

```croft
fn new_game(): Game {
  Game {
    snake: start(),
    food: Some(Position { column: 6, row: 2 }),
    score: 0
  }
}
```

If you leave out a field that has no [starting value](#starting-values), the compiler will give you an error: `` `Game` needs a value for `score` ``. Each value also has to keep its field's constraints, and [Constraints](07-constraints.md) explains when that's checked. You read a field with a `.` and its name, as in `game.snake.heading`, and `==` compares two structs field by field.

## Copies

Since a struct is copied wherever it goes, a function you pass one to can't change yours. To change some of its fields, you make a copy: braces with `..` and the struct to copy first, then the fields that are different. The original stays as it was.

```croft
fn steer(game: Game, direction: Direction): Game {
  { ..game, snake: turn(game.snake, direction) }
}
```

A copy is an expression, so you can use one anywhere a value goes, and the struct's constraints and invariants are checked on the finished copy. You can also change one field of a `let mut` in place, as in `game.score = 0`. See [Body expressions](12-body-expressions.md) for how.

## Starting values

A field can have a starting value, written after its type and constraints. If you make the struct without that field, it holds the starting value.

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

## Invariants

An invariant is a [constraint](07-constraints.md) on the struct as a whole, so it can compare one field with another. Every struct you make or copy has to keep it.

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

When the compiler knows an invariant is broken, `croft check` tells you which one:

```
error: `Area { from: Position { column: 5, row: 0 }, to: Position { column: 2, row: 3 } }` breaks `Area`'s invariant `TopLeftFirst`
```
