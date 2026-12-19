# Adapters

An adapter implements a [port](25-ports.md), in Croft or with native C. Adapters usually live in a Platform context, and croft.toml chooses which targets use each one, so one adapter can serve several.

> **In DDD terms:** an adapter is the other half of ports and adapters, the code that talks to a real screen, file or database. Database drivers and test fakes are both adapters.

## Writing one

An adapter is a declaration, not a body: its fields and operations go straight in braces, like an aggregate's members. It provides every operation its port declares, and the types come from the port, so the operations only name their parameters. Their constraints come from the port too, so an adapter's operation has no [contract](12-contracts.md) of its own: put any rule on the port's operation, where every caller keeps it.

```croft
// platform/spectrum.croft
context Platform {
  import { Display, Radio } from Shipping

  adapter SpectrumDisplay for Display {
    fn clear() = native zx_cls()
    fn mark(position) = native chart_mark(position.latitude, position.longitude)
    fn show(text, row) = native zx_print_at(row, 0, text)
  }

  adapter SpectrumRadio for Radio {
    fn next_report() = native read_report()
  }
}
```

An adapter can also be written with a [header line](02-contexts.md#braces-or-a-header-line), `adapter SpectrumDisplay for Display`, and split across files.

A program only pays for the operations it calls. When nothing in the program can call one of them, its C is left out, along with the checks of its arguments, so a program that uses three of a port's twenty operations carries the C for those three. Native C files are built as they are, though, so a native function stays in the program even when no operation calls it, unless its C leaves it out with the `#define` that `program.h` gives each native the program calls. [Native C](38-native-c.md#leaving-out-natives-the-program-doesnt-call) shows how.

## Native C

Only adapters may call native C functions. A native function gets:

- numbers by value, each whole number as a `croft_int` unless it has a narrow `Range` (see below)
- each plain enum, whose variants carry no fields, as its variant's number (see below)
- each string as a `croft_string_view`, its characters and length, borrowed for the call
- each `Bytes` as a `croft_bytes_view`, its values and length, borrowed the same way
- anything else by pointer
- a pointer for its result, last

So `program.h` declares `zx_print_at` above like this:

```c
typedef croft_ranged_u8 zx_print_at_row;
typedef croft_int zx_print_at_argument_2;
void zx_print_at(zx_print_at_row, zx_print_at_argument_2, croft_string_view, croft_unit *);
```

`row` is a parameter with the port's `Range(0, 23)`, which fits in a byte, so it comes as a `croft_ranged_u8`. The `0` is just a number written in the call, with no `Range` of its own, so it comes as a `croft_int`. Each whole number with a `Range` comes as the first of `croft_ranged_u8`, `croft_ranged_i8`, `croft_ranged_i16` and `croft_ranged_u16` that holds all of it, and as a `croft_int` when none does. A whole number has a `Range` here when it names a parameter, `let` or loop counter written with one, reads a field written with one, such as `position.latitude`, or calls a function whose result is written with one, and both ends of that `Range` are constants. Arithmetic such as `row + 1` has no `Range` of its own, so give it a `let` with one first if the native should take it narrow.

Where `int` has 16 bits, as on the Z80 and the 6502, the `croft_ranged_*` types are that narrow, so the call passes one or two bytes where a `croft_int` takes four, and the native's arithmetic on it is worked out in an `int`. Everywhere else they're a `croft_int`. The number has always been checked against its `Range` before the call, so it fits.

A native called in more than one place takes, for each whole number, a type that holds what every call gives it, and a `croft_int` if any call gives one with no `Range`. Every native's prototype is in `program.h`, so include it in the native's C file and copy the types from there: then the C compiler reports a type that doesn't match.

Each whole number a native takes also has a type name of its own in `program.h`, made of the native's name and the argument's, such as `zx_print_at_row`. An argument that isn't a name, such as the `0`, is named after its place instead, counted from 1, and so is one that the native's calls give different names. Declare the native's parameters with these names:

```c
// platform/spectrum.c
#include "program.h"

void zx_print_at(zx_print_at_row row, zx_print_at_argument_2 column, croft_string_view text, croft_unit *out)
{
    // ...
}
```

The names matter when a `Range` reads a constant that a target [sets in croft.toml](03-constants.md#overriding-a-constant-for-a-target), since the C type can then change from target to target. Say a port's `plot` takes `x: Int where Range(0, LAST_X)`, `LAST_X` is 319, and the `spectrum_48k` target sets it to 255. On the Spectrum `x` fits in a byte, and everywhere else it needs 16 bits, so `fn plot(x, y) = native chart_plot(x, y)` gives:

```c
/* program.h for spectrum_48k */
typedef croft_ranged_u8 chart_plot_x;

/* program.h for every other target */
typedef croft_ranged_i16 chart_plot_x;
```

C that declares `chart_plot_x x` builds for every target. C that writes `croft_ranged_u8 x` or `croft_ranged_i16 x` doesn't build where `int` has 16 bits on the target whose type differs, because it no longer matches the prototype in `program.h`.

An enum whose variants carry no fields comes as its variant's number, 0 for the first, in the enum's own C type, a `croft_u8`. `program.h` names each number with a `#define`, the context's name, the enum's and the variant's joined by `_`, with a package's name in front for an enum from a package (`Air_Screen_Colour_Black`). So with `enum Direction { North, East, South, West }` in Shipping, an adapter's `fn point(heading) = native zx_arrow(heading)` calls:

```c
// program.h has `#define Shipping_Direction_North 0` and so on.
void zx_arrow(Shipping_Direction heading, croft_unit *out)
{
    if (heading == Shipping_Direction_South) {
        // ...
    }
}
```

A native giving back such an enum writes its number the same way. An enum whose variants carry fields comes by pointer, like any other value.

A native giving back `Bytes`, alone or in a `Result`, is given a `croft_bytes_writer *` before that last pointer. The writer says where the values go, where their length goes, and how many there is room for, which is as many as the result keeps.

The last pointer is then for the `Result` without the bytes, a `croft_result_unit_error`. For plain `Bytes` there is no last pointer at all. StdioFiles reads a file this way:

```c
void croft_files_read(croft_string_view path, croft_ranged_u16 most, croft_bytes_writer *into, croft_result_unit_error *out);
```

## Adapters with state

Adapters may hold state, changed with `set`. Every adapter field needs a [starting value](06-values.md#starting-values), written after its type and constraints, which it holds when the program starts.

An operation reads the adapter's fields by their plain names, so, as in a [command](14-commands.md#parameters-and-fields), its parameters and the names its body brings in can't share a name with one of them.

This one is written in Croft, for tests. It hands out a fixed list of position reports, then None.

```croft
adapter ScriptedRadio for Radio {
  reports: List<PositionReport> where Length(0, 8) = [
    PositionReport { voyage_id: 12, position: Position { latitude: 51, longitude: 1 }, heading: Direction.East },
    PositionReport { voyage_id: 12, position: Position { latitude: 52, longitude: 3 }, heading: Direction.North }
  ]

  fn next_report() = match reports.first() {
    Some(next) -> {
      set reports = reports.drop(1)
      Some(next)
    }
    None -> None
  }
}
```
