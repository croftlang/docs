# Constraints

A constraint is a named, pure check that returns `Bool`. You write a rule once, give it a name from the domain, and attach it wherever the rule applies.

## Declaring a constraint

The first parameter is the value being checked. Any others are the settings you pass when you use it.

```croft
constraint Loaded(container: Voyage.Container) = container.weight_kg > 0
```

Constraints can call each other. Pass the value being checked as the first argument.

```croft
constraint OnChart(position: Position) =
  Range(position.latitude, -80, 80) && Range(position.longitude, -180, 180)
```

A constraint reads a string or `Bytes` where it is, so its parameter takes one of any length, as long as the value it checks. `Shouting` works on a note of 100 characters, though a string with no `Length` holds 32:

```croft
constraint Shouting(text: String) = text == text.to_upper()

fn shout(note: String where Length(0, 100), Shouting): String where Length(0, 100) = note
```

A `Length` on the constraint's own parameter is still a rule, and is checked as well.

Constraints can also be [generic](08-generics.md), as the built-in `Length` below is.

## Range and Length

Two constraints are built in. `Range` limits a number, and `Length` limits a string or a list. Written out, they would look like this:

```croft
constraint Range(number: Int, low: Int, high: Int) = number >= low && number <= high
constraint Length(items: String or List<T>, low: Int, high: Int) = items.length() >= low && items.length() <= high
```

`Length` with one argument means exactly that long, so `Length(4)` is exactly 4.

A string, `Bytes`, list, map or set holds at most its target's [`max_length`](30-project-file.md#the-most-a-value-holds): 65535 on a Z80 or an Atari ST, and the largest `Int` on a desktop. A `Length` can't ask for more than that, so `Length(0, 70000)` is fine on the desktop and an error on a Spectrum.

`Range` also limits a `Float` or a `Decimal`, with bounds of its own type or whole numbers:

```croft
draft: Float where Range(0.5, 21.5)
```

## Where constraints go

A constraint attaches to a field, a parameter, a `let`, a constant, each item of a list, a type argument, or a whole value or aggregate as an invariant. You leave out the first argument, because that is the thing it is attached to.

On a field, with `where`:

```croft
crew: Int where Range(1, 40)
```

`Range` also sizes a number. This field is kept in one byte, and arithmetic on it is worked out in 16 bits where that is enough.

On a list, and on each of its items with `each`:

```croft
containers: List<Container> where Length(0, MAX_CONTAINERS), each Loaded
```

`Length` also sizes a string. This field holds 12 characters, not 32:

```croft
title: String where Length(1, 12)
```

So do the strings made from it, such as `title.trim()` or each part of a split. Longer text stops the program, and the message names the field.

It counts bytes, as `length` does, so `é` takes two of the 12.

On a parameter:

```croft
command Unload(container_id: ContainerId, weight_kg: Int where Range(1, 5000)) { ... }
```

A parameter's constraint can read the other parameters, and constants, as its arguments:

```croft
constraint AtLeast(number: Int, low: Int) = number >= low

fn span(low: Int, high: Int where AtLeast(low)): Int = high - low
fn pick(low: Int, high: Int, middle: Int where Range(low, high)): Int = middle
```

A field's or a result's constraint can't read parameters like this. Only a parameter's can.

On a `let`, which keeps its constraints whatever `set` changes it to:

```croft
let unloaded: List<ContainerId> where Length(0, MAX_CONTAINERS) = []
```

A list or map that `set` changes needs a `Length`, which sizes it as a field's does.

On a [constant](03-constants.md):

```croft
const MAX_CREW: Int where Range(1, 40) = 24
```

On a type argument, inside the angle brackets, where it checks every item, key or value the type holds, or the value inside a `Some` or an `Ok`:

```croft
crew: List<String where Length(1, 24)> where Length(0, MAX_CREW)
berths: Map<String where Length(1, 8), Int where Range(1, 40)>
pilot: Option<String where Length(1, 24)>
```

A `Length` there sizes what the type holds, as it sizes a field. Each name in `crew` takes 24 characters, not 32, and a value in a map can be longer than a string with no `Length`, such as a long header in [Std.Http](35-serving-http.md#reading-requests). A generic value used with a constrained type argument, such as `Pair<String where Length(0, 8), Int>`, is a type of its own.

Only one constraint fits inside the brackets, since a comma there starts the next type argument. A list can add more with `each`, and any type can use a constraint of its own that checks several things. A `Result`'s error type takes none, since each error is checked by its own fields where it's made.

## Invariants

A constraint can relate the fields of a whole [value](06-values.md). Inside the value it becomes an invariant, and every value made must keep it.

```croft
constraint Ordered(span: Span) = span.low <= span.high

value Span {
  low: Int
  high: Int

  invariant Ordered
}
```

A constraint can relate the fields of a whole aggregate too. Inside the aggregate it becomes an invariant, with the error it fails with, so a command that breaks it fails.

```croft
constraint DestinationCharted(voyage: Voyage) = OnChart(voyage.destination)

aggregate Voyage {
  invariant DestinationCharted or DestinationUncharted
}
```

## When constraints are checked

The compiler works out every constraint it can. Wherever a value is known when the program is compiled, a broken constraint is an error from `croft check`, and editors show it as you type.

A value is known when it is:

- a literal or a constant
- a list of known values
- a single value or identity made from a known value, such as `Tile(65)`, and its `.value`
- arithmetic or `length()` on known values
- a `let` name that nothing in the body changes with `set`
- what a function or translation gives back for known arguments

This holds for arguments to functions, operations, commands and factories, for fields in records and `with`, for a value's invariants when all its fields are known, for single values, for enum variants, for the result of a function, and for the values a `let` with constraints starts with or is `set` to.

```croft
constraint Overdose(mg: Int, max: Int) = mg <= max

fn give(mg: Int where Overdose(4000)): Int = mg

// error: `give` is given `5000` for `mg`, which breaks `Overdose(4000)`
let given = give(5000)
```

A call that a function makes in its own body is followed too, when the arguments it was given make that call's arguments known. A constraint broken there is an error at the call that led to it.

```croft
fn inner(n: Int where Range(0, 10)): Int = n
fn outer(n: Int): Int = inner(n + 1)

// error: `outer(10)` calls `inner(11)`, whose `n` breaks `Range(0, 10)`
let reached = outer(10)
```

Values made with their fields, such as `Date { year: 9999, month: 12, day: 31 }`, are followed as well, and so are guards whose condition is known.

A constraint that reads another parameter is worked out with the value given for it.

```croft
// error: `span` is given `2` for `high`, which breaks `AtLeast(low)`, with `low` given `5`
let width = span(5, 2)
```

When either value is only known while the program runs, it is checked then.

A constraint added where a single-value type is used is worked out the same way.

```croft
value Tile: Int where Range(32, 191)

constraint OwnTile(tile: Tile) = tile.value >= 128

fn load_tile(tile: Tile where OwnTile): Int = tile.value

// error: `load_tile` is given `65` for `tile`, which breaks `OwnTile`
let loaded = load_tile(Tile(65))
```

A known value that keeps its constraints costs nothing while the program runs. When every call to a function gives a parameter values the compiler has worked out and found keep its constraints, the function doesn't check them again. A function your own contexts export still checks every argument, since C outside the program may call it.

Some values are only known while the program runs, such as input or something read from a [port](25-ports.md). These are checked when they reach the constraint. A broken one stops the program with exit code 1, and a message on standard error naming it: `give: mg must satisfy Overdose(4000)`.

This happens on every target, and there's no setting that turns it off.

On a ZX Spectrum, a Commodore 64 or a Plus/4, the message is printed through the machine's own ROM rather than the C library's standard output, so a program doesn't need that just to say why it stopped. It appears where `Console.print` would print. A Spectrum program that prints nothing through `Console` or `debug` also leaves out z88dk's own console, which saves about 1.6 KB, and the ROM prints the message in 32 columns. If your [native C](38-native-c.md#native-c-files) prints through z88dk's console, see there how to keep it.

## Failing with an error

A constraint on a parameter can end with `or` and an [error](16-errors.md). Breaking it is then not a mistake but a failure the domain expects. The call fails with that error, and the caller [handles it](17-handling-failure.md) like any other.

```croft
error Overdosed

fn give(mg: Int where Overdose(4000) or Overdosed): Result<Int, Overdosed> = mg

// compiles; fails with Overdosed
let given = give(5000)?
```

So `croft check` accepts a call it knows will fail. A constraint with `or` is always checked, whatever the target's `checks` setting.

Only a parameter's constraint can have `or`, whether it is written inline or in the [contract](12-contracts.md). A field, single value, result, loop counter, `let` or constant has nowhere to fail, so its constraints must hold, and so must a value's invariants.

An aggregate's invariant is different. It always names the error its command or factory fails with.
