# Native C and @extern

Croft code reaches the outside world through [ports](16-ports-and-adapters.md), and an adapter can fill a port with C written by hand. This chapter covers both directions: Croft calling C with `native`, and C calling Croft through `@extern`. It also covers the C side of croft.toml: the C files a target builds, the C libraries they call, and C that belongs to one adapter or to one machine.

## Calling C

`native` calls a C function, and only an [adapter](16-ports-and-adapters.md#filling-a-port) can use it, so every call to C goes through a port. Snake's terminal screen hands each of its ports to C:

```croft
// Draws each frame as lines of text, a character for each cell.
module text_screen

import { Tile } from snake

@adapter(snake.clear)
fn clear() {
  native text_clear()
}

@adapter(snake.tile)
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile) {
  native text_tile(column, row, tile)
}

@adapter(snake.score)
fn score(points: Int & Range(0, 999)) {
  native text_score(points)
}

@adapter(snake.show)
fn show() {
  native text_show()
}

@adapter(snake.over)
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native text_over(message, points)
}
```

Anywhere else, `native` is an error:

```
error: only an adapter can call native code such as `text_show`
```

## What C is given

`croft compile` writes `program.h` beside the C, declaring every native the adapters call. Its prototypes come from the calls. A native gets:

- each whole number by value, as a `croft_int` unless it has a narrow `Range`
- each plain enum, whose variants carry no fields, as its variant's number
- each string as a `croft_string_view`, its characters and length, borrowed for the call
- each `Bytes` as a `croft_bytes_view`, its values and length, borrowed the same way
- anything else by pointer
- a pointer for its result, last

So Snake's `program.h` has:

```c
void keyboard_key(snake_Key *);
void text_clear(croft_unit *);
typedef croft_ranged_i16 text_over_points;
void text_over(croft_string_view, text_over_points, croft_unit *);
typedef croft_ranged_i16 text_score_points;
void text_score(text_score_points, croft_unit *);
void text_show(croft_unit *);
typedef croft_ranged_u8 text_tile_column;
typedef croft_ranged_u8 text_tile_row;
void text_tile(text_tile_column, text_tile_row, snake_Tile, croft_unit *);
```

A function with no result, such as `text_clear`, still gets a `croft_unit *` last, which it can ignore.

### Whole numbers

`column` is a parameter with the port's `Range(0, 39)`, which fits in a byte, so it comes as a `croft_ranged_u8`. `points` has `Range(0, 999)`, which needs 16 bits, so it comes as a `croft_ranged_i16`. Each whole number with a `Range` comes as the first of `croft_ranged_u8`, `croft_ranged_i8`, `croft_ranged_i16` and `croft_ranged_u16` that holds all of it, and as a `croft_int` when none does or it has no `Range`. A whole number has a `Range` here when it names a parameter, `let` or loop counter written with one, reads a field written with one, or calls a function whose result is written with one. Arithmetic such as `row + 1` has no `Range` of its own, so give it a `let` with one first if the native should take it narrow.

Where `int` has 16 bits, as on the Z80 and the 6502, the `croft_ranged_*` types are that narrow, so the call passes one or two bytes where a `croft_int` takes four. Everywhere else they're a `croft_int`. The number has always been checked against its `Range` before the call, so it fits.

Each whole number also has a type name of its own, made of the native's name and the argument's, such as `text_tile_column`. An argument that isn't a name is named after its place instead, counted from 1, such as `zx_print_at_argument_2`. Declare the native's parameters with these names, since a `Range` can read a constant that a target [sets in croft.toml](18-sizes-and-length.md#sizes-a-target-sets), and the C type can then change from target to target. With Snake's grid and screen made constants, a Spectrum target could have its `column` in a byte where a desktop needs 16 bits, and C that declares `text_tile_column column` builds for both.

### Enums

A plain enum comes as its variant's number, 0 for the first, in the enum's own C type, a `croft_u8`. `program.h` names each number with a `#define`, the module's name, the enum's and the variant's joined by `_`:

```c
typedef croft_u8 snake_Tile;
#define snake_Tile_Empty 0
#define snake_Tile_Body 1
#define snake_Tile_Head 2
#define snake_Tile_Food 3
```

A native giving back such an enum writes its number the same way. Snake's terminal C uses both, drawing a tile by its number and reading a key:

```c
void text_tile(text_tile_column column, text_tile_row row, snake_Tile tile, croft_unit *out)
{
    static const char shown[] = ".o@*";

    (void) out;
    cells[row][column] = shown[tile];
    /* ... */
}

void keyboard_key(snake_Key *out)
{
    int c = getchar();
    /* ... */
    switch (c) {
    case 'w': *out = snake_Key_Up; break;
    case 's': *out = snake_Key_Down; break;
    case 'a': *out = snake_Key_Left; break;
    case 'd': *out = snake_Key_Right; break;
    case 'q': case EOF: *out = snake_Key_Quit; break;
    default: *out = snake_Key_Nothing; break;
    }
}
```

`shown` keeps the same order as `Tile`'s variants, so a tile's number picks its character. An enum whose variants carry fields comes by pointer, like any other value.

### Strings and Bytes

A `croft_string_view` isn't ended with a NUL, so read its `length`. Snake prints the message the game ended with this way:

```c
void text_over(croft_string_view message, text_over_points points, croft_unit *out)
{
    (void) out;
    fwrite(message.text, 1, (size_t) message.length, stdout);
    printf(". Final score %ld\n", (long) points);
}
```

A native giving back `Bytes`, alone or in a `Result`, is given a `croft_bytes_writer *` before that last pointer. The writer says where the values go, where their length goes, and how many there's room for, which is as many as the result keeps. The last pointer is then for the `Result` without the bytes. `std.stdio_files` reads a file this way:

```c
void croft_files_read(croft_string_view, croft_files_read_most, croft_bytes_writer *, croft_result_unit_error *);
```

Read `program.h` after `croft compile` for the exact prototypes, and include it in the native's C file, so the C compiler reports a type that doesn't match.

## Native C files

`native` lists a target's own C files, and `croft compile` copies them beside the generated C:

```toml
[package]
name = "snake"
version = "0.1.0"

[target.desktop]
native = ["platform/terminal.c"]

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"
```

A native file can't share a name with a file Croft writes there, such as `program.c`, `program.h`, `croft.h` or `croft_runtime.c`, whatever its case. `croft check` reports one that would replace one of Croft's own, on its line in croft.toml. Two native files in one target can't share a file name either, even in different folders, since they'd overwrite each other.

`croft run` builds everything with the target's `cc`, or else the compiler named by `CC`, or else `cc`, as optimised strict C89:

```sh
cc -std=c89 -pedantic -Wall -Wextra -Wdeclaration-after-statement -O2
```

Every warning is an error in the C Croft writes, standard adapters included. In native files the warnings are shown, but don't stop the build. z88dk's `zcc` takes its own options, so it gets none of these.

On a ZX Spectrum, a program that prints nothing through `std.console` or `debug` has z88dk's console sent through the ROM, which prints in 32 columns, so that z88dk's own console, with its 64-column font, isn't built in. If your native C prints through z88dk's console itself, with `printf` for example, add `-DCROFT_Z88DK_CONSOLE` to the target's `cc` to keep it.

## C libraries

Native C can call a C library, such as libpq for Postgres. List it in the target's `libraries`, by the name the linker uses for it, so `pq` for libpq:

```toml
[package]
name = "scores"
version = "0.1.0"

[target.desktop]
native = ["postgres.c"]
libraries = ["pq"]
include_folders = ["/opt/homebrew/opt/libpq/include"]
library_folders = ["/opt/homebrew/opt/libpq/lib"]
```

The library has to be installed already, from Homebrew, apt or similar. Croft doesn't download or build it. Croft finds each library in one of three ways:

1. If the target sets `include_folders` or `library_folders`, it uses those folders.
2. Otherwise, if the target's compiler builds for this machine, it asks pkg-config, first for `pq` and then for `libpq`.
3. If neither finds it, the library is linked as `-lpq`, and the linker looks in its usual folders.

Libraries are linked after the program's own files, which is the order the linker needs. A library's header folders are given to GCC and Clang as system headers, so warnings inside the library's own headers aren't shown. A folder that doesn't start with `/` is read from the project folder.

pkg-config only knows about this machine's libraries, so Croft doesn't ask it when a target builds with a cross-compiler such as `m68k-atari-mint-gcc` or z88dk's `zcc`. Give those targets their folders. If the build fails after a library was linked by name alone, the error says which one Croft didn't find and suggests setting the folders. The standard adapters find their libraries the same way: `std.curl_http` links `curl`.

## C for one adapter

A target's `native` and `libraries` are built into every program for that target. When C belongs to one adapter module, give it an `[adapter.<module>]` table instead, and a target builds and links it only when it takes an adapter from that module. Snake's `terminal.c` belongs to its terminal screen:

```toml
[package]
name = "snake"
version = "0.1.0"

# The terminal's C, built only on targets that take adapters from
# `text_screen`.
[adapter.text_screen]
native = ["platform/terminal.c"]

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

[target.test.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "scripted_controls.pressed"
std.random.between = "fixed_random.between"
```

`terminal.c` also holds `keyboard_controls`'s native, which works here because every target that reads the keyboard draws on the terminal too. The C files must be inside the project folder, and `croft check` reports a table that names no adapter module of the program.

Croft copies the files in an `[adapter]` table beside the generated C with the package's name in front, so Snake's `terminal.c` becomes `snake_terminal.c`. Two packages can then each have a `storage.c`. A [package's](24-packages.md) `[adapter]` tables travel with it, and its files get the same names whether a program that uses it is built or the package is built with its own targets. So when one of those C files includes another, it uses that name: `#include "snake_terminal.h"`. The files in a target's own `native` list keep their names.

The program's own targets still say where libraries are, with `include_folders` and `library_folders`, since where a library is installed depends on the machine that builds the program.

Native function names are shared by the whole program, so a package and the program, or two packages, can't call native functions of the same name. `croft check` reports the second one. Package authors should put the package's name in front of theirs, as in `air_draw_sprite`.

## C for each machine

An adapter's C is often mostly the same on every machine, with a part that isn't, such as the code that draws on the screen. Rather than writing an adapter for each machine, give the adapter's table a table for each machine, and say in each target which machine it's for with `machine`:

```toml
[package]
name = "snake"
version = "0.1.0"

[adapter.text_screen.terminal]
native = ["platform/terminal.c"]

[adapter.text_screen.spectrum]
native = ["platform/spectrum.c"]

[target.desktop]
machine = "terminal"

[target.desktop.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
std.random.between = "std.seeded_random.between"

[target.spectrum_48k]
machine = "spectrum"
cc = "zcc +zx -compiler=sdcc"

[target.spectrum_48k.adapters]
snake.clear = "text_screen.clear"
snake.tile = "text_screen.tile"
snake.score = "text_screen.score"
snake.show = "text_screen.show"
snake.over = "text_screen.over"
snake.pressed = "keyboard_controls.pressed"
```

The Spectrum target needs no line for `std.random`, since `std.seeded_random` is the default there. A machine's table takes `native` and `libraries`, like the adapter's own table. A target that takes an adapter from the module builds the C in the adapter's own table on every machine, and adds the C for its machine. A machine's name is made of ASCII letters, digits, `_` and `-`, like a target's.

When a target takes an adapter from a module that has machine tables, it has to say which machine it's for, and the adapter needs a table for that machine. Otherwise `croft check` reports it:

```
error: `text_screen` has C for the machines `spectrum` and `terminal`, but target `test` doesn't say which machine it's for: add one under `[target.test]`, such as `machine = "spectrum"`
```

An adapter with no machine tables builds the same C on every target, whatever its `machine` says.

## Leaving out natives the program doesn't call

Croft leaves out the C for an adapter that nothing in the program can call, but it builds native C files whole. So a package's native C is in every program that uses the package, even the natives that program never calls. On an 8-bit machine that can cost more than the program has room for.

To help with that, `program.h` defines `CROFT_USES_` followed by the native's name for each native the program calls. Snake's desktop target calls them all:

```c
/* The natives the program calls, so native C can leave out the rest with `#ifdef`. */
#define CROFT_USES_croft_random_between
#define CROFT_USES_keyboard_key
#define CROFT_USES_text_clear
#define CROFT_USES_text_over
#define CROFT_USES_text_score
#define CROFT_USES_text_show
#define CROFT_USES_text_tile
```

Wrap a native in `#ifdef` with its name, and a program that doesn't call it leaves it out:

```c
#ifdef CROFT_USES_keyboard_key
void keyboard_key(snake_Key *out)
{
    /* ... */
}
#endif
```

A native counts as called when the program can still reach it once Croft has left out the functions nothing calls. Each target works this out for itself, so a native can be defined for one target and not for another.

Croft only sees the calls a Croft adapter makes. It can't see one native's C calling another, or a helper of your own. So keep that C outside every `#ifdef`, or wrap it in all the natives that call it: `#if defined(CROFT_USES_text_tile) || defined(CROFT_USES_text_show)`. A `static` helper only one native calls goes inside that native's `#ifdef`, or the C compiler warns that it's unused in programs that leave the native out.

## C that calls the program

C outside the program can call into it too, such as a host that runs Snake as WebAssembly and asks for the score after each step, or a test harness. `@extern` above a function lets it:

```croft
// Scores a game of Snake for a host written in C, such as a page that
// runs the game as WebAssembly and asks for the score after each step.

// The points for `eaten` pieces of food and `steps` survived.
@extern
fn points(eaten: Int & Range(0, 60), steps: Int & Range(0, 999)): Int {
  eaten * 10 + steps
}

fn main() {}
```

An `@extern` function is always kept in `program.c`, with its prototype in `program.h`, even when nothing in Croft calls it, and so is whatever it calls. Its C name is its module's name and its own joined by `_`, so `scoring_points` in a package called `scoring`:

```c
void scoring_points(croft_int p_eaten, croft_int p_steps, croft_int *out);
```

C may pass it any number, so it takes each whole number as a `croft_int`, however narrow its `Range`, and checks every argument itself, against everything its parameters' constraints say. A call from C that doesn't fit stops the program with the same message a call in Croft would give:

```c
#include <stdio.h>
#include "program.h"

int main(void)
{
    croft_int earned;

    scoring_points(3, 40, &earned);
    printf("%ld\n", (long) earned);
    scoring_points(200, 40, &earned);
    printf("%ld\n", (long) earned);
    return 0;
}
```

```
70
points: eaten must satisfy Range(0, 60)
```

`program.c` has a `main` of its own, which starts the program, so a host with its own `main` builds `program.c` with `-Dmain=croft_program_main` and calls that first if the program needs starting.

C's calls are out of the compiler's sight, so an `@extern` function's parameters and result keep the sizes written on them rather than ones worked out from Croft's calls. When Croft calls it with arguments it has already checked, those calls go to a second version that doesn't check them again, and takes each number in the narrowest C type that fits.

`@extern` goes on a function with a body and no type parameters, and not on a `@port`, `@adapter` or `@task` function or a [named signature](22-named-signatures.md):

```
error: `@extern` can't go on a `@port` function: C outside the program can only call a plain function with a body, such as `fn beep(...) { ... }`
```

`@extern` doesn't let other modules use the function: write `@export` above it too for that. And `@export` alone doesn't make a function callable from C. An exported function is built like any other, and left out of `program.c` when nothing calls it, as are the functions a [standard module](17-standard-modules.md) or a [package](24-packages.md) exports that the program never calls.
