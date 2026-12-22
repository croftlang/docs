# Loops

`loop` repeats a block, in any function, pure or `@io`. Nothing can call itself to repeat work (see [Functions](09-functions.md)), so a loop or a list method such as `map` or `fold` is how Croft does it.

## Looping until break

`loop` on its own runs until `break`. Snake's `main` is one: each turn reads a key, moves the game on a step and draws it, until the player quits or the snake crashes.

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

    match tick(game) {
      Ok(next) -> {
        game = next
      }
      Err(HitWall { at }) -> {
        over("Hit the wall", game.score)
        break
      }
      Err(HitSelf { at }) -> {
        over("Hit itself", game.score)
        break
      }
    }

    game = with_food(game)
    draw(game)
  }
}
```

`game` is a `let mut`, so the loop can give it the next game on each turn. `break` ends the loop it's in, and goes on a line of its own, usually inside a guard or a match arm.

A loop gives back `Unit`. A `?` inside it leaves the whole function as well as the loop.

## Loops that never end

A `loop` with no `break` of its own never ends, so nothing after it can run. A line after one is an error:

```croft
import { print } from std.console

fn main() {
  loop {
    print("again")
  }

  print("done")
}
```

```
error: this line is never reached, since the `loop` before it never ends: give the loop a `break`, or take this line out
```

A `break` inside a loop of its own, or inside a lambda, ends only that one, so it doesn't count. A `loop` inside a guard can still be skipped, so the lines after the guard are fine.

A function that ends in a loop like this never gives anything back, so it can have any return type. This one stops the whole program through `exit` instead:

```croft
import { exit, print } from std.console

@io
fn count_to(last: Int): Int {
  let mut count = 0

  loop {
    count = count + 1
    print("{count}")

    if count == last {
      exit(0)
    }
  }
}
```

## Reading until there's nothing left

A port that hands things over one at a time, such as [std.console](17-standard-modules.md#stdconsole)'s `read_line`, gives back an `Option`: `Some` with the next one, or `None` once there's nothing left. To read them all, `match` on each one inside the loop and `break` in the `None` arm:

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

`break` works as a match arm, so there's no need to check `is_none()` first and then match again.

## Counted loops

A counted loop writes its counter after `let`, with its type and constraints, and runs once for each value they allow, in order. `Range` includes both ends, so Snake's `draw` goes over rows 0 to 23 and, in each, columns 0 to 39:

```croft
@io
fn draw(game: Game) {
  clear()

  loop (let row: Int & Range(0, 23)) {
    loop (let column: Int & Range(0, 39)) {
      if row < ROWS && column < COLUMNS {
        tile(column, row, tile_at(game, Position { column, row }))
      }
    }
  }

  score(game.score)
  show()
}
```

Those are the rows and columns the `tile` [port](16-ports-and-adapters.md) takes, and the guard draws only the cells the grid has. A `Range` can name constants too, so `loop (let row: Int & Range(0, LAST_ROW))` would go over the grid's rows alone.

The counter is a plain `let`, so it can't be assigned to, and it has its `Range`: `row` passed to `tile` is known to fit, with nothing to check.

## Growing a list in a loop

A `let mut` that a loop adds to needs a `Length` saying how many items it can hold, since the program keeps room for that many and nothing else says how many turns there will be:

```croft
fn squares(): List<Int> {
  let mut found: List<Int> = []

  loop (let n: Int & Range(1, 200)) {
    found = found.add(n * n)
  }

  found
}
```

```
error: `found` is assigned again later, so say how many items it can hold with a `Length`, such as `let mut found: List<Int> & Length(0, 100) = ...`
```

With room for 200, it checks:

```croft
fn squares(): List<Int> {
  let mut found: List<Int> & Length(0, 200) = []

  loop (let n: Int & Range(1, 200)) {
    found = found.add(n * n)
  }

  found
}
```

The `let mut` keeps its constraints whatever it's given. A value known when the program is compiled that breaks one is an error, and so is a counted loop known to add more items than the `Length` allows:

```croft
fn squares(): List<Int> {
  let mut found: List<Int> & Length(0, 100) = []

  loop (let n: Int & Range(1, 200)) {
    found = found.add(n * n)
  }

  found
}
```

```
error: this loop runs 200 times and adds to `found` each time, so it ends up with at least 200 items, more than `Length(0, 100)` allows
```

A value only known while the program runs stops it with a message naming the function, as a parameter's does. This one keeps the first two lines it reads:

```croft
import { print, read_line } from std.console

fn main() {
  let mut words: List<String & Length(0, 32)> & Length(0, 2) = []

  loop {
    match read_line() {
      Some(line) -> {
        words = words.add(line)
      }
      None -> break
    }
  }

  print("{words.length()} lines")
}
```

Given three lines, it stops at the third with `main: let words must satisfy Length(0, 2)`.

A string built up in a loop needs a `Length` in the same way: `let mut trail: String & Length(0, 80) = ""`. [Sizes and Length](18-sizes-and-length.md) has the rest of the rules.

## Changing one item

A list's `set` gives back a copy with the item at a place changed. Assigned back to the same `let mut`, it changes the list where it is, so a loop over a long list doesn't copy it each time:

```croft
fn bumped(): List<Int> {
  let mut counts: List<Int> & Length(0, 10) = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

  loop (let n: Int & Range(0, 9)) {
    counts = counts.set(n, counts.get(n).unwrap_or(0) + n)
  }

  counts
}
```

## Constraints are worked out once

A constraint's arguments are worked out once, when the `let mut` is made. Later assignments are checked against those values, even if the names in them change:

```croft
import { AtLeast } from std.numbers
import { arguments } from std.console

fn main() {
  let mut low: Int & Range(0, 99) = arguments().length()
  let mut load: Int & AtLeast(low) = 5
  low = 50
  // still checked against the first `low`, so 10 passes when `low` started below 10
  load = 10
}
```

## Loops while compiling

The compiler runs a pure function while it compiles when it knows the arguments, to check a constraint on what it gives back. A loop can run for a long time, so it gives up after a fixed number of steps and leaves that check to run time.
