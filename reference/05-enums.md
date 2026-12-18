# Enums

An enum is a fixed set of named variants. Use one when a thing can be exactly one of a few known options. An enum can have up to 256 variants, and `croft check` reports one that has more.

## Simple variants

The simplest enum is just a list of names.

```croft
enum Direction { North, East, South, West }
```

## Variants with data

Variants can carry data, and each one can carry different data, or none. A variant's fields are given like arguments, so unlike other fields they have no [starting values](06-values.md#starting-values).

```croft
enum Freight {
  Bulk(tonnes: Int where Range(1, 999))
  Mail
  Boxed(container: ContainerId)
}
```

## Writing a variant

A variant is written with a dot after the enum's name: `Direction.North`, or `Freight.Bulk(tonnes: 20)` for one that carries data.
