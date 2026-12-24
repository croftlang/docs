# Putting it together

Snake is the game the examples in this reference come from: a snake moves round a grid, eating food and growing until it hits a wall or itself. This chapter shows the whole program, file by file, so you can see how the parts sit together. Each part has its own chapter, linked as it comes up.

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
```

The game is in `snake/`, and none of its files has a header line, so they're all the [root module](02-modules-and-imports.md), named `snake` after the package. Its files see each other's declarations without importing them. The modules in `platform/` fill the game's ports, one module to a file, and each starts with its header line.

## The project file

```toml
# Snake: the example game the compiler's tests, the glossary and the docs
# use. The game is in snake/, and the modules in platform/ fill its ports.
# Each target's adapters table says which adapter fills each port there,
# and a target builds the C its adapters name, platform/terminal.c here.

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

# Food comes from the xorshift generator in `std.seeded_random`, in
# place of the random numbers a desktop takes from its system by default.
std.random.between = "std.seeded_random.between"

# Played through from a script with food in fixed places, so every run
# prints the same frames.
[target.test]

[target.test.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

Two targets play the same game. `desktop` reads keys from the terminal and puts food at random, and `test` plays a fixed route with food in fixed places, so every run prints the same frames. [Project file](19-project-file.md) covers the rest of what a target can say.

## The grid

```croft
// The grid the snake moves on, and the ways it can move across it.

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

fn across(direction: Direction): Int & Range(-1, 1) {
  match direction {
    Direction.Left -> -1
    Direction.Right -> 1
    _ -> 0
  }
}

fn down(direction: Direction): Int & Range(-1, 1) {
  match direction {
    Direction.Up -> -1
    Direction.Down -> 1
    _ -> 0
  }
}

@export
fn opposite(direction: Direction): Direction {
  match direction {
    Direction.Up -> Direction.Down
    Direction.Down -> Direction.Up
    Direction.Left -> Direction.Right
    Direction.Right -> Direction.Left
  }
}
```

`COLUMNS` and `ROWS` are [constants](03-constants.md) with constraints of their own, and exported, so a target could set its own grid size. `Position` is a [struct](04-structs.md) whose fields can't leave the grid, and `Direction` an [enum](05-enums.md). `next_to` gives back an [`Option`](11-options.md): `None` past the edge, where the snake would hit the wall. `across` and `down` give back an `Int & Range(-1, 1)`, and their [matches](12-body-expressions.md) end with `_` for the directions that don't move that way.

## The snake

```croft
// The snake itself: how it turns, moves and grows.

import { max, min } from std.numbers

// The longest the snake can grow: every cell of the grid.
const MOST_CELLS: Int = COLUMNS * ROWS

// How many cells the snake grows by for each piece of food.
const GROWTH: Int = 2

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

@export
fn start(): Snake {
  Snake {
    body: [Position { column: 2, row: 2 }, Position { column: 1, row: 2 }],
    heading: Direction.Right,
    growing: 0
  }
}

@export
fn head(snake: Snake): Position {
  snake.body.first().unwrap_or(Position { column: 0, row: 0 })
}

// Turns the snake, unless that would take it straight back into itself.
@export
fn turn(snake: Snake, direction: Direction): Snake {
  if direction == opposite(snake.heading) {
    snake
  }

  { ..snake, heading: direction }
}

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

// The body behind the new head. The last cell moves away, unless the
// snake is growing.
fn tail_kept(snake: Snake): List<Position> {
  if snake.growing > 0 {
    snake.body
  }

  snake.body.take(snake.body.length() - 1)
}

@export
fn grow(snake: Snake): Snake {
  { ..snake, growing: min(snake.growing + GROWTH, 9) }
}
```

`Snake`'s body is a list of positions with a `Length` from 1 to every cell of the grid, since a struct's fields say how much they hold ([Sizes and Length](18-sizes-and-length.md)). `HitWall` and `HitSelf` are [errors](10-errors.md), and `Crash` takes both in, so `move` can fail with either. `or HitWall { at: from }` turns `next_to`'s `None` into a failure, and `max` and `min` come from [std.numbers](17-standard-modules.md#stdnumbers).

Everything here is pure: `move` works out a new snake from the old one and changes nothing, so the compiler can run it while it compiles to check what it gives back.

## The game

```croft
// A game in play: the snake, the food and the score, moved on a step at a time.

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

@export
fn new_game(): Game {
  Game {
    snake: start(),
    food: Some(Position { column: 6, row: 2 }),
    score: 0
  }
}

@export
fn steer(game: Game, direction: Direction): Game {
  { ..game, snake: turn(game.snake, direction) }
}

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

@export
fn tile_at(game: Game, position: Position): Tile {
  if head(game.snake) == position {
    Tile.Head
  }

  if game.snake.body.contains(position) {
    Tile.Body
  }

  if is_food(game.food, position) {
    Tile.Food
  }

  Tile.Empty
}

fn is_food(food: Option<Position>, position: Position): Bool {
  match food {
    Some(spot) -> spot == position
    None -> false
  }
}
```

`tick` moves the game on a step. `?` passes a `Crash` up from `move`, and a [copy](04-structs.md), `{ ..game, snake: moved }`, changes only the fields it names. The guard in `tick` gives back the game with the food eaten when the head lands on it, and the body carries on to its last line otherwise.

## The ports

```croft
// What the game needs from the machine it runs on.

// Draws one frame at a time: clear, draw, then show.
@export
@port
fn clear()

@export
@port
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile)

@export
@port
fn score(points: Int & Range(0, 999))

@export
@port
fn show()

// Says how the game ended, with the final score.
@export
@port
fn over(message: String & Length(0, 40), points: Int & Range(0, 999))

// A key pressed since the last frame.
@export
enum Key { Nothing, Up, Down, Left, Right, Quit }

@export
@port
fn pressed(): Key
```

These are everything the game needs from the machine it runs on: a screen it draws a frame at a time, and the keys pressed. Each is a function with `@port` and no body. [Ports and adapters](16-ports-and-adapters.md) explains them.

## The game loop

```croft
// The game loop: read the controls, move the game on a step, draw it.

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
  if game.food.is_some() {
    game
  }

  let spot = Position {
    column: between(0, COLUMNS - 1),
    row: between(0, ROWS - 1)
  }

  if game.snake.body.contains(spot) {
    game
  }

  { ..game, food: Some(spot) }
}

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

fn steer_by(game: Game, key: Key): Game {
  match key {
    Key.Up -> steer(game, Direction.Up)
    Key.Down -> steer(game, Direction.Down)
    Key.Left -> steer(game, Direction.Left)
    Key.Right -> steer(game, Direction.Right)
    _ -> game
  }
}
```

`main` is where the program starts. It counts as `@io`, so it can call the ports, and its `let mut game` takes the next game on each turn of the [loop](14-loops.md) until a key or a crash ends it with `break`. `with_food` calls `std.random`'s `between`, a port, so it's marked `@io`, and so is `draw`, which calls the screen's ports for every cell in two counted loops. `steer_by` stays pure.

That's the whole game: pure rules in `grid`, `snake` and `game`, and an `@io` edge in `play` that reaches the world only through ports.

## The platform

The terminal screen hands each call to C:

```croft
// Draws each frame as lines of text, a character for each cell.
module text_screen

import { Tile } from snake

@adapter(snake.clear, native: "terminal.c")
fn clear() {
  native text_clear()
}

@adapter(snake.tile, native: "terminal.c")
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile) {
  native text_tile(column, row, tile)
}

@adapter(snake.score, native: "terminal.c")
fn score(points: Int & Range(0, 999)) {
  native text_score(points)
}

@adapter(snake.show, native: "terminal.c")
fn show() {
  native text_show()
}

@adapter(snake.over, native: "terminal.c")
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native text_over(message, points)
}
```

The keyboard does too:

```croft
// Reads a line from the keyboard for each step: w, a, s or d to turn, q
// to stop, and anything else to carry on.
module keyboard_controls

import { Key } from snake

@adapter(snake.pressed, native: "terminal.c")
fn pressed(): Key {
  native keyboard_key()
}
```

The test target's adapters are written in Croft, each keeping what it needs between calls in a module `let mut`:

```croft
// A route round the grid that eats two pieces of food, then turns back
// into itself.
module scripted_controls

import { Key } from snake

let mut keys: List<Key> & Length(0, 16) = [
  Key.Nothing, Key.Nothing, Key.Nothing, Key.Nothing,
  Key.Down, Key.Down, Key.Left, Key.Left, Key.Left, Key.Up, Key.Right,
  Key.Down
]

@adapter(snake.pressed)
fn pressed(): Key {
  let next = keys.first().unwrap_or(Key.Quit)
  keys = keys.drop(1)
  next
}
```

```croft
// Gives back the numbers in `numbers` in turn, so food lands in the same
// places every run.
module fixed_random

let mut numbers: List<Int> & Length(0, 8) = [3, 4, 0, 0, 8, 5]

@adapter(std.random.between)
fn between(low: Int, high: Int): Int {
  let next = numbers.first().unwrap_or(low)
  numbers = numbers.drop(1) + [next]

  if next < low || next > high {
    low
  }

  next
}
```

`terminal.c` holds the natives, a few lines of C each, and `terminal.h` beside it declares them. [Native C and @extern](23-native-c-and-extern.md) walks through both.

## Running it

`croft check .` checks the program for both targets at once:

```
$ croft check .
Checked 10 files: 5 modules, no errors
```

The desktop target is played a line at a time: `w`, `a`, `s` and `d` turn the snake, `q` stops, and Enter on its own moves it on a step. Given `s`, then Enter, then `q`:

```
$ croft run . --target desktop
Score 0
..........
..........
.o@...*...
..........
..........
..........

Score 0
..........
..........
..o...*...
..@.......
..........
..........

Score 0
..........
..........
......*...
..o.......
..@.......
..........

Stopped. Final score 0
```

The test target plays its fixed route, eats two pieces of food and turns back into itself:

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

And `croft size . --target test` shows the whole game takes 1581 bytes of memory without its code, 136 of them for a `Game`, as [Sizes and Length](18-sizes-and-length.md#croft-size) shows in full.
