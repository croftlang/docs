# Errors

An error is a named way that something in the domain can fail. Errors are part of the ubiquitous language, so they are named in the domain's words.

## Declaring errors

An aggregate declares the errors its commands and factories fail with. Each has a name, and can have fields describing the failure. A comment directly above an error documents it.

```croft
aggregate Voyage {
  error NotFound

  error ContainerMissing {
    container_id: ContainerId
  }

  // Voyage data lists one container twice; usually a bad manifest file.
  error ContainersOverlap
}
```

The compiler numbers errors automatically, so you never pick the numbers yourself.

## Errors in a context

A context can declare errors too, outside any aggregate. Its functions, services and ports can fail with them. That's how a port says what can go wrong, since a port belongs to no aggregate:

```croft
context Billing

error NoTariff {
  port_code: String
}

port Tariffs {
  fn rate(port_code: String): Result<Int, NoTariff>
}
```

The standard contexts work the same way: `Std.Files` declares `NotFound`, `NoRoom` and `Unreadable` in the context, and gathers them in the enum `FileError` that its `Files` port fails with.

## Errors that hold errors

An error's field can hold another error, which keeps the cause of a failure with it. The field can be a single error, an aggregate's error set such as `Voyage.Error`, or an enum of errors such as `ShippingError`:

```croft
error Delayed {
  hours: Int
}

error Rerouted {
  cause: Delayed
  port_code: String
}

error Refused {
  cause: Voyage.Error
}

error Cancelled {
  cause: ShippingError
}
```

The error has to be the field's whole type. `croft check` won't let an error keep another one inside a `List`, an `Option` or a value:

```croft
error Rerouted {
  causes: List<Delayed>
}
// error: error `Rerouted` can only hold another error directly, but its field
// `causes` keeps `Delayed` inside `List<Delayed>`; give `Rerouted` a field of
// type `Delayed` instead
```

An error can't hold itself either. That includes holding an enum or another error that could turn out to be it:

```croft
error Rerouted {
  cause: Holdup
}

enum Holdup {
  include Delayed
  include Rerouted
}
// error: error `Rerouted` can't hold itself, but its field `cause` can; give
// `cause` an error that never holds `Rerouted`
```

An aggregate can keep an error that holds another in one of its fields, and its [repository](26-repositories.md) saves it along with everything else.

## Naming an error with fields

When an error has fields, you fill them in where you name it, for example in a [contract](12-contracts.md):

```croft
containers.contains(container_id) or ContainerMissing { container_id }
```

## Reading an error's fields

An error's fields are read with `.`, and `with` copies it with some of them changed, as on any value:

```croft
fn missing(error: Voyage.ContainerMissing): ContainerId = error.container_id

fn elsewhere(error: Voyage.ContainerMissing, other: ContainerId): Voyage.ContainerMissing =
  error with { container_id: other }
```

An enum of errors, such as `ShippingError`, can be any of its errors, so `match` on it first and read the fields in an arm, as `message` does below.

In a `match`, an error's fields can be named the way the error is made, in braces. Each name binds that field, in any order, and `container_id: missing` binds it to another name.

```croft
fn missing(error: ShippingError): Option<ContainerId> = match error {
  ContainerMissing { container_id } -> Some(container_id)
  _ -> None
}
```

Name every field, or leave the braces out to match the error whatever its fields hold. Brackets work too, `ContainerMissing(container_id)`, and bind the fields in the order they're declared.

When an error holds another, you can read the one inside with `.` as well, as in `error.cause.hours`, or swap it with `with`, as in `error with { cause: Delayed { hours: 9 } }`. To match on it, put one pattern inside another:

```croft
fn missing(error: Cancelled): Option<ContainerId> = match error {
  Cancelled(ContainerMissing(container_id)) -> Some(container_id)
  _ -> None
}
```

## Messages

Messages shown to the user aren't part of the domain. They live in the outer layer, which turns each error into text.

```croft
fn message(error: ShippingError): String = match error {
  ContainerMissing(container_id) -> "That container has gone."
  NotFound -> "Voyage missing."
  _ -> "Something went wrong."
}
```

How to pass errors up, or swap one for another, is in [Handling failure](17-handling-failure.md).
