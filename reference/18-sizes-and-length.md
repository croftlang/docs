# Sizes and Length

Croft never asks the machine for memory while your program runs. Every string, `Bytes`, list, map and set has room for a fixed number of bytes or items, worked out when the program is compiled. A program that fits on a ZX Spectrum keeps fitting however long it runs, and there's no garbage collector and no out-of-memory error halfway through a game.

You won't write most of those sizes yourself, because the compiler works them out from the values. You only need a `Length` in the few places where it can't see where a value comes from.

## Sized from their values

A value with no `Length` of its own is as long as the longest value it can hold. That covers every `let`, every temporary, every constant and every function's result, whether it's exported or not:

```croft
// "Hit the wall" or "Hit itself", so it holds 12 bytes.
fn reason(crash: Crash): String {
  match crash {
    HitWall { at } -> "Hit the wall"
    HitSelf { at } -> "Hit itself"
  }
}
```

The compiler follows each value through the methods that make one from another. A joined string is as long as both parts, and `filter`, `map` and `take` hold no more than the list they start with. A parameter borrows what it's given, so it doesn't need a `Length` either.

## Where a Length is needed

You need a `Length` on every string, `Bytes`, list, map or set, and on each item type inside one, where the compiler can't see every value a place will hold:

- the fields of a struct or an error, and the fields of an enum's or an error's variants
- a [port](16-ports-and-adapters.md)'s result, and each item inside one of its parameters
- a [channel](20-tasks-and-channels.md)'s messages
- a list, map or set that's built up by `fold`, by `set` or `add` on a map or set, or by a `let mut` that grows

### Fields

A struct can be made anywhere in the program, so each field says how much it holds. Snake's body says how many cells it can have:

```croft
const MOST_CELLS: Int = COLUMNS * ROWS

@export
struct Snake {
  body: List<Position> & Length(1, MOST_CELLS)
  heading: Direction
  growing: Int & Range(0, 9)
}
```

If you leave it off, the compiler will give you an error that tells you where the `Length` goes:

```croft
struct Scores {
  names: List<String>
}
```

```
error: field `names` of `Scores` needs a `Length` wherever its type holds a `String`, `Bytes`, list, map or set, since a value keeps room for the most each of its fields can hold: write `names: List<String & Length(0, 32)> & Length(0, 16)`
```

The `Length` inside the brackets is for each name, and the one after `>` is for the list.
A string that's too long for its field stops the program and tells you which field it was, such as `Best: name is longer than 8 characters`.

### Port results

An adapter makes a port's result out of the compiler's sight, so the result needs a `Length`, as `std.console`'s `read_line` has:

```croft
@export
@port
fn read_line(): Option<String & Length(0, TEXT_LENGTH)>
```

A port's own parameters borrow, so they don't need one, but each item inside one does, such as the names in `names: List<String & Length(0, 8)>`.

A port's result can also take its `Length` from one of its parameters, as `std.files`'s `read` does:

```croft
@export
@port
fn read(path: String, most: Int & Range(1, 65535)): Result<Bytes, FileError> & Length(0, most)
```

The result keeps room for the most that any call asks for, so each call has to give `most` a number or a constant.

### Built-up values

When `fold` builds a list, map or set, or `set` or `add` adds to one, the compiler can't tell how many items it could end up with. You give it a `Length` on the `let`, the result or the field the value goes into:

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

A `let mut` that a loop makes longer on each turn needs a `Length` too, as [Loops](14-loops.md#growing-a-list-in-a-loop) shows.

## Sizes a target sets

Some sizes depend on the machine. These sizes are exported constants, and you can change them for a target in [croft.toml](19-project-file.md) under `[target.<name>.constants]`:

- `std.console.TEXT_LENGTH`, the most bytes a line from `read_line`, an argument or an environment variable holds, 32 by default
- `std.console.ARGUMENTS`, the most arguments `arguments()` returns, 16 by default
- `std.http.REQUEST_BODY_LENGTH`, the most bytes in the body of a request served over HTTP, 64 by default ([Serving HTTP](21-serving-http.md) covers `std.http`'s other sizes)

Your own exported constants work the same way, so your sizes can follow the machine. Snake's grid is 10 by 6, and `MOST_CELLS` is `COLUMNS * ROWS`. A desktop target can make it fill a terminal instead:

```toml
[target.desktop.constants]
COLUMNS = 40
ROWS = 24
```

`croft check` checks the program again with each target's values, and a value that breaks the constant's own constraints, such as `COLUMNS = 50` against `Range(4, 40)`, is an error.

## croft size

`croft size` shows how much memory your program takes on a target, and what each type and function takes. For Snake's test target it starts like this:

```
Sizes for test, in bytes
8-byte pointers, values aligned to 8 bytes, from the default compiler, `cc`. You can change the layout with pointer_size, alignment and struct_alignment in croft.toml.

Program                   Bytes
Code                  not built
Static data                  72
Deepest stack              1506
Total, without code        1578
Stack                   1048576
Stack free              1047070
```

After that it explains each line, then lists the size of each type, the largest stack frames and how much room each kind of string and list has.

When a `Length` or `Range` is bigger than anything the program ever holds, `croft size` suggests a smaller one and the bytes it would save, and the editor shows the same hints on their lines. [The project file](19-project-file.md#will-it-fit) has the settings that tell `croft size` how much memory the target has.
