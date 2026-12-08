# Issuing commands

[Commands](14-commands.md) are issued, never called. You say which command, and `on` says which aggregate it goes to.

## On a value you hold

Issue a command on an aggregate you already hold, and you get the changed aggregate back. Saving it is up to you.

```croft
let unloaded = issue Unload(container_id: target, weight_kg: 500) on voyage?
Voyages.save(unloaded)?
```

## On an identity

Put an [identity](04-identities.md) in brackets after the aggregate's name, and the aggregate is loaded, changed and saved for you in one step.

```croft
const MAIN_INVOICE: InvoiceId = 1

issue AddCharge(amount: 100) on Invoice(MAIN_INVOICE)?
```

## Arguments

Arguments are always named. A command with no parameters drops its brackets.

```croft
issue Clear on Invoice(MAIN_INVOICE)?
```

An issued command can fail, so it gives back a `Result`. The `?` passes a failure up, as [Handling failure](17-handling-failure.md) explains.
