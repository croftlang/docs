# Domain

The domain is the whole program, declared once, outside every [context](02-contexts.md). Like a [function](19-functions.md), it has a [contract block](12-contracts.md) and a body.

> **In DDD terms:** the domain declares the context map, which lists every bounded context and what each one depends on. Its body runs first, like a `main` function.

## The contract block

The contract block holds the context map: every context, and which contexts each one uses. A `uses` line names the downstream context first, so `Billing uses Shipping` says Billing is downstream of Shipping and may import what Shipping exports. A context may only import from contexts it uses, and the `uses` lines may not go round in a circle. A context that uses nothing and that nothing uses is written on its own. A [package's](30-project-file.md#packages) context is written with the package's name in front, as in `Billing uses Tariffs.Customs`.

```croft
contexts {
  Billing uses Shipping
  Platform uses Shipping
}
```

When croft.toml names the domain's file with `domain`, this list is also how croft finds the program: it reads that file and the files that declare these contexts, and nothing else. [Which files it reads](30-project-file.md#which-files-it-reads) says more.

The contract block also imports what the body needs, and names the [ports](25-ports.md) it calls, with the context they come from.

```croft
import { Navigation } from Shipping
import { Invoicing } from Billing

calls { Console }
```

## The body

The body runs first. Any error passed up with `?` stops the program with exit code 1, printing the error's name on standard error.

The body can't [loop](22-loops.md), so it always finishes. Work that repeats goes in a service, and the body calls it.

Here is the whole domain, contract block and body together.

```croft
// logistics.croft
domain Logistics {
  // downstream uses upstream: a context only imports from contexts it uses
  contexts {
    Billing uses Shipping
    Platform uses Shipping
  }

  import { Navigation } from Shipping
  import { Invoicing } from Billing

  calls { Console }
} = {
  Navigation.set_up()?
  Invoicing.set_up()?
  Navigation.listen()?
  Console.print("Every report handled")
}
```

A context that imports from another without a `uses` line for it is an error that names the line to add:

```
`Billing` can't use `Shipping` until `contexts` says so: add `Billing uses Shipping`
```

## Starting data

The body only sees what contexts export, so each context sets up its own starting data. Shipping exports a [service](27-services.md), and the service exports the operations the domain calls: `set_up` makes the first voyage, and `listen` loops over the radio's reports until there are none left.

```croft
// in context Shipping, exported for the domain
service Navigation {
  export { set_up, listen }

  fn set_up(): Result<Unit, ShippingError> {
    calls { Voyages }
  } = {
    let vessel = Voyage.Vessel { id: 1, position: Position { latitude: 22, longitude: 114 }, crew: 12 }
    let voyage = Voyage.Plan(id: FIRST_VOYAGE, vessel: vessel, destination: Position { latitude: 60, longitude: 25 })?
    Voyages.save(voyage)?
  }

  fn listen(): Result<Unit, ShippingError> {
    calls { Radio, Display, Voyages }
  } = {
    loop {
      match Radio.next_report() {
        Some(report) -> handle_report(FIRST_VOYAGE, Some(report))?
        None -> break
      }
    }
  }
}
```