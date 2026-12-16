# Commands

A command is the only way to change an aggregate. A new one is made by a [factory](13-factories.md); after that, every change goes through a command.

> **In DDD terms:** a command is a request to change one aggregate, the way CQRS and event storming use the word. In other languages it's closest to a method that changes an object's fields. A command can only set its aggregate's fields and emit events, so it can't call a port, load another aggregate or issue another command.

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

## All or nothing

Nothing changes unless the whole command succeeds. If its contract fails, or the result would break one of the aggregate's invariants, the aggregate is left as it was.

To run a command, you [issue it](15-issuing-commands.md).
