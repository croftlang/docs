# Identities

An identity is a distinct type whose only job is to tell entities apart. A `ContainerId` can never be passed where a `VoyageId` is expected, however alike the two numbers look.

## Declaring an identity

An identity is declared in the context. After `for`, it names the aggregate or entity it identifies.

```croft
identity VoyageId for Voyage: Int where Range(1, 999)
identity VesselId for Vessel: Int where Range(1, 99)
identity ContainerId for Container: Int where Range(0, MAX_CONTAINERS - 1)
```

## The identity field

The aggregate or entity holds its identity in one field, and that field can have any name.

Other fields of an identity type are references. A `HandlingEvent` with `tracking_id: TrackingId` points at a cargo, and its own identity is still the field of type `HandlingEventId`.

## Entities with the same name

When two aggregates have an entity of the same name, write which one you mean:

```croft
identity ContainerId for Voyage.Container: Int where Range(0, MAX_CONTAINERS - 1)
```
