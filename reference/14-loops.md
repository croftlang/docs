# Loops

A function in Croft can't call itself, so when you need to repeat work, you use `loop` or a list method such as `map` or `fold`. You can write a `loop` in any function, pure or `@io`. See [Functions](09-functions.md) for why recursion isn't allowed.

## Looping until break

A `loop` on its own runs until it reaches `break`. Snake's `main` is one: each turn reads a key, moves the game on a step and draws it, until the player quits or the snake crashes.

```croft
fn main() {
  let mut game = new_game()
  draw(game)

  loop {
    let key = pressed()

    if key == Key.Quit {
      over("Stopped", game.score)
      break
    }

    game = steer_by(game, key)
    // ...
  }
}
```

`game` is a `let mut`, so the loop can give it the next game on each turn. `break` ends the loop it's in and goes on a line of its own, usually inside a guard or a match arm. A loop returns `Unit`, and a `?` inside one leaves the whole function.

## Loops that never end

A `loop` with no `break` of its own never ends, so nothing after it can run. If you write a line after one, the compiler will give you an error:

```
error: this line is never reached, since the `loop` before it never ends: give the loop a `break`, or take this line out
```

A `break` inside an inner loop, or inside a lambda, only ends that one, so it doesn't count.

## Reading until there's nothing left

A port that hands things over one at a time, such as [std.console](17-standard-modules.md)'s `read_line`, returns an `Option`: `Some` with the next one, or `None` once there's nothing left. To read them all, `match` on each one inside the loop and `break` in the `None` arm:

```croft
import { print, read_line } from std.console

// Prints each line it's given back, until the input ends.
fn main() {
  loop {
    match read_line() {
      Some(line) -> print(line)
      None -> break
    }
  }
}
```

## Counted loops

A counted loop declares its counter after `let`, with a type and constraints, and runs once for each value they allow, in order. It does the job of a `for` loop over a range in Python or Rust, except the range is part of the counter's type. `Range` includes both ends, so this goes over every row of Snake's grid, from 0 to `LAST_ROW`:

```croft
loop (let row: Int & Range(0, LAST_ROW)) {
  tile(0, row, Tile.Empty)
}
```

The counter is a plain `let`, so you can't assign to it. It keeps its `Range`, so when `row` is passed to the `tile` [port](16-ports-and-adapters.md), the compiler already knows it fits.

## Growing a list in a loop

When a loop adds to a `let mut` list, you need to declare a `Length` saying how many items it can hold. The program keeps room for that many, and nothing else tells the compiler how many turns there'll be:

```croft
fn squares(): List<Int> {
  let mut found: List<Int> & Length(0, 200) = []

  loop (let n: Int & Range(1, 200)) {
    found = found.add(n * n)
  }

  found
}
```

Without the `Length`, you'll get this error:

```
error: `found` is assigned again later, so say how many items it can hold with a `Length`, such as `let mut found: List<Int> & Length(0, 100) = ...`
```

A string built up in a loop needs a `Length` in the same way. See [Sizes and Length](18-sizes-and-length.md) for more information.

## Changing one item

A list's `set` method returns a copy with the item at one place changed. When you assign it back to the same `let mut`, as in `counts = counts.set(n, 0)`, the list is changed where it is, so a loop over a long list doesn't copy it each time.
