# Events

An event is something that happened, named in the past tense. Other parts of the program, such as [policies](18-policies.md), can react to it.

> **In DDD terms:** an event is a domain event, something that people who know the domain would want to hear about. If you've used an event bus, it's close to a message you'd publish there, except that only an aggregate's commands and factories can raise one, and policies only see it once the aggregate is saved.

## Declaring events

An event is declared inside the aggregate that raises it, with fields for what is worth knowing about it.

```croft
aggregate Voyage {
  event VesselMoved { to: Position }
  event ContainerUnloaded { container_id: ContainerId, remaining_kg: Int }
  event ContainerEmptied { container_id: ContainerId, at: Position }
}
```

[Commands](14-commands.md) and [factories](13-factories.md) raise events with `emit`.

Every event also carries its aggregate's identity as `event.source`, so the event needs no field of its own for it.

From outside the aggregate, the event's name includes the aggregate's: `Voyage.ContainerEmptied`.

## When an event counts

An event only counts once its aggregate is saved. If the changed aggregate is never saved, the event is dropped, so policies never react to a change that was not kept.
