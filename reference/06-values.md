# Values

Values are value objects. A value is defined only by its fields, two values are equal when their fields are equal, and a value never changes.

> **In DDD terms:** a value object describes something, such as a position or an amount of money, and has no identity of its own. In other languages it's closest to an immutable struct or a record, like a record in Java or C#.

## Declaring a value

Values can be declared at context level and shared.

```croft
value Position {
  latitude: Int where Range(-90, 90)
  longitude: Int where Range(-180, 180)
}
```

Fields can share a line, with a comma between them. That's the rule for every list in Croft: items on the same line are separated by commas, and inside braces a new line separates them too.

```croft
value Speed { knots: Int, heading: Int }
```

A value's fields can be other values and enums.

```croft
value Sighting {
  kind: Hazard
  at: Position
}
```

A value can't hold itself, though, not even in a list or an option, and neither can two values that hold each other. Croft keeps each value whole inside the one holding it, so every type needs a known size, and one that holds itself never ends. It's an error from `croft check`, and the same goes for enums, entities and aggregates.

```croft
// error: value `Route` holds itself, so it has no known size, and every type needs one; hold an index into a list instead of `Route`, such as `stops: List<Int>`
value Route {
  stops: List<Route>
}
```

A value has no identity, so keep the values in one list and hold their indexes into it instead.

```croft
value Route {
  stops: List<Int> // indexes into the list of every Route
}
```

An aggregate or entity holds an id instead. Its [identity](04-identities.md) is made for this.

```croft
aggregate Cargo {
  id: TrackingId
  split_from: Option<TrackingId> // the Cargo it came from, by its id
}
```

## Making one

Make a value with its type name and its fields.

```croft
let start = Position { latitude: 51, longitude: 1 } // make a new Position
```

## Starting values

A field can have a starting value, written after its type and constraints. A value made without that field holds it.

```croft
value Sighting {
  kind: Hazard
  at: Position
  reported: Bool = false
}

let iceberg = Sighting { kind: Iceberg, at: start } // reported is false
```

A starting value is worked out on its own, so it can name constants and variants but not the other fields. When it breaks the field's constraints, it's an error from `croft check`.

```croft
value Crew {
  // error: `Crew` starts with `50` for `count`, which breaks `Range(1, 40)`
  count: Int where Range(1, 40) = 50
}
```

The fields of entities, aggregates, [events](11-events.md), [errors](16-errors.md) and [adapters](28-adapters.md) can have starting values too. An [enum](05-enums.md) variant's fields can't, since they are given like arguments.

## Changing one

A value never changes, so to change one you copy it with `with`, giving the fields that are different. The original stays as it was.

```croft
let moved = start with { longitude: start.longitude + 1 } // copy it, changing longitude
```

## Invariants

A value can have invariants. These are [constraints](09-constraints.md) on the value as a whole, relating its fields.

```croft
constraint Ordered(span: Span) = span.low <= span.high

value Span {
  low: Int
  high: Int

  invariant Ordered
}
```

Every value made, by its type name or with `with`, must keep them. Making a value can't fail, so an invariant on a value has no `or`.

When the compiler knows one is broken, it's an error from `croft check`.

```croft
let wide = Span { low: 1, high: 9 }
// error: `Span { low: 9, high: 1 }` breaks `Span`'s invariant `Ordered`
let backwards = Span { low: 9, high: 1 }
```

Otherwise a broken one stops the program with a message naming it: `Span must satisfy Ordered`.

Storage checks them on each value it reads back.
