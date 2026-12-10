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
  _ -> 0          // every variant not handled above
}
```

Inside a variant's brackets, a plain name binds that field, and a pattern matches only what it names. Patterns go as deep as the value does, and arms are tried in order, so a later arm can take whatever the arms above it leave.

```croft
match found {
  Some(Ok(Bulk(tonnes))) -> tonnes    // bulk freight, found without trouble
  Some(Ok(other)) -> 1                // any other freight
  Some(Err(NotFound)) -> 0            // one error, by name
  Some(Err(error)) -> -1              // every other error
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
