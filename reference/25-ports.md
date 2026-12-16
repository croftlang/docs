# Ports

A port says what the domain needs from the outside world, such as a display or a radio. It gives the signatures only, never how the work is done, so the domain stays the same whatever machine it runs on.

> **In DDD terms:** ports come from the ports and adapters (hexagonal) architecture that's often used with DDD. In other languages a port is closest to an interface the domain owns, with the implementation passed in through dependency injection. In Croft the project file picks the implementation for each target when the program is built, and each service operation names the ports it uses in `calls`.

## Declaring a port

Each operation is a signature with no body. An operation with no return type gives back Unit.

```croft
port Display {
  fn clear()
  fn mark(position: Position)
  fn show(text: String where Length(0, 32), row: Int where Range(0, 23))
}
```

An operation can give back a value, like any function.

```croft
port Radio {
  fn next_report(): Option<PositionReport>
}
```

A port is always braced: it has no [header line](02-contexts.md#braces-or-a-header-line), since its operations have no bodies.

The work itself is done by an [adapter](28-adapters.md), and the [project file](30-project-file.md) picks which adapter fills each port on each target.

## Contracts on operations

An operation can have a [contract](12-contracts.md), with constraints on its parameters or lines such as `first_day <= last_day`. Every caller keeps it, whatever adapter fills the port.

```croft
port Tides {
  fn highest(first_day: Int, last_day: Int): Int {
    first_day <= last_day
  }
}
```

Broken by known arguments, it is an error from `croft check`:

```croft
// error: `Tides.highest(6, 1)` breaks `first_day <= last_day`
let highest = Tides.highest(6, 1)
```

Otherwise the program stops when the adapter's operation starts. The message names the adapter's operation, and uses the port's names for the parameters, whatever the adapter calls them: `TideTables.highest: first_day <= last_day must hold`.

A port has nowhere to fail, so its contract lines can't end with `or` and an error. An operation that can fail gives back a `Result`.

## Calling a port

A [service](27-services.md)'s operation lists the ports it calls in `calls`, in its contract block, and calls each one by that name, or by the alias after `as`.

```croft
// in a service
fn greet() {
  calls { Console as out }
} = out.print("Welcome aboard")
```

## Built-in ports

`Console`, `Arguments`, `Environment` and `Process` are declared in Std.Console, which every program has without an import. Every target supplies them, so croft.toml never names an adapter for them.

They have no adapter, so a broken contract on one of them names the port instead, such as `Process.exit: code must satisfy Range(0, 255)`.

`Arguments` gives the command-line arguments, and is empty on machines without a command line.

```croft
fn start(): Bool {
  calls { Arguments }
} = Arguments.all().contains("--demo")
```

`Console` prints a line.

```croft
fn greet() {
  calls { Console }
} = Console.print("Welcome aboard")
```

It also reads a line, and prints a line on the error output.

```croft
fn echo() {
  calls { Console }
} = match Console.read_line() {
  Some(line) -> Console.print(line)
  None -> Console.print_error("nothing to read")
}
```

`Console.read_line()` gives the next line without its `"\n"` or `"\r\n"`, and None at the end of the input. A target with nothing to read gives None.

A line is never cut short. One longer than a string stops the program, as an argument longer than a string does.

`Console.print_error` writes to the error output, kept apart from what `Console.print` writes.

`Console.write` writes the text as it is, without starting a new line.

```croft
fn count(voyages: Int) {
  calls { Console }
} = {
  Console.write("Voyages: ")
  Console.print(voyages.to_string())
}
```

It goes to the same output as `Console.print`, in the order they're called. On a terminal, what it writes shows with the next line `Console.print` writes. It always shows before the next `Console.read_line`, so a question appears before its answer is typed, and everything still waiting goes out when the program ends.

`Console.write_bytes` writes bytes as they are, for output that isn't text, such as an image. Every byte goes out, 0 and 255 included, in order with what `Console.print` and `Console.write` write.

```croft
fn header(width: Int, height: Int) {
  calls { Console }
} = {
  Console.write("P4\n{width} {height}\n")
  Console.write_bytes([0, 255])
}
```

On a machine whose output is its screen, such as the ZX Spectrum, `Console.write` shows the text without a line break, and `Console.write_bytes` shows each byte as the character with that code, if the screen has one.

`Environment` gives an environment variable, or None when it isn't set.

```croft
fn home(): String {
  calls { Environment }
} = Environment.get("HOME").unwrap_or("/")
```

`Environment.get(name)` reads the variable through C's `getenv`. A target without environment variables gives None. So does a name no variable can have: an empty one, one longer than 127 characters, or one holding `=` or a NUL byte.

A value is never cut short. One longer than a string stops the program, as an argument does.

`Process` stops the program at once, with an exit code from 0 to 255.

```croft
fn quit() {
  calls { Process }
} = Process.exit(2)
```

A code known to be outside 0 to 255 is an error from `croft check`. One found only while the program runs stops it.

A port of the program's own with the same name replaces the built-in one.
