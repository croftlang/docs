# Body expressions

A body is the block of lines inside a function's braces. Its lines run in order, and the last one is what the body returns. This page covers everything you can write in one.

## Naming a value

The `let` keyword names a value. A plain `let` can't change once it's set:

```croft
let from = head(snake)
```

If you assign to it later, the compiler will give you an error that tells you what to write instead:

```
error: `from` is a `let`, so it can't be assigned: write `let mut from` where it's named
```

A `let` can declare its type and [constraints](07-constraints.md), just like a struct field, and its value has to keep them: `let column: Int & Range(0, LAST_COLUMN) = position.column + 1`.

## Changing a value with `let mut`

You can give a `let mut` a new value later, with `=` on a line of its own. You can also assign to a single field, at any depth, as in `game.snake.heading = Direction.Up`. Every value is the function's own copy, so changing a `let mut` never changes the value it came from:

```croft
fn moved_left(position: Position): Position {
  let mut moved = position
  moved.column = 0
  moved
}
```

A `let mut` keeps the constraints it was declared with, whatever you give it later. An assignment is a statement, so it can't go inside an expression. List and string methods return a changed copy, which you assign back: `keys = keys.drop(1)`. See [Loops](14-loops.md) for `let mut` in a loop and [Ports and adapters](16-ports-and-adapters.md) for a module's own `let mut`.

## Guards instead of else

Croft has no `else`. An `if` is a guard: when its condition holds, the body returns the guard's value and stops there. When no guard matches, the body's last line is the result. It reads the same as an early `return` in most other languages:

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

`match` picks a value by enum variant, error, struct or whole number, and it has to handle every possible value. Each arm is a pattern, `->` and a value, or a block in braces when it needs several lines. Inside a variant's brackets, a plain name binds that value, and patterns can go as deep as the value does. Arms are tried in order, so a later arm, or a last `_`, can take whatever the arms above it leave:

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

If you leave out a case, the compiler will tell you which one. Without the `Some(Err(crash))` arm, you'll see:

```
error: this match doesn't handle `Some(Err(HitSelf))`
```

### Structs

You write a struct's pattern the way you'd make the struct, with its fields in braces in any order. A name binds a field, and a field can hold a pattern of its own, such as a number:

```croft
fn edge(position: Position): String {
  match position {
    Position { column: 0, row: 0 } -> "top left corner"
    Position { row: 0, column } -> "top edge at {column}"
    _ -> "inside"
  }
}
```

A pattern has to name every field unless it ends with `..`, which skips the rest. If you forget, the compiler shows you how to write it:

```
error: this pattern leaves out `row`: name every field, end it with `..` to skip the rest, as in `Position { column, .. }`, or write `Position` on its own
```

### Numbers

A whole number is a pattern too, such as `0`, `-1` or `0x4F`. It matches an `Int`, and you'll need a last `_` arm for the rest unless the `Int` has a small `Range` with an arm for every number in it:

```croft
fn growth_text(cells: Int): String {
  match cells {
    0 -> "not growing"
    1 -> "one more cell"
    _ -> "{cells} more cells"
  }
}
```

## Copies

A copy is a struct with some of its fields changed. You write it in braces, with `..` and the struct to copy first, then the fields that change:

```croft
fn grow(snake: Snake): Snake {
  { ..snake, growing: min(snake.growing + GROWTH, 9) }
}
```

The original struct is left as it was. See [Structs](04-structs.md#copies) for more information.

## Lists, sets and maps

You write a list in brackets, `[a, b]`, or `[]` when it's empty, and join two lists with `+`. Sets are written the same way, wherever a set is expected. Maps are written as `[key: value]`, or `[:]` when empty. The `Map` and `Set` types come from [`std.collections`](17-standard-modules.md):

```croft
import { Map, Set } from std.collections

fn main() {
  let turns: Map<String, Int> = ["w": 1, "s": 2]
  let eaten: Set<Int> = [3, 1]
}
```

## Strings

A string is written in double quotes. You can put any expression in braces inside it, and its value is written into the text:

```croft
let line = "Score {game.score}, {game.snake.body.length()} cells long"
```

Only a `String`, `Int`, `Float` or `Decimal` can go in a string. For anything else, the compiler suggests one of its fields:

```
error: `spot` is a `Position`, which can't be put in a string. Put in one of its fields instead, such as `{spot.column}`.
```

A backslash starts an escape: `\n`, `\r`, `\t`, `\"` and `\\` work as they do in C, and `\{` writes a `{` itself. A string can run over several lines, and it keeps every new line and indent exactly as written.

### Format codes

A `:` after a value in braces starts its format codes, which say how the value is written. They're the same codes Python and Rust use:

```croft
let row = "{name:<8}|{best:>4}"
```

With `name` as `"Ann"` and `best` as 42, that's `"Ann     |  42"`. Every code is optional, and they go in this order: fill and alignment, sign, `0`, width, `.` and places, then kind. Each type takes the codes that make sense for it:

| Type | Fill and alignment | Sign | `0` | Width | Places | Kind |
| --- | --- | --- | --- | --- | --- | --- |
| `Int` | yes | yes | yes | yes | no | `x`, `X`, `b` |
| `Float` | yes | yes | yes | yes | 0 to 17 | no |
| `Decimal` | yes | yes | yes | yes | no | no |
| `String` | yes | no | no | yes | keeps the first characters | no |

`croft check` tells you when a code doesn't make sense for the value's type. The same codes work with the `format` method, which [Built-ins](15-built-ins.md) describes.

## Lambdas

A lambda is a small function written inline: a parameter, `->` and a value, as in `cell -> cell.row`. If you've used arrow functions in JavaScript, the shape will look familiar. A lambda with two or more parameters puts them in brackets, but a single parameter never takes them:

```croft
snake.body.fold(0, (total, cell) -> total + cell.column)
```

If you write `(cell) -> cell.row`, you'll get this error:

```
error: a lambda with one parameter is written without brackets: `cell -> ...`
```

See [Built-ins](15-built-ins.md) for the list methods that take lambdas.

## Passing a failure up

`?` passes a failure up to the caller, as in `let moved = move(game.snake)?`, and `or` swaps it for an error of your own. See [Errors](10-errors.md) for more information.
