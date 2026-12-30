# Putting it together

Most of the examples in this reference come from Snake, a small game where a snake moves round a grid, eating food and growing until it hits a wall or itself. This chapter walks through the whole program, file by file, so you can see how the parts fit together. Each file is shown with its important parts, and `// ...` marks where the rest was. Each feature has its own chapter, linked as it comes up.

## The files

```
snake/
  croft.toml
  snake/
    grid.croft
    snake.croft
    game.croft
    ports.croft
    play.croft
  platform/
    text_screen.croft
    keyboard_controls.croft
    scripted_controls.croft
    fixed_random.croft
    terminal.c
    terminal.h
```

The game lives in `snake/`. None of its files has a `module` line, so together they make up the [root module](02-modules-and-imports.md), called `snake` after the package, and they can use each other's declarations without importing them. The modules in `platform/` fill the game's ports, one module to a file.

## The project file

```toml
[package]
name = "snake"
version = "0.1.0"

# Played in a terminal: w, a, s and d turn the snake, q stops, and Enter
# moves it on a step.
[target.desktop]

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

# Played through from a script with food in fixed places.
[target.test]

[target.test.adapters]
# ...
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

Both targets play the same game. `desktop` reads keys from the terminal and puts food at random, while `test` plays a fixed route with food in fixed places, so every run prints the same frames. See [Project file](19-project-file.md) for everything else a target can set.

## The grid

```croft
@export
const COLUMNS: Int & Range(4, 40) = 10
@export
const ROWS: Int & Range(4, 24) = 6
const LAST_COLUMN: Int = COLUMNS - 1
const LAST_ROW: Int = ROWS - 1

// A cell of the grid, counted from the top left.
@export
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}

@export
enum Direction { Up, Down, Left, Right }

// The cell one step from `position`, or None past the edge of the grid.
@export
fn next_to(position: Position, direction: Direction): Option<Position> {
  let column = position.column + across(direction)
  let row = position.row + down(direction)

  if column < 0 || column > LAST_COLUMN || row < 0 || row > LAST_ROW {
    None
  }

  Some(Position { column, row })
}

// ...
```

`COLUMNS` and `ROWS` are exported [constants](03-constants.md) with their own constraints, so a target can set its own grid size. `Position` is a [struct](04-structs.md) whose fields can't leave the grid, and `Direction` is an [enum](05-enums.md). `next_to` returns an [`Option`](11-options.md), with `None` past the edge, where the snake would hit the wall. The rest of the file has `across`, `down` and `opposite`, which [match](12-body-expressions.md) on a direction.

## The snake

```croft
import { max, min } from std.numbers

// The longest the snake can grow: every cell of the grid.
const MOST_CELLS: Int = COLUMNS * ROWS

// ...

// The snake, head first.
@export
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction
  // Cells still to grow by. The tail stays put while this is above 0.
  growing: Int & Range(0, 9)
}

@export
error HitWall { at: Position }
@export
error HitSelf { at: Position }

// Every way a move can end the game.
@export
error Crash {
  ..HitWall
  ..HitSelf
}

// ...

// Moves the snake one cell the way it's heading.
@export
fn move(snake: Snake): Result<Snake, Crash> {
  let from = head(snake)
  let next = next_to(from, snake.heading) or HitWall { at: from }
  let kept = tail_kept(snake)

  if kept.contains(next) {
    Err(HitSelf { at: next })
  }

  Ok(Snake { body: [next] + kept, heading: snake.heading, growing: max(snake.growing - 1, 0) })
}

// ...
```

The snake's body is a list of positions with a `Length` from 1 up to every cell of the grid, because a struct's fields have to say how much they can hold (see [Sizes and Length](18-sizes-and-length.md)). `HitWall` and `HitSelf` are [errors](10-errors.md), and `Crash` includes both, so `move` can fail with either. `or HitWall { at: from }` turns `next_to`'s `None` into a failure, and `max` and `min` come from [std.numbers](17-standard-modules.md#stdnumbers). The rest of the file has `start`, `head`, `turn` and `grow`.

Everything in this file is pure. `move` builds a new snake from the old one and doesn't change anything.

## The game

```croft
@export
struct Game {
  snake: Snake
  // Where the food is, or None while there's none on the grid.
  food: Option<Position>
  score: Int & Range(0, 999)
}

// What a cell of the grid shows.
@export
enum Tile { Empty, Body, Head, Food }

// ...

// Moves the game on one step. The snake moves, and eats the food when its
// head lands on it.
@export
fn tick(game: Game): Result<Game, Crash> {
  let moved = move(game.snake)?

  if is_food(game.food, head(moved)) {
    Ok({ ..game, snake: grow(moved), food: None, score: game.score + 1 })
  }

  Ok({ ..game, snake: moved })
}

// ...
```

The `?` passes a `Crash` from `move` up to the caller, and a [copy](04-structs.md) such as `{ ..game, snake: moved }` changes only the fields it names. When the head lands on the food, the `if` returns the game with the food eaten. Otherwise the function carries on to its last line. The rest of the file has `new_game`, `steer` and `tile_at`.

## The ports

```croft
// Draws one frame at a time: clear, draw, then show.
@export
@port
fn clear()

@export
@port
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile)

// ...

// A key pressed since the last frame.
@export
enum Key { Nothing, Up, Down, Left, Right, Quit }

@export
@port
fn pressed(): Key
```

This is everything the game needs from the machine it runs on: a screen to draw on, a frame at a time, and the keys being pressed. The file also has `score`, `show` and `over`. Each port is a function with `@port` and no body. See [Ports and adapters](16-ports-and-adapters.md) for how they work.

## The game loop

```croft
import { between } from std.random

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

// Puts new food on a cell picked at random, unless that cell is under
// the snake. Then it tries again on the next step.
@io
fn with_food(game: Game): Game {
  // ...
}

// ...
```

`main` is where the program starts. It counts as `@io` without you writing it, so it can call the ports. Its `let mut game` holds the latest game on each pass of the [loop](14-loops.md), until a key or a crash ends it with `break`. `with_food` calls `between` from `std.random`, which is a port, so it needs `@io`, and so does `draw`. `steer_by` doesn't touch a port, so it stays pure.

That's the whole game. The rules in `grid`, `snake` and `game` are pure, and only `play` reaches the outside world, through the ports.

## The platform

The modules in `platform/` are the adapters. The terminal screen and the keyboard pass each call to C:

```croft
module text_screen

import { Tile } from snake

@adapter(snake.clear, native: "terminal.c")
fn clear() {
  native text_clear()
}

// ...
```

The test target's adapters are written in Croft. Each one keeps what it needs between calls in a module-level `let mut`:

```croft
module scripted_controls

import { Key } from snake

let mut keys: List<Key> & Length(0, 16) = [
  // ...
]

@adapter(snake.pressed)
fn pressed(): Key {
  let next = keys.first().unwrap_or(Key.Quit)
  keys = keys.drop(1)
  next
}
```

`fixed_random` works the same way, handing out the numbers in its list in turn. `terminal.c` holds the native functions, a few lines of C each, and `terminal.h` declares them. [Native C and @extern](23-native-c-and-extern.md) walks through both files.

## Running it

`croft check .` checks the program for both targets at once:

```
$ croft check .
Checked 10 files: 5 modules, no errors
```

The test target plays its fixed route. The snake eats two pieces of food, then turns back into itself:

```
$ croft run . --target test
Score 0
..........
..........
.o@...*...
..........
..........
..........

...

Score 2
*.........
..........
..........
...o@.....
...oooo...
..........

Hit itself. Final score 2
```

You play the desktop target a line at a time with `croft run . --target desktop`: `w`, `a`, `s` and `d` turn the snake, `q` stops, and Enter on its own moves it on a step.

Finally, `croft size . --target test` shows that the whole game needs 1578 bytes of memory, not counting its code, and that a `Game` takes 136 of them. See [Sizes and Length](18-sizes-and-length.md#croft-size) for the full output.
