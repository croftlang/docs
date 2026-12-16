# Services

Services are the outer layer, where the program meets the world. A service is a named group of operations. Each operation lists the [ports](25-ports.md) it calls, loads aggregates, [issues commands](15-issuing-commands.md) and calls ports.

> **In DDD terms:** a Croft service is closest to what DDD calls an application service, the thin layer that runs a use case and leaves the rules to the aggregates. In other languages it's like a stateless service class with its dependencies injected, except that each operation lists the ports it uses and the compiler holds it to that list. Logic that belongs to no aggregate, which Evans would put in a domain service, goes in a [function](19-functions.md) in Croft.

## A service

This one has a single operation. It applies one position report to the voyage, saves the voyage and marks the vessel on the display. It finds the voyage through the `Voyages` [repository](26-repositories.md), which is a port too, so it goes in `calls` beside `Display`.

```croft
service Navigation {
  export { handle_report }

  // Applies one position report to the voyage, saves it and marks the vessel.
  fn handle_report(voyage_id: VoyageId, report: Option<PositionReport>): Result<Unit, ShippingError> {
    calls { Display, Voyages }
  } = {
    let voyage = Voyages.find(voyage_id)?
    let moved = match report {
      Some(received) -> issue Steer(direction: received.heading) on voyage?
      None -> voyage
    }
    Voyages.save(moved)?
    Display.mark(moved.vessel.position)
  }
}
```

The service never says which adapter fills `Display` or `Voyages`. That's the [project file](30-project-file.md)'s job.

A service holds no state of its own, only its operations. Its name is in PascalCase and its operations' names are in snake_case.

## Calling an operation

An operation is called with its service in front, from another service's operation or from the [domain](29-domain.md).

```croft
Navigation.handle_report(FIRST_VOYAGE, report)?
```

Inside a service, its operations call each other by their own names. Anything else can call only the operations the service exports, which is why `Navigation` above starts with `export { handle_report }`.

## Calls for the whole service

When most of a service's operations call the same ports, list them once for the whole service. They're the default contract for every operation in the service: one that lists no `calls` of its own gets these.

```croft
service Navigation {
  calls { Display, Voyages }

  fn handle_report(voyage_id: VoyageId, report: Option<PositionReport>): Result<Unit, ShippingError> = ...

  fn clear_chart() {
    calls { Display }
  } = Display.clear()
}
```

An operation that lists its own `calls` in its contract block can only narrow them. Listing a port the service doesn't list is an error.

```croft
fn greet() {
  calls { Console } // error: `greet` calls `Console`, which `Navigation` doesn't list in its `calls`
} = Console.print("hello")
```

## What a service exports

A service lists the operations other services and the domain may call in `export`. The rest are its own: only the other operations of the same service can call them, so a helper stays out of everyone else's way.

```croft
service Navigation {
  export { start }
  calls { Console }

  fn start() = describe("Fog in the Channel.")

  fn describe(text: String) = Console.print(text)
}
```

Calling `describe` from anywhere else is an error:

```
`describe` isn't exported from `Navigation`, so only `Navigation`'s own operations can call it: add it to `Navigation`'s `export`
```

A service with no `export` exports nothing, just like a [context](02-contexts.md) with none. Exporting a name the service doesn't declare, or the same name twice, is an error too.

Another context can call an operation only when both lists say so: its context exports the service, and the service exports the operation. The one exception is `main` in the [project file](30-project-file.md), which may name any operation, because it's where the program starts rather than a caller.

## Where `export` and `calls` go

By convention a service starts with its `export`, then its `calls`, then its operations, so a reader finds what it offers and what it reaches in one place. The compiler reads them anywhere among the operations, and a service can list either more than once; the lists join. `croft fmt` puts them back in order, keeping the comments above each one with it. This:

```croft
service Navigation {
  fn start() = describe("Fog in the Channel.")

  fn describe(text: String) = Console.print(text)
  calls { Console }
  export { start }
}
```

comes out of `croft fmt` as:

```croft
service Navigation {
  export { start }
  calls { Console }

  fn start() = describe("Fog in the Channel.")

  fn describe(text: String) = Console.print(text)
}
```

## Calling another operation of the same service

An operation's `calls` say every port it can reach. So one that calls another operation of its own service lists every port that one calls.

```croft
service Navigation {
  fn start() {
    calls { Voyages }
  } = describe(1) // error: `start` calls `describe`, which calls `Console`: add `Console` to `start`'s `calls`

  fn describe(id: VoyageId) {
    calls { Console }
  } = Console.print("Fog in the Channel.")
}
```

Other services are their own business: calling `Invoicing.charge(10)` doesn't add its ports to yours.

## Named signatures in a service

A service can hold [named signatures](36-named-signatures.md) beside its operations. One written there holds operations, of this service or any other, and only operations can call through it. It's named like an operation, `Navigation.Report`, and `export` lists it for other contexts to use. [Named signatures in services](36-named-signatures.md#named-signatures-in-services) covers what fits one.

## A service across files

A service can be written with a [header line](02-contexts.md#braces-or-a-header-line), `service Navigation`. Its `export` and its `calls`, if it has them, go on the next lines, in that order, as they do in braces.

```croft
context Shipping
service Navigation
export { handle_report }
calls { Display, Voyages }

fn handle_report(voyage_id: VoyageId, report: Option<PositionReport>): Result<Unit, ShippingError> = ...
```

When a service is split across files this way, each file's `calls` apply only to the operations in that file, so what an operation can call is always written where it is. Each file can have its own `export` too, listing operations from that file, and the service exports everything the lists name together.
