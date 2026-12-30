# Single-value types

A single-value type wraps one value of another type in a type of its own. A score is an `Int` underneath, but as a `Score` you can't mix it up with any other `Int`, such as the snake's speed or a row of the grid.

If you've used newtypes in Rust or Haskell, this is the same idea. In TypeScript you might reach for a branded type to get the same safety.

## Declaring one

You write `struct`, the name, then the type it holds after a colon, with any constraints. One that holds a string, `Bytes`, list, map or set needs a `Length`, just like a [struct's field](04-structs.md#fields-that-hold-text-or-lists).

```croft
// Points scored in one game.
struct Score: Int & Range(0, 999)

// A player's name, as shown beside the best scores.
struct Name: String & Length(1, 12)
```

## Making one

You make one by calling its name with the value it holds, as in `Score(10)`, and the value has to keep the type's constraints. Where the type is already expected, such as a function's result, you can give a literal on its own.

## Reading what it holds

You read what it holds with `.value`. A single-value type doesn't get the operators of the type it holds, so instead of `score + 1` you work with the value inside and make a new one:

```croft
fn ate(score: Score): Score {
  Score(score.value + 1)
}
```

You can compare two of the same type with `==`, but for `<` or `>` you compare their `.value`s.

## Keeping things apart

Each single-value type is a type of its own, so you can't use one where another is expected, even when both hold an `Int`. If you pass a `Speed` to a function that takes a `Score`, `croft check` stops you:

```
error: expected `Score`, found `Speed`
```
