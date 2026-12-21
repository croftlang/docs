# Enums

An enum is a fixed set of named variants. Use one when a thing can be exactly one of a few known options, such as the way the snake is heading or what a cell of the grid shows.

## Simple variants

The simplest enum is just a list of names.

```croft
enum Direction { Up, Down, Left, Right }

// What a cell of the grid shows.
enum Tile { Empty, Body, Head, Food }
```

A variant is written with a dot after the enum's name: `Direction.Up`, `Tile.Food`. Where the compiler already knows which enum is wanted, such as a parameter's argument or a `match` arm, the variant's name is enough: `turn(snake, Up)`.

Two values of an enum are equal when they're the same variant, so Snake's game loop stops like this:

```croft
if key == Key.Quit {
  over("Stopped", game.score)
  break
}
```

## Variants with data

Variants can carry data, and each one can carry different data, or none. Here's what can happen to the snake on each step:

```croft
enum Step {
  Moved
  Ate(at: Position)
  Grew(cells: Int & Range(1, 9))
  Said(text: String & Length(0, 40))
}
```

A variant's fields take constraints like a struct's, and one that holds a string, `Bytes`, list, map or set says its `Length`, as `text` does, for the same reason a [struct's field](04-structs.md#fields-that-hold-text-or-lists) does.

A variant with data is written like a call, with its values by place or all of them by name:

```croft
fn ate(spot: Position): Step {
  Step.Ate(spot)
}

fn grew(): Step {
  Step.Grew(cells: 2)
}
```

A variant's fields are given like arguments, so unlike a struct's fields they have no starting values.

## Choosing by variant

`match` chooses by variant, and must handle every one. Snake turns a direction into the step it takes across the grid:

```croft
fn across(direction: Direction): Int & Range(-1, 1) {
  match direction {
    Direction.Left -> -1
    Direction.Right -> 1
    _ -> 0
  }
}
```

The last arm, `_`, handles every variant the arms above it don't. Leave a variant out with no `_` and `croft check` names it:

```
error: this match doesn't handle `Right`
```

Inside a variant's brackets, a name binds that field, as `cells` does here:

```croft
fn growth(step: Step): Int {
  match step {
    Step.Grew(cells) -> cells
    _ -> 0
  }
}
```

[Body expressions](12-body-expressions.md#match) shows the rest of what `match` can do.

## Taking in another enum's variants

An enum can take in the variants of another by writing `..` and its name among its own. A move is a direction, or staying put:

```croft
enum Direction { Up, Down, Left, Right }

enum Move {
  ..Direction
  Stay
}
```

The variants taken in are `Move`'s own, as if they were written there, so a `match` on a `Move` names `Move.Up` as it names `Move.Stay`. A `Direction` can go wherever a `Move` is wanted:

```croft
fn moving(direction: Direction): Move {
  direction
}
```

An enum takes in only enums. Errors take in errors, in the same way, as [Errors](10-errors.md) shows. Writing an error there is a mistake that says so:

```
error: `HitWall` is an error, so the enum `Move` can't take it in with `..`: an enum takes in other enums, so declare `Move` with `error` if it's one
```

An enum can have up to 256 variants, counting the ones it takes in, and `croft check` reports one that has more.
