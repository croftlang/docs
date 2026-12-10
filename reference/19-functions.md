# Functions

A function is a pure domain service: a calculation that doesn't belong to one value or aggregate. It has a signature, an optional [contract](12-contracts.md), and a body after `=`.

## A simple function

A comment directly above a function documents it. A return type can carry `where` [constraints](09-constraints.md), just like a field.

```croft
// Distance between two positions in whole degrees, counted along the grid.
fn distance(start: Position, end: Position): Int where Range(0, 540) =
  abs(start.latitude - end.latitude) + abs(start.longitude - end.longitude)
```

With no return type, a function gives back `Unit`.

## Working on a list

A body can be one expression spread over several lines. This one gives back the identity of the nearest vessel, or `None` when there are no vessels.

```croft
// The vessel closest to a position, or none if there are no vessels.
fn nearest_vessel(start: Position, vessels: List<Voyage.Vessel>): Option<VesselId> = vessels
  .min_by(v -> distance(start, v.position))
  .map(v -> v.id)
```

## With a contract

The contract goes in a contract block, the braces between the signature and the `=`. This one says what the caller must never pass in.

```croft
fn average(numbers: List<Int>): Int {
  !numbers.is_empty()
} = numbers.sum(n -> n) / numbers.length()
```

## Naming the arguments

A call gives its arguments in the order of the parameters, or names every one of them, in any order:

```croft
distance(home, dock)
distance(end: dock, start: home)
```

A call can't mix the two. `distance(home, end: dock)` stops with "name every argument to `distance` or none of them: `distance(start: home, end: dock)`".

[Factories](13-factories.md) and [commands](14-commands.md) always name their arguments, since they're the domain's own sentences. A [constraint](09-constraints.md)'s arguments follow the same rule as a function's, and their names leave out the value it checks: `where Range(low: 0, high: 540)`.

## No calling itself

A function can't call itself, directly or through other functions, operations or constraints. Each call needs room on the stack until it ends, and a call that can come back round to where it started needs room no one can work out. Without one, every program's stack has a known size, which is how [`croft size`](30-project-file.md) can tell you whether a program fits the machine.

So this doesn't compile:

```croft
// function `total` calls itself, so the stack it needs has no known size, and every program's stack needs one; use a loop instead
fn total(distances: List<Int>): Int = {
  if distances.is_empty() {
    0
  }
  distances.first().unwrap_or(0) + total(distances.drop(1))
}
```

A list method does the same work:

```croft
fn total(distances: List<Int>): Int = distances.sum(d -> d)
```

For work a list method can't do, a service's [loop](22-loops.md) can. Functions that call each other get the same error, naming each step: "function `outbound` goes round in a circle: `outbound` calls `inbound`, which calls `outbound`".
