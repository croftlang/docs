# Repositories

A repository is a [port](25-ports.md) for keeping one aggregate. You declare its operations, named in the ubiquitous language, and an adapter decides where the aggregates actually live.

> **In DDD terms:** a repository lets the domain find and save aggregates as if they were kept in a collection in memory. In other languages it's closest to a repository class or a data access object in a database access layer. In Croft it's a port, so the domain only sees its operations, and each target picks an adapter, or the built-in Storage, to keep the aggregates.

## The rules for operations

Every operation works on the aggregate the repository is for. Each one takes or gives back that aggregate, its identity, or plain values, and never another aggregate.

Every operation can fail with StorageError, so swapping one adapter for another never changes a signature. StorageError has three variants:

```croft
// StorageError: StorageFull, StorageDamaged, StorageUnavailable
// StorageDamaged: written by a different version of the program, or damaged:
// a number that doesn't fit its field, a variant or flag that isn't one, a
// map key or set item kept twice, or a broken constraint or invariant
```

StorageError and Storage are built in, so a context with a repository needs no import for them.

## With no body

Written with no body, a repository has a find and a save.

```croft
repository Voyages for Voyage
// gives: find(id: VoyageId): Result<Voyage, Voyage.Error or StorageError>
//        save(voyage: Voyage): Result<Unit, StorageError>
```

## With its own operations

A repository can declare its own operations instead.

```croft
repository Cargos for Cargo {
  fn find(id: CargoId): Result<Option<Cargo>, StorageError>
  fn awaiting_customs(): Result<List<Cargo>, StorageError>
  fn save(cargo: Cargo): Result<Unit, StorageError>
  fn remove(id: CargoId): Result<Unit, StorageError>
}
```

## Constraints on operations

An operation's parameters can have [constraints](09-constraints.md), as a port's can.

```croft
repository Beds for Bed {
  fn save(bed: Bed where Made): Result<Unit, StorageError>
}
```

One broken while the program runs stops it with a message naming the operation, `Beds.save: bed must satisfy Made`. When the repository has an adapter of its own, the message names that adapter's operation instead, as a port's does: `ListBeds.save: bed must satisfy Made`.

## Issuing commands through a repository

Issuing a command on `Voyage(id)` loads and saves through the repository, so the repository needs a find that fails with NotFound, and a save. The no-body repository above has both.

To issue commands on `Cargo(id)`, Cargos would need a find that fails when nothing is kept. Its error includes the aggregate's NotFound and StorageError:

```croft
enum Lookup {
  include Cargo.NotFound
  include StorageError
}
// fn load(id: CargoId): Result<Cargo, Lookup>
```

## Two ways to keep aggregates

An [adapter](28-adapters.md) written for the repository keeps aggregates its own way, such as in table columns.

```croft
// how cargos are kept, written for the repository
adapter PostgresCargos for Cargos {
  fn find(id) = native pg_find_cargo(id)
  fn awaiting_customs() = native pg_cargos_awaiting_customs()
  fn save(cargo) = native pg_save_cargo(cargo)
  fn remove(id) = native pg_remove_cargo(id)
}
```

Or croft.toml can bind the repository to an adapter for the built-in Storage port. Storage keeps the bytes the compiler makes from each aggregate, under a key such as `voyag12`.

```croft
port Storage {
  fn load(key: String where Length(1, 8)): Result<Option<Bytes>, StorageError>
  fn save(key: String where Length(1, 8), data: Bytes): Result<Unit, StorageError>
  fn remove(key: String where Length(1, 8)): Result<Unit, StorageError>
}
```

The Storage adapter can be MemoryStorage, which is the default, FileStorage, or one of the program's own.

```croft
// where the bytes live
adapter RedisStorage for Storage {
  fn load(key) = native redis_get(key)
  fn save(key, data) = native redis_set(key, data)
  fn remove(key) = native redis_del(key)
}
```

## Keys

A key is the repository's name in lower case, cut short to leave room for the identity's digits, then the identity. VoyageId is `Range(1, 999)`, so three digits leave room for `voyag`, and voyage 12 is kept under `voyag12`. An identity with no `Range` gets room for five digits.

Two repositories kept through the same Storage adapter can't have keys that start the same, or one would save over the other's aggregates. `croft check` says so for each target that keeps both in one adapter, and you rename one of them:

```croft
repository Voyages for Voyage
repository VoyagePlans for Plan
// error: `Voyages` and `VoyagePlans` both keep their aggregates under keys
// that start `voyag` on target `desktop`, so each would overwrite the
// other's: rename one so their first 5 letters differ
```

A key never holds more than 8 characters. An identity too long for the room left, such as cargo 123456 when CargoId has no `Range`, stops the program, whatever its `checks` setting, rather than cutting the key short:

```croft
identity CargoId for Cargo: Int
// Cargos.save of cargo 123456 stops with: a key for `Cargos` is longer
// than 8 characters: give `CargoId` a `Range` with fewer digits
```

## What Storage can provide

Storage can only provide operations of three shapes:

- find by identity, giving back an Option or failing with the aggregate's NotFound error
- save the aggregate
- remove by identity

A repository with any other operation needs an adapter of its own, and `croft check` says so for each target that binds it to Storage.

## What it can keep

A repository keeps every field of its aggregate, and everything inside them: lists, maps, options, values, entities, enums and errors. Two kinds of field can't be kept. A `Float` would come back changed, so use a `Decimal` instead. A `Result` can't be saved at all, so keep the value in an `Option`, or the error in a field of its own. `croft check` points at the field, even when the `Float` or `Result` sits inside one of its values.

```croft
aggregate Voyage {
  id: VoyageId
  fuel: Float
}

repository Voyages for Voyage
// error: repository `Voyages` saves `Voyage`, so its field `fuel` can't hold
// a `Float`; use a `Decimal` instead, such as `Decimal<2>`
```

## Reading back

Storage keeps bytes from outside the program, which can be damaged or changed. So finding an aggregate checks everything it reads back:

- each number fits its field and its `Range`
- each enum tag names a variant
- each `Bool` and option is true or false
- no map key or set item is kept twice
- every field constraint and invariant holds

Anything else gives back `StorageDamaged`, on every target, whatever its `checks` setting.

## Choosing in croft.toml

Each target in the [project file](30-project-file.md) picks how each repository is kept. FileStorage saves through the Files port, so a target that uses it also needs an adapter for Files.

```toml
[target.spectrum_48k.adapters]
Files = "DivmmcFiles"
Voyages = "FileStorage"    # voyag12.dat for voyage 12

[target.server.adapters]
Voyages = "MemoryStorage"
Cargos = "PostgresCargos"  # Storage has no awaiting_customs, so Cargos needs its own adapter
```
