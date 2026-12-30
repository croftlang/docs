# Options

An `Option` is a value that might not be there. Croft doesn't have `null`, so when something can be missing, its type tells you: an `Option<Position>` is either `Some(position)` or `None`.

In Java or TypeScript, a value that might be `null` looks like any other, so it's easy to forget to check it. In Croft, the compiler won't let you use an `Option<Position>` as if it were a `Position` until you've said what happens when it's `None`.

## Making one

A function that doesn't always have an answer returns an `Option`. You wrap the answer in `Some`, and return `None` when there isn't one:

```croft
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

A field can be an option too, as in `food: Option<Position>`. You'll also get options back from [built-ins](15-built-ins.md) that might not find anything, such as `first()` on an empty list.

## Getting the value out

You have to open an option before you can use what's inside. `match` handles both cases, and binds the value inside `Some`:

```croft
fn is_food(food: Option<Position>, position: Position): Bool {
  match food {
    Some(spot) -> spot == position
    None -> false
  }
}
```

`unwrap_or` returns the value, or a fallback when it's `None`:

```croft
snake.body.first().unwrap_or(Position { column: 0, row: 0 })
```

`map` changes the value inside and keeps it an option, and `is_some` and `is_none` tell you which one it is.

## When empty is a failure

In a function that returns a `Result`, `or` takes the value out of the option, or fails with the error you give it when it's `None`. See [Errors](10-errors.md#failing-with-a-specific-error-using-or) for more information:

```croft
let next = next_to(from, snake.heading) or HitWall { at: from }
```

`?` only works on a `Result`, so you can't use it on an option.
