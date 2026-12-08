# Domain

The domain is the whole program, declared once, outside every [context](02-contexts.md). Like a [function](19-functions.md), it has a [contract](12-contracts.md) and a body.

## The contract

The contract holds the context map: every context, with arrows from upstream to downstream. A context may only import from contexts upstream of it, and the arrows may not go round in a circle.

```croft
contexts {
    Shipping -> Billing
    Shipping -> Platform
}
```

The contract also imports what the body needs, and names the [ports](25-ports.md) it calls, with the context they come from.

```croft
import { Navigation } from Shipping
import { Invoicing } from Billing

calls { Console }
```

## The body

The body runs first. Any error passed up with `?` stops the program with exit code 1, printing the error's name on standard error.

The body can't [loop](22-loops.md), so it always finishes. Work that repeats goes in a service, and the body calls it.

Here is the whole domain, contract and body together.

```croft
// logistics.croft
domain Logistics {
    // upstream -> downstream: a context only imports from contexts upstream of it
    contexts {
        Shipping -> Billing
        Shipping -> Platform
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

## Starting data

The body only sees what contexts export, so each context sets up its own starting data. Shipping exports a [service](27-services.md) whose operations the domain calls: `set_up` makes the first voyage, and `listen` loops over the radio's reports until there are none left.

```croft
// in context Shipping, exported for the domain
service Navigation {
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
            let report = Radio.next_report()
            if report.is_none {
                break
            }
            handle_report(FIRST_VOYAGE, report)?
        }
    }
}
```