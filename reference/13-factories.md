# Factories

A factory is the only way to make a new aggregate. Because every new aggregate comes from one, it is the place to say what a valid starting state looks like.

> **In DDD terms:** a factory keeps the work of building an aggregate away from the code that asks for one. Most languages would use a constructor or a static method such as `Voyage.plan(...)`.

## Declaring a factory

A factory is declared inside its aggregate. It takes named arguments, can have a [contract](12-contracts.md), and has a body that gives back the new aggregate. It can raise [events](11-events.md) with `emit`.

```croft
aggregate Voyage {
  id: VoyageId
  vessel: Vessel
  containers: List<Container> where Length(0, MAX_CONTAINERS), each Loaded
  destination: Position

  invariant DestinationCharted or DestinationUncharted

  error DestinationUncharted
  event Planned { destination: Position }

  // A new voyage starts with no containers; its destination must be on the chart.
  factory Plan(id: VoyageId, vessel: Vessel, destination: Position) = {
    emit Planned { destination }
    Voyage { id, vessel, containers: [], destination }
  }
}
```

A factory's body doesn't read the aggregate's fields, since there's no aggregate yet. So its parameters can share their names, as `id`, `vessel` and `destination` do here. A [command's](14-commands.md#parameters-and-fields) parameters can't.

The aggregate is held to its invariants before it exists. If one breaks, the factory fails with that invariant's error, and its events are dropped.

## Calling a factory

A service's operations, policies and functions call a factory by the aggregate's name and its own. They get back a `Result` with the aggregate's errors.

```croft
// in a service's operation
let voyage = Voyage.Plan(id: FIRST_VOYAGE, vessel: vessel, destination: Position { latitude: 60, longitude: 25 })?
voyages.save(voyage)?
```

Only the context that owns the aggregate calls its factories.

An aggregate with no errors and no invariants can't fail, so its factories give back the aggregate itself. There's nothing to pass up, so a `?` after one is an error, as it is after any value that isn't a `Result`.

```croft
aggregate Manifest {
  id: ManifestId
  containers: Int

  factory Open(id: ManifestId) = Manifest { id, containers: 0 }

  command Load(more: Int) = {
    set containers = containers + more
  }
}

// in a service's operation
let manifest = Manifest.Open(id: FIRST_MANIFEST)
```

## Writing an aggregate out

An aggregate written out with its fields is only allowed in two places: inside its own factories, and in an [adapter](28-adapters.md) written for its [repository](26-repositories.md), which builds it from what it kept.

Anywhere else, it is an error.

```croft
let voyage = Voyage { ... } // a new `Voyage` is made by its factory: `Voyage.Plan`
voyages.save(voyage with { ... }) // a `Voyage` changes by issuing one of its commands, not with `with`
```

To change a voyage you already have, issue one of its [commands](14-commands.md).
