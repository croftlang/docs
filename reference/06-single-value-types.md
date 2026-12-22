# Single-value types

A single-value type is a struct around one value of another type. A score is an `Int` underneath, but as a `Score` it can't be mixed up with any other `Int`, such as the snake's speed or a row of the grid.

## Declaring one

Write `struct`, its name, and the type it holds after a colon, with any constraints:

```croft
// Points scored in one game.
struct Score: Int & Range(0, 999)

// How many steps the snake takes each second.
struct Speed: Int & Range(1, 9)

// A player's name, as shown beside the best scores.
struct Name: String & Length(1, 12)
```

One that holds a string, `Bytes`, list, map or set says its `Length`, as a [struct's field](04-structs.md#fields-that-hold-text-or-lists) does:

```
error: struct `Name` needs a `Length` wherever its type holds a `String`, `Bytes`, list, map or set, since a value keeps room for the most it can hold: write `struct Name: String & Length(0, 32)`
```

## Making one

Make one by calling its name with the value it holds, or give a literal where one is expected:

```croft
fn starting_speed(): Speed {
  Speed(2)
}

fn no_score(): Score {
  0
}
```

The value is checked against the type's constraints. When `croft check` can work it out, breaking them is an error:

```
error: `Score` is given `1000` for `value`, which breaks `Range(0, 999)`
```

Otherwise the program stops when it runs, with `Score: value must satisfy Range(0, 999)`.

## Reading what it holds

Read what it holds with `.value`:

```croft
fn label(name: Name, score: Score): String {
  "{name.value}: {score.value}"
}
```

## Keeping things apart

Each single-value type is a type of its own, so one can't go where another is wanted, even when both hold an `Int`. Pass a `Speed` to a function that takes a `Score` and `croft check` stops you:

```
error: expected `Score`, found `Speed`
```

Nor can one go where the type it holds is wanted, so a `Score` isn't an `Int` until you read its `.value`. That's what makes them good for telling things apart, such as the number of a player and the number of a level, or a key into a list of saved games.

## No borrowed operators

A single-value type has none of the operators of the type it holds, so a `Score` has no `+`:

```croft
fn ate(score: Score): Score {
  // error: can't do arithmetic on `Score`
  score + 1
}
```

Work with the value inside, then make a new one. Making the new `Score` checks its constraints:

```croft
fn ate(score: Score): Score {
  Score(score.value + 1)
}
```

Two of the same type can be compared with `==`, which compares what they hold. They can't be compared by size with `<` or `>`, so compare their `.value`s for that.
