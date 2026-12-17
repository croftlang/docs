# Project file

croft.toml sits beside the .croft files, like Cargo.toml in Rust. It holds what is about the build, not the domain, so the domain code never has to mention a particular machine.

## What goes in it

For each target, croft.toml says:

- the [adapter](28-adapters.md) that fills each [port](25-ports.md)
- the C files holding the adapters' native functions
- the [C libraries](#c-libraries) that C calls, and where they are
- optionally, a `main` operation to run instead of the domain, such as a test entry point
- for a program that spawns [tasks](34-tasks-and-channels.md), how many can run at once
- for a server, its timeouts, sizes and processes
- optionally, whether to build the program [for speed or for size](#speed-or-size)
- optionally, [the most a value holds](#the-most-a-value-holds), when its compiler's default doesn't suit

Services only ask for ports. They never name adapters. The compiler checks every name in croft.toml against the program.

Some settings ask more of the program on their target, such as [`debug = false`](#debugging), [`stack`](#room-for-the-stack), [`max_length`](#the-most-a-value-holds), and a [`cc`](#will-it-fit) that builds with z88dk, whose `Float` can't hold every whole number exactly. `croft check` checks them on every target, and each error names the target it's for.

## An example

The package comes first.

```toml
[package]
name = "shipping"
version = "0.1.0"
```

Then each target, with its C files and its adapters.

```toml
[target.spectrum_48k]
native = ["platform/spectrum.c"]

[target.spectrum_48k.adapters]
Display = "SpectrumDisplay"
Radio = "SpectrumRadio"
Files = "DivmmcFiles"
Voyages = "FileStorage"
```

The package name and each target name are made of ASCII letters, digits, `_` and `-`, and don't start with `-`. They end up in file names and on the command line that builds the C, so `croft check` reports any other name. A native C file's name follows the same rule, with `.` allowed too.

A test target can run a service's operation instead of the domain, with adapters written in Croft. `main` names it with its service in front. It takes no parameters, and it doesn't have to be in its service's `export`, since it's where the program starts rather than a caller.

```toml
[target.test]
main = "Tests.run"

[target.test.adapters]
Display = "NullDisplay"
Radio = "ScriptedRadio"
Voyages = "MemoryStorage"
```

## Tasks and servers

`tasks` sets how many [task slots](34-tasks-and-channels.md#task-slots) a target has, which is how many tasks can run at once. It's 16 when the target doesn't say.

```toml
[target.desktop]
tasks = 256
```

A server's timeouts, the sizes of its requests and responses, and how many processes it runs in go in the target's `server` table. [Serving HTTP](35-serving-http.md#settings) lists them.

```toml
[target.desktop.server]
idle_timeout = 5
body_length = 2048
processes = "cores"
```

## Which files it reads

A project is every .croft file in its folder and the folders inside it. Folders whose names start with `.` are left out, and so are folders called `target`, where croft writes its C, and `node_modules`, which holds JavaScript packages.

`domain` in `[package]` names the file that holds the program's [domain](29-domain.md) instead. Then the program is that file and the files that declare the contexts its domain lists, and croft reads nothing else. A website, for example, can keep sample programs as page content beside its own code.

```toml
[package]
name = "site"
domain = "site.croft"
```

`croft check`, `croft run`, `croft fmt` and the editor all read only those files. In the editor, a .croft file that isn't one of them is checked as a program of its own.

## Packages

A program can use the contexts of another project, called a package. Every project with a croft.toml can be one. List the packages a program uses in `[dependencies]`, each with the `path` of the folder that holds it:

```toml
[package]
name = "shipping"
version = "0.1.0"

[dependencies]
tariffs = { path = "../tariffs" }
```

The name on the left must be the `name` in the package's own croft.toml. A `path` that doesn't start with `/` is read from the project folder.

The program imports a package's contexts with the package's name in front, in PascalCase, so the package `tariffs` gives `Tariffs.Customs`. A package called `sea-tariffs` would give `SeaTariffs.Customs`. The prefix means two packages can each have a context called `Customs`.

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
```

Only what a package's context exports can be imported from it. The package's own files name its contexts without the prefix, so inside `tariffs`, `Customs` imports from `Rates`.

A package's context goes in the [domain's](29-domain.md) context map like any other, because using it means depending on someone else's model:

```croft
domain Logistics {
  contexts {
    Billing uses Tariffs.Customs
  }

  import { Invoicing } from Billing
} = {
  Invoicing.print_duty()
}
```

The package's other contexts, such as `Tariffs.Rates`, stay out of the map. The package decides how they use each other.

Croft only reads the contexts of a package that the program reaches. That means the ones it imports from or names in full, the ones holding an adapter its croft.toml binds, and whatever those use. A package's domain and its targets are never read, so it can keep a domain and a test target for running by itself.

A context of the program can't have the same name as a package's prefix, or `Std`, because a name like `Tariffs.Customs` would then mean two things.

A package can use packages of its own, listed in its own `[dependencies]`. The program and each package can only import from the packages their own croft.toml lists. A package the program only reaches through another one isn't the program's to import.

### Packages from git

There's no registry to host packages. Any project in a git repository can be one, once it has a version tag. Publishing version 0.1.0 means pushing a tag called `v0.1.0`, and the `version` in the package's croft.toml must say `0.1.0` too.

A program names the repository and the version:

```toml
[dependencies]
tariffs = { git = "https://github.com/croftlang/tariffs", version = "0.1.0" }
```

`croft add` writes that line for you, with the newest version the repository has tagged, and fetches it:

```sh
croft add https://github.com/croftlang/tariffs
```

It also says whether the package has [native C](#c-for-one-adapter), and which C libraries it links. Croft code can only reach the world through ports the program binds, but native C can do anything, so read it before you bind one of its adapters.

`croft check`, `croft compile`, `croft run` and `croft size` fetch any package that's missing before they start. Croft runs the git already on the machine, so private repositories work with the login you already have. It only fetches from `https://` and `ssh://` addresses, or ones written like `git@github.com:croftlang/tariffs.git`, and never runs anything from a package while fetching it.

Fetched packages go in a cache that every project on the machine shares, in `.croft/packages` in your home folder. Set `CROFT_PACKAGES` to keep them somewhere else. Once a package is in the cache, builds need no network. The editor never fetches. It asks you to run `croft check` instead.

### croft.lock

The first time Croft fetches a package, it writes the commit the tag pointed at and a hash of the package's files to `croft.lock`, beside croft.toml:

```toml
[[package]]
name = "tariffs"
git = "https://github.com/croftlang/tariffs"
version = "0.1.0"
commit = "b360f8d68f9f8c89d0d0b0bb9d469a3f1bbd2252"
hash = "sha256:b6f0dbf5cb60ffae6ea8144a7aed9bea38c149c440ecf093e92d1754c9df1f44"
```

Commit it with the project. Another machine then builds from exactly the same files. If someone moves the tag to another commit, Croft refuses to use it until you take the package out of croft.lock. The hash is worked out from the files as git stores them, so line endings on Windows don't change it.

Packages used by `path` aren't locked.

### Which version is used

A program uses one version of each package. The `version` in `[dependencies]` is the lowest version that will do. When the program asks for `tariffs` 0.1.0 and a package it uses asks for 0.1.2, both get 0.1.2, even if 0.1.5 is out. A new release never changes a build by itself.

The versions asked for must be compatible: the same first number, such as 1.2.0 and 1.9.0, or before 1.0.0 the same first two, such as 0.1.0 and 0.1.2. If one package needs `tariffs` 0.1.0 and another needs 0.2.0, the program can't be built until one of them changes.

A `path` in the program's own croft.toml beats every other copy of that package. If the program lists `tariffs = { path = "../tariffs" }`, the packages it uses get that folder too, so you can change a package and the program using it together. A package fetched with git can't name a package by `path`, since other machines don't have that folder.

### croft update

`croft update` moves every package fetched with git to the newest compatible version its repository has tagged. `croft update tariffs` moves just that one:

```sh
croft update tariffs
```

A package the program lists has its `version` changed in croft.toml. One the program only reaches through another package moves in croft.lock instead, since its versions count as lowest versions too. If there's a newer version that isn't compatible, `croft update` says so but leaves it alone, because moving to it means changing the version in croft.toml yourself.

## Without a project file

A project doesn't need one. Without croft.toml, the program runs its domain on one `desktop` target, with no adapters. It is named after the domain in snake_case, so `domain Logistics` builds `logistics`.

A folder with no domain has nothing to run, but can still be checked. When there's a domain, `croft check` also checks the `desktop` target's rules, such as how deep its stack can go.

## Picking a target

When croft.toml has only one target, `croft compile`, `croft run` and `croft size` use it without `--target`.

`croft check` checks every target unless you name one with `--target`, as in `croft check . --target spectrum_48k`. A name croft.toml doesn't have is an error listing the ones it does:

```
error: croft.toml has no target `amiga`; it has `desktop`, `spectrum_48k`
```

Given a single file, as in `croft run main.croft`, they use the croft.toml in that file's folder.

## Runtime checks

Every target checks, while the program runs, the [constraints](09-constraints.md) without `or` that the compiler could not work out. When one is broken, the program stops with a message. So do arithmetic past 32 bits, dividing by zero, and text too long for where it goes. There's no setting that turns this off, so a rule you've written always holds.

Constraints with `or` are part of what the program does, so a broken one fails the call with its error.

Croft used to have a `checks = false` setting that turned these checks off for a target. It has been removed, and a target that still sets it is an error at that line:

```
croft.toml:8:1: error: `checks` under `[target.spectrum_48k]` has been removed: Croft always checks its constraints at run time where it can't at compile time, so delete this line
```

Delete the line and the target builds with its checks, as every other target does.

## Speed or size

Croft builds each target's C with the C compiler's usual optimisations, which give a balance of fast and small code. `optimise` asks for one over the other. `"speed"` is for a desktop program that does heavy work: its code runs faster, though the program usually gets bigger. `"size"` is for a small machine where every byte counts: the program gets smaller, though it may run a little slower. Without `optimise`, a target keeps the usual balance.

```toml
[target.desktop]
optimise = "speed"

[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc"
optimise = "size"
```

With GCC and Clang, `"speed"` builds with `-O3` and `"size"` with `-Os`, where a target without `optimise` gets `-O2`. z88dk has options of its own. There `"speed"` builds with `-SO3`, its most thorough tidying of the finished code, and `"size"` adds `--opt-code-size` to that. A target without `optimise` gets neither, and z88dk uses whatever its `cc` says. z88dk's own option for speed, `--opt-code-speed`, made two of the three Z80 programs below bigger and slower, so Croft doesn't use it.

Here's what each one did to a few programs:

- An n-body simulation on a Mac took 0.56 seconds with `"speed"`, where it took 1.06 seconds without `optimise`. With `"size"` its code was a quarter smaller and it took 1.16 seconds.
- On the Atari ST, `"size"` made two test programs' own code 13% and 11% smaller than `-O2`. The C library is most of an ST program, so the whole program shrank by about 1%.
- On the Z80, `"size"` made three test programs 0.3% to 2% smaller, z88dk's own library included, though they ran up to 5% slower. `"speed"` made them a little smaller and up to about 1% faster. On the Z80, neither setting changes much.

When a target sets `optimise`, `croft size` builds with the same options, so it measures the program you'll run.

`optimise` is `"speed"` or `"size"`, and `croft check` reports anything else:

```
./croft.toml:5:12: error: `optimise` is "fast" under `[target.desktop]`, but it's "speed" for faster code or "size" for smaller code
```

## Debugging

[`debug` and `debug_stop`](23-built-ins.md#looking-at-a-value) work on every target. `debug = false` stops a target being built while the program calls either one, so a release can't go out with one left in.

```toml
[package]
name = "freight"
version = "0.1.0"

[target.desktop]

[target.spectrum_48k]
debug = false
```

This program weighs a load with a `debug` around the sum:

```croft
context Shipping {
  export { Manifests }

  fn weight(crates: Int): Int = debug(crates * 40)

  service Manifests {
    export { print }

    fn print(): Unit {
      calls { Console }
    } = {
      Console.print(weight(12).to_string())
    }
  }
}

domain Freight {
  contexts { Shipping }
  import { Manifests } from Shipping
} = {
  Manifests.print()
}
```

`croft check` reports the `debug` once for each target that turns it off, at the call:

```
./shipping.croft:4:33: error: `debug` is turned off for target `spectrum_48k`: take it out, or remove `debug = false` from `[target.spectrum_48k]`
  |
4 |   fn weight(crates: Int): Int = debug(crates * 40)
  |                                 ^

1 error found
```

Building for that target fails the same way, naming where it is:

```
error: shipping.croft:4:33: `debug` is turned off for target `spectrum_48k`: take it out, or remove `debug = false` from `[target.spectrum_48k]`
```

The program still runs on `desktop`, which allows it, and `croft check . --target desktop` passes.

## The most a value holds

`max_length` is the most a string, `Bytes`, list, map or set can hold on a target, so it's also the most any `Length` can ask for there. When you leave it out, it comes from the target's compiler, the first word of `cc`, as the [layout](#sizes-for-croft-size) does:

- No `cc`, or `cc`, `gcc` or `clang`, or a 32-bit or 64-bit cross-compiler Croft knows, such as `x86_64-w64-mingw32-gcc`: 2147483647, the largest `Int`.
- `zcc` or `sdcc`, any compiler starting with `m68k-`, or a compiler Croft doesn't know: 65535.

You can set it yourself, from 1 to 2147483647, on any target:

```toml
[target.desktop]

[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc"

[target.atari_st]
cc = "m68k-atari-mint-gcc"
max_length = 200000
```

It decides how much room each length takes. With a `max_length` of 65535 or less, the C keeps every length in 2 bytes. Past 65535 it takes 4, so on that target every string, `Bytes`, list, map and set is 2 bytes bigger, and a map or set with room for more than 65535 entries keeps 4 bytes for each slot of its hash index. That's why the Spectrum and the ST keep 65535 unless you say otherwise: their values stay as small as they were.

A `Length` that asks for more than a target's `max_length` is an error on that target, at the `Length`. `croft check` reports it for each target it's too long for, and the program still builds for the others:

```
./shipping.croft:16:37: error: `Length(0, MOST_READINGS)` is more than target `spectrum_48k`'s `max_length` (65535): use a smaller `Length`, or raise `max_length` under `[target.spectrum_48k]` in croft.toml
   |
16 |       let readings: List<Int> where Length(0, MOST_READINGS) = []
   |                                     ^

1 error found
```

A value that holds that much doesn't need room on the stack. A list of 100,000 `Int`s takes 400,000 bytes, and on a target whose lengths take 4 bytes, Croft keeps a value that big in static storage, so three of them in one function still leave the default stack of 1 MiB free. See [Large values](#large-values).

An aggregate a repository keeps can't hold a string, `Bytes`, list, map or set with room for more than 65535, whatever the target's `max_length`. A save writes each length in two bytes, so a save made on the desktop still loads on a Spectrum. `croft check` reports it at the aggregate:

```
./shipping.croft:11:13: error: `Voyage.containers` has room for 70000 items, but a saved aggregate keeps each length in two bytes, so nothing in `Voyage` can hold more than 65535: give it a `Length` of at most 65535
   |
11 |   aggregate Voyage {
   |             ^

1 error found
```

## Room for bytes and strings

A `Bytes` with no `Length` of its own keeps room for 64 values. `bytes_length` sets how many for a target, from 1 to its [`max_length`](#the-most-a-value-holds): fewer on a small machine, more where HTTP bodies are large.

A `Bytes` with a `Length`, and what `Files.read(path, most)` gives back, keep their own room either way.

A string with no `Length` of its own keeps room for 32 characters. That covers a field, a list item, a map key, or a line read from the console. `strings_length` sets how many for a target, from 1 to its `max_length`.

```toml
[target.spectrum_48k]
native = ["platform/spectrum.c"]
bytes_length = 32
strings_length = 24
```

A string with a `Length`, shorter or longer, keeps its own room. So one long `Length`, such as the 1024 characters of Std.Http's URL, doesn't make every string as long.

A longer value going into a string with no `Length` stops the program.

A string parameter borrows what it is given rather than copying it, and takes as many characters as any other string: as many as its `Length` says, or `strings_length` without one. A longer value stops the program at the call, so give the parameter a `Length` to take longer ones, as in `fn shout(text: String where Length(0, 200))`. `Console.print` and the operations a standard adapter does in C, such as `Files.write`, take one of any length, and so does a [constraint](09-constraints.md), which reads what it checks where it is.

### Inferred sizes

Some strings and `Bytes` with no `Length` don't take the target's room at all. The compiler works out the most each can hold from every value it's given, its inferred size, and keeps it in just that:

- a `let`, whether `set` changes it or not, and the text a literal or `+` makes
- the result and parameters of a function or operation that isn't exported: a context's function its `export` doesn't list, or a service's operation its `export` doesn't list

```croft
service Voyage {
  fn plan(): Unit {
    calls { Arguments, Console }
  } = {
    let route = "Leith"
    if Arguments.all().length() > 0 {
      set route = route + " to Rotterdam"
    }
    Console.print(label(route))
  }

  fn label(stop: String): String = "Voyage from " + stop
}
```

With `strings_length = 8`, `route` still keeps room for the 18 characters of `Leith to Rotterdam`, `stop` takes 18 too, and `label` gives back 30. Nothing is cut short.

A `Length` you write always wins. When every value a `let` is given is shorter than its `Length`, it's kept in the longest of them, and the `Length` is still checked. It never holds more than its `Length` either: a longer value stops the program. A string `set` from itself in a loop, such as `set report = report + ","`, has no end the compiler can see, so it keeps the target's `strings_length`; give it a `Length` to hold more.

Fields, exported operations, exported functions, translations and ports never get an inferred size: they're what other code and saved data rely on, so they keep their `Length` or the target's room. A field given a literal that's always too long for it is an error from `croft check`:

```
main.croft:11:29: error: `Note` is given 63 characters for `text`, more than the 32 a `String` holds on `desktop`, so it would always be cut short: give the field a `Length`, such as `text: String where Length(0, 63)`
```

A value whose inferred size is more than the target's [`max_length`](#the-most-a-value-holds) stops the build. On a Spectrum, whose `max_length` is 65535:

```
error: main.croft:15:9: `report` can hold 80000 characters, more than any string can (65535): give it a `Length`, such as `let report: String where Length(0, 4000) = ""`
```

A value kept in an inferred size longer than `strings_length` takes more stack, so a target with a small `stack` can stop fitting. The error then names the value and the `Length` that would shrink it.

## Sizes for `croft size`

`croft size` reports how much memory each type and function takes, and hovering in the editor shows the same sizes. Both lay things out the way the target's C compiler does. Croft works that out from the compiler's name, the first word of `cc` (see [Will it fit?](#will-it-fit)), without running it, so the editor stays quick and works offline:

- No `cc`, or `cc`, `gcc` or `clang`: as on the machine running Croft. On a 64-bit Mac, Linux or Windows, that's 8-byte pointers, values aligned to 8 bytes, and no padding in a struct.
- `m68k-atari-mint-gcc`, or any compiler starting with `m68k-`: 4-byte pointers, values aligned to 2 bytes, and structs to 2, as on the Atari ST.
- `zcc` or `sdcc`: 2-byte pointers and no padding, as on the Z80.
- A cross-compiler named for its machine, such as `x86_64-w64-mingw32-gcc` or `aarch64-linux-gnu-gcc`: that machine's layout. 32-bit x86 Linux (`i686-linux-gnu-gcc`) has 4-byte pointers and aligns values to 4 bytes. 32-bit Windows, 32-bit ARM and WebAssembly (`clang --target=wasm32-wasi`) have 4-byte pointers and align values to 8.

A compiler Croft doesn't know is laid out as a Z80, with 2-byte pointers and no padding. `croft size` says under its title which layout it used and where it came from:

```
Sizes for atari_st, in bytes
4-byte pointers, values aligned to 2 bytes, structs to 2, from the compiler `m68k-atari-mint-gcc`. You can change the layout with pointer_size, alignment and struct_alignment in croft.toml.
```

Three settings change it. Each one you write wins over the compiler's, and the ones you leave out still come from the compiler:

- `pointer_size`: the bytes a pointer takes, 2, 4 or 8.
- `alignment`: the most bytes a value is aligned to, 1, 2, 4 or 8. A number starts at a multiple of its own size, or of this if that's less.
- `struct_alignment`: the least bytes a struct is aligned to, 1, 2, 4 or 8.

On the Atari ST's 68000, pointers are 4 bytes, anything of 2 bytes or more starts at an even address, and every struct is an even size. If you build for it with a compiler Croft doesn't know, write that yourself:

```toml
[target.atari_st]
pointer_size = 4
alignment = 2
struct_alignment = 2
```

So a value with a `Bool` and an `Int` takes 6 bytes there, 8 on a 64-bit desktop, and 5 on a Spectrum, where nothing is padded.

These settings only change what `croft size` and the editor report. The C that Croft writes is the same, and the C compiler still lays it out its own way.

## Will it fit?

`croft size` starts with the whole program: its code, its static data and its deepest stack, added up. Two settings tell it how to measure the code and what the total has to fit in:

- `cc`: the command that builds C for this target. `croft size` builds the program with it and reads back the code and static data, C library included. Put the options you build with in it too, as they change the size. A target's [`optimise`](#speed-or-size) is added for you.
- `memory`: the bytes free for the program on this target. `croft size` shows how many are left, or how far over the program is. A program that doesn't fit makes `croft size` fail, so a CI job can catch it.

```toml
[target.atari_st]
cc = "m68k-atari-mint-gcc -O2"
memory = 400000

[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc -SO3"
memory = 32000
```

For a GCC or Clang build, `croft size` uses the `size` tool beside the compiler, so `m68k-atari-mint-gcc` needs `m68k-atari-mint-size`. For z88dk it reads the map file `zcc` writes. `cc` runs in the shell from the generated C's folder, so z88dk can run through Docker too:

```toml
cc = "docker run --rm -v \"$PWD\":/src -w /src z88dk/z88dk zcc +zx -compiler=sdcc"
```

Without `cc`, the code isn't measured, and static data counts only the generated C's own variables, so the total is less than the program needs. Those include the [large values](#large-values) kept in static storage rather than on the stack.

A `cc` that builds with z88dk also changes what a `Float` holds. z88dk's `Float` has 32 bits, and 24 of them hold its digits, so it can't hold every whole number past 16777216. `croft check` reports a whole number used as a `Float` that it can't hold exactly, such as `16777217`, where it's written, once for each target built with z88dk, and building for that target stops there. Write `16777217.0` instead if the nearest `Float` will do.

The deepest stack follows the chain of calls from `main` whose variables add up to the most. It doesn't count return addresses, so leave a little room. Since no function [calls itself](19-functions.md#no-calling-itself), that chain always ends.

## Room for the stack

`stack` says how many bytes the program's stack may take on this target. `croft check`, `croft compile`, `croft run` and `croft size` work out the deepest stack, and when it's over `stack` they stop before the program is built, rather than let it crash when it runs out. `croft check` does it for every target, without writing any C to disk. The error names the chain of calls and the function on it whose own variables take the most, which is where a shorter `Length` helps most.

```toml
[target.spectrum_48k]
main = "Manifests.print"
cc = "zcc +zx -compiler=sdcc"
stack = 2048
```

This program reads up to 100 lines from its arguments, and both `print` and `count` hold a copy of the list:

```croft
context Shipping {
  fn count(lines: List<String> where Length(0, 100)): Int = lines.reverse().length()

  service Manifests {
    fn print(): Unit {
      calls { Arguments, Console }
    } = {
      Console.print(count(Arguments.all()).to_string())
    }
  }
}
```

With room for 2048 bytes, `croft compile --target spectrum_48k` stops:

```
error: the deepest stack on `spectrum_48k` takes at least 6827 bytes, 4779 more than its stack of 2048: `main` > `Shipping_Manifests_print` > `Shipping_count` > `croft_check_Shipping_count`, where `Shipping_Manifests_print` alone takes 3422. Make the values in `Shipping_Manifests_print` smaller, such as with a shorter `Length`, or raise `stack` under `[target.spectrum_48k]` in croft.toml
```

The names are the C functions Croft writes: `Shipping_count` is `count` in the `Shipping` context, and `Shipping_Manifests_print` is the `print` operation of its `Manifests` service.

`croft check` gives the same error at the target's name in croft.toml, once for each target whose stack is too small:

```
./croft.toml:5:9: error: the deepest stack on `spectrum_48k` takes at least 6827 bytes, 4779 more than its stack of 2048: `main` > `Shipping_Manifests_print` > `Shipping_count` > `croft_check_Shipping_count`, where `Shipping_Manifests_print` alone takes 3422. Make the values in `Shipping_Manifests_print` smaller, such as with a shorter `Length`, or raise `stack` under `[target.spectrum_48k]` in croft.toml
  |
5 | [target.spectrum_48k]
  |         ^

1 error found
```

Working out the stack means writing the program's C for every target, which takes too long to do on every key you press. So the editor shows this error when you open or save a file.

A target that doesn't set `stack` gets 1 MiB (1048576 bytes), the main thread's stack on Windows. Linux and macOS give 8 MiB, so the default keeps a program to what all three can give it. If yours only runs where there's more, set `stack` higher.

The estimate counts each function's own variables, laid out as the target's compiler does (see [Sizes for `croft size`](#sizes-for-croft-size)), but not the return addresses and saved registers every call adds. Leave room for them: set `stack` a little below what the machine really has.

### Large values

On a target whose `max_length` is past 65535, so its lengths take 4 bytes, a value bigger than 64 KiB (65536 bytes) is kept in static storage instead of on the stack. That's any `let`, or any value Croft works out on the way, such as the list a `filter` gives back. You don't write anything for it. The program reserves the room when it starts, as it does for its other variables, and Linux and macOS only count the pages a value has written to as memory in use.

This program keeps three lists of 100,000 `Int`s, 400,004 bytes each:

```toml
[target.desktop]
main = "Manifests.print"
```

```croft
context Shipping {
  const MOST_CONTAINERS: Int = 100000

  service Manifests {
    // The weight of each container on a voyage, in tonnes.
    fn weights(containers: Int where Range(1, MOST_CONTAINERS)): List<Int> where Length(0, MOST_CONTAINERS) = {
      let weights: List<Int> where Length(0, MOST_CONTAINERS) = []
      loop (let i where Range(1, containers)) {
        set weights = weights + [10 + i % 20]
      }
      weights
    }

    fn print(): Unit {
      calls { Console }
    } = {
      let weights = weights(MOST_CONTAINERS)
      let heavy = weights.filter(tonnes -> tonnes > 25)
      let light = weights.filter(tonnes -> tonnes <= 25)
      Console.print("{heavy.length()} of {weights.length()} containers are heavy, and {light.length()} are light")
    }
  }
}
```

On the stack they'd take 1.2 MB, more than the default stack. Kept in static storage, they leave the stack almost empty, and `croft size . --target desktop` counts them under static data and lists them, each with the `let` it holds and the function it's in:

```
Program                   Bytes
Code                  not built
Static data             1200222
Deepest stack               162
Total, without code     1200384
Stack                   1048576
Stack free              1048414
```

```
Largest static values            Function                    Bytes
`heavy` at shipping.croft:18     Shipping_Manifests_print   400004
`light` at shipping.croft:19     Shipping_Manifests_print   400004
`weights` at shipping.croft:17   Shipping_Manifests_print   400004
Lengths on this target are 32 bits, so a value over 64 KiB is kept in static storage instead of on the stack. Static data counts these, and the stack doesn't.
```

`weights` in `print` is the only list of weights there is. The `weights` function makes its list straight in the place `print` keeps it, as [Copies of large values](#copies-of-large-values) explains, so the function has no list of its own.

`stack` and the stack check count only what's left on the stack, so a function whose small values add up to too much is still stopped.

A value in static storage has one place for the whole run, so it's only used where no call of its function can start while another is still going. Since no function [calls itself](19-functions.md#no-calling-itself), that holds almost everywhere. Two cases keep their large values on the stack:

- A function that takes a `Next`, since a [chain](36-named-signatures.md#chains) can list it twice, and then it runs inside itself.
- In a program that [spawns tasks](34-tasks-and-channels.md#taking-turns), every operation and policy. The tasks take turns while code outside them waits at a port call or a channel, so a task could call an operation while an earlier call of it is waiting. A task's own operations keep their values in its slot, as they always have.

Stack room is shared: two functions that never run at the same time use the same bytes. Static storage isn't, so each large value takes its own room for the whole run.

On a Spectrum or an ST, where `max_length` is 65535 and lengths take 2 bytes, every value stays on the stack, as before.

### Copies of large values

On those same targets, copying a value over 64 KiB is an error. A copy needs as much room again, and nothing in the source shows it, so a list of 100 MB copied once would quietly take 200 MB.

Most of the time Croft doesn't need to copy:

- A `let` that a function gives back at its end is made straight in the place its caller keeps the result, so the function has no room of its own for it.
- `set weights = weights + [40]` adds to the list where it is. Setting a map's key with `set counts = counts.set(...)` changes the map where it is too.
- `set heavy = weights.filter(...)`, or `set` with a call to a function, writes the new value straight into `heavy`.
- `let all = weights` gives the same list a second name, when neither is changed afterwards.
- Emptying a large map or set with `[:]` or `[]` clears only the parts of its hash index that its entries used, so a map with room for a million entries that holds a thousand doesn't touch the rest.

Each copy that's left is an error at its line, naming the value and its size and saying what to write instead:

```croft
context Shipping {
  const MOST_CONTAINERS: Int = 100000

  service Manifests {
    // The weight of each container on a voyage, in tonnes.
    fn weights(containers: Int where Range(1, MOST_CONTAINERS)): List<Int> where Length(0, MOST_CONTAINERS) = {
      let weights: List<Int> where Length(0, MOST_CONTAINERS) = []
      loop (let i where Range(1, containers)) {
        set weights = weights + [10 + i % 20]
      }
      weights
    }

    fn print(): Unit {
      calls { Console }
    } = {
      let weights: List<Int> where Length(0, MOST_CONTAINERS) = weights(MOST_CONTAINERS)
      // error: this copies `weights`, which takes 400004 bytes. Target `desktop` doesn't copy a value over 64 KiB, since a copy needs as much room again. Use `weights` itself, or give it a smaller `Length`
      let before = weights
      set weights = weights + [40]
      Console.print("{before.length()} containers became {weights.length()}")
    }
  }
}
```

```
./shipping.croft:19:11: error: this copies `weights`, which takes 400004 bytes. Target `desktop` doesn't copy a value over 64 KiB, since a copy needs as much room again. Use `weights` itself, or give it a smaller `Length`
   |
19 |       let before = weights
   |           ^

1 error found
```

Here `let count = weights.length()`, before the `set`, keeps all that `print` needs in 4 bytes. These are the copies `croft check` reports:

- `let b = a`, when `a` or `b` is changed afterwards.
- `set a = f(a)`, when `f` still reads `a` after it has started on its result, and `set a = a.filter(...)`. The new value is made from `a`, so it's made somewhere else and then copied over `a`. Keep it in a new `let` instead.
- A function that gives back one of its parameters, or a field of one. Read the value where it's kept instead of calling the function.
- `with` that makes a new value from another one, such as `let later = manifest with { ... }`. To change `manifest` itself, write `set manifest = manifest with { ... }`.
- `a + b` on lists, giving a new list. To add to `a` itself, write `set a = a + b`.
- A large value given to a field of a record or an event, when it's kept somewhere else already. Make the value right where the record is made, such as with a call or a `filter`.

On a Spectrum or an ST, where lengths take 2 bytes, values are copied as before, however large they are.

## Size hints

A size hint is a `Length`, `Range` or setting that would fit what your program actually holds, with the bytes it would save. `croft size` lists them for the target you ask about, most saved first, each with where it goes and the exact text to write there. A size hint never changes the program: you write the `Length` yourself.

```toml
[package]
name = "shipping"
version = "0.1.0"

[target.spectrum_48k]
main = "Voyage.plan"
cc = "zcc +zx -compiler=sdcc"
memory = 32000
```

```croft
context Shipping

export { Voyage }

value Container {
  code: String
  harbour: String where Length(0, 40)
  weight: Int
}

fn containers(): List<Container> = [
  Container { code: "MSCU1234", harbour: "Leith", weight: 12 },
  Container { code: "MAEU77", harbour: "Rotterdam", weight: 30 }
]

service Voyage {
  fn plan(): Unit {
    calls { Console }
  } = {
    let all = containers()
    Console.print(all.get(0).map(c -> c.harbour).unwrap_or("none"))
  }
}
```

`croft size . --target spectrum_48k` ends with:

```
Size hints     Saves   Write                                Note
croft.toml:5     192   strings_length = 8
main.croft:7      31   harbour: String where Length(0, 9)   lowers your Length
main.croft:6      24   code: String where Length(0, 8)
main.croft:8       3   weight: Int where Range(12, 30)
Size hints would save about 58 bytes on spectrum_48k (27347 free now).
For fields and results, Saves is the bytes saved in each value. For settings, it's the whole program.
```

A field's Saves is per value, so a field in a list of 20 saves 20 times that. The total leaves settings out, because a setting shrinks the same strings the field hints do.

What gets a size hint:

- a string, `Bytes` or list field, when every place that gives it a value has a known size: a literal, a `Length` or a `Range` is behind it. One place whose size comes only from the target's default, such as typed input or `Arguments`, means no size hint. A field with a `Length` is listed too, with the note "lowers your Length".
- a field that's given more than it holds somewhere, so it's cut short. Fixing it costs bytes, so it comes first.
- a whole-number field, with a `Range`, when every value it's given is known and that keeps it in fewer bytes.
- the result of an exported function or operation, when its body never gives back as much as its `Length` holds, or gives back more than it can hold.
- `strings_length` or `bytes_length`, when every value kept in the target's room is known and none needs as much.

A size hint suggests the exact size, not one rounded up, since a field `Length` broken by a value the compiler can see is already an error from `croft check`. When the values come from a Croft adapter's literals, the size hint notes there's no room to add more: if you add a word to the adapter, you'll need to raise the `Length` too. A shorter `Length` on a saved field means older saves with a longer value load as `StorageDamaged`, so those size hints note that they change the save format.

The editor shows each size hint on its line too, quietly, as a hint rather than a problem, when you open or save a file in a project with no errors:

```
size hint: `Container.code` never holds more than 8 characters; `Length(0, 8)` would save 24 bytes per `Container`
```

It's worked out for every target in croft.toml. One that reads the same on every target shows once, and one that differs shows once for each group of targets, naming them.

## Native C files

`native` lists the project's own C files for a target. `croft compile` copies them beside the generated C.

So a native file can't share a name with a file Croft writes there: `program.c`, `program.h`, `croft.h`, `croft_runtime.c`, or a standard adapter's `croft_files.c`, `croft_http.c`, `croft_random.c` or `croft_time.c`. Case doesn't matter, since macOS and Windows don't tell `Program.c` from `program.c`. `croft check` reports a native file that would replace one of Croft's own, on its line in `croft.toml`.

Two native files in one target can't share a file name either, even in different folders: `a/keys.c` and `b/keys.c` would overwrite each other, so `croft check` reports the second one. Case doesn't matter here either.

`croft run` builds everything with the target's `cc`, or else the compiler named by `CC`, or else `cc`, as optimised strict C89:

```sh
cc -std=c89 -pedantic -Wall -Wextra -Wdeclaration-after-statement -O2
```

Every warning is an error in the C Croft writes, standard adapters included. In native files the warnings are shown, but don't stop the build. z88dk's `zcc` takes its own options, so it gets none of these.

## C libraries

Native C can call a C library, such as libpq for Postgres. List it in the target's `libraries`, by the name the linker uses for it, so `pq` for libpq:

```toml
[target.desktop]
native = ["postgres.c"]
libraries = ["pq"]
```

The library has to be installed already, from Homebrew, apt or similar. Croft doesn't download or build it.

Croft finds each library in one of three ways:

1. If the target sets `include_folders` or `library_folders`, it uses those folders.
2. Otherwise, if the target's compiler builds for this machine, it asks pkg-config, first for `pq` and then for `libpq`.
3. If neither finds it, the library is linked as `-lpq`, and the linker looks in its usual folders.

Libraries are linked after the program's own files, which is the order the linker needs.

A library's header folders are given to GCC and Clang as system headers, so warnings inside the library's own headers aren't shown. Warnings in your native files still are.

Set the folders when pkg-config can't find a library. Homebrew keeps libpq out of the usual folders, for example:

```toml
[target.desktop]
native = ["postgres.c"]
libraries = ["pq"]
include_folders = ["/opt/homebrew/opt/libpq/include"]
library_folders = ["/opt/homebrew/opt/libpq/lib"]
```

A folder that doesn't start with `/` is read from the project folder.

pkg-config only knows about this machine's libraries, so Croft doesn't ask it when a target builds with a cross-compiler such as `m68k-atari-mint-gcc` or z88dk's `zcc`. Give those targets their folders.

If the build fails after a library was linked by name alone, the error says which one Croft didn't find and suggests setting the folders.

The standard adapters find their libraries the same way. `CurlHttp` links `curl`.

## C for one adapter

A target's `native` and `libraries` are built into every program for that target. When C belongs to one adapter, give it an `[adapter]` table instead, and a target builds and links it only when it binds that adapter:

```toml
[adapter.LibpqVoyages]
native = ["libpq_voyages.c"]
libraries = ["pq"]

[target.desktop.adapters]
Voyages = "LibpqVoyages"

[target.spectrum_48k.adapters]
Voyages = "FileStorage"
```

The desktop build compiles `libpq_voyages.c` and links libpq. The Spectrum build binds another adapter, so it never sees either. The C files must be inside the project folder, and `croft check` reports a table that names no adapter of the program.

A [package's](#packages) `[adapter]` tables travel with it. When a program binds one of its adapters, Croft copies the package's C files beside the generated C with the package's name in front, so the `postgres` package's `storage.c` becomes `postgres_storage.c`. Two packages can then each have a `storage.c`.

The program's own targets still say where libraries are, with `include_folders` and `library_folders`. Where a library is installed depends on the machine that builds the program.

Native function names are shared by the whole program, so a package and the program, or two packages, can't call native functions of the same name. `croft check` reports the second one. Package authors should put the package's name in front of theirs, as in `postgres_storage_load`.
