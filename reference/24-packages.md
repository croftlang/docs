# Packages

A package is a Croft project whose modules another program uses. There's nothing special to write: every project with a croft.toml can be one. There's no registry to sign up to either. A package lives in a git repository, and a program names that repository and a version in its croft.toml.

This chapter makes a small package called `tariffs`, which works out the duty owed on goods, and uses it from a `shipping` program.

## Writing a package

`tariffs` has a croft.toml and two modules:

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
module rates

// The duty on goods, as a percentage of what they're worth.
@export
fn percent_for(kilos: Int): Int {
  2 + kilos / 1000
}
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

What a module exports is the package's public face. Anything a module doesn't export stays inside the package, so the package can change it without breaking the programs that use it.

A package's files name its own modules plainly, as `customs` imports from `rates` here, and import its root module by the package's name.

A package can have targets of its own, to run it or test it by itself. A program that uses the package never reads them.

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

The program imports a package's root module by the package's name, and its other modules with the package's name in front, so `tariffs`'s `customs` is `tariffs.customs`. The name in front means two packages can each have a module called `customs`:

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

Croft only reads the package modules the program reaches: the ones it imports from or names in full, the ones holding an adapter its croft.toml names, and whatever those use in turn. A module of the program can't have the package's name, since a name like `tariffs.customs` would then mean two things:

```
error: a module can't be called `tariffs`, because the program uses a package by that name
```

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
[package]
name = "shipping"
version = "0.1.0"

[dependencies]
tariffs = { git = "https://github.com/croftlang/tariffs", version = "0.1.0" }

[target.desktop]
```

You can write that line by hand instead. `croft check`, `croft compile`, `croft run` and `croft size` fetch any package that's missing before they start.

Croft fetches with the git already on your machine, so a private repository works with the login you already use for it. It only fetches from `https://` and `ssh://` addresses, or ones written like `git@github.com:croftlang/tariffs.git`. Fetching never runs anything from the package: there are no install scripts, and git submodules aren't fetched.

Fetched packages go in a cache that every project on the machine shares, in `.croft/packages` in your home folder. Set `CROFT_PACKAGES` to keep them somewhere else. Once a package is in the cache, builds need no network.

The editor never fetches. When a package is missing, it asks you to run `croft check`.

## croft.lock

The first time Croft fetches a package, it writes down the commit the tag pointed at and a hash of the package's files, in `croft.lock` beside croft.toml:

```toml
# Written by Croft: the commit and files of each package fetched with git.

[[package]]
name = "tariffs"
git = "https://github.com/croftlang/tariffs"
version = "0.1.1"
commit = "2caa4b3f9b2b06b8e575766bc4b6824bdef4f14d"
hash = "sha256:4db27f7991e2b9df5be5a3b492b7c5746910f5003af1d7fbdade21e21b23923f"
```

Croft writes this file, so you don't edit it, but do commit it with the project. Every machine then builds the program from exactly the same files. If someone moves the tag to another commit later, Croft won't use it:

```
error: the tag `v0.1.1` of package `tariffs` has moved since croft.lock was written: it was at 2caa4b3f9b2b and is now at eee4b475ea46, so Croft won't use it. If you trust the new commit, take `tariffs` out of croft.lock
```

The hash is worked out from the files as git stores them, so Windows line endings don't change it. A package used by `path` isn't locked, since it's on your machine.

## Which version a program gets

The `version` in `[dependencies]` is the lowest version the program will take, and it may get a later one. A program uses one version of each package. When it asks for `tariffs` 0.1.0 and another package it uses asks for 0.1.1, both get 0.1.1, even if 0.1.5 is out.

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
error: `tariffs.customs` is in a package that this project's croft.toml doesn't list in [dependencies]. Add it there to use it
```

A package fetched with git can't name its own packages by `path`, since nobody else has that folder.

## Working on a package and a program together

A `path` in the program's croft.toml stands in for every copy of that package, including the ones other packages fetch with git. To change `tariffs` and try it in `shipping` straight away, point `shipping` at your checkout:

```toml
[package]
name = "shipping"
version = "0.1.0"

[dependencies]
tariffs = { path = "../tariffs" }
ledger = { git = "https://github.com/croftlang/ledger", version = "0.1.0" }

[target.desktop]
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

`croft run` in `examples/invoice` builds the example with the package's modules in it. `croft check` and `croft fmt` in `tariffs` leave the example's files out, so the package never reads them as its own. The editor does the same, and checks a file in `examples/invoice` with the example's program.

## Packages with ports and native C

A package can declare ports, as any module can, and carry adapter modules that fill them. A target's adapters table names the package's ports and adapters in full, with the package's name in front. Here `beeper` has a `sound` module with a port, and a `native_beeper` module that fills it with C. Inside the package, the adapter names the port as `sound.beep`, without the package's name, as its modules name each other:

```croft
module sound

@export
@port
fn beep(pitch: Int & Range(0, 99))
```

The adapter names its C in its decorator, and the path is read from the folder of `native_beeper.croft` in the package. So the package's croft.toml needs no line for its C:

```croft
module native_beeper

@adapter(sound.beep, native: "c/beeper.c", libraries: "SDL2")
fn beep(pitch: Int & Range(0, 99)) {
  native beeper_beep(pitch)
}
```

A program that uses `beeper` fills the port with a line under its target's adapters table:

```toml
[target.desktop.adapters]
beeper.sound.beep = "beeper.native_beeper.beep"
```

A target only compiles that C, and links SDL2, when it takes `beeper.native_beeper.beep`. The same program can use the package on the desktop and fill `beeper.sound.beep` from a different adapter on the ZX Spectrum, which never sees SDL2. A package that works on several machines gives each machine's C an adapter of its own, as [C for one machine](23-native-c-and-extern.md#c-for-one-machine) shows.

Croft copies the package's C files beside the program's generated C with the package's name in front, so `c/beeper.c` becomes `beeper_beeper.c`, and two packages can each have a `rates.c`. A file whose name starts with the package's name and `_` already keeps its name. When the package is built with its own targets it's the program, so there its files keep their own names.

Headers are copied the same way, so name the package's own headers with its name in front, such as `c/beeper_sound.h`, which declares the native the adapter calls:

```c
/* The native that beeper's adapter calls. */
#ifndef BEEPER_SOUND_H
#define BEEPER_SOUND_H

void beeper_beep(int pitch);

#endif
```

Then one `#include` finds the header in a program that uses the package and in the package's own build, and `program.c` includes it in both:

```c
#include <SDL.h>
#include "program.h"
#include "beeper_sound.h"
```

A header called `sound.h` would be copied as `beeper_sound.h` into a program that uses the package, so `#include "sound.h"` would only build in the package's own targets.

A package can't give its C in an `[adapter.<module>]` table in its croft.toml any more. A program that uses one written that way gets an error from `croft check`:

```
error: package `beeper` names its C in `[adapter.native_beeper]` in its croft.toml, which Croft doesn't read any more: an adapter names its own C now, as in `@adapter(<module>.<port>, native: ["<file>.c"])` in the package's source, with paths read from the folder of the adapter's file. C for one machine goes on an adapter of its own, which the adapters table of that machine's target takes. Use a version of `beeper` written that way
```

`croft add` says when a package, or any package it uses, has native C, which C libraries it links, and the lines that take its adapters:

```
beeper has native C for these modules of adapters: `native_beeper`, linking SDL2. Native C can do anything the program can, so read it before a target takes an adapter from one. A target takes them with lines such as these under `[target.<name>.adapters]`:
  beeper.sound.beep = "beeper.native_beeper.beep"
```

Croft never downloads or builds C libraries. They have to be installed on the machine already, from apt, Homebrew or similar. Native function names are shared by the whole program, so put the package's name at the front of yours, as in `beeper_beep`.

## Sizes in a package

A package's structs say the `Length` of every string, `Bytes`, list, map or set their fields hold, as any program's do, so a value keeps the same room in every program that uses it. A constant the package exports can give a program's target a say, as `std.console.TEXT_LENGTH` does: the target sets it under `[target.<name>.constants]` with the package's name in front, such as `"tariffs.customs.MOST_LINES" = 40`. [Sizes and Length](18-sizes-and-length.md) has the rules.

## The playground

The playground in the browser can't run git, so programs there can't use packages yet.
