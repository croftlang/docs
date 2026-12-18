# Packages

A package is a Croft project whose contexts another program uses. There's nothing special to write: every project with a croft.toml can be one. There's no registry to sign up to either. A package lives in a git repository, and a program names that repository and a version in its croft.toml.

This chapter makes a small package called `tariffs`, which works out the duty owed on goods, and uses it from a `shipping` program.

## Writing a package

`tariffs` has a croft.toml and two contexts:

```
tariffs/
  croft.toml
  customs.croft
  rates.croft
```

```toml
[package]
name = "tariffs"
version = "0.1.0"
```

```croft
context Rates {
  export { percent_for }

  // The duty on goods, as a percentage of what they're worth.
  fn percent_for(kilos: Int): Int = 2 + kilos / 1000
}
```

```croft
context Customs {
  export { duty }

  import { percent_for } from Rates

  // The duty owed on goods worth `worth` pence that weigh `kilos`.
  fn duty(worth: Int, kilos: Int): Int = worth * percent_for(kilos) / 100
}
```

What a context exports is the package's public face. Anything a context doesn't export stays inside the package, so the package can change it without breaking the programs that use it.

A package's files name its own contexts plainly, as `Customs` imports from `Rates` here.

A package can have a `domain` and targets of its own, to run it or test it by itself. A program that uses the package never reads them.

## Using it from a folder

While you're writing a package, the quickest way to try it is from a folder on the same machine. List it in the program's `[dependencies]` with its `path`:

```toml
[package]
name = "shipping"
version = "0.1.0"

[dependencies]
tariffs = { path = "../tariffs" }

[target.desktop]
```

The name on the left has to be the `name` in the package's own croft.toml. A `path` that doesn't start with `/` is read from the program's folder.

The program imports a package's contexts with the package's name in front, in PascalCase, so `tariffs` gives `Tariffs.Customs`. A package called `sea-tariffs` would give `SeaTariffs.Customs`. The name in front means two packages can each have a context called `Customs`.

```croft
context Billing {
  export { Invoicing }

  import { duty } from Tariffs.Customs

  service Invoicing {
    export { print_duty }

    fn print_duty() {
      calls { Console }
    } = {
      let owed = duty(20000, 1500)

      Console.print("Duty: {owed}")
    }
  }
}

domain Logistics {
  contexts {
    Billing uses Tariffs.Customs
  }

  import { Invoicing } from Billing
} = {
  Invoicing.print_duty()
}
```

```sh
$ croft run
Duty: 600
```

The package's context goes in the [domain's](29-domain.md) context map like any other, since using it means depending on someone else's model. Only the contexts the program uses go in the map. How `Tariffs.Customs` gets its rates is the package's business, so `Tariffs.Rates` stays out.

Croft only reads the package contexts the program reaches: the ones it imports from or names in full, the ones holding an adapter its croft.toml binds, and whatever those use in turn.

A context of the program can't be called `Tariffs`, or `Std`, because a name like `Tariffs.Customs` would then mean two things.

## Publishing it

To publish version 0.1.0, put the package in a git repository and push a tag called `v0.1.0`:

```sh
git tag v0.1.0
git push origin v0.1.0
```

The `version` in the package's croft.toml must say `0.1.0` too. Croft checks, so a tag can't point at a different version by mistake.

A version is three whole numbers, such as `0.1.0`. Bump the last one for a fix, the middle one for something new, and the first one for a change that breaks the programs using it. Before 1.0.0, the middle number is the one that says a change breaks things.

## Adding it from git

`croft add` adds the newest version a repository has tagged:

```sh
$ croft add https://github.com/croftlang/tariffs
Added tariffs 0.1.0 from https://github.com/croftlang/tariffs
tariffs is all Croft. It has no native C.
```

It writes the package into `[dependencies]` with its address and version:

```toml
[dependencies]
tariffs = { git = "https://github.com/croftlang/tariffs", version = "0.1.0" }
```

You can write that line by hand instead. `croft check`, `croft compile`, `croft run` and `croft size` fetch any package that's missing before they start.

Croft fetches with the git already on your machine, so a private repository works with the login you already use for it. It only fetches from `https://` and `ssh://` addresses, or ones written like `git@github.com:croftlang/tariffs.git`. Fetching never runs anything from the package: there are no install scripts, and git submodules aren't fetched.

Fetched packages go in a cache that every project on the machine shares, in `.croft/packages` in your home folder. Set `CROFT_PACKAGES` to keep them somewhere else. Once a package is in the cache, builds need no network.

The editor never fetches. When a package is missing, it asks you to run `croft check`.

## croft.lock

The first time Croft fetches a package, it writes down the commit the tag pointed at and a hash of the package's files, in `croft.lock` beside croft.toml:

```toml
[[package]]
name = "tariffs"
git = "https://github.com/croftlang/tariffs"
version = "0.1.0"
commit = "a1e0de3982d877e7c0b7debfc2330ac06f510e37"
hash = "sha256:1d39e5da822178754692510df1298545f975f41e6ea2dbd2aada73e8f2a1701f"
```

Croft writes this file, so you don't edit it, but do commit it with the project. Every machine then builds the program from exactly the same files. If someone moves the tag to another commit later, Croft won't use it:

```
error: the tag `v0.1.0` of package `tariffs` has moved since croft.lock was written: it was at a1e0de3982d8 and is now at 95ab286848d4, so Croft won't use it. If you trust the new commit, take `tariffs` out of croft.lock
```

The hash is worked out from the files as git stores them, so Windows line endings don't change it.

A package used by `path` isn't locked, since it's on your machine.

## Which version a program gets

The `version` in `[dependencies]` is the lowest version the program will take, not the only one. A program uses one version of each package. When it asks for `tariffs` 0.1.0 and another package it uses asks for 0.1.1, both get 0.1.1, even if 0.1.5 is out.

So a new release never changes a build by itself. The version only moves when someone asks for it, in croft.toml or with `croft update`.

The versions asked for must be compatible: the same first number, such as 1.2.0 and 1.9.0, or before 1.0.0, the same first two, such as 0.1.0 and 0.1.1. Versions that aren't compatible stop the build, naming who asked for each:

```
error: `shipping` needs tariffs 0.1.1 but `ledger` needs 0.2.0: these versions aren't compatible
```

## croft update

`croft update` moves every package fetched with git to the newest compatible version its repository has tagged. `croft update tariffs` moves just that one. Run it in the program's folder:

```sh
$ croft update
Updated tariffs 0.1.0 to 0.1.1
tariffs 0.2.0 is out too, but it isn't compatible with 0.1.1. To move to it, change its version in croft.toml.
```

A package the program lists has its `version` changed in croft.toml. One the program only reaches through another package moves in croft.lock instead, which counts as asking for that version too.

`croft update` never moves to a version that isn't compatible, because that version can break the program. Change the version in croft.toml yourself when you're ready for it. If the new versions don't build, `croft update` puts croft.toml and croft.lock back as they were.

## Packages that use packages

A package can use packages of its own, listed in its own `[dependencies]`. Here `ledger` uses `tariffs`:

```toml
[package]
name = "ledger"
version = "0.1.0"

[dependencies]
tariffs = { git = "https://github.com/croftlang/tariffs", version = "0.1.1" }
```

A program that uses `ledger` gets `tariffs` too, but it can't import from `tariffs` unless its own croft.toml lists it. Otherwise dropping `tariffs` from `ledger` would break the program:

```
./logistics.croft:4:24: error: `Tariffs.Customs` is in a package that this project's croft.toml doesn't list in [dependencies]. Add it there to use it
  |
4 |   import { duty } from Tariffs.Customs
  |                        ^
```

A package fetched with git can't name its own packages by `path`, since nobody else has that folder.

## Working on a package and a program together

A `path` in the program's croft.toml stands in for every copy of that package, including the ones other packages fetch with git. To change `tariffs` and try it in `shipping` straight away, point `shipping` at your checkout:

```toml
[dependencies]
tariffs = { path = "../tariffs" }
ledger = { git = "https://github.com/croftlang/ledger", version = "0.1.0" }
```

`ledger` now uses `../tariffs` too. When you're done, publish a new version of `tariffs` and put the `git` line back.

## Examples in a package

A package can keep example programs in its own folder. Give each example a folder with a croft.toml of its own, and croft reads it as a project of its own:

```
tariffs/
  croft.toml
  customs.croft
  rates.croft
  examples/
    invoice/
      croft.toml
      invoice.croft
```

The example's croft.toml uses the package by its folder, two levels up:

```toml
[package]
name = "invoice"

[dependencies]
tariffs = { path = "../.." }

[target.desktop]
```

`croft run` in `examples/invoice` builds the example with the package's contexts in it. `croft check` and `croft fmt` in `tariffs` leave the example's files out, so the package never reads them as its own. The editor does the same, and checks a file in `examples/invoice` with the example's program.

## Packages with native C

Croft code can only reach the outside world through [ports](25-ports.md), and the program picks the adapter for each one. Native C can do anything. A package can carry native C for an adapter, with an [`[adapter]` table](30-project-file.md#c-for-one-adapter) in its croft.toml:

```toml
[package]
name = "postgres"
version = "0.1.0"

[adapter.PostgresVoyages]
native = ["c/voyages.c", "c/voyages.h"]
libraries = ["pq"]
```

A target only compiles that C, and links libpq, when it binds `PostgresVoyages`. The same program can use the package on the desktop and bind a different adapter on the ZX Spectrum, which never sees libpq.

Croft copies the package's C files beside the program's generated C with the package's name in front, so `c/voyages.c` becomes `postgres_voyages.c`. They get those names in a program that uses the package and in the package's own targets alike, so `voyages.c` includes its header as `#include "postgres_voyages.h"`, and builds both ways.

A package that works on several machines can keep one adapter, and give it C for each machine in a table of its own:

```toml
[package]
name = "displays"
version = "0.1.0"

[adapter.NativeDisplay]
native = ["c/display.c", "c/display.h"]

[adapter.NativeDisplay.spectrum]
native = ["c/spectrum.c"]

[adapter.NativeDisplay.desktop]
native = ["c/desktop.c"]
libraries = ["SDL2"]
```

Every target that binds `NativeDisplay` builds `c/display.c`, and adds the C for its machine. The program's target says which machine that is:

```toml
[target.spectrum_48k]
machine = "spectrum"
cc = "zcc +zx -compiler=sdcc"

[target.spectrum_48k.adapters]
Display = "NativeDisplay"
```

`croft check` reports a target that binds `NativeDisplay` without a `machine`, or with one the adapter has no C for. See [C for each machine](30-project-file.md#c-for-each-machine).

`croft add` says when a package, or any package it uses, has native C, and which C libraries it links:

```
postgres has native C for these adapters: `PostgresVoyages`, linking pq. Native C can do anything the program can, so read it before you bind one.
```

Croft never downloads or builds C libraries. They have to be installed on the machine already, from apt, Homebrew or similar. Native function names are shared by the whole program, so put the package's name at the front of yours, as in `postgres_voyages_load`.

## Strings and bytes in a package

A `String` or `Bytes` with no `Length` of its own takes its room from the target's `strings_length` or `bytes_length` (see [Room for bytes and strings](30-project-file.md#room-for-bytes-and-strings)). In a package, that means the room depends on the program using it, so the same value keeps 32 characters in one program and 24 in another.

So when a package exports a value with a string in it, give that string a `Length` of its own, and it keeps the same room in every program:

```croft
context Customs {
  export { Tariff }

  value Tariff {
    code: String where Length(0, 10)
    percent: Int
  }
}
```

## The playground

The playground in the browser can't run git, so programs there can't use packages yet.
