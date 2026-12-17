# Aggregates and entities

An aggregate is the consistency boundary around its entities and values. Its invariants hold for all of it at once, and it only changes through its own commands.

> **In DDD terms:** Evans describes an aggregate as a group of entities and values that's loaded and saved together. Picture a class that owns its child objects and is the only code that can change them.

## The root and its entities

An aggregate's own fields form the root. An entity is declared inside the aggregate that owns it, and lives only there. Outside the aggregate, an entity is known by its [identity](04-identities.md). Fields can have [starting values](06-values.md#starting-values), like a vessel's `crew` here, which a factory can leave out.

```croft
aggregate Voyage {
  id: VoyageId
  vessel: Vessel
  containers: List<Container> where Length(0, MAX_CONTAINERS), each Loaded
  destination: Position

  entity Vessel {
    id: VesselId
    position: Position
    crew: Int where Range(1, 40) = 12
  }

  entity Container {
    id: ContainerId
    weight_kg: Int where Range(0, MAX_WEIGHT_KG)
  }
}
```

Something with identity that stands on its own is an aggregate with no entities.

A big aggregate can be written with a [header line](02-contexts.md#braces-or-a-header-line), `aggregate Voyage`, and split across files, such as one for its fields and one for its commands.

A new aggregate is only made by one of its [factories](13-factories.md).

## Invariants and errors

An aggregate declares its own [errors](16-errors.md), which are part of the ubiquitous language.

Each invariant names the error it fails with. If a [command](14-commands.md) would break one, its changes are thrown away and the aggregate is left as it was.

```croft
aggregate Voyage {
  invariant DestinationCharted or DestinationUncharted
  invariant ContainersApart or ContainersOverlap

  error NotFound
  error ContainerMissing
  error DestinationUncharted
  error ContainersOverlap
}
```

The error an invariant names has to be one of the aggregate's own, and so does the error each of its entities' invariants names. The aggregate's commands and factories can only fail with its own errors, so naming an error declared somewhere else, such as at the top of the context, is a `croft check` error:

```croft
error Uncharted

aggregate Voyage {
  id: VoyageId
  destination: Position

  // error: `Voyage.Error` doesn't include `Uncharted`, so this invariant
  // can't fail with it: declare the error in `Voyage`
  invariant DestinationCharted or Uncharted
}
```
