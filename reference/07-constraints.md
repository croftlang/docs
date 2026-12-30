# Constraints

A constraint is a rule a value has to keep, such as "between 0 and 9" or "an even number". You attach it to a type with `&`, and the compiler checks every value of that type against it. When the compiler can work a value out, a broken rule is an error from `croft check`. Otherwise the program checks it while it runs.

If you've written validation rules for a form or an API request, constraints do a similar job. The difference is that they're part of the type, so the check happens wherever a value of that type is made and you can't forget to call it.

## Attaching a constraint

You can put a constraint anywhere a type is written: on a field, a parameter, a result, a `let`, a constant or a loop counter.

```croft
struct Position {
  column: Int & Range(0, LAST_COLUMN)
  row: Int & Range(0, LAST_ROW)
}
```

Now a `Position` can never be off the grid. If you make one at column 12 on a grid ten cells across, `croft check` tells you:

```
error: `Position` is given `12` for `column`, which breaks `Range(0, LAST_COLUMN)`
```

You can chain several constraints with more `&`s, as in `Int & Range(0, 98) & Even`, and the value has to keep all of them. A constraint inside a type's angle brackets applies to every item of a list, key or value of a map, or the value inside an option, as in `List<Position & OnGrid> & Length(1, MOST_CELLS)`.

## Range and Length

Two constraints are built in. `Range(low, high)` limits a number, with both ends included. `Length(low, high)` limits how many items a list holds or how many bytes a string holds, and `Length(4)` means exactly 4.

The compiler also uses both to decide how much memory a value takes. See [Sizes and Length](18-sizes-and-length.md) for more information.

## Declaring a constraint

You can declare your own constraint as a function with `@constraint` above it. Its first parameter is the value being checked, and it returns a `Bool` that's `true` when the value keeps the rule:

```croft
@constraint
fn Even(number: Int): Bool {
  number % 2 == 0
}

fn half(steps: Int & Range(0, 98) & Even): Int {
  steps / 2
}
```

When you use it after `&`, you leave out the first argument, since that's the value it's attached to. Any parameters after the first are settings you pass where you use it, as `Range` takes its low and high.

A constraint's name is written in PascalCase, so it reads like `Range` and `Length` in a type. If you use snake_case, the compiler will give you an error:

```
error: constraint function `at_least` should be written in PascalCase, since it's used in types beside `Range` and `Length`
```

The compiler runs your constraints to check the values it already knows, so a constraint's body has to be pure: it can't be `@io` or call a port.

## Reading other parameters

A parameter's constraints can read the parameters before it. This bar, drawn along a row of the grid, can't run off the end:

```croft
fn bar(column: Int & Range(0, LAST_COLUMN), width: Int & Range(1, COLUMNS - column)): Int {
  column + width
}
```

## When constraints are checked

The compiler works out every value it can while compiling: literals, constants, arithmetic on them, structs and lists made from them, and what a pure function returns for known arguments. Wherever a known value breaks a constraint, it's an error from `croft check`, and your editor shows it as you type.

```croft
fn main() {
  // error: `half` is given `7` for `steps`, which breaks `Even`
  let middle = half(7)
}
```

Some values are only known while the program runs, such as a key the player pressed or a number from a [port](16-ports-and-adapters.md). These are checked when they reach the constraint, and a broken one stops the program with exit code 1 and a message on standard error, such as `half: steps must satisfy Range(0, 98)`. You can't turn this off.

## Failing with an error

A constraint on a parameter can end with `or` and an [error](10-errors.md). Breaking it is then a failure your program expects: the call fails with that error, and the caller [handles it](10-errors.md#handling-a-failure) like any other.

```croft
error OffGrid { column: Int }

fn column_at(column: Int & Range(0, LAST_COLUMN) or OffGrid { column }): Result<Int, OffGrid> {
  Ok(column)
}
```

The error can use the parameter's value, as `OffGrid { column }` does. Only a parameter's constraints can have `or`, since a field, a result, a `let` or a constant has nowhere to fail.

## Invariants

A constraint can also compare the fields of a whole struct. Inside the struct it becomes an [invariant](04-structs.md#invariants), and every struct you make or copy has to keep it.
