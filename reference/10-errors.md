# Errors

Errors are how Croft deals with things that can fail. There are no exceptions like you'd find in Java or PHP: a function that can fail says so in its return type, and whoever calls it has to decide what happens to every failure.

## Declaring errors

You declare an error with the `error` keyword. It can have fields that describe the failure, just like a [struct](04-structs.md), or none at all, as in `error Paused`. Snake's snake can run into a wall or into itself, and each error records where:

```croft
error HitWall { at: Position }
error HitSelf { at: Position }
```

## Errors with variants

An error can list variants instead of fields, like an [enum](05-enums.md). It can also take in other errors with `..`, which makes them its own variants:

```croft
error ScoresError {
  Unreadable(path: String & Length(0, 64))
  TooMany(count: Int)
  ..NoRoom
}
```

Snake's `Crash` is made only of the two errors above, so a move can fail with either one:

```croft
error Crash {
  ..HitWall
  ..HitSelf
}
```

## Result

A function that can fail returns a `Result`, which is either `Ok` with a value or `Err` with an error. Snake's `move` returns the moved snake, or a `Crash`:

```croft
fn move(snake: Snake): Result<Snake, Crash> {
  // ...
  if kept.contains(next) {
    Err(HitSelf { at: next })
  }

  Ok(Snake { body: [next] + kept, heading: snake.heading, growing: max(snake.growing - 1, 0) })
}
```

## Passing a failure up with `?`

Putting `?` after a `Result`, as in `move(game.snake)?`, returns the value inside an `Ok`, or passes the failure up to whoever called this function. This works when the function fails with the same error, or with one that takes it in, as `Crash` takes in `HitWall`.

## Failing with a specific error using `or`

`or` also passes up a failure, but with an error you choose. It works on a `Result`, on an [option](11-options.md) when it's `None`, and on a `Bool` when it's `false`:

```croft
let next = next_to(from, snake.heading) or HitWall { at: from }
```

## Handling a failure

When you want to deal with a failure yourself, `match` on the `Result`. You match an error the same way you make it:

```croft
match tick(game) {
  Ok(next) -> {
    game = next
  }
  Err(HitWall { at }) -> {
    over("Hit the wall", game.score)
    break
  }
  // ...
}
```

If you leave an error out, the compiler will tell you which ones you haven't handled:

```
error: this match doesn't handle `Err(TooMany)`, `Err(NoRoom)`
```

## Every Result is handled

You can't ignore a `Result`. If you call `move` on a line of its own and forget the `?`, the compiler will give you this error:

```
error: this `Result` isn't handled: add `?`, or `or` and an error
```

`main` can return a `Result` too. When an error reaches `main`, the program prints its name, such as `snake.HitWall`, on standard error and stops with exit code 1.
