# Sizes and Length

Croft never asks the machine for memory while a program runs. Every string, `Bytes`, list, map and set has room for a fixed number of bytes or items, worked out when the program is compiled, so a program that fits on a ZX Spectrum keeps fitting, however long it runs, with no garbage collector and no out-of-memory error halfway through a game.

Most of those sizes you never write. The compiler works them out from the values. A `Length` is needed only in a few places, where it can't see where a value comes from.

## Sized from their values

A value with no `Length` of its own is as long as the longest value it can hold. That's every `let`, every temporary, every constant and what every function gives back, whether it's exported or not:

```croft
// "Hit the wall" or "Hit itself", so it holds 12 bytes.
fn reason(crash: Crash): String {
  match crash {
    HitWall { at } -> "Hit the wall"
    HitSelf { at } -> "Hit itself"
  }
}
```

The compiler follows each value through the methods that make one from another. A literal is as long as it is. A joined string is as long as both parts, one with values in braces as long as its text and the longest those values can be written, and `trim`, `slice` and each part of `split` or `lines` no longer than the string they come from. A list's `add` holds one more item than the list, `+` as many as both, and `filter`, `map`, `take`, `drop`, `sort` and the rest no more than the list they come from. So Snake's `move` needs no `Length` on its new body:

```croft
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
```

A parameter borrows what it's given, so it has no size of its own and needs no `Length` either, whoever calls it.

## Where a Length is needed

A `Length` is needed where the compiler can't see every value a place will hold:

- the fields of a struct or an error, and the fields of an enum's or an error's variants
- a [port](16-ports-and-adapters.md)'s result, and each item inside one of its parameters
- a [channel](20-tasks-and-channels.md)'s messages
- a list, map or set that's built up, by `fold`, by `set` or `add` on a map or set, or by a `let mut` that grows

In each of those, every string, `Bytes`, list, map or set says its `Length`, and so does each item type inside one that holds one.

### Fields

A struct can be made anywhere in the program, so its fields say how much they hold. Snake's body says how many cells it can have:

```croft
// The longest the snake can grow: every cell of the grid.
const MOST_CELLS: Int = COLUMNS * ROWS

// The snake, head first.
@export
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction
  // Cells still to grow by. The tail stays put while this is above 0.
  growing: Int & Range(0, 9)
}
```

A field without one is an error that says where the `Length` goes:

```croft
struct Scores {
  names: List<String>
}
```

```
error: field `names` of `Scores` needs a `Length` wherever its type holds a `String`, `Bytes`, list, map or set, since a value keeps room for the most each of its fields can hold: write `names: List<String & Length(0, 32)> & Length(0, 16)`
```

The `Length` inside the brackets is about each name, and the one after `>` about the list. Errors and variants are the same:

```croft
error Unknown { word: String & Length(0, 16) }

enum Change {
  Renamed(name: String & Length(1, 20))
  Moved(cells: List<Int> & Length(0, 8))
}
```

A string too long for its field stops the program and says which field it was. This keeps the first line it reads as a name of up to 8 bytes:

```croft
import { print, read_line } from std.console

// One line of the table of best scores.
struct Best {
  name: String & Length(0, 8)
  points: Int & Range(0, 999)
}

fn main() {
  let name = read_line().unwrap_or("")
  let best = Best { name, points: 12 }
  print("{best.name} scored {best.points}")
}
```

Given `Bartholomew`, it stops with `Best: name is longer than 8 characters`.

### Port results

An adapter makes a port's result out of the compiler's sight, so the result says its `Length`, as `std.console`'s `read_line` does:

```croft
@export
@port
fn read_line(): Option<String & Length(0, TEXT_LENGTH)>
```

A port's own parameters borrow, as any function's do, so they need none. Each item inside one does, such as the names in `names: List<String & Length(0, 8)>`, since the adapter may keep them. So does a string that an adapter passes to C, which Croft copies into room for its most length and a NUL, as [Native C and @extern](23-native-c-and-extern.md#strings-and-their-length) shows.

A string or `Bytes` from C kept in a `let`, an argument, a field, `Some`, `Ok` or a list item gets the room of that place's own `Length`, and is cut at it. Croft 0.20.0 gave these 32 characters or 64 bytes whatever the `Length` said, as [Keeping a string from C](23-native-c-and-extern.md#keeping-a-string-from-c) shows:

```croft
let text: String & Length(0, 120) = native motd_text()
```

### A result as long as a parameter

A port's result can take its `Length` from one of its parameters, as `std.files`'s `read` does:

```croft
@export
@port
fn read(path: String, most: Int & Range(1, 65535)): Result<Bytes, FileError> & Length(0, most)
```

The result keeps room for the most that any call asks for, so each call gives `most` a number or a constant that the compiler can work out. A value only known while the program runs is an error:

```
error: `most` must be known when the program is compiled, since it says how much room `read` keeps for its result: use a number or a constant
```

A `let` in an adapter for that port can name the same parameter in its `Length`, and it then gets as much room as the result. That's how `std.stdio_files` keeps the bytes C reads while it asks C how the read went, before it gives back `Ok(data)` or an `Err`:

```croft
@adapter(std.files.read)
fn read(path: String, most: Int & Range(1, 65535)): Result<Bytes, FileError> & Length(0, most) {
  let data: Bytes & Length(0, most) = native croft_files_read(path.to_bytes(), path.length())
  let code: Int = native croft_files_failure()

  match code {
    0 -> Ok(data)
    _ -> Err(failure(code))
  }
}
```

C is given no more room than `most`, so `data` can't be longer than its `Length`, and it's made in the result itself, so its bytes are never copied. A `let` whose `Length` names a parameter that the result's `Length` doesn't, such as a second parameter `least`, is an error, since its room has to be known when the program is compiled:

```
error: the `Length` of `data` must be known when the program is compiled, since it says how much room to keep: use a number or a constant. It can name the parameter `least` only in an adapter whose result has `Length(0, least)` too, and then `data` gets as much room as the result
```

### Built-up values

A list, map or set that `fold` builds, or that `set` or `add` adds to, could hold any number of items as far as the compiler can tell. It needs a `Length` of its own, on the `let`, the result or the field the value goes into:

```croft
fn doubled(numbers: List<Int>): List<Int> {
  let found: List<Int> = numbers.fold([], (kept, n) -> kept.add(n * 2))
  found
}

fn main() {
  let all = doubled([1, 2, 3, 4])
}
```

```
error: `found` is built up by `fold`, so say how many items it can hold with a `Length`, such as `let found: List<Int> & Length(0, 100) = ...`
```

With one, it checks:

```croft
fn doubled(numbers: List<Int>): List<Int> {
  let found: List<Int> & Length(0, 4) = numbers.fold([], (kept, n) -> kept.add(n * 2))
  found
}

fn main() {
  let all = doubled([1, 2, 3, 4])
}
```

A `Length` on some other value of the same type doesn't count: each built-up value says its own. A map built up inside a longer line, such as `stock.set("drum", 1).keys()`, goes in a `let` with a `Length` first.

A `let mut` is as long as the longest value it's ever given. When a loop gives it a longer one on each turn, with nothing to stop it growing, it needs a `Length` too, as [Loops](14-loops.md#growing-a-list-in-a-loop) shows: `let mut trail: String & Length(0, 80) = ""`.

## Sizes a target sets

Some sizes depend on the machine. A desktop can read a 200-byte line of input, and a Spectrum would rather not keep room for one. These are exported constants that a target can change in [croft.toml](19-project-file.md), under `[target.<name>.constants]`:

- `std.console.TEXT_LENGTH`, the most bytes a line from `read_line`, an argument or an environment variable holds, 32 unless a target says otherwise
- `std.console.ARGUMENTS`, the most arguments `arguments()` gives, 16
- `std.http.REQUEST_BODY_LENGTH`, the most bytes a request served over HTTP holds in its body, 64

`std.http`'s other sizes, such as `BODY_LENGTH` for a response's body, are set in the target's `server` table instead, which [Serving HTTP](21-serving-http.md#settings) covers.

```toml
[package]
name = "notes"
version = "0.1.0"

[target.desktop.constants]
"std.console.TEXT_LENGTH" = 200
"std.http.REQUEST_BODY_LENGTH" = 4096
```

A program's own exported constants work the same way, so its sizes can follow the machine. Snake's grid is 10 by 6, and `MOST_CELLS` is `COLUMNS * ROWS`. A desktop target can make it fill a terminal instead:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

[target.desktop.constants]
COLUMNS = 40
ROWS = 24

[target.test.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

Then the snake's body has room for 960 cells on the desktop and 60 in the test, and `croft size` shows a `Snake` of 1928 bytes on one and 128 on the other. `croft check` checks the program again with each target's values, and a value that breaks the constant's own constraints is an error:

```
error: [target.test.constants] sets `COLUMNS` to 50, but `COLUMNS` must satisfy `Range(4, 40)`
```

Every string, `Bytes`, list, map and set also holds at most the target's `max_length`: 65535 on a Z80 or an Atari ST, and the largest `Int` on a desktop. A `Length` that asks for more is an error on that target.

## croft size

`croft size` shows how much memory a program takes on a target, and what each type and function takes. Here it is for Snake's test target:

```
Sizes for test, in bytes
8-byte pointers, values aligned to 8 bytes, from the default compiler, `cc`. You can change the layout with pointer_size, alignment and struct_alignment in croft.toml.

Program                   Bytes
Code                  not built
Static data                  72
Deepest stack              1509
Total, without code        1581
Stack                   1048576
Stack free              1047067
Code isn't measured until you set cc in croft.toml. Static data here doesn't include the C library.
Deepest stack: main > snake_main > snake_tick > snake_move > snake_tail_kept > croft_clear_unused > croft_clear. It counts the variables in each function, but not return addresses.
Set memory in croft.toml to check the program fits.
This target doesn't set stack in croft.toml, so Stack is the default.

Types            In memory
snake.Game             136
snake.Snake            128
snake.Position           2
```

It goes on to list the largest stack frames, one function's variables each, and how many items or bytes each kind of string and list has room for.

When a `Length` or `Range` is larger than anything a program holds, `croft size` suggests a smaller one, with the bytes it would save. With the table of best scores above, but room for a 200-byte name that's only ever given `"Ada"`:

```croft
import { print } from std.console

struct Best {
  name: String & Length(0, 200)
  points: Int & Range(0, 999)
}

fn main() {
  let best = Best { name: "Ada", points: 12 }
  print("{best.name} scored {best.points}")
}
```

```
Size hints     Saves   Write                         Note
main.croft:4     196   name: String & Length(0, 3)   lowers your Length
Size hints would save about 196 bytes on desktop.
For fields and results, Saves is the bytes saved in each value. For settings, it's the whole program.
```

A size hint never changes the program. The editor shows the same hints on their lines, and you write the `Length` yourself if you want it. [The project file](19-project-file.md#will-it-fit) has the settings that tell `croft size` how the target lays out memory and how much it has.
