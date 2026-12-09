# Services

Services are the outer layer, where the program meets the world. A service is a named group of operations. Each operation lists the [ports](25-ports.md) it calls, loads aggregates, [issues commands](15-issuing-commands.md) and calls ports.

## A service

This one has a single operation. It applies one position report to the voyage, saves the voyage and marks the vessel on the display. It finds the voyage through the `Voyages` [repository](26-repositories.md), which is a port too, so it goes in `calls` beside `Display`.

```croft
service Navigation {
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

Inside a service, its operations call each other by their own names. Another context calls a service it imports, which the service's own context must export.

## Calls for the whole service

When most of a service's operations call the same ports, list them once, before the first operation. They're the default contract for every operation in the service: one that lists no `calls` of its own gets these.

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
  calls { Console }   // error: `greet` calls `Console`, which `Navigation` doesn't list in its `calls`
} = Console.print("hello")
```

## Private operations

`private` in front of `fn` makes an operation that only the other operations of its service can call.

```croft
service Navigation {
  calls { Console }

  fn start() = describe("Fog in the Channel.")

  private fn describe(text: String) = Console.print(text)
}
```

Calling it from outside is an error: `` `describe` is private to `Navigation`, so only its own operations can call it ``.

## Calling another operation of the same service

An operation's `calls` say every port it can reach. So one that calls another operation of its own service lists every port that one calls.

```croft
service Navigation {
  fn start() {
    calls { Voyages }
  } = describe(1)   // error: `start` calls `describe`, which calls `Console`: add `Console` to `start`'s `calls`

  private fn describe(id: VoyageId) {
    calls { Console }
  } = Console.print("Fog in the Channel.")
}
```

Other services are their own business: calling `Invoicing.charge(10)` doesn't add its ports to yours.

## A service across files

In a file with a context header, `service Navigation` as a header line claims the rest of the file, the way `aggregate` does. Its `calls`, if any, come on the next line.

```croft
context Shipping
service Navigation
calls { Display, Voyages }

fn handle_report(voyage_id: VoyageId, report: Option<PositionReport>): Result<Unit, ShippingError> = ...
```

A service can be split across files like this. Each file's `calls` apply only to the operations in that file, so what an operation can call is always written where it is.