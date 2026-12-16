# Policies

A policy reacts to an [event](11-events.md) by issuing a [command](14-commands.md), often on another aggregate or in another context. This is how a change spreads without one command touching two aggregates.

> **In DDD terms:** a policy is a rule of the form "when this happens, do that". If you've written event-driven code, it's close to an event listener, but all it can do is issue commands, so every change it causes still goes through an aggregate. Evans's book also uses "policy" for the Strategy pattern, which is a different idea.

## Reacting in the same context

`when` names the event, and the body comes after `=`, like a function's. Inside the body, `event` is the event that happened, and `event.source` is the identity of the aggregate that raised it.

```croft
policy RecordEmptyOnUnload when Voyage.ContainerEmptied = {
  issue RecordEmpty(at: event.at) on Voyage(event.source)
}
```

## Reacting in another context

From another context, the event's name starts with the context it comes from. Here the Billing context adds a charge whenever a container in Shipping is emptied.

```croft
// in context Billing
policy ChargeOnEmptied when Shipping.Voyage.ContainerEmptied = {
  issue AddCharge(amount: 100) on Invoice(MAIN_INVOICE)
}
```

Shipping has to [export](02-contexts.md) `Voyage.ContainerEmptied` for Billing to see it. Apart from that, Shipping doesn't know Billing exists, which is rather the point.
