# Native C and @extern

Croft code reaches the outside world through [ports](16-ports-and-adapters.md), and an adapter can fill a port with C written by hand. This chapter covers both directions: Croft calling C with `native`, and C calling Croft through `@extern`. It also covers the C an adapter names in its decorator: the files a target builds, the C libraries they call, and C for one machine.

## Calling C

`native` calls a C function, and only an [adapter](16-ports-and-adapters.md#filling-a-port) can use it, so every call to C goes through a port. Snake's terminal screen hands each of its ports to C:

```croft
// Draws each frame as lines of text, a character for each cell.
module text_screen

import { Tile } from snake

@adapter(snake.clear, native: "terminal.c")
fn clear() {
  native text_clear()
}

@adapter(snake.tile, native: "terminal.c")
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile) {
  native text_tile(column, row, tile)
}

@adapter(snake.score, native: "terminal.c")
fn score(points: Int & Range(0, 999)) {
  native text_score(points)
}

@adapter(snake.show, native: "terminal.c")
fn show() {
  native text_show()
}

@adapter(snake.over, native: "terminal.c")
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native text_over(message, points)
}
```

Each adapter names the C file that holds its native, `terminal.c` here, which [Naming the C](#naming-the-c) covers. Anywhere else, `native` is an error:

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
void croft_files_read(croft_string_view, croft_files_read_most, crof## Naming the C

An adapter that calls a native names the C file holding it with `native:`, after the port. Snake's `clear` calls `text_clear`, which is in `terminal.c`:

```croft
@adapter(snake.clear, native: "terminal.c")
fn clear() {
  native text_clear()
}
```

Every adapter of `text_screen` names `terminal.c` the same way, and so does `keyboard_controls`, since `keyboard_key` is in there too. A target that takes several of them builds the file once.

### Paths

A path is read from the folder of the `.croft` file the adapter is in. Snake's adapters are in `platform/text_screen.croft`, so `"terminal.c"` is `platform/terminal.c`, and C kept in a `c` folder beside `platform` would be named like this:

```croft
@adapter(snake.clear, native: "../c/terminal.c")
fn clear() {
  native text_clear()
}
```

The path has to stay inside the project, so the C goes wherever the project does. `croft check` reports one that leaves it, at its string:

```
error: native file `../../outside.c` isn't inside the project: an adapter's C files must be, so they go wherever the project does. The path is read from the folder of `platform/text_screen.croft`, the file the adapter is in
```

A file that isn't there is an error from `croft check` too, so a misspelt name shows up before anything's built:

```
error: native file `platform/termnal.c` doesn't exist: `termnal.c` is read from the folder of `platform/text_screen.croft`, the file the adapter is in
```

A file's name is made of ASCII letters, digits, `_`, `-` and `.`, and doesn't start with `-` or `.`. It can't share a name with a file Croft writes beside it, such as `program.c`, `program.h`, `croft.h` or `croft_runtime.c`, whatever its case:

```
error: native file `program.c` would replace Croft's own `program.c` in each target's folder: rename it
```

Two C files that one target builds can't share a name either, even in different folders, since they'd overwrite each other. `croft compile` says which two they are.

### Helper C

C that an adapter's C calls goes in the same list, so the target builds it as well. When Snake's `text_show` prints each row with `show_row` from `rows.c`, `show` names both files:

```croft
@adapter(snake.show, native: ["terminal.c", "rows.c"])
fn show() {
  native text_show()
}
```

`native:` takes one path in quotes or a list of them. A helper left out of the list isn't built, and the linker then stops at the call it can't find.

### Headers

Only `.c` files go in `native:`. Croft copies every `.h` in the folder of each C file a target builds beside the generated C, so `terminal.c` can include `rows.h` with no line of its own:

```c
#include <stdio.h>
#include "program.h"
#include "rows.h"
```

A header in the list is an error that says so:

```
error: native file `terminal.h` is a header: `native:` names only `.c` files, and Croft copies every `.h` in the folder of a C file it builds
```

### Building the C

`croft run` builds everything with the target's `cc`, or else the compiler named by `CC`, or else `cc`, as optimised strict C89:

```sh
cc -std=c89 -pedantic -Wall -Wextra -Wdeclaration-after-statement -O2
```

Every warning is an error in the C Croft writes, standard adapters included. In native files the warnings are shown, but don't stop the build. z88dk's `zcc` takes its own options, so it gets none of these.

On a ZX Spectrum, a program that prints nothing through `std.console` or `debug` has z88dk's console sent through the ROM, which prints in 32 columns, so that z88dk's own console, with its 64-column font, isn't built in. If your native C prints through z88dk's console itself, with `printf` for example, add `-DCROFT_Z88DK_CONSOLE` to the target's `cc` to keep it.

## C libraries

Native C can call a C library, such as libpq for Postgres. The adapter names it with `libraries:`, by the name the linker uses for it, so `pq` for libpq:

```croft
// Saves each score in Postgres, through libpq.
module postgres_scores

@adapter(storage.save, native: "postgres.c", libraries: "pq")
fn save(points: Int & Range(0, 999)) {
  native postgres_save(points)
}
```

`libraries:` takes one name in quotes or a list of them, such as `libraries: ["sdl3", "m"]`, and `native:` and `libraries:` can come in either order after the port. Where the library is installed depends on the machine that builds the program, so the target says that, with `include_folders` and `library_folders`:

```toml
[package]
name = "scores"
version = "0.1.0"

[target.desktop]
include_folders = ["/opt/homebrew/opt/libpq/include"]
library_folders = ["/opt/homebrew/opt/libpq/lib"]

[target.desktop.adapters]
storage.save = "postgres_scores.save"
```

The library has to be installed already, from Homebrew, apt or similar. Croft doesn't download or build it. Croft finds each library in one of three ways:

1. If the target sets `include_folders` or `library_folders`, it uses those folders.
2. Otherwise, if the target's compiler builds for this machine, it asks pkg-config, first for `pq` and then for `libpq`.
3. If neither finds it, the library is linked as `-lpq`, and the linker looks in its usual folders.

Libraries are linked after the program's own files, which is the order the linker needs. A library's header folders are given to GCC and Clang as system headers, so warnings inside the library's own headers aren't shown. A folder that doesn't start with `/` is read from the project folder.

pkg-config only knows about this machine's libraries, so Croft doesn't ask it when a target builds with a cross-compiler such as `m68k-atari-mint-gcc` or z88dk's `zcc`. Give those targets their folders. If the build fails after a library was linked by name alone, the error says which one Croft didn't find and suggests setting the folders. The standard adapters find their libraries the same way: `std.curl_http` links `curl`.

## What a target builds

A target builds the C files of the adapters it takes, the ones on its `[target.<name>.adapters]` lines and the standard adapters it has by default, and links their libraries. It builds each file once, however many of those adapters name it, and links each library once. An adapter the target doesn't take builds nothing, even when another target takes it.

So Snake's desktop target builds `terminal.c` once for `text_screen` and `keyboard_controls`. Its test target builds `terminal.c` for `text_screen` alone, since `scripted_controls` is all Croft. The C files keep their own names beside the generated C, and a [package's](24-packages.md#packages-with-ports-and-native-c) are copied with the package's name in front.

## C for one machine

C that only one machine needs goes on an adapter of its own, which that machine's target takes. A ZX Spectrum draws Snake with a `spectrum_screen` module whose adapters name `spectrum.c`:

```croft
// Draws each frame on the Spectrum's screen, a character for each cell.
module spectrum_screen

import { Tile } from snake

@adapter(snake.clear, native: "spectrum.c")
fn clear() {
  native zx_clear()
}

@adapter(snake.tile, native: "spectrum.c")
fn tile(column: Int & Range(0, 39), row: Int & Range(0, 23), tile: Tile) {
  native zx_tile(column, row, tile)
}

@adapter(snake.score, native: "spectrum.c")
fn score(points: Int & Range(0, 999)) {
  native zx_score(points)
}

@adapter(snake.show, native: "spectrum.c")
fn show() {
  native zx_show()
}

@adapter(snake.over, native: "spectrum.c")
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native zx_over(message, points)
}
```

The Spectrum's target takes those adapters, and a `spectrum_keys` module that reads its keyboard from the same file. It builds `spectrum.c` alone, and Snake's other two targets never build it:

```toml
[target.spectrum]
machine = "spectrum"
cc = "zcc +zx -compiler=sdcc"

[target.spectrum.adapters]
snake."*" = "spectrum_screen.*"
snake.pressed = "spectrum_keys.pressed"
```

C that two machines share goes in both adapters' lists, such as `native: ["board.c", "spectrum.c"]` on the Spectrum's and `native: ["board.c", "terminal.c"]` on the terminal's. Each target builds `board.c` with its own machine's file.

## C in a package

A [package's](24-packages.md#packages-with-ports-and-native-c) adapters name their C the same way, with paths read from the package's own `.croft` files, and a program builds that C on the targets that take those adapters.

Native function names are shared by the whole program, so a package and the program, or two packages, can't call native functions of the same name. `croft check` reports the second one. Package authors should put the package's name in front of theirs, as in `air_draw_sprite`.

## Where C used to go

Before 0.19, a target listed its C under `native` and `libraries`, and croft.toml gave an adapter module's C in an `[adapter.<module>]` table, with a table for each machine. Each of those is now an error from `croft check` that shows the `@adapter(...)` line to write, built from your own files:

```
error: `native` and `libraries` don't go under `[target.desktop]` any more: an adapter names its own C, and a target builds the C of the adapters it takes. Put each file on the adapters that call its natives, such as `@adapter(snake.clear, native: ["terminal.c"])` above `fn clear` in `platform/text_screen.croft`, since a path is read from the folder of the adapter's file.
```

An `[adapter.<module>]` table gets the same kind of line:

```
error: croft.toml doesn't take `[adapter.text_screen]` any more: an adapter names its own C, as in `@adapter(snake.clear, native: ["terminal.c"])` above `fn clear` in `platform/text_screen.croft`, since a path is read from the folder of the adapter's file. A target builds that C when it takes the adapter, and Croft copies every `.h` beside it.
```

A table for one machine says to give that machine an adapter of its own:

```
error: croft.toml doesn't take `[adapter.text_screen.spectrum]` any more: C for one machine goes on an adapter of its own, such as one in a module `text_screen_spectrum` that names `native: ["spectrum.c"]`, and the adapters table of the machine's target takes that adapter.
```

`test` doesn't say which machine it's for: add one under `[target.test]`, such as `machine = "spectrum"`
```

An adapter with no machine tables builds the same C on every target, whatever its `machine` says.

## Leaving out natives the program doesn't call

A target builds each C file its adapters name whole, so every native in the file is in the program, even the ones the program never calls. A package's C file is in every program whose target takes one of its adapters. On an 8-bit machine that can cost more than the program has room for.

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
