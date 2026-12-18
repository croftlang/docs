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

A program only pays for the operations it calls. When nothing in the program can call one of them, its C is left out, along with the checks of its arguments, so a program that uses three of a port's twenty operations carries the C for those three. Native C files are built as they are, though, so a native function stays in the program even when no operation calls it.

## Native C

Only adapters may call native C functions. A native function gets:

- numbers by value
- each string as a `croft_string_view`, its characters and length, borrowed for the call
- each `Bytes` as a `croft_bytes_view`, its values and length, borrowed the same way
- anything else by pointer
- a pointer for its result, last

So `zx_print_at` above is declared in C like this:

```c
// platform/spectrum.c
void zx_print_at(croft_int row, croft_int column, croft_string_view text, croft_unit *out);
```

A native giving back `Bytes`, alone or in a `Result`, is given a `croft_bytes_writer *` before that last pointer. The writer says where the values go, where their length goes, and how many there is room for, which is as many as the result keeps.

The last pointer is then for the `Result` without the bytes, a `croft_result_unit_error`. For plain `Bytes` there is no last pointer at all. StdioFiles reads a file this way:

```c
void croft_files_read(croft_string_view path, croft_int most, croft_bytes_writer *into, croft_result_unit_error *out);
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
