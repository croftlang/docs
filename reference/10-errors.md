# Errors

An error is a named way that something can fail. A function that can fail says so in its result, and Croft makes whoever calls it decide what happens to every failure.

## Declaring errors

An error is declared with `error`, in the module whose functions fail with it. It can have fields that describe the failure, as a [struct](04-structs.md) does, or none. Snake's snake can run into a wall or into itself, and each error says where:

```croft
@export
error HitWall { at: Position }
@export
error HitSelf { at: Position }
```

An error with no fields is just its name:

```croft
error Paused
```

A comment directly above an error documents it.

An error's fields follow the rules a struct's fields do. One that holds a string, `Bytes`, list, map or set says its `Length`, and a field can have a starting value. A field can hold another error, which keeps the cause of a failure with it, but only as the field's whole type, never inside a list or an option.

## Errors with variants

An error can list variants instead of fields, as an [enum](05-enums.md) does, each plain or with fields in brackets. It can also take in other errors with `..`, and what it takes in becomes its own variants. Snake's `Crash` is every way a move can end the game:

```croft
// Every way a move can end the game.
@export
error Crash {
  ..HitWall
  ..HitSelf
}
```

A table of best scores, saved to a file, might fail in several ways of its own as well as one it shares:

```croft
error NoRoom

error ScoresError {
  Unreadable(path: String & Length(0, 64))
  TooMany(count: Int)
  ..NoRoom
}
```

An error has fields or variants, never both. It takes in only errors, as an enum takes in only enums. Every error in a program shares one numbering, so an error has no limit on its variants.

The standard modules declare their errors the same way. `std.files` declares `NotFound`, `NoRoom` and `Unreadable`, and takes them into the error `FileError`, which its ports fail with.

## Result

A function that can fail gives back a `Result`, which is `Ok` with a value or `Err` with an error. Snake's `move` gives back the moved snake, or a `Crash`:

```croft
// Moves the snake one cell the way it's heading.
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

An error with fields is made like a struct, `HitSelf { at: next }`, and one with none by its name, `Err(Paused)`. A variant is made like an enum's, `ScoresError.TooMany(count: 12)`.

The error side of a `Result` has to be an error. Structs and enums are for data:

```
error: `Position` is a struct, so it can't be the error side of a `Result`: declare it with `error` instead, as in `error Position { ... }`
```

A body whose last line is a plain value counts as success, so a function giving back `Result<Unit, Crash>` can end with a call that gives back nothing.

## Passing a failure up with `?`

`?` after a `Result` gives the value inside an `Ok`, or passes the failure up to whoever called this body. Snake's `tick` moves the snake, and if the move fails, so does the tick:

```croft
@export
fn tick(game: Game): Result<Game, Crash> {
  let moved = move(game.snake)?

  if is_food(game.food, head(moved)) {
    Ok({ ..game, snake: grow(moved), food: None, score: game.score + 1 })
  }

  Ok({ ..game, snake: moved })
}
```

That works when the body's error is the same error, or one that takes it in. A function failing with `HitWall` can pass it up through `Crash`, since `Crash` takes in `HitWall`. One failing with `ScoresError` can't:

```
error: `ScoresError` doesn't take in `HitWall`, so it can't be passed up here
```

An error made only of others, such as `Crash`, passes up through any error that takes in each of them. One with variants of its own, such as `ScoresError` with `TooMany`, passes up only through an error that takes in `ScoresError` itself, since nothing else has room for `TooMany`.

## Failing with a specific error using `or`

`or` after a `Result` passes up a failure too, but with an error you choose in place of the one it had. It also works on an [option](11-options.md), failing when it's `None`, and on a `Bool`, failing when it's `false`. Snake's `move` uses it on the option `next_to` gives back, which is `None` past the edge of the grid:

```croft
let next = next_to(from, snake.heading) or HitWall { at: from }
```

On a `Bool`, `or` stands on a line of its own, as a check that must hold:

```croft
fn check_scores(count: Int): Result<Int, ScoresError> {
  count <= 10 or ScoresError.TooMany(count)
  Ok(count)
}
```

The error after `or` has to fit the body's error, as with `?`. A parameter's constraint can end with `or` and an error too, as [Constraints](07-constraints.md#failing-with-an-error) shows.

## Handling a failure

To deal with a failure yourself, `match` on the `Result`. Snake's game loop ends the game when a tick fails, with a message for each way it can:

```croft
match tick(game) {
  Ok(next) -> {
    game = next
  }
  Err(HitWall { at }) -> {
    over("Hit the wall", game.score)
    break
  }
  Err(HitSelf { at }) -> {
    over("Hit itself", game.score)
    break
  }
}
```

An error with fields is matched as it's made, with its fields in braces in any order. `HitWall { at }` binds the field `at`, `HitWall { at: spot }` binds it to `spot`, and a field can hold a pattern of its own: `HitWall { at: Position { row: 0, .. } }` matches only a wall at the top of the grid. One with no fields is named alone, as in `Err(Paused)`, and so is one whose fields don't matter, as in `Err(HitWall)`. The variants of an error, its own and those it takes in, are named directly with their fields in brackets: `Err(TooMany(count))`.

Naming every error does without a last arm. To handle one and pass on the rest, bind the rest with a name in a later arm:

```croft
fn scores_or_none(result: Result<Int, ScoresError>): Result<Int, ScoresError> {
  match result {
    Ok(count) -> Ok(count)
    Err(Unreadable(path)) -> Ok(0) // no file yet, so no scores
    Err(other) -> Err(other) // anything else fails as before
  }
}
```

Naming only some of them doesn't compile, and the error lists what's missing.

An error's fields are read with `.`, as in `hit.at`, and copied with some of them changed as a struct is, as in `{ ..hit, at: next }`.

## Every Result is handled

A `Result` that's neither passed up, handled nor the body's result doesn't compile. Call `move` on a line of its own and forget the `?`, and the compiler says:

```
error: this `Result` isn't handled: add `?`, or `or` and an error
```

`main` can give back a `Result` and pass errors up with `?`. When one reaches it, the program prints the error's name on standard error, with its module in front, and stops with exit code 1:

```
snake.HitWall
```

## Messages

An error says what went wrong in the program's own terms. The message a person reads isn't part of it, so it's written where the error is handled. Snake's `main` turns `HitWall` into "Hit the wall", and a Spectrum build could say something else in the same place.
