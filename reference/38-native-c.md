# Native C

Croft code reaches the outside world through [ports](25-ports.md), and an [adapter](28-adapters.md) can fill a port with C written by hand. This chapter covers the C side in croft.toml: the C files a target builds, the C libraries they call, and C that belongs to one adapter or to one machine.

## Native C files

`native` lists the project's own C files for a target. `croft compile` copies them beside the generated C.

A native file includes `program.h`, which declares every native function an adapter calls. Declare each whole number a native takes with the type name `program.h` gives it, such as `chart_plot_x`. Its C type can change from target to target, and the name always matches it. [Adapters](28-adapters.md#native-c) says how the names are made.

So a native file can't share a name with a file Croft writes there: `program.c`, `program.h`, `croft.h`, `croft_runtime.c`, or a standard adapter's `croft_files.c`, `croft_http.c`, `croft_random.c` or `croft_time.c`. Case doesn't matter, since macOS and Windows don't tell `Program.c` from `program.c`. `croft check` reports a native file that would replace one of Croft's own, on its line in `croft.toml`.

Two native files in one target can't share a file name either, even in different folders: `a/keys.c` and `b/keys.c` would overwrite each other, so `croft check` reports the second one. Case doesn't matter here either.

`croft run` builds everything with the target's `cc`, or else the compiler named by `CC`, or else `cc`, as optimised strict C89:

```sh
cc -std=c89 -pedantic -Wall -Wextra -Wdeclaration-after-statement -O2
```

Every warning is an error in the C Croft writes, standard adapters included. In native files the warnings are shown, but don't stop the build. z88dk's `zcc` takes its own options, so it gets none of these.

On a ZX Spectrum, a program that prints nothing through `Console` or `debug` has z88dk's console sent through the ROM, which prints in 32 columns, so that z88dk's own console, with its 64-column font, isn't built in. If your native C prints through z88dk's console itself, with `printf` for example, add `-DCROFT_Z88DK_CONSOLE` to the target's `cc` to keep it:

```toml
[target.spectrum_48k]
cc = "zcc +zx -compiler=sdcc --reserve-regs-iy -DCROFT_Z88DK_CONSOLE"
```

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

Croft copies the files in an `[adapter]` table beside the generated C with the package's name in front, so the `postgres` package's `storage.c` becomes `postgres_storage.c`. Two packages can then each have a `storage.c`. A [package's](37-packages.md) `[adapter]` tables travel with it, and its files get the same names whether a program that uses it is built or the package is built with its own targets. So when one of those C files includes another, it uses that name: `#include "postgres_storage.h"`. The files in a target's own `native` list keep their names.

The program's own targets still say where libraries are, with `include_folders` and `library_folders`. Where a library is installed depends on the machine that builds the program.

Native function names are shared by the whole program, so a package and the program, or two packages, can't call native functions of the same name. `croft check` reports the second one. Package authors should put the package's name in front of theirs, as in `postgres_storage_load`.

## C for each machine

An adapter's C is often mostly the same on every machine, with a part that isn't, such as the code that draws on the screen. Rather than writing an adapter for each machine, give the adapter's table a table for each machine, and say in each target which machine it's for with `machine`:

```toml
[adapter.NativeDisplay]
native = ["c/display.c", "c/display.h"]

[adapter.NativeDisplay.spectrum]
native = ["c/spectrum.c"]

[adapter.NativeDisplay.desktop]
native = ["c/desktop.c"]
libraries = ["SDL2"]

[target.spectrum_48k]
machine = "spectrum"
cc = "zcc +zx -compiler=sdcc"

[target.spectrum_48k.adapters]
Display = "NativeDisplay"

[target.desktop]
machine = "desktop"

[target.desktop.adapters]
Display = "NativeDisplay"
```

A machine's table takes `native` and `libraries`, like the adapter's own table. A target that binds the adapter builds the C in the adapter's own table on every machine, and adds the C for its machine. Here the Spectrum build compiles `display.c` and `spectrum.c`, and the desktop build compiles `display.c` and `desktop.c` and links SDL2. A machine's name is made of ASCII letters, digits, `_` and `-`, like a target's.

When a target binds an adapter that has machine tables, it has to say which machine it's for, and the adapter needs a table for that machine. Otherwise `croft check` reports it at the binding:

```
error: `NativeDisplay` has C for the machines `desktop` and `spectrum`, but target `spectrum_48k` doesn't say which machine it's for: add one under `[target.spectrum_48k]`, such as `machine = "spectrum"`
```

An adapter with no machine tables builds the same C on every target, whatever its `machine` says. Nothing else reads `machine` yet.

## Leaving out natives the program doesn't call

Croft leaves out the C for an adapter operation that nothing in the program can call, but it builds native C files whole. So a package's native C is in every program that uses the package, even the natives that program never calls. On an 8-bit machine that can cost more than the program has room for.

To help with that, `program.h` defines `CROFT_USES_` followed by the native's name for each native the program calls. Wrap a native in `#ifdef` with it, and a program that doesn't call that native leaves it out. Take a chart drawn by native C:

```croft
context Charts

export { Chart, NativeChart, Start }

port Chart {
  fn plot(x: Int where Range(0, 319), y: Int where Range(0, 199))
  fn draw_grid()
}

adapter NativeChart for Chart {
  fn plot(x, y) = native chart_plot(x, y)
  fn draw_grid() = native chart_draw_grid()
}

service Start {
  export { run }

  fn run() {
    calls { Chart }
  } = {
    Chart.plot(10, 20)
  }
}
```

This program plots a point but never draws the grid, so its `program.h` still declares both natives, and defines only one of them:

```c
void chart_draw_grid(croft_unit *);
typedef croft_ranged_i16 chart_plot_x;
typedef croft_ranged_u8 chart_plot_y;
void chart_plot(chart_plot_x, chart_plot_y, croft_unit *);
/* The natives the program calls, so native C can leave out the rest with `#ifdef`. */
#define CROFT_USES_chart_plot
```

The C for `chart_draw_grid` goes inside `#ifdef CROFT_USES_chart_draw_grid`, so it's built only for a program that draws the grid:

```c
/* chart.c */
#include <stdio.h>
#include "program.h"

/* Every program that draws calls this, and chart_draw_grid calls it too,
   which Croft can't see, so it's always built. */
void chart_plot(chart_plot_x x, chart_plot_y y, croft_unit *out)
{
    printf("%d %d\n", (int)x, (int)y);
    (void)out;
}

#ifdef CROFT_USES_chart_draw_grid
/* Only chart_draw_grid calls this, so it goes inside the same #ifdef. */
static void draw_line(int y)
{
    croft_unit done;
    int x;

    for (x = 0; x < 320; x += 8) {
        chart_plot(x, y, &done);
    }
}

void chart_draw_grid(croft_unit *out)
{
    int y;

    for (y = 0; y < 200; y += 8) {
        draw_line(y);
    }

    (void)out;
}
#endif
```

A native counts as called when the program can still reach it once Croft has left out the functions nothing calls. So a native that only an unused adapter operation calls gets no `#define`. Each target works this out for itself, so a native can be defined for one target and not for another.

Croft only sees the calls a Croft adapter makes. It can't see one native's C calling another, as `chart_draw_grid` calls `chart_plot` here, or a helper of your own. So keep that C outside every `#ifdef`, as `chart_plot` is above, or wrap it in all the natives that call it: `#if defined(CROFT_USES_chart_plot) || defined(CROFT_USES_chart_draw_grid)`. A `static` helper only one native calls goes inside that native's `#ifdef`, as `draw_line` does, or the C compiler warns that it's unused in programs that leave the native out.

## C that calls the program

C outside the program can call into it too, such as a host that runs the program as WebAssembly and calls one of its functions for each request. It can call any function or service operation that the program's own contexts export:

```croft
context Weights

export { Scales }

service Scales {
  export { reading }

  // The host calls this for each weight.
  fn reading(weight: Int): Int = weight * 10

  fn start() = Unit
}
```

Croft keeps each one in `program.c`, with its prototype in `program.h`, even when nothing in Croft calls it, and keeps whatever it calls as well. Its C name is its context's name and its own joined by `_`, with its service's name between them for an operation, so `Weights_Scales_reading` here. Copy the prototype from `program.h`, since the C types of its parameters and its result depend on what Croft works out about them. This one gives its result through a pointer:

```c
#include "program.h"

croft_int weigh(croft_int weight)
{
    croft_int reading;
    Weights_Scales_reading(weight, &reading);
    return reading;
}
```

Each one checks its own arguments when it starts, against everything its parameters' constraints and contract say, so C can't give it a value that doesn't fit. Say `reading` took `weight: Int where Range(1, 40)`. Calling `Weights_Scales_reading(200, &reading)` from C then stops the program with the same message a call in Croft would give:

```
Scales.reading: weight must satisfy Range(1, 40)
```

It checks even when every call in Croft passes a weight that fits. For that reason a whole number with a `Range` comes as a `croft_int`, however narrow the `Range` is, so the check sees all of the number C passed. A function nothing exports can leave a `Range` check out when every call in Croft passes a number that's known to fit, and then it takes that number in a narrower C type.

A function that nothing calls and nothing exports is left out of `program.c`, and so are the functions a [standard context](24-standard-contexts.md) or a [package](37-packages.md) exports that the program never calls. Those exports are for the Croft code that uses them.
