# Loops

Services and adapters can repeat a block. Domain bodies can't: they iterate with list operations such as `map` and `sum` instead, so they always finish. Nothing can call itself to repeat work either (see [functions](19-functions.md#no-calling-itself)), so a loop or a list method is how Croft does it.

A domain body that tries gets this error:

```croft
// only services and adapters can loop; use a list method such as `map` here
```

## Looping until break

`loop` runs until `break`. In a service's operation, `set` can change the operation's own `let` names, which is how each report hands the voyage to the next.

```croft
// Handles report after report until the radio signs off or a report fails.
fn listen(): Result<Unit, ShippingError> {
  calls { Radio }
} = {
  let voyage_id = FIRST_VOYAGE
  loop {
    if Radio.signed_off() {
      break
    }
    set voyage_id = Reports.apply(voyage_id, Radio.next_report())?
  }
}
```

A loop gives back `Unit`. A `?` inside it leaves the whole operation, not only the loop.

## Reading until a port has nothing left

A port that hands things over one at a time, such as the radio's reports, gives back an `Option`: `Some` with the next one, or `None` once there's nothing left. To read them all, `match` on each one inside the loop and `break` in the `None` arm.

```croft
// Steers by every report the radio has, then stops.
fn follow_reports(): Result<Unit, ShippingError> {
  calls { Radio }
} = {
  loop {
    match Radio.next_report() {
      Some(report) -> steer_by(report)?
      None -> break
    }
  }
}
```

`break` works as a match arm, so there's no need to check `is_none()` first and then match again.

## Counted loops

A counted loop runs once for each value its counter's constraints allow, in order. `Range` includes both ends.

```croft
// runs 24 times: bays 0 to 23
loop (let bay where Range(0, 23)) {
  Console.print("Bay " + bay.to_string())
}
```

## Growing a list in a loop

A `let` list or map that `set` changes must say with a `Length` how many items it can hold, since the program keeps room for that many.

```croft
// room for 200 items, one for each turn of the loop
let squares: List<Int> where Length(0, 200) = []
loop (let n where Range(1, 200)) {
  set squares = squares.add(n * n)
}
```

Without a `Length`, `croft check` reports an error.

```croft
// doesn't compile: `seen` is changed with `set`, so it needs a `Length`
let seen: List<Int> = []
set seen = seen.add(1)
```

`set` with a place changes one item. Written with the list's own name on both sides, it changes the list where it is, so a loop over a long list doesn't copy it each time.

```croft
// adds 1 to each of the 200 squares
loop (let n where Range(0, 199)) {
  set squares = squares.set(n, squares.get(n).unwrap_or(0) + 1)
}
```

The `let` keeps its constraints whatever `set` gives it. A value known when the program is compiled that breaks one is an error, and so is a counted loop known to add more items than the `Length` allows.

```croft
// doesn't compile: this loop runs 200 times and adds to `few` each time
let few: List<Int> where Length(0, 100) = []
loop (let n where Range(1, 200)) {
  set few = few.add(n)
}
```

A value only known while the program runs stops it with a message naming the operation or function, as a parameter's does, such as `Manifests.build: let weights must satisfy Length(0, 200)`. A target with `checks = false` skips that.

A constraint's arguments are worked out once, when the `let` is made. Later `set`s are checked against those values, even if the names in them change.

```croft
let low: Int where Range(0, 99) = Arguments.all().length()
let load: Int where AtLeast(low) = 5
set low = 50
// still checked against the first `low`, so 10 passes when `low` started below 10
set load = 10
```
