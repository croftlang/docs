# Body expressions

This page lists everything a body can hold. A body is a block of lines, run in order, and its last line is its result.

## Naming a value

`let` names a value. A plain `let` never changes:

```croft
let from = head(snake)
```

Assigning to one is an error that says what to write instead:

```
error: `from` is a `let`, so it can't be assigned: write `let mut from` where it's named
```

And another `let` with the same name in the same body is an error too, `` `from` is already named in this body ``.

A `let` can say its type and [constraints](07-constraints.md), as a field does, and its value must keep them: `let column: Int & Range(0, LAST_COLUMN) = position.column + 1`.

## Changing a value with `let mut`

A `let mut` can be given a new value later, with `=` on a line of its own. Snake's game loop keeps the game in one, and swaps in each new game as it's worked out:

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
  }
}
```

An assignment can change one field, at any depth, as in `game.score = 0` or `game.snake.heading = Direction.Up`. A `let mut` is the function's own copy, as every value is, so changing it never changes the value it was made from:

```croft
fn moved_left(position: Position): Position {
  let mut moved = position
  moved.column = 0
  moved
}
```

A `let mut` keeps the constraints it was written with, whatever it's given later, so `let mut total: Int & Range(0, 99) = 0` stays in that `Range`. A field's constraints and the struct's invariants are checked again after each assignment. To change several fields at once and check them once, assign a [copy](#copies): `game = { ..game, snake: moved, food: None }`.

An assignment is a statement, never a value, so it can't sit inside an expression. List and string methods give back a changed copy, and a list changes by assigning that copy back, as Snake's `scripted_controls` does with the keys it plays:

```croft
keys = keys.drop(1)
```

A module can have a `let mut` of its own, which keeps a value between calls. Only `@io` functions and adapters can use one, as [Ports and adapters](16-ports-and-adapters.md) explains.

## Guards instead of else

There's no `else`. An `if` is a guard: when its condition holds, it gives back its value and the body ends. When no guard matched, the last line of the body is the result.

```croft
// Turns the snake, unless that would take it straight back into itself.
fn turn(snake: Snake, direction: Direction): Snake {
  if direction == opposite(snake.heading) {
    snake
  }

  { ..snake, heading: direction }
}
```

A guard whose block only takes steps, such as an assignment, a `break` or a port call, runs them and the body carries on.

## Match

`match` chooses by enum variant, error, struct or whole number, and must handle every value. Each arm is a pattern, `->` and a value:

```croft
fn down(direction: Direction): Int & Range(-1, 1) {
  match direction {
    Direction.Up -> -1
    Direction.Down -> 1
    _ -> 0
  }
}
```

A last arm of `_` handles every value the arms above it don't, so it can only come last. An arm whose value takes several lines puts them in braces, as the arms of Snake's game loop do:

```croft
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
```

Inside a variant's brackets, a plain name binds that field, and a pattern matches only what it names. Patterns go as deep as the value does, and arms are tried in order, so a later arm can take whatever the arms above it leave:

```croft
fn ate(found: Option<Result<Game, Crash>>): Int {
  match found {
    Some(Ok(Game { score: 0, .. })) -> 0 // still hungry
    Some(Ok(game)) -> game.score
    Some(Err(HitWall)) -> -1 // one error, by name
    Some(Err(crash)) -> -2 // every other error
    None -> 0
  }
}
```

Every value still has to be handled. Leave out `Some(Err(crash))` and the compiler says:

```
error: this match doesn't handle `Some(Err(HitSelf))`
```

An arm the arms above it already cover is an error too. Move `Some(Err(HitWall))` below `Some(Err(crash))` and the compiler says:

```
error: `Some(Err(HitWall))` is handled more than once
```

### Structs

A struct's pattern is written the way the struct is made, with its fields in braces in any order. A name binds a field, `row: top` binds it to another name, and a field can hold a pattern of its own, such as a number, and then matches only that:

```croft
fn edge(position: Position): String {
  match position {
    Position { column: 0, row: 0 } -> "top left corner"
    Position { column: 0, .. } -> "left edge"
    Position { row: 0, column } -> "top edge at {column}"
    _ -> "inside"
  }
}
```

Without `..` every field has to be named. With `..` at the end, the fields it doesn't name are skipped. Leave a field out with no `..` and the compiler says how to write it:

```
error: this pattern leaves out `row`: name every field, end it with `..` to skip the rest, as in `Position { column, .. }`, or write `Position` on its own
```

The struct's name on its own matches any of them and binds nothing. Errors with fields are matched the same way, as [Errors](10-errors.md#handling-a-failure) shows.

### Numbers

A whole number is a pattern too, written as anywhere else: `0`, `-1`, `0x4F` or `1_000`. It matches an `Int`, and a last arm of `_` handles the numbers the arms above it don't.

```croft
fn growth_text(cells: Int): String {
  match cells {
    0 -> "not growing"
    1 -> "one more cell"
    _ -> "{cells} more cells"
  }
}
```

Leave out the `_` and the compiler says:

```
error: this match doesn't handle every number: add a `_` arm for the rest
```

When the `Int` has a `Range` of at most 256 numbers and each of them has an arm, nothing is left for `_`, so you leave it out:

```croft
fn third(row: Int & Range(1, 3)): String {
  match row {
    1 -> "top"
    2 -> "middle"
    3 -> "bottom"
  }
}
```

A number outside the `Range` would never match, so it's an error too. Add `4 -> "below"` and the compiler says:

```
error: `row` is only ever 1 to 3, so `4` never matches
```

When the number on the left of `%` can't be below 0, because its `Range` starts at 0 or above or it's a `length()`, and the one on the right is a number above 0 the compiler knows, the remainder counts as having the `Range` 0 to one less than that number. So this `match` needs no `_`:

```croft
// Which way the food's sparkle faces on each frame.
fn sparkle(frame: Int & Range(0, 999)): String {
  match frame % 4 {
    0 -> "|"
    1 -> "/"
    2 -> "-"
    3 -> "\\"
  }
}
```

A call has the `Range` on its function's or port's result, and a plain `let` has the `Range` of what it's given, as well as its own. So a `let` given Snake's `across(direction)`, which is from -1 to 1, can be matched with an arm for each of them and no `_`.

Numbers go inside brackets and braces as well, as in `Some(0)` or `Position { column: 0, row }`. A plain name there binds the numbers the arms above it leave.

## Copies

A copy is a struct with some of its fields changed. It's written in braces, with `..` and the struct to copy first, then the fields that change:

```croft
fn grow(snake: Snake): Snake {
  { ..snake, growing: min(snake.growing + GROWTH, 9) }
}
```

The struct copied is left as it was. A bare name gives the field of that name its value, so `{ ..snake, heading }` means `{ ..snake, heading: heading }`. [Structs](04-structs.md#copies) has the rest.

## Lists, sets and maps

Lists are written in brackets, `[a, b]`, or `[]` when empty:

```croft
let body = [Position { column: 2, row: 2 }, Position { column: 1, row: 2 }]
```

Two lists join with `+`, as in `[next] + kept`, which puts the new head in front of the rest of the body.

Sets are written the same way, wherever a set is expected. Maps are written as `[key: value]`, or `[:]` when empty. The `Map` and `Set` types come from [`std.collections`](17-standard-modules.md):

```croft
import { Map, Set } from std.collections

fn main() {
  let turns: Map<String, Int> = ["w": 1, "s": 2]
  let eaten: Set<Int> = [3, 1]
}
```

## Strings

A string is written in double quotes: `"Hit the wall"`. Any expression in braces inside it is worked out and its value written into the text, so you can use a name, a field, a sum or a call there.

```croft
let line = "Score {game.score}, {game.snake.body.length()} cells long"
let next = "{game.score + 1} with the next piece of food"
```

Each value is written the way its `to_string` writes it, so a `Decimal<2>` of 4 is written `4.00`. The braces can hold another string too, quotes and all. The compiler works out how long the result can be from its parts, as it does for strings joined with `+`.

Only a `String`, `Int`, `Float` or `Decimal` can go in a string. For anything else the compiler suggests one of its fields:

```
error: `spot` is a `Position`, which can't be put in a string. Put in one of its fields instead, such as `{spot.column}`.
```

A backslash starts an escape. `\n` is a new line, `\r` a carriage return and `\t` a tab, while `\"` and `\\` write a quote and a backslash. To write a `{` itself, write `\{`. A `}` on its own is just text, though `\}` works as well.

```croft
let shown = "Written as Position \{ column: {spot.column} }"
```

A `{` that's never closed is an error:

```
error: This string's `{` has no closing `}`. To write a `{` itself, write `\{`.
```

A string can run over several lines, and it keeps its text exactly as written, every new line and indent included. That suits a block of HTML or a message of a few lines. HTML attributes can use single quotes, which need no escape, or you can write each `"` as `\"`.

```croft
let page = "<ul class='scores'>
  <li>Score {game.score}</li>
  <li>{game.snake.body.length()} cells</li>
</ul>"
```

The two middle lines of `page` start with two spaces, just as they do in the source. Each value in braces still has to end on the line its `{` is on.

### Format codes

A `:` after a value in braces starts its format codes, which say how the value is written. `"{seconds:.2}"` writes a `Float` with two places after its point, and `"{score:03}"` pads a number with zeros to three digits.

```croft
let row = "{name:<8}|{best:>4}"
```

With `name` as `"Ann"` and `best` as 42, that gives `"Ann     |  42"`. The codes are the ones Python and Rust use. Each is optional, and they go in this order: a fill and an alignment, a sign, `0`, a width, `.` and places, then a kind.

A width is the fewest characters to write. A shorter value is padded with spaces, at the end of a string and at the start of a number. A longer one is written in full.

```croft
"{best:5}" // "   42"
```

`<`, `>` and `^` put the value at the start, at the end or in the middle of its width. When the padding can't be split evenly, the extra space goes after it.

```croft
"{title:^10}" // "  Snake   "
```

A character before the alignment is the fill, which pads in place of spaces. It's any one ASCII character.

```croft
"{title:*^11}" // "***Snake***"
```

`+` writes a `+` in front of a number that's zero or more. A number below zero always gets its `-`.

```croft
"{change:+}" // "+3"
```

`0` pads a number with zeros after its sign, so `-5` with `05` is `-0005`. To pad text with zeros, write a fill of `0` instead, as in `0>8`.

```croft
"{score:03}" // "007"
```

`.` and a number give a `Float` that many places after its point, rounded as C's `printf` rounds it with `%.2f`. Without places a `Float` is written as its `to_string` writes it, with six significant digits.

```croft
"{seconds:.2}" // "182.46"
```

On a `String`, places keep only that many characters from the start.

```croft
"{title:.3}" // "Sna"
```

`x` writes an `Int` in hexadecimal, `X` the same in capitals, and `b` in binary. A number below zero is written with a `-`, so `-255` with `x` is `-ff`.

```croft
"{flags:08b}" // "00000101"
```

Each type takes the codes that mean something for it:

| Type | Fill and alignment | Sign | `0` | Width | Places | Kind |
| --- | --- | --- | --- | --- | --- | --- |
| `Int` | yes | yes | yes | yes | no | `x`, `X`, `b` |
| `Float` | yes | yes | yes | yes | 0 to 17 | no |
| `Decimal` | yes | yes | yes | yes | no | no |
| `String` | yes | no | no | yes | keeps the first characters | no |

A `Decimal` is always written with the places its type gives it, so a `Decimal<2>` of 4 is `4.00`.

The codes are written in the source, so the compiler works out how long the text can be from them, as it does for any string. A `Float` with places can be long: the largest one has 309 digits before its point, so a string holding one has room for 310 characters as well as the point and places, even though most numbers need far fewer. On an 8-bit machine built with z88dk, a `Float` holds about seven significant digits, so places past those, and halves, can come out differently from the desktop.

The same codes work through `format`, which [Built-ins](15-built-ins.md) describes.

`croft check` stops at codes that don't read, or that the value's type can't take, and says why:

```
error: `.2` gives a number of places, which an `Int` doesn't have.
error: `x` writes a whole number in hexadecimal, which a `Float` isn't.
error: `.20` asks for 20 places, but a `Float` holds only about 17 significant digits, so places go from 0 to 17.
error: `+` writes a number's sign, which a `String` doesn't have.
error: `>` lines a value up within a width, so it needs one after it, such as `>8`.
error: `0` pads a number with zeros after its sign, so it can't follow an alignment such as `<`. To pad with zeros on one side, write `0>8` or `0<8`.
error: `300` is too wide: a width can be at most 255.
```

Codes that start with `%` are kept for dates, which can't be put in a string yet:

```
error: Codes starting with `%` are for dates, which can't be formatted yet.
```

A `:` inside brackets belongs to the value, so a named argument or a struct in the braces works as it does anywhere else:

```croft
"{place(column: 0, row: 0).column:>3}"
```

## Lambdas

A lambda is a parameter, `->` and a value: `cell -> cell.row`. List methods take them to do the iterating:

```croft
snake.body.filter(cell -> cell.row == 0).map(cell -> cell.column)
```

A lambda with two or more parameters puts them in brackets:

```croft
snake.body.fold(0, (total, cell) -> total + cell.column)
```

A single parameter never takes brackets. `(cell) -> cell.row` is an error:

```
error: a lambda with one parameter is written without brackets: `cell -> ...`
```

The full set of list methods is in [Built-ins](15-built-ins.md). A lambda can also be given where a [named signature](22-named-signatures.md) is expected, and then it can read names from around it.

## Passing a failure up

`?` passes a failure up, and `or` swaps it for an error of your own, as [Errors](10-errors.md) explains:

```croft
let moved = move(game.snake)?
```
