# Standard modules

The standard library is a set of modules you import from, like any other: `std.text`, `std.numbers`, `std.collections`, `std.encoding`, `std.console`, `std.files`, `std.http`, `std.random` and `std.time`. Beyond the [built-ins](15-built-ins.md), nothing is there until a module imports it.

## Importing

An import brings in the names you list, and covers every file of the module that writes it:

```croft
import { Map } from std.collections
import { trim, split } from std.text
import { Decimal, max } from std.numbers
```

Importing costs nothing you don't use: whatever is imported, the generated C only carries what the program calls.

Leave an import out and the compiler says which one you need:

```croft
fn tidy(name: String): String {
  name.trim()
}
```

```
error: `trim` needs `import { trim } from std.text`
```

A standard name can also be written in full, with its module in front. Then it needs no import, as `snake.Position` needs none:

```croft
fn due(): std.time.Date {
  std.time.add_days(std.time.Date { year: 2026, month: 12, day: 2 }, 7)
}
```

Some standard modules have ports, such as `std.files` and `std.random`. Their ports are imported like any other function, and a standard adapter module fills them on every target without a line in [croft.toml](19-project-file.md), as [Ports and adapters](16-ports-and-adapters.md#standard-ports) explains. These are the standard adapter modules:

- `std.stdio_files`, for `std.files`, on any machine with C's stdio
- `std.curl_http`, for `std.http`'s requests, wherever libcurl is, which also brings HTTPS
- `std.socket_server`, for `std.http`'s server, wherever there are POSIX sockets
- `std.seeded_random`, for `std.random`, on any machine
- `std.system_random`, for `std.random`, wherever the operating system has random numbers to give
- `std.system_clock`, for `std.time`, wherever C's `time` and `localtime` are

Which ones a target takes depends on the machine its `cc` builds for. On the machine Croft runs on, which is what a target with no `cc` builds for, it takes `std.stdio_files`, `std.system_clock`, `std.system_random`, `std.curl_http` and `std.socket_server`. On WASI it takes `std.stdio_files`, `std.system_clock` and `std.system_random`, and on any other machine `std.stdio_files`, `std.system_clock` and `std.seeded_random`.

No standard adapter fills `std.http`'s ports on those other machines, so a target there that calls one names an adapter of the program's own. A line in a target's adapters table takes another adapter in place of a default:

```toml
[package]
name = "notes"
version = "0.1.0"

[target.desktop.adapters]
std.random.between = "std.seeded_random.between"
```

`std.console` needs no adapter: every target fills its ports itself.

## std.console

Printing, reading lines, the program's arguments and environment, and stopping. These are ports, so only `@io` functions call them:

```croft
import { exit, print, print_error, read_line, write } from std.console

fn main() {
  write("Your name: ")

  match read_line() {
    Some(name) -> print("Hello, {name}")
    None -> {
      print_error("nothing to read")
      exit(1)
    }
  }
}
```

- `print(text)` prints the text and starts a new line.
- `write(text)` writes the text as it is, without starting a new line. It goes out in order with what `print` writes, and always before the next `read_line`, so a question shows before its answer is typed.
- `write_bytes(bytes)` writes bytes as they are, for output that isn't text, such as an image.
- `print_error(text)` prints to the error output, kept apart from what `print` writes.
- `read_line()` gives the next line without its `"\n"` or `"\r\n"`, or `None` at the end of the input. A target with nothing to read gives `None`.
- `arguments()` gives the words the program was run with, after its own name. A target without a command line, such as the ZX Spectrum, gives an empty list.
- `environment_variable(name)` gives a variable's value, or `None` when it isn't set. A target without environment variables gives `None`.
- `exit(code)` stops the program at once, with an exit code from 0 to 255.

On a desktop, output to a terminal appears a line at a time, and output to a file or a pipe is written in blocks. On a machine whose output is its screen, such as the ZX Spectrum, `write_bytes` shows each byte as the character with that code, if the screen has one.

A line from `read_line`, each argument and each variable's value hold up to `TEXT_LENGTH` bytes, and `arguments` gives up to `ARGUMENTS` of them. They're 32 and 16 unless a target raises them under `[target.<name>.constants]`:

```toml
[package]
name = "notes"
version = "0.1.0"

[target.desktop.constants]
"std.console.TEXT_LENGTH" = 200
```

Nothing is ever cut short: a longer line, argument or value, or more arguments, stops the program. [Sizes and Length](18-sizes-and-length.md) says more about constants like these.

## std.text

Strings, and text to and from bytes. How to write a string itself is in [Body expressions](12-body-expressions.md). Each of these is a method of the string, imported by name:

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

`trim` takes off the spaces, tabs, `"\r"` and `"\n"` at either end.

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

`lines` leaves out each `"\n"` or `"\r\n"`, and gives no empty line after the last. `join` is for a list of strings.

Numbers and codes:

```croft
import { Decimal } from std.numbers
import { code_at, from_code, from_hex, to_decimal, to_hex, to_int } from std.text

fn read() {
  let count = "42".to_int() // Some(42); None for "x42" or past an Int
  let price: Option<Decimal<2>> = "12.5".to_decimal() // Some(12.50)
  let code = "Hiss".code_at(0) // Some(72); None past the end
  let letter = from_code(65) // "A"
  let hex = 255.to_hex() // "FF"
  let back = from_hex("ff") // Some(255)
}
```

`to_int` reads digits with an optional `"-"`. `to_decimal` takes its number of places from where it goes. `code_at` gives a character's code from 0 to 255, and `from_code` goes the other way: a code that isn't from 0 to 255 is a mistake. `to_hex` writes capitals with no prefix, and a number below zero as its 32 bits, so `(-1).to_hex()` is `"FFFFFFFF"`. `from_hex` reads either case, with no prefix or sign, and gives `None` past 32 bits.

Text to bytes and back:

```croft
import { to_bytes, to_text } from std.text

fn round_trip(): String {
  let data = "Hi".to_bytes() // [0x48, 0x69]
  data.to_text() // "Hi"
}
```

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

A `clamp` whose low is above its high, a `pow` with an exponent below zero or an answer past 32 bits, and the `sqrt` of a number below zero are mistakes. `checked_add`, `checked_subtract` and `checked_multiply` give `None` where `+`, `-` and `*` would stop the program. [Numbers](13-numbers.md) says what happens to the mistakes.

`std.numbers` also has the constraint functions `AtLeast(low)` and `AtMost(high)`, which keep a number at or above `low` and at or below `high`:

```croft
import { AtMost } from std.numbers

const MOST_SEATS: Int = 250

fn booked(seats: Int & AtMost(MOST_SEATS)): Int {
  seats
}
```

## std.collections

`Map` and `Set`.

A map's literal is keys and values in brackets, or `[:]` when it's empty. `get` gives back an `Option`, and `set` and `remove` give back a changed copy. The rest read it:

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

`keys` and `values` come out in the order the keys were added. Setting a key the map already has keeps its place, and removing one moves the keys after it down one place. Two maps are equal when they hold the same keys with the same values, in any order.

A map that `set` adds to needs a `Length` of its own, as `more` has, since nothing else says how many entries it can get. [Sizes and Length](18-sizes-and-length.md) explains.

A set is written like a list, or `[]` when it's empty, where a set is expected. `add` and `remove` give back a changed copy, and adding an item that's already there changes nothing. `items` gives the items in the order they were added:

```croft
import { Set } from std.collections

fn visited(): List<Int> {
  let seen: Set<Int> = [3, 1]
  let more: Set<Int> & Length(0, 3) = seen.add(2)
  let fewer = seen.remove(3) // holds only 1
  let has = seen.contains(1) // true

  more.items() // [3, 1, 2]
}
```

A map or set with room for more than 32 entries also keeps a hash index, so finding a key takes about as long however many it holds. The index takes 2 to 8 bytes for each entry there's room for. A smaller one looks through its keys in order, which is quicker at that size and needs no more memory.

## std.encoding

Bytes as text and back, text for URLs, and checksums. `to_hex`, `to_base64`, `crc16` and `crc32` are methods of `Bytes`, and the percent methods of a `String`. `from_hex` and `from_base64` are functions taking the text, since they make `Bytes` from a `String`:

```croft
import { to_bytes } from std.text
import { crc16, crc32, from_base64, from_hex, to_base64, to_hex } from std.encoding

fn encoded() {
  let header: Bytes = [0x44, 0x4E, 0xFF]
  let hex = header.to_hex() // "444EFF"
  let back = from_hex("444eff") // Some([0x44, 0x4E, 0xFF]); None for "444"
  let base64 = header.to_base64() // "RE7/"
  let again = from_base64("RE7/") // Some([0x44, 0x4E, 0xFF])
  let short = "123456789".to_bytes().crc16() // 0x29B1
  let long = "123456789".to_bytes().crc32() // 0xCBF43926 as 32 bits: -873187034
}
```

`to_hex` writes two upper-case digits for each byte, and `from_hex` reads either case, two digits for each byte, with nothing between them. Base64 is RFC 4648's standard alphabet with `=` padding. `from_base64` gives `None` for a length that isn't a multiple of 4, a character outside the alphabet, `=` anywhere but the end, or leftover bits that aren't 0, so each `Bytes` has exactly one base64 text.

`crc16` is CRC-16/CCITT-FALSE: polynomial 0x1021, starting from 0xFFFF. `crc32` is the CRC-32 of zip, PNG and Ethernet. Its 32 bits are given as an `Int`, so one with the top bit set is below zero.

`percent_encode` keeps letters, digits and `-._~`, RFC 3986's unreserved characters, and writes every other character as `%` and two upper-case hex digits. `percent_decode` reads either case, gives `None` for a `%` not followed by two hex digits, and leaves `+` as it is:

```croft
import { percent_decode, percent_encode } from std.encoding

fn for_a_url() {
  let sent = "fish and chips!".percent_encode() // "fish%20and%20chips%21"
  let read = sent.percent_decode() // Some("fish and chips!"); None for "100%"
}
```

Each result has room for all of it: two characters for each byte of hex, four for each three bytes of base64, and three for each character percent-encoded.

`to_hex` and `from_hex` are in both `std.text` and `std.encoding`. `to_hex` is a method, so the value it's called on picks one: `255.to_hex()` is `std.text`'s and `header.to_hex()` is `std.encoding`'s. `from_hex` is a function, so the import decides: from `std.text` it gives an `Option<Int>`, and from `std.encoding` an `Option<Bytes>`. A module can't import it from both:

```croft
import { from_hex } from std.text
import { from_hex } from std.encoding
```

```
error: `from_hex` can't come from both `std.text` and `std.encoding`: they mean different things, so import it from one
```

Two modules of one program can each import their own.

## std.files

Reading and writing files, through ports that `std.stdio_files` fills. Each gives back a `Result` whose error is a `FileError`: `NotFound`, `NoRoom` or `Unreadable`.

```croft
import { to_bytes, to_text } from std.text
import { FileError, append, read, write } from std.files

@io
fn keep(): Result<String, FileError> {
  write("notes.txt", "first line\n".to_bytes())?
  append("notes.txt", "second line\n".to_bytes())?
  let data = read("notes.txt", 4096)? // at most 4096 bytes

  Ok(data.to_text())
}
```

`read` takes at most the number of bytes you give it, which must be known when the program is compiled, since the result keeps room for that many. A longer file fails with `NoRoom`. The others:

- `read_part(path, offset, length)` skips `offset` bytes and reads up to `length` more, giving none past the end.
- `size(path)` gives how many bytes the file holds, up to 2147483647.
- `exists(path)` is `true` when there's a file or folder at the path.
- `remove(path)` deletes a file.
- `list(folder)` gives the names in a folder in byte order, with a `/` on the end of each folder's name.
- `make_folder(path)` makes the folder, and each folder on the way that isn't there yet.
- `copy(from, to)` copies a file of any size, even one larger than a `Bytes` can hold.
- `rename(from, to)` moves a file on the same disk.

To read a large file in parts, open it once with `open`, which gives back a `File`. Each `read_from` gives the next part, up to a length you choose, and nothing once the file has ended. `close` lets it go:

```croft
import { FileError, close, open, read_from } from std.files

@io
fn first_parts(): Result<Int, FileError> {
  let file = open("manifest.bin")?
  let first = read_from(file, 4096)? // up to 4096 bytes
  let next = read_from(file, 4096)? // the 4096 after them
  close(file)

  Ok(first.length() + next.length())
}
```

A `File` that's been closed reads nothing: `read_from` fails with `Unreadable`, even if another file has been opened since. `std.stdio_files` keeps as many files open as the target has [task slots](20-tasks-and-channels.md), or as many as C allows in a program without tasks. `open` fails with `NoRoom` when that many are open already. Files a task opened are closed if it fails a check.

`std.stdio_files`'s `write` never leaves half a file. It writes the new bytes beside the old file first, under the same name with its last character changed to `~` (`notes.tx~` for `notes.txt`, or `!` when the name already ends in `~`), then renames that over the old one. If the write fails part way, say the disk is full, you've still got the old file as it was. `copy` writes its copy the same way.

On Linux, macOS and other Unix-like machines, `write` won't touch a file that's already sitting at that `~` name: it fails with `Unreadable` and leaves both files alone. Writing to a symbolic link changes the file the link points to, and the link stays a link. The new file keeps the old one's permissions. `list` and `make_folder` need POSIX, so they fail with `Unreadable` on machines without it.

## std.http

Requests to web servers, through ports that `std.curl_http` fills: `get(url, headers)`, `post(url, headers, body)`, `put(url, headers, body)` and `delete(url, headers)`. Each gives back a `Response`, with its `status`, `headers`, `cookies` and `body`, or an `HttpError`: `Unreachable`, `TimedOut` or `TooLarge`. Headers are a map, or `[:]` for none:

```croft
import { HttpError, get, post } from std.http

@io
fn upload(manifest: Bytes): Result<Int, HttpError> {
  let sent = post("https://example.com/manifests", ["Content-Type": "application/octet-stream"], manifest)?
  let listed = get("https://example.com/manifests", [:])?

  Ok(listed.status)
}
```

`std.curl_http` fills these ports on a target built for the machine Croft runs on, and only a program that calls one of them is linked with `-lcurl`. It speaks only http and https, redirects included, and follows at most 10 redirects (301, 302, 303, 307 and 308), giving the last answer's status, headers, cookies and body. Any other URL, such as `file:///etc/passwd`, fails with `Unreachable`, and so does an eleventh redirect. A 303 turns any request into a `get`, and a 301 or 302 turns a `post` into one, each leaving the body behind. A 307 or 308 keeps the method and the body.

Each request takes a URL of up to 1024 characters and up to 8 headers, which are sent only to the origin you named: once a redirect leads to another scheme, host or port, none of them are sent again. A header fails the request with `Unreachable` before anything is sent if its name or value holds a carriage return, a line feed or a NUL, or if its name is empty or holds a colon.

The response keeps up to 16 headers, with their names in lower case. A header the server sends more than once is kept once, with its values joined by `, ` in the order they came. A header whose name is longer than 64 characters or whose value is longer than `HEADER_LENGTH` is left out. `cookies` keeps each `set-cookie` value on its own, in the order they came, up to 8.

The body holds up to `BODY_LENGTH` bytes, 16384 unless the target sets it, and a longer one fails with `TooLarge`. [Serving HTTP](21-serving-http.md) shows how a target sets it, and covers `std.http`'s ports for answering requests rather than making them.

## std.random

`between(low, high)` gives a whole number from `low` to `high`, with both ends included. Snake puts its food on a cell picked this way:

```croft
import { between } from std.random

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
```

A `low` above `high` breaks the port's `AtLeast(low)`, which [Ports and adapters](16-ports-and-adapters.md#rules-on-a-ports-parameters) shows.

`std.seeded_random` is a xorshift32 generator. It's seeded the first time it's used from C's `time` and, where there are processes, the process id, so two runs in the same second still give different numbers. A machine with neither gives the same ones every run. It's fine for games and test data, and never for anything secret.

`std.system_random` reads the operating system's own random numbers, the ones its keys and passwords come from: `arc4random_buf` on macOS and the BSDs, `getrandom` on Linux, `random_get` on WASI, and the file `/dev/urandom` anywhere else. Pick it when a number mustn't be guessed, such as a token. A machine with none of those, such as a ZX Spectrum, would stop the program the first time it drew a number, so a target for any machine other than the one Croft runs on or WASI takes `std.seeded_random` by default.

## std.time

`std.time` has `Date`, with a `year`, `month` and `day`, `Time`, with an `hour`, `minute` and `second` on a 24-hour clock, and the ports `today`, `now`, `wait` and `elapsed`, which `std.system_clock` fills:

```croft
import { elapsed, now, today, wait } from std.time

@io
fn timed(): Int {
  let date = today() // Date { year: 2026, month: 12, day: 21 }
  let time = now() // Time { hour: 9, minute: 30, second: 0 }
  let started = elapsed()
  wait(250)

  elapsed() - started // about 250, in milliseconds
}
```

`std.system_clock` reads the machine's own time zone. A machine with no clock gives 1 January 1970 at midnight.

`wait` waits a number of milliseconds before carrying on. In a [task](20-tasks-and-channels.md), only that task waits, and the others get turns. Anywhere else the whole program waits.

`elapsed` gives the milliseconds since the program first used the clock. It's for measuring how long something took, and can't tell the time: it runs on a steady clock that changes to the time of day don't move, and it starts again from 0 after about 24 days.

### Dates

A `Date` is a day on the Gregorian calendar, carried back before 1582, from year 1 to 9999. A date is only ever one its month has: its invariant `DayInMonth` makes a 29 February in 2025 an error from `croft check`, and such a date made while the program runs stops it.

`days_between` and `add_days` count leap years. `days_between` is negative when the second date is earlier:

```croft
import { Date, add_days, days_between } from std.time

fn calendar() {
  let start = Date { year: 2026, month: 11, day: 27 }
  let due = add_days(start, 30) // Date { year: 2026, month: 12, day: 27 }
  let leap = add_days(Date { year: 2024, month: 2, day: 28 }, 1) // 29 February 2024
  let days = days_between(start, Date { year: 2027, month: 1, day: 1 }) // 35
}
```

A date past either end is an error from `croft check` when the date and the days are known. Otherwise it stops the program.

`DayInMonth` and `is_leap_year` are exported, so a program's own [constraints](07-constraints.md) can build on them. `is_leap_year` is true of a year 4 divides, unless 100 does and 400 doesn't, so `is_leap_year(1900)` is false and `is_leap_year(2000)` is true:

```croft
import { is_leap_year } from std.time

@constraint
fn LeapYear(year: Int): Bool {
  is_leap_year(year)
}

// 29 February, which only comes round in a leap year.
struct LeapDay {
  year: Int & LeapYear
}
```
