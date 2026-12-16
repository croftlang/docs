# Identities

An identity is a distinct type whose only job is to tell entities apart. A `ContainerId` can never be passed where a `VoyageId` is expected, however alike the two numbers look.

> **In DDD terms:** an entity is defined by its identity, so two entities with the same fields are still different things when their identities differ. An identity is closest to a primary key with a type of its own, like a newtype in Rust or Haskell. Unlike most newtypes, only code in the identity's own context can make one from a number it works out.

## Declaring an identity

An identity is declared in the context. After `for`, it names the aggregate or entity it identifies.

```croft
identity VoyageId for Voyage: Int where Range(1, 999)
identity VesselId for Vessel: Int where Range(1, 99)
identity ContainerId for Container: Int where Range(0, MAX_CONTAINERS - 1)
```

## Making an identity

An identity comes from one of three places.

A whole-number literal works wherever an identity built on `Int` is expected:

```croft
const FIRST_VOYAGE: VoyageId = 1
```

A [port](25-ports.md) can give one back, such as an adapter that reads them from a file.

Code in the identity's own context can make one built on `Int` from a number it worked out while the program runs. Write the identity's name with the number in brackets:

```croft
fn next_voyage(after: VoyageId): VoyageId = VoyageId(after.value + 1)
```

The number is checked against the identity's constraints, as a [single-value type](07-single-value-types.md)'s is. When `croft check` can work it out, breaking them is an error:

```
error: `VoyageId` is given `1000` for `value`, which breaks `Range(1, 999)`
```

Otherwise the program stops when it runs with `VoyageId: value must satisfy Range(1, 999)`.

Only the identity's own context can make one from a number. Other contexts get theirs from that context, through its services and events:

```
error: only `Shipping` can make a `VoyageId`, so this context has to get one from `Shipping`
```

## Reading the number

`.value` gives the number an identity built on `Int` holds, in any context. That's how you print one:

```croft
Console.print("Voyage " + voyage.value.to_string())
```

## The identity field

The aggregate or entity holds its identity in one field, and that field can have any name.

Other fields of an identity type are references. A `HandlingEvent` with `tracking_id: TrackingId` points at a cargo, and its own identity is still the field of type `HandlingEventId`.

## Entities with the same name

When two aggregates have an entity of the same name, write which one you mean:

```croft
identity ContainerId for Voyage.Container: Int where Range(0, MAX_CONTAINERS - 1)
```
