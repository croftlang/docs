# Constants

A constant is a named value fixed at compile time. Give a number or a string a name once, and every use of it says what it means.

## Declaring constants

Constant names are in UPPER_SNAKE_CASE.

```croft
const MAX_LATITUDE: Int = 90
const MAX_LONGITUDE: Int = 180
const MAX_CONTAINERS: Int = 16
const LINE_NAME: String = "North Sea Line"
```

## Using constants

A constant can be used anywhere an expression can. That includes the arguments of a [constraint](09-constraints.md):

```croft
value Position {
  latitude: Int where Range(-MAX_LATITUDE, MAX_LATITUDE)
  longitude: Int where Range(-MAX_LONGITUDE, MAX_LONGITUDE)
}
```

## Constraints on constants

A constant can take [constraints](09-constraints.md) after its type, as a field does:

```croft
const MAX_CREW: Int where Range(1, 40) = 24
const WELCOME: String where Length(0, 200) =
  "Welcome aboard. Containers are loaded from the north quay, and the line sails at six."
```

A constant's value is known when the program is compiled, so `croft check` tells you when it breaks one:

```
error: `MAX_CREW` is `48`, which breaks `Range(1, 40)`
```

A `Length` also says how much room a string, `Bytes` or list constant is kept in. Without one, a string constant gets the target's `strings_length`, which is 32 characters unless `croft.toml` says otherwise. A `Bytes` constant gets the target's `bytes_length`, which is 64 unless it says otherwise, and a list constant holds 16 items. `croft check` tells you when a constant's value is longer than that, so the longer text above needs its `Length`. Without it, you'd see:

```
error: `WELCOME` is 85 characters long, but a string constant without a `Length` holds up to 32. Add one that fits it, such as `where Length(0, 85)`.
```

When a target in `croft.toml` sets less room, the error names that target and its number.

## Overriding a constant for a target

A target can give an exported constant a value of its own in croft.toml, under `[target.<name>.constants]`. It's like a scene in Unity overriding a public field's default. The code is unchanged, and every other target keeps its value:

```croft
context Screen {
  export { COLUMNS, ROWS, LAST_COLUMN, draw_tile }

  const COLUMNS: Int where Range(1, 40) = 40
  const ROWS: Int where Range(1, 25) = 25
  const LAST_COLUMN: Int = COLUMNS - 1

  fn draw_tile(column: Int where Range(0, LAST_COLUMN), tile: Int): Int = column + tile
}
```

```toml
[target.spectrum_48k.constants]
COLUMNS = 32
ROWS = 24
```

On `spectrum_48k`, `COLUMNS` is 32, and `LAST_COLUMN`, worked out from it, is 31. On every other target they're 40 and 39. If a target sets a constant that's worked out from others, its value wins.

Only a constant its context exports can be set. What a context exports is its public face, and a constant it keeps to itself might hold something up inside it, so croft.toml can't change it:

```
error: [target.spectrum_48k.constants] sets `Screen.SPACE`, but `Screen` doesn't export `SPACE`, so croft.toml can't change it
```

A constant of the program's own is written as its bare name, `COLUMNS`. When two of its contexts export a constant with that name, `croft check` asks which one you mean, `"Screen.COLUMNS"`. A [package](37-packages.md)'s constant is written with its package and context in front, as the program's code names it: `"Air.Screen.COLUMNS"`. A name with dots goes in quotes, so TOML doesn't read the dots as tables. A name that isn't an exported constant is an error, with the nearest one if there is one:

```
error: [target.spectrum_48k.constants] sets `COLUMS`, but no context exports a constant by that name. Did you mean `COLUMNS`?
```

croft.toml can set `Int`, `Bool` and `String` constants for now, with a whole number, `true` or `false`, or text.

`croft check` checks the program again for each target that sets constants, so every constraint that reads them is checked against that target's values. Each value has to be of the constant's type and keep its constraints:

```
error: [target.spectrum_48k.constants] sets `ROWS` to 0, but `ROWS` must satisfy `Range(1, 25)`
```

A call that only breaks on one target says which, and what the constants it reads are there. Drawing at column 35 is fine on a 40-column screen, but not on the Spectrum's:

```
error: on target `spectrum_48k`, `draw_tile` is given `35` for `column`, which breaks `Range(0, LAST_COLUMN)`, and `LAST_COLUMN` is 31 there
```

Each target is checked with its own values only, so a target can raise a constant past the code's value as well as lower it, and the code's value is checked only on the targets that don't set it. A map's widest row can be 0 in the code and 96 on a target that sets `MAX_COLUMNS = 96`, which can then draw a row 64 wide. `croft check` still checks every target, so a target that keeps the code's 0 says so:

```
error: on target `desktop`, `draw_row` is given `64` for `columns`, which breaks `Range(1, MAX_COLUMNS)`
```

The C gets the target's values too, so [native C](38-native-c.md) reading `Screen_COLUMNS` from `program.h` sees 32 on `spectrum_48k`. Hovering over a constant in your editor shows the value in the code and what each target sets it to.
