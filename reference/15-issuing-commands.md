# Issuing commands

[Commands](14-commands.md) are issued, never called. You say which command, and `on` says which aggregate it goes to.

## On a value you hold

Issue a command on an aggregate you already hold, and you get the changed aggregate back. Saving it is up to you.

```croft
let unloaded = issue Unload(container_id: target, weight_kg: 500) on voyage?
Voyages.save(unloaded)?
```

A command on an aggregate with no errors and no invariants can't fail, so you get the changed aggregate itself, with no `?` after it. Here `Manifest` is the one from [Factories](13-factories.md).

```croft
let loaded = issue Load(more: 3) on manifest
```

Write it back over the one you hold, and the generated C changes that aggregate where it is, without copying it.

```croft
set manifest = issue Load(more: 3) on manifest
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

An issued command that can fail gives back a `Result`, and issuing one by its identity always can, since loading and saving it can fail. The `?` passes a failure up, as [Handling failure](17-handling-failure.md) explains.
