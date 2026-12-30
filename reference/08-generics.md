# Generics

Generics let you write a struct or function once and use it with many types. You write a pair once, and it works for a pair of anything. If you've used generics in TypeScript, Java or Rust, the syntax will look familiar.

## Type parameters

Type parameters are single capital letters, in angle brackets after the name. Structs and functions declare them the same way:

```croft
struct Pair<A, B> {
  first: A
  second: B
}

fn swap<A, B>(pair: Pair<A, B>): Pair<B, A> {
  Pair { first: pair.second, second: pair.first }
}
```

## Instances

Each use with different types is an instance, such as `Pair<Position, Tile>`. The compiler checks each instance as if you'd written it out by hand, so if there's a mistake in a generic, the error shows up where you use it, with the types you used.

## Working out the types

You'll rarely write the types out. A call works out its type parameters from the values you pass, and from the type the call has to return:

```croft
fn main() {
  let drawn = Pair { first: Position { column: 6, row: 2 }, second: Tile.Food } // a Pair<Position, Tile>
  let swapped = swap(drawn) // a Pair<Tile, Position>
}
```

When a value doesn't fit the instance, `croft check` tells you both types. If you give a `Pair<Int, Int>` a string, you'll see:

```
error: expected `Int`, found `String`
```
