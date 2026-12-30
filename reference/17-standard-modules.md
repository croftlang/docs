# Standard modules

The standard library is a set of modules for the everyday jobs most programs need: working with text and numbers, maps and sets, encodings, the console, files, HTTP, random numbers and time. Apart from the [built-ins](15-built-ins.md), nothing from it is in your program until you import it.

## Importing

You import standard names the same way as your own, listing the ones you want, as in `import { trim, split } from std.text`. If you leave an import out, the compiler tells you which one you need:

```croft
fn tidy(name: String): String {
  name.trim()
}
```

```
error: `trim` needs `import { trim } from std.text`
```

You can also write a standard name in full, such as `std.time.Date`, and then it doesn't need an import.

Some standard modules, such as `std.files` and `std.random`, have ports. A standard adapter module fills them on every target without a line in [croft.toml](19-project-file.md), as [Ports and adapters](16-ports-and-adapters.md#standard-ports) explains. These are the standard adapter modules:

- `std.stdio_files`, for `std.files`, on any machine with C's stdio
- `std.curl_http`, for `std.http`'s requests, wherever libcurl is, which also brings HTTPS
- `std.socket_server`, for `std.http`'s server, wherever there are POSIX sockets
- `std.seeded_random`, for `std.random`, on any machine
- `std.system_random`, for `std.random`, wherever the operating system has random numbers to give
- `std.system_clock`, for `std.time`, wherever C's `time` and `localtime` are

A target with no `cc` takes all of them except `std.seeded_random`. On WASI it takes `std.stdio_files`, `std.system_clock` and `std.system_random`, and on any other machine `std.stdio_files`, `std.system_clock` and `std.seeded_random`, with no HTTP adapter. `std.console` doesn't need an adapter, since every target fills its ports itself.

## std.console

Printing, reading lines, the program's arguments and environment, and stopping. These are ports, so only `@io` functions can call them:

```croft
import { print, print_error, read_line, write } from std.console

fn main() {
  write("Your name: ")

  match read_line() {
    Some(name) -> print("Hello, {name}")
    None -> print_error("nothing to read")
  }
}
```

- `print(text)` prints the text and starts a new line.
- `write(text)` writes the text without starting a new line.
- `write_bytes(bytes)` writes bytes as they are, for output that isn't text, such as an image.
- `print_error(text)` prints to the error output.
- `read_line()` returns the next line without its `"\n"` or `"\r\n"`, or `None` at the end of the input.
- `arguments()` returns the words the program was run with, after its own name.
- `environment_variable(name)` returns a variable's value, or `None` when it isn't set.
- `exit(code)` stops the program straight away, with an exit code from 0 to 255.

A line, argument or variable holds up to `TEXT_LENGTH` bytes, 32 unless the target raises it, and `arguments` returns up to `ARGUMENTS` of them, 16 by default. A longer value stops the program. See [Sizes and Length](18-sizes-and-length.md) for how to raise them.

## std.text

Strings, and text to and from bytes. Each of these is a method of the string, imported by name:

```croft
import { contains, ends_with, index_of, starts_with, to_lower, to_upper, trim } from std.text

fn searched(name: String) {
  let has = name.contains("Sir") // true for "  Sir Hiss!  "
  let starts = name.trim().starts_with("Sir") // true
  let ends = name.trim().ends_with("!") // true
  let place = name.index_of("Sir") // Some(2)
  let loud = name.to_upper() // "  SIR HISS!  "
  let quiet = name.to_lower() // "  sir hiss!  "
  let tidy = name.trim() // "Sir Hiss!"
}
```

Cutting a string up and building one:

```croft
import { join, lines, pad_left, pad_right, repeat, replace, slice, split } from std.text

fn built() {
  let front = "Hiss".slice(0, 3) // "His"
  let keys = "w,a,s,d".split(",") // ["w", "a", "s", "d"]
  let rows = "one\ntwo\r\nthree\n".lines() // ["one", "two", "three"]
  let plain = "a & b".replace("&", "and") // "a and b"
  let rule = "-".repeat(8) // "--------"
  let score = "7".pad_left(3, "0") // "007"
  let name = "Hiss".pad_right(6, ".") // "Hiss.."
  let listed = ["w", "a", "s"].join(", ") // "w, a, s"
}
```

Numbers, character codes and bytes:

```croft
import { Decimal } from std.numbers
import { code_at, from_code, from_hex, to_bytes, to_decimal, to_hex, to_int, to_text } from std.text

fn read() {
  let count = "42".to_int() // Some(42); None for "x42" or past an Int
  let price: Option<Decimal<2>> = "12.5".to_decimal() // Some(12.50)
  let code = "Hiss".code_at(0) // Some(72); None past the end
  let letter = from_code(65) // "A"
  let hex = 255.to_hex() // "FF"
  let back = from_hex("ff") // Some(255)
  let data = "Hi".to_bytes() // [0x48, 0x69]
  let text = data.to_text() // "Hi"
}
```

`to_decimal` takes its number of places from the type it's going into.

## std.numbers

`Decimal`, which [Numbers](13-numbers.md#decimal) covers, and these:

```croft
import { abs, checked_add, clamp, max, min, pow, sign, sqrt } from std.numbers

fn worked_out() {
  let larger = max(3, 9) // 9
  let smaller = min(3, 9) // 3
  let size = abs(-4) // 4
  let kept = clamp(14, 0, 11) // 11, kept from 0 to 11
  let raised = pow(2, 10) // 1024
  let side = sign(-7) // -1, 0 or 1
  let root = sqrt(16.0) // 4.0
  let past = checked_add(2147483647, 1) // None, since it doesn't fit
}
```

`checked_add`, `checked_subtract` and `checked_multiply` return `None` where `+`, `-` and `*` would stop the program. `std.numbers` also has the constraints `AtLeast(low)` and `AtMost(high)`:

```croft
import { AtMost } from std.numbers

fn booked(seats: Int & AtMost(250)): Int {
  seats
}
```

## std.collections

`Map` and `Set`. If you've used a dictionary in Python or a `Map` in JavaScript, a map works much the same, except that changing one returns a changed copy and leaves the original alone.

You write a map's literal as keys and values in brackets, or `[:]` when it's empty. `get` returns an `Option`, `set` and `remove` return a changed copy, and the rest read it:

```croft
import { Map } from std.collections

fn stocked(): Int {
  let stock: Map<String, Int> = ["pallet": 1, "crate": 2]
  let crates = stock.get("crate") // Some(2)
  let more: Map<String, Int> & Length(0, 3) = stock.set("drum", 1)
  let names = more.keys() // ["pallet", "crate", "drum"]
  let fewer = more.remove("pallet").keys() // ["crate", "drum"]
  let has = stock.contains("crate") // true

  stock.length() + more.values().length()
}
```

A map that `set` adds to needs a `Length` of its own, as `more` has. See [Sizes and Length](18-sizes-and-length.md) for more information.

You write a set like a list, or `[]` when it's empty. `add` and `remove` return a changed copy, `contains` works as it does for a map, and `items` returns the items in the order they were added:

```croft
import { Set } from std.collections

fn visited(): List<Int> {
  let seen: Set<Int> = [3, 1]
  let more: Set<Int> & Length(0, 3) = seen.add(2)
  let fewer = seen.remove(3) // holds only 1
  more.items() // [3, 1, 2]
}
```

## std.encoding

Bytes as text and back, text for URLs, and checksums. `to_hex`, `to_base64`, `crc16` and `crc32` are methods of `Bytes`. `from_hex` and `from_base64` are functions that take the text:

```croft
import { to_bytes } from std.text
import { crc16, crc32, from_base64, from_hex, percent_decode, percent_encode, to_base64, to_hex } from std.encoding

fn encoded() {
  let header: Bytes = [0x44, 0x4E, 0xFF]
  let hex = header.to_hex() // "444EFF"
  let back = from_hex("444eff") // Some([0x44, 0x4E, 0xFF]); None for "444"
  let base64 = header.to_base64() // "RE7/"
  let again = from_base64("RE7/") // Some([0x44, 0x4E, 0xFF])
  let short = "123456789".to_bytes().crc16() // 0x29B1
  let long = "123456789".to_bytes().crc32() // 0xCBF43926 as 32 bits: -873187034
  let sent = "fish and chips!".percent_encode() // "fish%20and%20chips%21"
  let read = sent.percent_decode() // Some("fish and chips!"); None for "100%"
}
```

`from_hex` is in both `std.text`, returning an `Option<Int>`, and `std.encoding`, returning an `Option<Bytes>`. A module can't import it from both:

```croft
import { from_hex } from std.text
import { from_hex } from std.encoding
```

```
error: `from_hex` can't come from both `std.text` and `std.encoding`: they mean different things, so import it from one
```

## std.files

Reading and writing files, through ports that `std.stdio_files` fills. Each one returns a `Result` whose error is a `FileError`: `NotFound`, `NoRoom` or `Unreadable`.

```croft
import { to_bytes, to_text } from std.text
import { FileError, append, close, open, read, read_from, write } from std.files

@io
fn keep(): Result<String, FileError> {
  write("notes.txt", "first line\n".to_bytes())?
  append("notes.txt", "second line\n".to_bytes())?
  let data = read("notes.txt", 4096)? // at most 4096 bytes

  let file = open("manifest.bin")?
  let first = read_from(file, 4096)? // up to 4096 bytes, then the next 4096
  close(file)

  Ok(data.to_text())
}
```

`read` takes at most the number of bytes you give it, and a longer file fails with `NoRoom`. A failed `write` leaves the old file as it was. To read a large file in parts, `open` returns a `File`, each `read_from` returns the next part, and `close` lets it go. The others:

- `read_part(path, offset, length)` skips `offset` bytes and reads up to `length` more.
- `size(path)` returns how many bytes the file holds.
- `exists(path)` is `true` when there's a file or folder at the path.
- `remove(path)` deletes a file.
- `list(folder)` returns the names in a folder, with a `/` on the end of each folder's name.
- `make_folder(path)` makes the folder, and any missing folders on the way.
- `copy(from, to)` copies a file of any size.
- `rename(from, to)` moves a file on the same disk.

## std.http

Requests to web servers, through ports that `std.curl_http` fills: `get(url, headers)`, `post(url, headers, body)`, `put(url, headers, body)` and `delete(url, headers)`. Each returns a `Response`, with its `status`, `headers`, `cookies` and `body`, or an `HttpError`: `Unreachable`, `TimedOut` or `TooLarge`. Headers are a map, or `[:]` for none:

```croft
import { HttpError, get, post } from std.http

@io
fn upload(manifest: Bytes): Result<Int, HttpError> {
  let sent = post("https://example.com/manifests", ["Content-Type": "application/octet-stream"], manifest)?
  let listed = get("https://example.com/manifests", [:])?

  Ok(listed.status)
}
```

The body holds up to `BODY_LENGTH` bytes, 16384 unless the target sets it, and a longer one fails with `TooLarge`. [Serving HTTP](21-serving-http.md) covers the limits and `std.http`'s ports for answering requests.

## std.random

`between(low, high)` returns a whole number from `low` to `high`, including both ends. Snake picks a cell for its food this way:

```croft
import { between } from std.random

@io
fn food_spot(): Position {
  Position { column: between(0, COLUMNS - 1), row: between(0, ROWS - 1) }
}
```

`std.seeded_random` is fine for games and test data, but never for anything secret. Use `std.system_random` when a number mustn't be guessed, such as a token.

## std.time

`std.time` has `Date`, with a `year`, `month` and `day`, `Time`, with an `hour`, `minute` and `second` on a 24-hour clock, and the ports `today`, `now`, `wait` and `elapsed`, which `std.system_clock` fills:

```croft
import { Date, add_days, days_between, elapsed, now, today, wait } from std.time

@io
fn timed(): Int {
  let start = Date { year: 2026, month: 11, day: 27 }
  let due = add_days(start, 30) // Date { year: 2026, month: 12, day: 27 }
  let days = days_between(start, Date { year: 2027, month: 1, day: 1 }) // 35
  let date = today() // Date { year: 2026, month: 12, day: 21 }
  let time = now() // Time { hour: 9, minute: 30, second: 0 }
  let started = elapsed()
  wait(250)

  elapsed() - started // about 250, in milliseconds
}
```

`add_days` and `days_between` count leap years. `wait` pauses for a number of milliseconds: in a [task](20-tasks-and-channels.md) only that task waits. `elapsed` is for measuring how long something took, and starts again from 0 after about 24 days.

A `Date` is always a day its month really has, so 29 February 2025 is an error from `croft check`. The `DayInMonth` constraint and `is_leap_year` are exported, so your own [constraints](07-constraints.md) can build on them:

```croft
import { is_leap_year } from std.time

@constraint
fn LeapYear(year: Int): Bool {
  is_leap_year(year)
}
```
