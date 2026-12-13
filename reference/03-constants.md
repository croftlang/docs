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
