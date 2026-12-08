# Options

An `Option` is a value that might not be there. Croft has no `null`, so when something can come back empty, its type says so: an `Option<UnLocode>` is either `Some(location)` or `None`.

That means you can't forget the empty case. The compiler won't let you use an `Option<UnLocode>` as if it were an `UnLocode` until you've said what happens when it's `None`.

The examples on this page come from the [logistics fixture](https://github.com/croftlang/lang/tree/main/tests/fixtures/logistics), a small cargo shipping system.

## Making one

A function that doesn't always have an answer gives back an `Option`. Wrap the answer in `Some`, and give back `None` when there isn't one. A cargo is only on a voyage once it's been loaded:

```croft
fn voyage_after(kind: HandlingType, voyage: VoyageNumber): Option<VoyageNumber> = {
    if kind == Load {
        Some(voyage)
    }

    None
}
```

## Where they come from

You'll mostly meet options coming back from [built-ins](23-built-ins.md) that might not find anything.

```croft
legs.first                                // None when the list is empty
legs.get(2)                               // None past the end
legs.find(leg -> leg.load_at == origin)   // None when nothing matches
```

A few in the [standard contexts](24-standard-contexts.md) do the same, such as `to_int`, which is `None` when the text isn't a number.

## Getting the value out

An option has to be opened before you can use what's inside. Try to use it as the value and the compiler stops you:

```croft
fn first_port(legs: List<Leg>): UnLocode = legs.first.load_at
// `Option<Leg>` has no field `load_at`
```

`match` handles both cases, and binds the value inside `Some`.

```croft
fn transport_text(delivery: Delivery): String = match delivery.last_location {
    Some(location) -> "In port at " + location.value
    None -> "Not received"
}
```

`map` changes the value inside and keeps it an option, so you can carry on without opening it yet. An itinerary with no legs still gives `None`.

```croft
fn first_port(itinerary: Itinerary): Option<UnLocode> = itinerary.legs.first.map(leg -> leg.load_at)
```

`unwrap_or` gives the value, or a fallback when it's `None`. Use it when there's a sensible default.

```croft
fn voyage_text(delivery: Delivery): String =
    delivery.current_voyage.map(voyage -> voyage.value).unwrap_or("Not on a voyage")
```

`is_some` and `is_none` just ask which one it is.

```croft
if delivery.current_voyage.is_none {
    "Waiting in port"
}
```

## When empty is a failure

Sometimes a missing value means something's gone wrong. In a body that gives back a `Result`, `or` takes the value out of the option, or fails with the error you name when it's `None`. See [Handling failure](17-handling-failure.md).

```croft
let path = find_path(origin, destination, deadline) or NoRoute
```

`?` only works on a `Result`, so it can't do this for you:

```croft
let leg = legs.find(leg -> leg.load_at == origin)?
// `?` needs a `Result`, found `Option<Leg>`
```

## Optional fields

A field that doesn't always have a value is an option too. A cargo has no location until the docks first report it, and no voyage until it's loaded.

```croft
value Delivery {
    last_location: Option<UnLocode>
    current_voyage: Option<VoyageNumber>
    misdirected: Bool
}
```

Fill it in with `Some` or `None` when you make the value.

```croft
Delivery { last_location: None, current_voyage: None, misdirected: false }
Delivery { last_location: Some(location), current_voyage: None, misdirected: false }
```
