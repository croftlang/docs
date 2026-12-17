# Commands

A command is the only way to change an aggregate. A new one is made by a [factory](13-factories.md); after that, every change goes through a command.

> **In DDD terms:** the word comes from CQRS and event storming. A command plays the part of a method that changes an object, but it can only set its aggregate's fields and emit events.

## Declaring a command

A command is declared inside its aggregate. It can have a [contract](12-contracts.md), and it has a body.

```croft
// Unloads part of one container, and takes it off the ship once it's empty.
command Unload(container_id: ContainerId, weight_kg: Int where Range(1, 5000)) {
  containers.contains(container_id) or ContainerMissing { container_id }
} = {
  let container = containers.get(container_id)
  let remaining_kg = max(0, container.weight_kg - weight_kg)
  emit ContainerUnloaded { container_id, remaining_kg }
  if remaining_kg == 0 {
    set containers = containers.remove(container_id)
    emit ContainerEmptied { container_id, at: vessel.position }
  }
  if remaining_kg > 0 {
    set containers = containers.replace(container with { weight_kg: remaining_kg })
  }
}
```

## Set and emit

`set` describes the new state of the aggregate's fields.

`emit` raises an [event](11-events.md). You don't list a command's events anywhere: the compiler works out which ones it raises from the body.

## Parameters and fields

A command's body reads the aggregate's fields by their plain names, just as it reads its parameters. So a parameter can't have the same name as one of the fields. If it could, the body would read the parameter while `set` changed the field. `croft check` says so, and you give the parameter a different name:

```croft
aggregate Voyage {
  id: VoyageId
  destination: Position

  // error: `Voyage` has a field named `destination`, so in this command
  // `destination` would mean the parameter and the field couldn't be read:
  // give the parameter a different name
  command Steer(destination: Position) = {
    set destination = destination
  }
}
```

Written as `command Steer(to: Position) = { set destination = to }`, it changes the voyage's destination. The same goes for the names a command's body brings in itself, such as a `let`, a name in a `match` pattern or a lambda's parameter.

## All or nothing

Nothing changes unless the whole command succeeds. If its contract fails, or the result would break one of the aggregate's invariants, the aggregate is left as it was.

To run a command, you [issue it](15-issuing-commands.md).
