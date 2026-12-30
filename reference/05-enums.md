# Enums

An enum is a fixed set of named variants. You'll use one whenever a value can be exactly one of a few known options, such as the way the snake is heading or what a cell of the grid shows.

If you've used Rust, Croft's enums will feel familiar: each variant can carry data of its own, and the compiler checks that a `match` handles every variant. They're closer to a tagged union in TypeScript than to a TypeScript `enum`, which is only a set of named constants.

## Simple variants

The simplest enum is just a list of names, such as `enum Direction { Up, Down, Left, Right }`.

You write a variant with a dot after the enum's name, as in `Direction.Up`. Where the compiler already knows which enum it expects, you can use the variant's name on its own: `turn(snake, Up)`. Two values are equal when they're the same variant.

## Variants with data

A variant can carry data, and each variant can carry different data, or none at all:

```croft
enum Step {
  Moved
  Grew(cells: Int & Range(1, 9))
  Said(text: String & Length(0, 40))
}
```

A variant's fields take constraints just like a [struct's](04-structs.md) fields. You create one the same way you call a function, as in `Step.Grew(cells: 2)`.

## Choosing by variant

You can use `match` to choose what to do for each variant, and it has to handle every one. Inside a variant's brackets, a name binds that field so you can use it in the arm:

```croft
fn growth(step: Step): Int {
  match step {
    Step.Grew(cells) -> cells
    _ -> 0
  }
}
```

The last arm, `_`, handles every variant the arms above it don't. See [Body expressions](12-body-expressions.md) for everything else `match` can do. If you leave a variant out and there's no `_`, `croft check` tells you which one:

```
error: this match doesn't handle `Right`
```

## Taking in another enum's variants

An enum can include all the variants of another enum by writing `..` and its name among its own, as in `enum Move { ..Direction, Stay }`. They become its own variants, so you can use a `Direction` anywhere a `Move` is expected. Errors take in other errors in the same way, which [Errors](10-errors.md) covers.
