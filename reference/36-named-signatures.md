# Named signatures

Every [function](19-functions.md) has a signature: its parameters and what it gives back. A named signature gives one a name of its own, so a function can take another function as a parameter, and a field or a list can hold one. A port charges for each container by weight, and each port works it out its own way:

```croft
// How much a port charges for one container, in pounds.
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

fn flat_charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int = 40
fn by_weight(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int = weight_kg / 100

fn charge_for(weight_kg: Int where Range(0, MAX_WEIGHT_KG), charge: Charge): Int = charge(weight_kg)

fn oban_charge(): Int = charge_for(2000, flat_charge)
fn stornoway_charge(): Int = charge_for(2000, by_weight)
```

A named signature has no body. It's a type, written like any other, so `charge_for` takes a `Charge` the way it takes an `Int`. Inside `charge_for`, the parameter is called like a function, with its name in front of the brackets. Each caller passes the function it wants by writing its name without brackets.

## What fits

A function fits a named signature when its parameters have the same types, with the same constraints, in the same order, and it gives back the same type. Its parameters can have other names. Both `flat_charge` and `by_weight` fit `Charge`.

One that doesn't fit stops the program from compiling, and the message says which part is different:

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

fn any_weight(weight_kg: Int): Int = 40

fn charge_for(weight_kg: Int where Range(0, MAX_WEIGHT_KG), charge: Charge): Int = charge(weight_kg)

// error: `any_weight` doesn't fit `Charge`: its parameter `weight_kg` is `Int`, and a `Charge`'s `weight_kg` is `Int where Range(0, MAX_WEIGHT_KG)`
fn oban_charge(): Int = charge_for(2000, any_weight)
```

The constraints have to match because a call through a `Charge` passes its arguments the way `Charge` describes them. A `Range` decides how many bytes a number takes, and a `Length` decides how much room a string gets.

A function's name on its own, with nowhere a named signature is expected, is still a mistake: "`flat_charge` is a function, so it's called, as in `flat_charge(...)`".

## Lambdas

A [lambda](21-body-expressions.md) can be passed where a named signature is expected, too, so a function that's only needed once doesn't need a name:

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

fn charge_for(weight_kg: Int where Range(0, MAX_WEIGHT_KG), charge: Charge): Int = charge(weight_kg)

fn eigg_charge(): Int = charge_for(2000, weight_kg -> weight_kg / 50)
```

The compiler writes it as a function of its own.

## Closures

A lambda can read names from around it. It's then a closure: it keeps a copy of each name it reads, made when the lambda is, and the copy goes wherever the value goes:

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

fn charge_for(weight_kg: Int where Range(0, MAX_WEIGHT_KG), charge: Charge): Int = charge(weight_kg)

fn charge_with_rate(weight_kg: Int where Range(0, MAX_WEIGHT_KG), rate: Int where Range(0, 10)): Int =
  charge_for(weight_kg, kg -> kg * rate)
```

Since the copy goes with the value, a function can also make a closure and give it back. Here `charge_at` gives back a `Charge` that keeps a copy of `rate`, and `heavy_charge` calls it later:

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

fn charge_at(rate: Int where Range(0, 10)): Charge = weight_kg -> weight_kg * rate

fn heavy_charge(): Int = {
  let heavy = charge_at(3)
  heavy(200)
}
```

Croft's values never change in place, so the copy reads as the original would. A name that a `set` changes can't be read, since the copy could be out of date:

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

service Tariffs {
  fn quote(): Int = {
    let rate = 2
    set rate = 3
    // error: this lambda reads `rate`, which a `set` changes, so the copy it keeps could be out of date: give it a `let` of the value it needs
    let charge: Charge = weight_kg -> weight_kg * rate
    charge(100)
  }
}
```

A closure can't keep a `Next`, a port, a repository or a channel, only values. It can keep a value of another named signature and call it, but not one of its own, since a `Charge` would then have to hold a `Charge`.

The copies take room. A named signature that has a closure anywhere in the program keeps room in every value of it for the largest closure's copies, and `croft size` shows how much. A named signature with no closures is still only a pointer.

## Fields

A field can hold a function too, and it's called the same way as a parameter. Here each port keeps its own way of charging:

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

value Harbour {
  name: String
  charge: Charge
}

fn flat_charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int = 40

const HARBOURS: List<Harbour> where Length(0, 2) = [
  Harbour { name: "Oban", charge: flat_charge },
  Harbour { name: "Stornoway", charge: weight_kg -> weight_kg / 50 },
]

fn landing_charge(harbour: Harbour, weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int =
  harbour.charge(weight_kg)
```

## Where one can be held

Parameters, `let`s, lists, options, constants, values and enum variants can hold a function. Anything that's saved, compared or sent somewhere else can't:

- An aggregate, an entity, an event or an error can't have a field that holds one, even inside a value.
- `==` and `!=` can't compare one.
- A map's key and a set's item can't hold one.
- A [channel](34-tasks-and-channels.md) can't carry one.

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

// error: can't compare values of `Charge`: a function can't be compared
fn same_charge(first: Charge, second: Charge): Bool = first == second
```

A generic function can't be held yet, and a named signature can't have type parameters of its own yet.

## Named signatures in services

Where a named signature is written decides what it holds, as it does for `fn`. One written in a context, outside any service, is pure: it holds functions and lambdas, which can't call [ports](25-ports.md) or [services](27-services.md), and anything can call through it.

One written in a service is for operations. It's named like them, `Bridge.Report`, and the service's `export` lists it for other contexts to use. It calls the ports its service calls, or fewer, listed in a contract block of its own, as an operation's are:

```croft
service Bridge {
  export { Report, send }
  calls { Radio }

  // Holds operations, and calls `Radio` at most.
  signature Report(position: Position): Unit {
    calls { Radio }
  }

  fn send(report: Report, position: Position) = report(position)
}
```

It holds operations of any service, plain functions, and lambdas. An operation of the same service fits when it calls no port the signature doesn't list. An operation of another service fits whatever it calls, since calling another service never adds its ports to yours. That's what lets shared code, such as a web framework's `Handler`, hold an application's own operations without knowing the ports they use. A lambda given as one is checked as an operation that calls the signature's ports, so it can call services too.

Only a service operation or the [domain](29-domain.md) can call through one, as only they can call services. A function that takes a `Next` whose end is written in a service has to be an operation for the same reason.

A named signature outside a service can't list ports:

```croft
// error: `Report` is written outside a service, so it's pure and can't call ports: write it in the service whose ports it calls
signature Report(position: Position): Unit {
  calls { Radio }
}
```

Inside a [task](34-tasks-and-channels.md), a call through a named signature written in a service runs the operation it holds to its end without pausing, for now. A task pauses before each port call, and a call through a value doesn't say which operation it'll pause in, so the other tasks wait while it runs. A later version will let it pause, with nothing in the program to change.

## No calling itself

The rule from [Functions](19-functions.md) still holds: a call can't come back round to where it started. A call through a value counts as a call to every function the value can hold there. The compiler follows where values come from: a function named, a lambda, a constant, a list, a field of a value, or what each caller passes to a parameter. A function called through a parameter counts as run by the caller that passed it:

```croft
signature Charge(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int

fn apply_charge(charge: Charge, weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int = charge(weight_kg)

// error: function `doubled` may call itself, through a function it passes on that calls what it's given, so the stack it needs has no known size, and every program's stack needs one; use a loop instead
fn doubled(weight_kg: Int where Range(0, MAX_WEIGHT_KG)): Int = apply_charge(doubled, weight_kg) * 2
```

When it can't tell where a value came from, such as what another function gives back, it counts every function given as that named signature anywhere in the program.

## Chains

A named signature whose last parameter is a `Next` runs as a chain. The `Next` names the named signature that ends the chain, and the chain's own named signature takes what its end takes, then the `Next`, and gives back the same. Each function in the chain can give back an answer itself, or call `next` to run the rest of the chain and get back what the rest gives. It can change the arguments before it hands them on, and change the answer before it gives it back:

```croft
value Delivery {
  weight_kg: Int where Range(0, MAX_WEIGHT_KG)
  island: String where Length(1, 32)
}

signature Price(delivery: Delivery): Int
signature Pricing(delivery: Delivery, next: Next<Price>): Int

// Nothing heavier than the ferry takes goes to Eigg.
fn eigg_limit(delivery: Delivery, next: Next<Price>): Int = {
  if delivery.island == "Eigg" && delivery.weight_kg > 500 {
    0
  }
  next(delivery)
}

// Winter fares are half as much again.
fn winter(delivery: Delivery, next: Next<Price>): Int = next(delivery) * 3 / 2

fn by_weight(delivery: Delivery): Int = delivery.weight_kg * 2

const PRICING: List<Pricing> where Length(0, 4) = [eigg_limit, winter]

fn price(delivery: Delivery): Int = PRICING.run(delivery, by_weight)
```

A list of a chain's named signature runs with `run`, as `price` does. It's given the arguments and a value of the chain's end, here a `Price`, which runs once every function in the list has called `next`. An empty list runs only the end.

Calling `next` takes what the end takes and gives back what it does, so any function can take a `Next<Price>` as its last parameter, whatever else it takes, and run the rest of a chain it's passed:

```croft
value Delivery {
  weight_kg: Int where Range(0, MAX_WEIGHT_KG)
  island: String where Length(1, 32)
}

signature Price(delivery: Delivery): Int

fn island_limit(island: String, delivery: Delivery, next: Next<Price>): Int = {
  if delivery.island == island && delivery.weight_kg > 500 {
    0
  }
  next(delivery)
}

fn rum_limit(delivery: Delivery, next: Next<Price>): Int = island_limit("Rum", delivery, next)
```

A `Next` can only be called, or passed on as the last argument to a function that takes a `Next` with the same end. It can't be kept in a `let`, a field or a list, since it's only valid while its chain is running.

A chain calls back into the functions it runs, but never deeper than its list is long, so the rule against calls that come back round doesn't apply to `next`. The stack a chain needs is counted from the longest list it can run, or from its list's `Length` when the compiler can't tell which lists it's given. A function that runs its own list again still can't, as that would come back round.

A chain's named signature written in a service holds operations, and so do its `Next` and its end.

## In C

A named signature becomes a C function pointer type, and every function that fits it is written with exactly that C type, so one call works for all of them. A lambda becomes a function of its own. A value of `Charge` takes as many bytes as a pointer on the target: two on the ZX Spectrum.

When a named signature has closures, its values are a struct of the function and a union with room for each closure's copies, and each function takes a pointer to the copies first. A named function given as one is called through a small function that takes the copies and passes the rest on.

A `Next` is passed as a pointer to a small `croft_next`: the list, how far along it the chain is, and the end. Calling `next` goes through one C function for each shape of chain, which calls the next function in the list, or the end, with the arguments as they came, so nothing is copied as it goes down the chain.
