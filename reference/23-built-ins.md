# Built-ins

These functions and methods are in every program, with no import. Anything else from the standard library comes from a [standard context](24-standard-contexts.md).

Every method is called with brackets, even one that takes nothing, such as `name.length()`. Only fields are read without them.

## Functions

`Some` wraps a value in an [`Option`](33-options.md). `Some(42)` is an `Option<Int>` with 42 inside.

```croft
Some(container)
```

`None` is an empty `Option`, for when there's nothing to give back.

```croft
None
```

`Ok` is the `Result` of something that worked, with its value inside.

```croft
Ok(voyage)
```

`Err` is the `Result` of something that failed, with the error inside. See [Handling failure](17-handling-failure.md).

```croft
Err(error)
```

`Range` is a [constraint](09-constraints.md) that keeps a number between `low` and `high`, including both ends. You'll mostly write it after `where` on a field or parameter, without the number: `where Range(0, 100)`.

```croft
Range(n, low, high)
```

`Length` does the same for how long a string or list is. Give it one number for an exact length, like `Length(4)`.

```croft
Length(items, low, high)
```

`debug` prints a value to the error output and hands it back, so you can wrap it around any expression. There's more in [Looking at a value](#looking-at-a-value).

```croft
debug(weight_kg)
```

`debug_stop` prints the value the same way, then stops the program with exit code 1.

```croft
debug_stop(weight_kg)
```

## Looking at a value

`debug(value)` writes a value to the error output and gives it back, so it can go around any expression without changing what the program does. It works in any body: a function, a service, a command, a translation or the domain.

```croft
fn doubled(mg: Int): Int = debug(mg * 2) + 1

let given = debug([dose, stronger, other])
```

Each value is written after its file, line and expression, as it would be written in Croft. One that doesn't fit in 80 characters puts each part on a line of its own.

```
ward.croft:31: mg * 2 = 40
ward.croft:58: [dose, stronger, other] = [
    Dose { mg: 250, name: "aspirin", given: true, checked: false },
    Dose { mg: 500, name: "aspirin", given: true, checked: false },
    Dose { mg: 250, name: "ibuprofen", given: true, checked: false }
]
```

`debug_stop(value)` writes the value the same way, then stops the program with exit code 1.

When the compiler works out a value to check a [constraint](09-constraints.md), `debug` gives back what it's given and writes nothing. A target with [`debug = false`](30-project-file.md#debugging) can't be built while the program calls either one. A function of the program's own named `debug` is called instead of the built-in.

## Strings and numbers

How to write a string, with values in braces or over several lines, is in [Strings](21-body-expressions.md#strings).

`length` gives how many bytes a string has. Text is UTF-8, so a letter outside ASCII counts 2 to 4: `"café".length()` is 5.

```croft
name.length()
```

`is_empty` is `true` when a string has no characters at all.

```croft
name.is_empty()
```

`+` joins two strings into one.

```croft
"Hong " + "Kong" // "Hong Kong"
```

`to_string` writes a whole number out in digits, with a `-` in front if it's below zero.

```croft
count.to_string()
```

`to_float` gives the same number as a `Float`.

```croft
count.to_float()
```

`round` gives the nearest whole number to a `Float`, as an `Int`. A half rounds to the even one, so `2.5` gives 2.

```croft
distance.round()
```

`floor` gives the largest whole number that isn't above a `Float`, so `-2.5` gives -3.

```croft
distance.floor()
```

A whole number past 32 bits is a mistake, as [Numbers](20-numbers.md#float) explains.

`format` writes a number or a string as format codes say, the same codes a string's braces take, which [Formatting](21-body-expressions.md#formatting) lists. It works on `Int`, `Float`, `Decimal` and `String`. `fuel.format(".2")` is `"182.46"`.

```croft
fuel.format(".2")
```

The codes have to be a string written in the call, since the compiler works out how long the text can be from them:

```croft
fuel.format(codes) // error: `format` takes its codes as a string written in the call, such as `format(".2")`, so the compiler can work out how long the text can be.
```

## Lists

`length` gives how many items a list has.

```croft
items.length()
```

`is_empty` is `true` when a list has no items.

```croft
items.is_empty()
```

`first` gives the first item. It's an `Option`, since the list might be empty.

```croft
items.first()
```

`last` gives the last item, as an `Option` for the same reason.

```croft
items.last()
```

`get` gives the item at a place, counting from 0. You get `None` if the place is past the end.

```croft
items.get(0)
```

`contains` tells you whether an item is in the list.

```croft
items.contains(item)
```

`index_of` gives where an item first appears, counting from 0, or `None` if it isn't there.

```croft
items.index_of(item)
```

`add`, `drop`, `take`, `reverse`, `+`, `unique`, `insert` and `set` don't change the list. Each gives back a new one and leaves the old one as it was.

`add` puts an item on the end.

```croft
items.add(item)
```

`drop` leaves out the first few items.

```croft
items.drop(1)
```

`take` keeps only the first few items.

```croft
items.take(3)
```

`reverse` turns the list back to front.

```croft
items.reverse()
```

`+` joins two lists. To put one item at the front, make it a list first: `[first] + rest`.

```croft
items + more
```

`unique` keeps the first of each item, in order.

```croft
items.unique() // [3, 1, 3].unique() is [3, 1]
```

`insert` puts an item at a place from 0 to the list's length, and moves the items from there on one place later.

```croft
items.insert(0, item)
```

A place known to be below 0 is a `croft check` error. So is one at or past the most items the list's `Length` allows: the list would need to be full for the place to be at its end, and then there's no room for one more.

```croft
// error: `insert` needs a place from 0 to the list's length, with room for one more item, so from 0 to 9 with `Length(0, 10)`, found 10
fn add_last(stops: List<Int> where Length(0, 10)): List<Int> = stops.insert(10, 0)
```

One past either end that's only known while the program runs stops it, unless the target sets `checks = false`, when the item goes at the nearest end.

`set` gives a copy with the item at a place changed, counting from 0. Written as `set items = items.set(i, x)`, it changes the list where it is, with no copy.

```croft
items.set(0, item)
```

A place known to be below 0, past the end of a list whose length is known, or at or past the most items the list's `Length` allows, is a `croft check` error, through calls to functions as well. The place can be known from constants, arithmetic, or a name with a `Range`, such as a loop's counter, and it counts only when none of the values it can be is in reach.

```croft
fn reroute(stops: List<Int> where Length(0, 10), at: Int): List<Int> = stops.set(at, 0)

// error: `reroute(..., 10)` works out `stops.set(10, 0)`, where `set` needs a place from 0 to one less than the list's length, so from 0 to 9 with `Length(0, 10)`, found 10
fn last_stop(stops: List<Int> where Length(0, 10)): List<Int> = reroute(stops, 10)
```

`get` at such a place is fine: it gives `None`. A place that's only known while the program runs stops `set` when it's out of reach, unless the target sets `checks = false`, when the list stays as it was.

Methods that take a lambda call it with each item in turn.

`filter` keeps the items the lambda says `true` to, in order.

```croft
items.filter(i -> i.ready)
```

`map` changes each item into something else, and gives back a list of the results.

```croft
items.map(i -> i.name)
```

`find` gives the first item the lambda says `true` to, or `None` if there isn't one.

```croft
items.find(i -> i.ready)
```

`all` is `true` when the lambda says `true` to every item. An empty list counts as `true`.

```croft
items.all(i -> i.ready)
```

`any` is `true` when the lambda says `true` to at least one item. An empty list counts as `false`.

```croft
items.any(i -> i.ready)
```

`count` is how many items the lambda says `true` to.

```croft
items.count(i -> i.ready)
```

`sum` adds up the whole number the lambda gives for each item.

```croft
items.sum(i -> i.weight)
```

`min_by` gives the item with the smallest number from the lambda, or `None` if the list is empty.

```croft
items.min_by(i -> i.cost)
```

`max_by` gives the item with the largest number, and `None` for an empty list too.

```croft
items.max_by(i -> i.cost)
```

`fold` builds a total from each item in turn. Its lambda takes two parameters, the total so far and the item, and gives back the next total. The total starts as the first argument.

```croft
items.fold(0, (total, i) -> total + i.weight)
```

`split` cuts a list into groups at each item its lambda gives back `true` for, and drops those items. Every group is kept, empty ones too, so a list with nothing to split at comes back whole, as one group.

```croft
words.split(w -> w == "and") // ["pack", "and", "ship"] gives [["pack"], ["ship"]]
```

Each group has room for the whole list, so splitting a list of 16 items keeps 17 lists of 16. More groups than the list of them has room for stops the program, unless the target sets `checks = false`, when the groups that fit are kept.

## Sorting

`sort` puts numbers in order by size, and strings byte by byte.

```croft
prices.sort()
```

`sort_by` puts items in order of the whole number the lambda gives for each one. Items with the same number stay in the order they were in.

```croft
items.sort_by(i -> i.cost)
```

## Lists of entities

A list of [entities](10-aggregates-and-entities.md) can also be looked up, replaced and removed by identity.

`get` gives the entity with that identity. Check with `contains` first, because a missing one comes back with every field set to zero or empty.

```croft
lines.get(line_id)
```

`contains` tells you whether the entity with that identity is in the list.

```croft
lines.contains(line_id)
```

`replace` swaps out the entity that has the same identity as the one you pass in.

```croft
lines.replace(line)
```

A list of entities has no `set`, since an entity is found by its identity. Change one with `replace` instead.

`remove` gives back the list without the entity with that identity.

```croft
lines.remove(line_id)
```

## Options

What an option is for, and when to use each of these, is in [Options](33-options.md).

`is_some` is `true` when the option holds a value.

```croft
found.is_some()
```

`is_none` is `true` when it's `None`.

```croft
found.is_none()
```

`map` changes the value inside, if there is one. `None` stays `None`.

```croft
found.map(e -> e.id)
```

`unwrap_or` gives the value, or the fallback you pass in when it's `None`.

```croft
found.unwrap_or(0)
```

## Results

`is_ok` is `true` when it worked.

```croft
loaded.is_ok()
```

`is_err` is `true` when it failed.

```croft
loaded.is_err()
```

`map` changes the value if it worked. A failure is passed on as it is.

```croft
loaded.map(r -> r.name)
```

`map_err` swaps the error for a different one if it failed. A success is passed on as it is.

```croft
loaded.map_err(e -> ShippingError.Unavailable)
```

`unwrap_or` gives the value, or the fallback you pass in when it failed.

```croft
loaded.unwrap_or(fallback)
```
