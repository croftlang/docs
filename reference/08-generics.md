# Generics

A generic struct or function is written once for many types. Write a pair once, and it works for a pair of anything.

## Type parameters

Type parameters are single capital letters, in angle brackets after the name. This pair can hold a cell of the grid and what's drawn there, or any other two things:

```croft
struct Pair<A, B> {
  first: A
  second: B
}
```

Functions take them the same way:

```croft
fn swap<A, B>(pair: Pair<A, B>): Pair<B, A> {
  Pair { first: pair.second, second: pair.first }
}

// The first item of a list, or `fallback` when it's empty.
fn first_or<T>(items: List<T>, fallback: T): T {
  items.first().unwrap_or(fallback)
}
```

## Instances

Each use with different types is an instance, such as `Pair<Position, Tile>` or `first_or<Position>`. The compiler makes and checks each instance as if it had been written out by hand, and compiles it to C of its own. So a mistake in a generic shows where it's used, with the types it was used with.

Each instance is one type for the whole program, so a `Pair<Int, Int>` made in one module is the `Pair<Int, Int>` another names. A type argument with constraints of its own makes an instance of its own, so `Pair<Int & Range(0, 9), Int>` isn't `Pair<Int, Int>`.

A generic function's body, and a generic struct's fields, use the names of the module that declares it, wherever it's used. Only the types for its type parameters come from where it's used.

## Working out the types

You rarely write the types out. A call works out its type parameters from what it's given:

```croft
fn main() {
  let drawn = Pair { first: Position { column: 6, row: 2 }, second: Tile.Food } // a Pair<Position, Tile>
  let swapped = swap(drawn) // a Pair<Tile, Position>
  let body = [Position { column: 2, row: 2 }, Position { column: 1, row: 2 }]
  let head = first_or(body, Position { column: 0, row: 0 }) // a Position
}
```

It also uses the type it must give back. An empty list and a `0` could be several types, but the `let` holds a [`Score`](06-single-value-types.md), so this `first_or` is `first_or<Score>`:

```croft
struct Score: Int & Range(0, 999)

fn main() {
  let best: Score = first_or([], 0)
}
```

When a value doesn't fit the instance, `croft check` names both types. Give a `Pair<Int, Int>` a string and it says:

```
error: expected `Int`, found `String`
```
