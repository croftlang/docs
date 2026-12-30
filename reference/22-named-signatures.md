# Named signatures

A named signature lets you pass a function around as a value. You give a function's shape, its parameters and what it returns, a name of its own, and then a parameter, a field or a list can hold any function with that shape. If you've used function types in TypeScript, such as `(game: Game, key: Key) => Game`, it's the same idea with a name attached.

Snake could be steered two ways. With absolute controls, Up, Down, Left and Right point the snake that way. With relative controls, Left and Right turn it a quarter turn from where it's heading. A named signature describes what both have in common:

```croft
// How a key turns the snake.
signature Controls(game: Game, key: Key): Game

// Up, Down, Left and Right point the snake that way.
fn absolute(game: Game, key: Key): Game {
  steer_by(game, key)
}

// Left and Right turn the snake a quarter turn from where it's heading.
fn relative(game: Game, key: Key): Game {
  match key {
    Key.Left -> steer(game, left_of(game.snake.heading))
    Key.Right -> steer(game, opposite(left_of(game.snake.heading)))
    _ -> game
  }
}

fn turned(game: Game, key: Key, controls: Controls): Game {
  controls(game, key)
}
```

You write a named signature like a `fn` line with the `signature` keyword in place of `fn`, and no body. It's a type, named in PascalCase like other types, so `turned` takes a `Controls` the same way it takes a `Game`. Inside `turned`, you call the parameter like any function. To pass a function, write its name without brackets: `turned(game, key, relative)`.

## What fits

A function fits a named signature when its parameters have the same types, with the same constraints, in the same order, and it returns the same type. The parameter names can differ. If a function doesn't fit, the compiler will give you an error that points to the part that's different:

```
error: `any_points` doesn't fit `Scored`: its parameter `points` is `Int`, and a `Scored`'s `points` is `Int & Range(0, 999)`
```

## Pure and @io

A named signature is pure unless you mark it `@io`, just like a function. A pure one only holds pure functions and lambdas, so passing Snake's `draw`, which calls ports, gives you:

```
error: `draw` doesn't fit `Drawing`: it's `@io`, and `Drawing` isn't, so it holds only pure functions: write `@io` above `Drawing`, or make `draw` pure
```

Put `@io` on the line above `signature`. An `@io` named signature holds pure and `@io` functions alike, but only `@io` code can call through it.

## Lambdas

When you only need a function once, you can pass a lambda instead of naming one, such as `turned(game, Key.Up, (game, key) -> game)`. Put its parameters in brackets when there's more than one.

## Closures

A lambda that reads names from around it is a closure. It keeps a copy of each value it reads, taken when the lambda is made, so a function can build one and return it:

```croft
// Controls that always steer one way, whatever key you press.
fn only(direction: Direction): Controls {
  (game, key) -> steer(game, direction)
}
```

A closure can't read a `let mut`, since its copy could go out of date. The copies take room in every value of that named signature, and `croft size` shows how much.

## Where one can be held

Parameters, `let`s, fields, lists, options, constants and enum variants can all hold a function, and you call a field the same way as a parameter: `scheme.controls(game, key)`. Errors, map keys, set items and [channels](20-tasks-and-channels.md) can't, and you can't compare two functions with `==` or `!=`:

```
error: can't compare values of `Controls`: a function can't be compared
```

## No calling itself

The rule from [Functions](09-functions.md) still applies: a function can't end up calling itself. A call through a value counts as a call to every function that value could hold, so passing a function to something that calls it back is caught too:

```croft
fn apply(controls: Controls, game: Game): Game {
  controls(game, Key.Up)
}

fn looped(game: Game, key: Key): Game {
  apply(looped, game)
}
```

```
error: function `looped` may call itself, through a function it passes on that calls what it's given, so the stack it needs has no known size, and every program's stack needs one; use a loop instead
```

## Chains

A chain lets a list of functions each wrap the next, the way middleware works in a web framework. A named signature whose last parameter is a `Next` runs as a chain, and the `Next` points to the named signature that ends it. Each function can return an answer itself, or call `next` to run the rest of the chain:

```croft
signature Step(game: Game): Result<Game, Crash>

signature Rule(game: Game, next: Next<Step>): Result<Game, Crash>

// The snake stays put until there's food to go for.
fn wait_for_food(game: Game, next: Next<Step>): Result<Game, Crash> {
  if game.food.is_none() {
    Ok(game)
  }

  next(game)
}

const RULES: List<Rule> & Length(0, 4) = [wait_for_food]

fn step(game: Game): Result<Game, Crash> {
  RULES.run(game, tick)
}
```

You run a list of rules with `run`, passing the arguments and the function that ends the chain, here Snake's `tick`. A `Next` can only be called or passed on, so you can't keep one in a `let`, a field or a list.

## In C

A named signature becomes a C function pointer type. See [Native C and @extern](23-native-c-and-extern.md) for more on how Croft's C looks.
