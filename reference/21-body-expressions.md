# Body expressions

This page lists everything a body can contain. A body is one expression or a block of lines, and the last line is its result.

## Naming a value

`let` names a value. It never changes.

```croft
let gap = distance(vessel.position, destination)
```

## Guards instead of else

There is no `else`. An `if` is a guard: when its condition holds, it returns its value and the body ends. When no guard matched, the last line of the body is the result.

```croft
if weight_kg == 0 {
  Empty
}

Aboard
```

A guard whose block only takes steps, such as `set`, `emit` or a port call, runs them and the body carries on.

## Match

`match` chooses by enum variant or whole number, and must handle every value.

```croft
match kind {
  Bulk(tonnes) -> tonnes * 10
  Mail -> 50
  Boxed(container) -> 80
}
```

A last arm of `_` handles every variant the arms above it don't.

```croft
match kind {
  Bulk(tonnes) -> tonnes
  _ -> 0 // every variant not handled above
}
```

Inside a variant's brackets, a plain name binds that field, and a pattern matches only what it names. Patterns go as deep as the value does, and arms are tried in order, so a later arm can take whatever the arms above it leave.

```croft
match found {
  Some(Ok(Bulk(tonnes))) -> tonnes // bulk freight, found without trouble
  Some(Ok(other)) -> 1 // any other freight
  Some(Err(NotFound)) -> 0 // one error, by name
  Some(Err(error)) -> -1 // every other error
  None -> 0
}
```

An error is made with braces, so its pattern can name its fields in braces too, in any order: `Err(Blocked { reason, at })`. Writing `at: when` binds the field to another name. Every field has to be named, unless you leave the braces out.

Every value still has to be handled. Leave out `Some(Ok(other))` above and the compiler says:

```croft
// this match doesn't handle `Some(Ok(Mail))`, `Some(Ok(Boxed))`
```

An arm the arms above it already cover is an error too. Move `Some(Err(NotFound))` below `Some(Err(error))` and the compiler says:

```croft
// `Some(Err(NotFound))` is handled more than once
```

### Numbers

A whole number is a pattern too, written as anywhere else: `0`, `-1`, `0x4F` or `1_000`. It matches an `Int`, and a last arm of `_` handles the numbers the arms above it don't.

```croft
match crates {
  0 -> "empty"
  1 -> "one crate"
  _ -> "{crates} crates"
}
```

Leave out the `_` and the compiler says:

```croft
// this match doesn't handle every number: add a `_` arm for the rest
```

When the `Int` has a `Range` of at most 256 numbers and each of them has an arm, nothing is left for `_`, so you leave it out.

```croft
fn quay(berth: Int where Range(1, 3)): String = match berth {
  1 -> "north"
  2 -> "east"
  3 -> "south"
}
```

A number outside the `Range` would never match, so it's an error too. Add `4 -> "west"` above and the compiler says:

```croft
// `berth` is only ever 1 to 3, so `4` never matches
```

When the number on the left of `%` can't be below 0, because its `Range` starts at 0 or above or it's a `length()`, and the one on the right is a number above 0 the compiler knows, the remainder counts as having the `Range` 0 to one less than that number, so this `match` needs no `_`.

```croft
fn lamp(tide: Int where Range(0, 999)): String = match tide % 4 {
  0 -> "red"
  1 -> "green"
  2 -> "red"
  3 -> "white"
}
```

A call has the `Range` on its function's or port operation's result, and a `let` that's never changed with `set` has the `Range` of what it's given. So a `let` given `Screen.frames_since_last_draw()`, which is from 1 to 4, can be matched with an arm for each of them and no `_`, and so can `frames % 4`.

```croft
port Screen {
  fn frames_since_last_draw(): Int where Range(1, 4)
}

service Walk {
  export { step }
  calls { Screen }

  fn step(): String = {
    let frames = Screen.frames_since_last_draw()
    match frames {
      1 -> "walk"
      2 -> "stride"
      3 -> "run"
      4 -> "sprint"
    }
  }
}
```

Numbers go inside brackets and braces as well, as in `Some(0)` or `Err(Held { bay: 0 })`. A plain name there binds the numbers the arms above it leave.

```croft
match free_bay {
  Some(0) -> "the loading bay"
  Some(bay) -> "bay {bay}"
  None -> "no bay free"
}
```

## Lists, sets and maps

Lists are written in brackets, `[a, b]`, or `[]` when empty.

```croft
let waypoints = [Position { latitude: 22, longitude: 114 }, Position { latitude: 51, longitude: 4 }]
```

Sets are written the same way, wherever a set is expected. Maps are written as `[key: value]`, or `[:]` when empty. The `Map` and `Set` types come from [Std.Collections](24-standard-contexts.md).

## Strings

A string is written in double quotes: `"Rotterdam"`. Any expression in braces inside it is worked out and its value written into the text, so you can use a name, a field, a sum or a call there.

```croft
let label = "Container {container.id.value} weighs {container.weight_kg} kg"
let notice = "{vessel.crew + 1} aboard with the pilot, and a fee of {fee_for(container)}"
```

Each value is written the way its `to_string` writes it, so a `Decimal<2>` of 4 is written `4.00`. The braces can hold another string too, quotes and all. The compiler works out how long the result can be from its parts, as it does for strings joined with `+`.

Only a `String`, `Int`, `Float` or `Decimal` can go in a string. For anything else the compiler suggests one of its fields:

```croft
"Heading for {destination}" // error: `destination` is a `Position`, which can't be put in a string. Put in one of its fields instead, such as `{destination.latitude}`.
```

A backslash starts an escape. `\n` is a new line, `\r` a carriage return and `\t` a tab, while `\"` and `\\` write a quote and a backslash. To write a `{` itself, write `\{`. A `}` on its own is just text, though `\}` works as well.

```croft
"Written as Position \{ latitude: {destination.latitude} }"
```

A `{` that's never closed is an error:

```croft
// error: This string's `{` has no closing `}`. To write a `{` itself, write `\{`.
"Bay {container.id.value"
```

A string can run over several lines, and it keeps its text exactly as written, every new line and indent included. That suits a block of HTML or a message of a few lines. HTML attributes can use single quotes, which need no escape, or you can write each `"` as `\"`.

```croft
let page = "<ul class='containers'>
  <li>Container {container.id.value}</li>
  <li>{container.weight_kg} kg</li>
</ul>"
```

The two middle lines of `page` start with two spaces, just as they do in the source. Each value in braces still has to end on the line its `{` is on.

### Formatting

A `:` after a value in braces starts its format codes, which say how the value is written. `"{fuel:.2}"` writes a `Float` with two places after its point, and `"{container.bay:03}"` pads a number with zeros to three digits.

```croft
let line = "Bay {container.bay:>3} | {container.destination:<10} | {container.weight_kg:>6} kg"
```

That gives `"Bay   7 | Rotterdam  |   1250 kg"`. The codes are the ones Python and Rust use. Each is optional, and they go in this order: a fill and an alignment, a sign, `0`, a width, `.` and places, then a kind.

A width is the fewest characters to write. A shorter value is padded with spaces, at the end of a string and at the start of a number. A longer one is written in full.

```croft
"{container.weight_kg:8}" // "    1250"
```

`<`, `>` and `^` put the value at the start, at the end or in the middle of its width. When the padding can't be split evenly, the extra space goes after it.

```croft
"{container.destination:^12}" // " Rotterdam  "
```

A character before the alignment is the fill, which pads in place of spaces. It's any one ASCII character.

```croft
"{container.destination:*^13}" // "**Rotterdam**"
```

`+` writes a `+` in front of a number that's zero or more. A number below zero always gets its `-`.

```croft
"{change:+}" // "+3"
```

`0` pads a number with zeros after its sign, so `-5` with `05` is `-0005`. To pad text with zeros, write a fill of `0` instead, as in `0>8`.

```croft
"{container.bay:03}" // "007"
```

`.` and a number give a `Float` that many places after its point, rounded as C's `printf` rounds it with `%.2f`. Without places a `Float` is written as its `to_string` writes it, with six significant digits.

```croft
"{fuel:.2}" // "182.46"
```

On a `String`, places keep only that many characters from the start.

```croft
"{container.destination:.5}" // "Rotte"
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

The same codes work through `format`, which [Built-ins](23-built-ins.md#strings-and-numbers) describes.

`croft check` stops at codes that don't read, or that the value's type can't take, and says why:

```croft
"{bay:.2}" // error: `.2` gives a number of places, which an `Int` doesn't have.
```

```croft
"{fuel:x}" // error: `x` writes a whole number in hexadecimal, which a `Float` isn't.
```

```croft
"{fuel:.20}" // error: `.20` asks for 20 places, but a `Float` holds only about 17 significant digits, so places go from 0 to 17.
```

```croft
"{name:+8}" // error: `+` writes a number's sign, which a `String` doesn't have.
```

```croft
"{bay:>}" // error: `>` lines a value up within a width, so it needs one after it, such as `>8`.
```

```croft
"{bay:<08}" // error: `0` pads a number with zeros after its sign, so it can't follow an alignment such as `<`. To pad with zeros on one side, write `0>8` or `0<8`.
```

```croft
"{bay:300}" // error: `300` is too wide: a width can be at most 255.
```

Codes that start with `%` are kept for dates, which can't be put in a string yet:

```croft
"{bay:%Y-%m-%d}" // error: Codes starting with `%` are for dates, which can't be formatted yet.
```

A `:` inside brackets belongs to the value, so a named argument or a record in the braces works as it does anywhere else:

```croft
"{fee_for(container: container):>8}"
```

## Lambdas

A lambda is a parameter, `->` and a value: `c -> c.id`. List methods take them to do the iterating, since domain bodies have no [loops](22-loops.md).

```croft
containers.filter(c -> c.weight_kg < 1000).map(c -> c.id)

containers.sum(c -> fee_for(c))
```

A lambda with two or more parameters puts them in brackets.

```croft
containers.fold(0, (total, c) -> total + fee_for(c))
```

A single parameter never takes brackets. `(c) -> c.id` is an error:

```croft
// a lambda with one parameter is written without brackets: `c -> ...`
```

The full set of list methods is in [built-ins](23-built-ins.md).

## A changed copy

`with` gives a copy of a value with some fields changed.

```croft
vessel with { crew: vessel.crew - 1 }
```

## Passing a failure up

`?` passes a failure up, as [handling failure](17-handling-failure.md) explains.

```croft
let voyage = Voyages.find(voyage_id)?
```
