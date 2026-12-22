# Named signatures

Every [function](09-functions.md) has a signature: its parameters and what it gives back. A named signature gives one a name of its own, so a function can take another function as a parameter, and a field or a list can hold one.

Snake could be steered two ways. With absolute controls, Up, Down, Left and Right point the snake that way. With relative controls, Left and Right turn it a quarter turn from where it's heading, as on an old phone. A named signature says what both have in common:

```croft
// How a key turns the snake.
signature Controls(game: Game, key: Key): Game

// Up, Down, Left and Right point the snake that way, as Snake's own
// `steer_by` does.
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

// The way a quarter turn to the left points.
fn left_of(direction: Direction): Direction {
  match direction {
    Direction.Up -> Direction.Left
    Direction.Left -> Direction.Down
    Direction.Down -> Direction.Right
    Direction.Right -> Direction.Up
  }
}

fn turned(game: Game, key: Key, controls: Controls): Game {
  controls(game, key)
}
```

A named signature is written as a `fn` line with the `signature` keyword in place of `fn`, and no body. It's a type, named in PascalCase like other types, so `turned` takes a `Controls` the way it takes a `Game`. Inside `turned`, the parameter is called like a function. Each caller passes the function it wants by writing its name without brackets, as in `turned(game, key, relative)`.

## What fits

A function fits a named signature when its parameters have the same types, with the same constraints, in the same order, and it gives back the same type. Its parameters can have other names. Both `absolute` and `relative` fit `Controls`.

One that doesn't fit stops the program from compiling, and the message says which part is different:

```croft
signature Scored(points: Int & Range(0, 999)): Int

fn any_points(points: Int): Int {
  points
}

fn use_scored(scored: Scored): Int {
  scored(3)
}

fn wrong(): Int {
  use_scored(any_points)
}
```

```
error: `any_points` doesn't fit `Scored`: its parameter `points` is `Int`, and a `Scored`'s `points` is `Int & Range(0, 999)`
```

The constraints have to match because a call through a `Scored` passes its arguments the way `Scored` describes them. A `Range` decides how many bytes a number takes, and a `Length` decides how much room a string gets.

A function's name on its own, with no named signature expected there, is still a mistake:

```
error: `new_game` is a function, so it's called, as in `new_game(...)`. To hold it as a value, give it where a named signature's type is written, such as a parameter or a `let` of that type
```

## Pure and @io

A named signature is pure unless it's marked `@io`, as a function is. A pure one holds only pure functions and lambdas, and any code can call through it. Snake's `draw` calls ports, so it doesn't fit a pure one:

```croft
signature Drawing(game: Game)

fn draw_with(drawing: Drawing) {
  drawing(new_game())
}

fn shown() {
  draw_with(draw)
}
```

```
error: `draw` doesn't fit `Drawing`: it's `@io`, and `Drawing` isn't, so it holds only pure functions: write `@io` above `Drawing`, or make `draw` pure
```

`@io` goes on the line above `signature`, as it does above `fn`. An `@io` one holds pure and `@io` functions alike, and a lambda given as one may call ports, but only `@io` code can call through it:

```croft
@io
signature Drawing(game: Game)

@io
fn draw_with(drawing: Drawing) {
  drawing(new_game())
}

@io
fn shown() {
  draw_with(draw)
  draw_with(game -> score(game.score))
}
```

Inside a [task](20-tasks-and-channels.md), a call through an `@io` named signature runs to its end without pausing, for now, so the other tasks wait while it does.

## Lambdas

A lambda can be passed where a named signature is expected, so a function that's only needed once doesn't need a name. Its parameters are in brackets when there's more than one:

```croft
// Controls that ignore every key.
fn steady(game: Game): Game {
  turned(game, Key.Up, (game, key) -> game)
}
```

The compiler writes it as a function of its own.

## Closures

A lambda can read names from around it. It's then a closure: it keeps a copy of each name it reads, made when the lambda is, and the copy goes wherever the value goes. So a function can make one and give it back. Here `only` gives back `Controls` that always steer one way, whatever key is pressed:

```croft
fn only(direction: Direction): Controls {
  (game, key) -> steer(game, direction)
}

fn down_only(game: Game): Game {
  let down = only(Direction.Down)
  down(game, Key.Up)
}
```

Croft's values never change in place, so the copy reads as the original would. A `let mut` can't be read, in its function or in the module, since the copy could be out of date, and `croft check` says to give the lambda a plain `let` of the value it needs.

A closure can't keep a `Next` or a channel, only values. It can keep a value of another named signature and call it, but not one of its own, since a `Controls` would then have to hold a `Controls`.

The copies take room. A named signature that has a closure anywhere in the program keeps room in every value of it for the largest closure's copies, and `croft size` shows how much. One with no closures is still only a pointer.

## Fields

A field can hold a function too, and it's called the same way as a parameter:

```croft
// A way of steering, with the name the menu shows.
struct Scheme {
  name: String & Length(0, 12)
  controls: Controls
}

const SCHEMES: List<Scheme> & Length(0, 2) = [
  Scheme { name: "Absolute", controls: absolute },
  Scheme { name: "Relative", controls: relative }
]

fn steered(scheme: Scheme, game: Game, key: Key): Game {
  scheme.controls(game, key)
}
```

## Where one can be held

Parameters, `let`s, lists, options, constants, structs and enum variants can hold a function. Anything that's compared or sent somewhere else can't:

- An error can't have a field that holds one.
- `==` and `!=` can't compare one.
- A map's key and a set's item can't hold one.
- A [channel](20-tasks-and-channels.md) can't carry one.

```croft
fn same(first: Controls, second: Controls): Bool {
  first == second
}
```

```
error: can't compare values of `Controls`: a function can't be compared
```

A generic function can't be held yet, and a named signature can't have type parameters of its own yet.

## No calling itself

The rule from [Functions](09-functions.md) still holds: a call can't come back round to where it started. A call through a value counts as a call to every function the value can hold there. The compiler follows where values come from: a function named, a lambda, a constant, a list, a field of a struct, or what each caller passes to a parameter. A function called through a parameter counts as run by the caller that passed it:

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

When it can't tell where a value came from, such as what another function gives back, it counts every function given as that named signature anywhere in the program.

## Chains

A named signature whose last parameter is a `Next` runs as a chain. The `Next` names the named signature that ends the chain, and the chain's own named signature takes what its end takes, then the `Next`, and gives back the same. Each function in the chain can give back an answer itself, or call `next` to run the rest of the chain and get back what the rest gives. It can change the arguments before it hands them on, and change the answer before it gives it back.

Here Snake's `tick` ends a chain of house rules:

```croft
import { min } from std.numbers

signature Step(game: Game): Result<Game, Crash>

signature Rule(game: Game, next: Next<Step>): Result<Game, Crash>

// The snake stays put until there's food to go for.
fn wait_for_food(game: Game, next: Next<Step>): Result<Game, Crash> {
  if game.food.is_none() {
    Ok(game)
  }

  next(game)
}

// A point for every step the snake survives.
fn survival(game: Game, next: Next<Step>): Result<Game, Crash> {
  let moved = next(game)?

  Ok({ ..moved, score: min(moved.score + 1, 999) })
}

const RULES: List<Rule> & Length(0, 4) = [wait_for_food, survival]

fn step(game: Game): Result<Game, Crash> {
  RULES.run(game, tick)
}
```

A list of a chain's named signature runs with `run`, as `step` does. It's given the arguments and a value of the chain's end, here a `Step`, which runs once every function in the list has called `next`. An empty list runs only the end. So `step(new_game())` gives back `Ok` of a game with a score of 1.

Calling `next` takes what the end takes and gives back what it does, so any function can take a `Next<Step>` as its last parameter, whatever else it takes, and run the rest of a chain it's passed:

```croft
// The snake stays put until the score reaches `points`.
fn wait_until(points: Int, game: Game, next: Next<Step>): Result<Game, Crash> {
  if game.score < points {
    Ok(game)
  }

  next(game)
}

fn wait_for_ten(game: Game, next: Next<Step>): Result<Game, Crash> {
  wait_until(10, game, next)
}
```

A `Next` can only be called, or passed on as the last argument to a function that takes a `Next` with the same end. It can't be kept in a `let`, a field or a list, since it's only valid while its chain is running.

A chain calls back into the functions it runs, but never deeper than its list is long, so the rule against calls that come back round doesn't apply to `next`. The stack a chain needs is counted from the longest list it can run, or from its list's `Length` when the compiler can't tell which lists it's given. A function that runs its own list again still can't, as that would come back round.

## In C

A named signature becomes a C function pointer type, and every function that fits it is written with exactly that C type, so one call works for all of them. A lambda becomes a function of its own. A value of `Controls` takes as many bytes as a pointer on the target: two on the ZX Spectrum.

When a named signature has closures, its values are a struct of the function and a union with room for each closure's copies, and each function takes a pointer to the copies first. A named function given as one is called through a small function that takes the copies and passes the rest on.

A `Next` is passed as a pointer to a small `croft_next`: the list, how far along it the chain is, and the end. Calling `next` goes through one C function for each shape of chain, which calls the next function in the list, or the end, with the arguments as they came, so nothing is copied as it goes down the chain.
