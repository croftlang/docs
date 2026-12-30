# Packages

A package lets you share modules between programs. You don't need to write anything special to make one: every project with a croft.toml can be a package. There's no registry to sign up to either. A package lives in a git repository, and your program lists that repository and a version in its croft.toml.

## Writing a package

Here's a small package called `tariffs`, which works out the duty owed on goods. It has a croft.toml and two modules, `customs` and `rates`:

```toml
[package]
name = "tariffs"
version = "0.1.0"
```

```croft
module customs

import { percent_for } from rates

// The duty owed on goods worth `worth` pence that weigh `kilos`.
@export
fn duty(worth: Int, kilos: Int): Int {
  worth * percent_for(kilos) / 100
}
```

What a module exports is the package's public API. Anything it doesn't export stays inside the package, so you can change it without breaking the programs that use it. Inside the package, modules import each other by their plain names, as `customs` imports from `rates` here.

## Using it from a folder

While you're writing a package, the quickest way to try it is from a folder on the same machine. Add it to the program's `[dependencies]` with a `path`:

```toml
[package]
name = "shipping"
version = "0.1.0"

[dependencies]
tariffs = { path = "../tariffs" }

[target.desktop]
```

The name on the left has to match the `name` in the package's own croft.toml. Your program imports the package's modules with the package's name in front, so `tariffs`'s `customs` module is `tariffs.customs`. It works a bit like a namespace:

```croft
import { print } from std.console
import { duty } from tariffs.customs

fn main() {
  let owed = duty(20000, 1500)

  print("Duty: {owed}")
}
```

```sh
$ croft run
Duty: 600
```

A `path` also replaces every copy of that package that other packages fetch with git, so you can change `tariffs` and try it in `shipping` straight away. You can keep example programs inside a package the same way: give each one a folder such as `examples/invoice` with its own croft.toml and `tariffs = { path = "../.." }`.

## Publishing it

To publish version 0.1.0, put the package in a git repository and push a tag called `v0.1.0`. The `version` in the package's croft.toml has to say `0.1.0` too:

```sh
git tag v0.1.0
git push origin v0.1.0
```

Versions are three whole numbers, as in semantic versioning. Before 1.0.0, it's the middle number that marks a breaking change.

## Adding it from git

`croft add` adds the newest version a repository has tagged:

```sh
$ croft add https://github.com/croftlang/tariffs
Added tariffs 0.1.0 from https://github.com/croftlang/tariffs
tariffs is all Croft. It has no native C.
```

It writes this line into `[dependencies]`, which you can also write by hand:

```toml
tariffs = { git = "https://github.com/croftlang/tariffs", version = "0.1.0" }
```

`croft check`, `croft compile`, `croft run` and `croft size` fetch any missing packages before they start. Croft fetches with the git already on your machine, so a private repository works with the login you already use. Fetching never runs anything from the package.

## croft.lock

The first time Croft fetches a package, it records the commit the tag pointed at and a hash of the package's files in `croft.lock`. If you've used `package-lock.json` or `Cargo.lock`, it does the same job. Don't edit it, but do commit it. If someone later moves the tag to another commit, Croft won't use it:

```
error: the tag `v0.1.1` of package `tariffs` has moved since croft.lock was written: it was at 2caa4b3f9b2b and is now at eee4b475ea46, so Croft won't use it. If you trust the new commit, take `tariffs` out of croft.lock
```

## Which version a program gets

The `version` in `[dependencies]` is the lowest version your program will accept. A program uses one version of each package, so when you ask for `tariffs` 0.1.0 and another package asks for 0.1.1, both get 0.1.1. The versions asked for have to be compatible, or the build stops:

```
error: `shipping` needs tariffs 0.1.1 but `ledger` needs 0.2.0: these versions aren't compatible
```

A new release never changes your build by itself. `croft update` moves every package fetched with git to the newest compatible version, and `croft update tariffs` moves just that one. To move to a version that isn't compatible, change it in croft.toml yourself.

When a package you use has packages of its own, your program gets them too, but it can only import from the ones its own croft.toml lists.

## Packages with ports and native C

A package can declare [ports](16-ports-and-adapters.md) and carry the adapters that fill them. Inside the package, the adapter refers to the port without the package's name, and the path to the C file is read from the adapter's own folder:

```croft
module native_beeper

@adapter(sound.beep, native: "c/beeper.c", libraries: "SDL2")
fn beep(pitch: Int & Range(0, 99)) {
  native beeper_beep(pitch)
}
```

A program that uses `beeper` fills the port in its target's adapters table, with the package's name in front of both sides:

```toml
[target.desktop.adapters]
beeper.sound.beep = "beeper.native_beeper.beep"
```

A target only compiles that C, and links SDL2, when it takes that adapter. `croft add` tells you when a package has native C and which libraries it links. Croft never downloads or builds C libraries, so they have to be installed already.

Croft copies the package's C files next to the program's generated C with the package's name in front, so `c/beeper.c` becomes `beeper_beeper.c`. A file whose name already starts with the package's name and `_` keeps its name, so give your headers that prefix, such as `beeper_sound.h`. Native function names are shared by the whole program, so start those with the package's name too, as in `beeper_beep`. See [Native C and @extern](23-native-c-and-extern.md) for more.

A package's exported constants work the same way: a program's target can set one under `[target.<name>.constants]` with the package's name in front. See [Sizes and Length](18-sizes-and-length.md).

The playground in the browser can't run git, so programs there can't use packages yet.
