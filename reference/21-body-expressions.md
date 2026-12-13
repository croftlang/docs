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

`match` chooses by enum variant, and must handle every one.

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
