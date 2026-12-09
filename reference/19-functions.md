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
  !numbers.is_empty
} = numbers.sum(n -> n) / numbers.length
```
