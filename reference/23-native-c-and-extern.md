# Native C and @extern

Sometimes your program needs C: to draw on a particular machine's screen, read its keyboard or use a C library such as libpq. Croft lets an [adapter](16-ports-and-adapters.md) call C with the `native` keyword, and lets C call back into your program through `@extern`. This chapter covers both, along with the C, assembly and libraries an adapter names in its decorator.

## Calling C

The `native` keyword calls a C function by its own name. Only an adapter can use it, so every call to C goes through a port. Snake's terminal screen hands each of its ports to C:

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

// ...

@adapter(snake.over, native: "terminal.c")
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native text_over(message, points)
}
```

`native: "terminal.c"` tells Croft which C file holds the function, which [Naming the C](#naming-the-c) covers. If you use `native` anywhere outside an adapter, the compiler will give you an error:

```
error: only an adapter can call native code such as `text_show`
```

## The header

Croft calls each native as plain C, so you declare it yourself in a header beside the C file. Croft copies every `.h` in that folder beside the C it writes, and `program.c` includes them. Snake's `terminal.h` declares the natives its adapters call:

```c
/* The natives the snake's adapters call, in terminal.c. A tile is its
   number in `Tile`, and a key is its number in `Key`. */
#ifndef SNAKE_TERMINAL_H
#define SNAKE_TERMINAL_H

void text_clear(void);
void text_tile(int column, int row, int tile);
void text_score(int points);
void text_show(void);
void text_over(const char *message, int points);
int keyboard_key(void);

#endif
```

Include the header from `terminal.c` too, so the C compiler checks each function against its declaration. You only need `program.h` when your C uses one of Croft's names, such as an enum's numbers or a record's struct. Keep headers to portable C89 (`int`, `long`, `double`, `char`, `unsigned char`, no `<stdint.h>`) so the same header builds on every machine.

If no header declares a native, `croft check` tells you where it looked and gives you a line to paste:

```
error: no header declares `native keyboard_key`: Croft looked in `terminal.h`, beside the C files the adapter names. Declare it in a header beside its C file, such as `int keyboard_key(void);`
```

## What C is given

Each value reaches C as a plain C value, and C returns its result the way any C function does. Some of the examples below come from an `arcade` module whose adapters call C in `cabinet.c`.

| Croft | In C |
|---|---|
| nothing | `void`, so a port that takes and returns nothing is `void f(void)` |
| `Bool` | `int`, where any number but 0 is `true` |
| `Int` | any whole-number type that holds the port's `Range`, such as `int` or `long` |
| `Float` | `double` |
| an enum with no fields | `int`, the variant's number, starting at 0 |
| `String` | `const char *`, ended with a NUL |
| `Bytes` | `const unsigned char *`, with the length passed separately |
| a record, list, map or set, or an enum with fields | a `const` pointer to its struct in `program.h` |

For whole numbers, C converts what Croft passes, so one header builds for every target. `int` holds -32768 to 32767 on every machine, and `long` holds any `Int`. Croft doesn't check that the header's type is wide enough for the `Range`, and C will quietly turn a number that doesn't fit into a different one.

### Enums

`program.h` names each variant's number with a `#define` made from the module, the enum and the variant joined by `_`, so Snake's `keyboard_key` can `return snake_Key_Up;` when you press `w`.

Croft checks that a number C returns is one of the enum's variants. If it isn't, the program stops and tells you which native returned it.

## Strings and their Length

A Croft string keeps its length beside its characters, with no NUL at the end, so Croft copies each string it passes to C into room for its longest length plus a NUL. That longest length comes from the `Length` on the port's parameter, so Snake's `text_over` (in [Calling C](#calling-c)) gets its message in room for 41 characters, and can print it like any C string:

```c
void text_over(const char *message, int points)
{
    printf("%s. Final score %d\n", message, points);
}
```

The copy only lasts for the call, so copy it again if your C needs it afterwards. If the port's parameter has no `Length`, `croft check` asks for one:

```
error: `message` is passed to `native text_over` as a C string, so Croft needs its most length to copy it: write `message: String & Length(0, 64)` on the port `snake.over`
```

A string literal written in the call is passed as it is, without a copy. A Croft string can hold a NUL, which would end a C string early, so when C must see every byte, as with a file's path, pass `text.to_bytes()` and `text.length()` instead.

A string C returns is copied into the port's result and cut at the result's `Length`. A null pointer becomes the empty string. The text has to stay where it is until the native returns, so return a literal or a `static` buffer, never a local array:

```croft
@adapter(arcade.player, native: "cabinet.c")
fn player(): String & Length(0, 8) {
  native player_name()
}
```

```c
const char *player_name(void)
{
    return "Sam";
}
```

## Bytes

`Bytes` don't end with anything, so the adapter passes their length with `length()`:

```croft
@adapter(arcade.checksum, native: "cabinet.c")
fn checksum(data: Bytes): Int {
  native tape_sum(data, data.length())
}
```

```c
long tape_sum(const unsigned char *data, long length);
```

A native that returns `Bytes` takes two extra parameters at the end: `out`, where the bytes go, and `room`, how much the result can hold. It returns how many bytes it wrote, and a number below 0 means no bytes. It mustn't write past `room`:

```croft
@adapter(arcade.header, native: "cabinet.c")
fn header(): Bytes & Length(0, 17) {
  native tape_header()
}
```

```c
long tape_header(unsigned char *out, long room);
```

`Bytes` kept in a `let` or another place with its own `Length` get that much room, as strings do.

## Records

A record goes to C as a pointer to its struct in `program.h`, named after its module and itself, so `arcade`'s `Box` is an `arcade_Box`. C reads its fields by their Croft names. When a native returns a record, C writes it through an `out` pointer after the other parameters:

```croft
@adapter(arcade.grown, native: "cabinet.c")
fn grown(box: Box): Box {
  native screen_grown(box)
}
```

```c
void screen_grown(const arcade_Box *box, arcade_Box *out)
{
    out->wide = box->wide * 2;
    out->high = box->high * 2;
}
```

Lists, maps and sets work the same way. Croft checks a record C writes against every constraint on its fields, just as it would a value made in Croft. `Box`'s `high` is `Int & Range(0, 191)`, so if `screen_grown` writes 200 into it, the program stops and tells you which field:

```
Box: high must satisfy Range(0, 191)
```

## Making a Result

C has no way to make a `Result` or an `Option`, so a native can't return one. Have C return a plain value, such as a status code, and make the `Result` in the adapter's body:

```c
/* 0 when it worked, or 1 when the card is missing. */
int disk_save(const char *name)
{
    return name[0] == '\0';
}
```

```croft
@adapter(arcade.save, native: "cabinet.c")
fn save(name: String & Length(0, 12)): Result<Unit, NoCard> {
  let code: Int = native disk_save(name)

  match code {
    0 -> Ok(Unit)
    _ -> Err(NoCard)
  }
}
```

If a `native` call's value would be a `Result`, the compiler will give you an error that shows how:

```
error: `native clock_ticks` can't give back `Result<Int, NoCard>`: C gives back a plain value, and the adapter's body makes the `Result` from it, such as `let value: Int = native clock_ticks()` followed by `Ok(value)`
```

When C returns something else as well, such as the bytes it read, keep that in a `let` and call a second native to find out how it went. A `let` can take its `Length` from a parameter when the result does too, which [Sizes and Length](18-sizes-and-length.md) explains.

## Names in C

A native keeps its own name in C, so Croft keeps its own names out of the way. It names an adapter after its module and itself, so `setup` in a module `screen` is `screen_setup`. If that clashes with a native your program calls, or with anything a header declares, Croft uses `croft_own_screen_setup` instead. The same goes for a module's constants, state and types. Only an [`@extern`](#c-that-calls-the-program) function keeps its C name whatever a header declares.

## Naming the C

An adapter that calls a native names the C file holding it with `native:` after the port, as `@adapter(snake.clear, native: "terminal.c")` does. Every adapter in `text_screen` names `terminal.c`, and so does `keyboard_controls`, since `keyboard_key` is in there too. A target builds each file once, however many of its adapters name it.

### Paths

A path is read from the folder of the `.croft` file the adapter is in. Snake's adapters are in `platform/text_screen.croft`, so `"terminal.c"` means `platform/terminal.c`, and C in a `c` folder beside `platform` would be `native: "../c/terminal.c"`.

The path has to stay inside the project, and the file has to exist. `croft check` points to a misspelt name before anything's built:

```
error: native file `platform/termnal.c` doesn't exist: `termnal.c` is read from the folder of `platform/text_screen.croft`, the file the adapter is in
```

A file can't share a name with one Croft writes, such as `program.c`, `program.h`, `croft.h` or `croft_runtime.c`, and two C files one target builds can't share a name even in different folders.

### Helper C

If your C calls C in another file, add that file to the list so the target builds it too. `native:` takes one path in quotes or a list of them:

```croft
@adapter(snake.show, native: ["terminal.c", "rows.c"])
fn show() {
  native text_show()
}
```

If you leave a helper out, it isn't built, and the linker stops at the call it can't find.

### Headers

Only `.c` files go in `native:`. Croft copies every `.h` in the folder of each C file a target builds, and `program.c` includes the ones that declare a native the program calls. So a header that only one machine can build, such as one that includes `<SDL.h>`, can sit beside C for other machines. Putting a header in the list is an error.

### Building the C

`croft run` builds everything with the target's `cc`, or else the compiler in `CC`, or else `cc`, as optimised strict C89:

```sh
cc -std=c89 -pedantic -Wall -Wextra -Wdeclaration-after-statement -O2
```

Warnings in the C Croft writes are errors. Warnings in your native files are shown but don't stop the build. z88dk's `zcc` takes its own options, so it gets none of these.

## Naming the assembly

An adapter names assembly files with `assembly:`, the same way it names C with `native:`. The paths follow the same [rules](#paths), and each file ends in `.s`, `.S` or `.asm`. An adapter can name only assembly:

```croft
@adapter(sound.beep, assembly: "beep.s")
fn beep(pitch: Int & Range(0, 255)) {
  native beep_now(pitch)
}
```

The adapter's body doesn't change: Croft writes an ordinary C call, and the linker finds the function by name. A header beside the assembly declares it with the C compiler's calling convention, and Croft copies it as it does a header beside C:

```c
/* beep.h, beside beep.s */
void __fastcall__ beep_now(unsigned char pitch);
```

For cc65, the routine's label is the C name with `_` in front, so `beep.s` exports `_beep_now`, and `__fastcall__` brings the last argument in A.

You can also have C call the assembly instead: the native is a C function, and its C calls routines in the `.s` file. That's easier when a routine needs a lot of setting up or shares variables with the C. Numbers are easy to take straight in assembly, but strings, `Bytes` and records arrive as pointers to Croft's own layout, so they're usually easier to take in C first.

A file in the wrong list is an error that tells you which list it goes in:

```
error: native file `beep.s` is assembly: `native:` names only `.c` files, so put it in `assembly:`, as in `@adapter(sound.beep, assembly: "beep.s")`
```

`croft compile` copies the assembly, with every `.h` and `.inc` beside it, into `target/croft/<target>/` beside the C, and `croft run` gives it to the target's `cc`, which hands it to its machine's assembler. `croft check` doesn't read assembly. An assembly file can't share its name, without the ending, with a C file the target builds, since both would build to the same object file.

`croft_uses.inc` names each native the program calls, in the syntax of the target's assembler, so assembly can leave out the rest, as [Leaving out natives the program doesn't call](#leaving-out-natives-the-program-doesnt-call) describes for C.

## C libraries

Your native C can call a C library, such as libpq for Postgres. The adapter names it with `libraries:`, using the name the linker knows it by, so `pq` for libpq:

```croft
// Saves each score in Postgres, through libpq.
module postgres_scores

@adapter(storage.save, native: "postgres.c", libraries: "pq")
fn save(points: Int & Range(0, 999)) {
  native postgres_save(points)
}
```

`libraries:` takes one name in quotes or a list, such as `libraries: ["sdl3", "m"]`. Where the library is installed depends on the machine that builds the program, so you can say that on the target with `include_folders` and `library_folders`:

```toml
[target.desktop]
include_folders = ["/opt/homebrew/opt/libpq/include"]
library_folders = ["/opt/homebrew/opt/libpq/lib"]

[target.desktop.adapters]
storage.save = "postgres_scores.save"
```

Croft doesn't download or build libraries, so install it first with Homebrew, apt or similar. Croft uses the target's folders if you set them. Otherwise, when the compiler builds for this machine, it asks pkg-config (first for `pq`, then `libpq`), and if that finds nothing it links `-lpq` and leaves the linker to look in its usual folders. pkg-config isn't asked for cross-compilers such as `zcc` or `m68k-atari-mint-gcc`, so give those targets their folders. A folder that doesn't start with `/` is read from the project folder.

## What a target builds

A target builds the C of the adapters it takes, both those in its `[target.<name>.adapters]` table and the standard adapters it has by default, and links their libraries once each. An adapter the target doesn't take builds nothing. So Snake's test target builds `terminal.c` for `text_screen` alone, since `scripted_controls` is written in Croft.

## C for one machine

C that only one machine needs goes on adapters of their own, which only that machine's target takes. Snake's Spectrum target takes the adapters in a `spectrum_screen` module, which name `spectrum.c`, so the other targets never build it:

```toml
[target.spectrum]
machine = "spectrum"
cc = "zcc +zx -compiler=sdcc"

[target.spectrum.adapters]
snake."*" = "spectrum_screen.*"
snake.pressed = "spectrum_keys.pressed"
```

C that two machines share goes in both adapters' lists, such as `native: ["board.c", "spectrum.c"]` on one and `native: ["board.c", "terminal.c"]` on the other.

## C in a package

A [package's](24-packages.md) adapters name their C the same way, with paths read from the package's own files. Native names are shared by the whole program, so two packages, or a package and your program, can't define natives with the same name. Put the package's name in front of yours, as in `air_draw_sprite`.

## Leaving out natives the program doesn't call

A target builds each C file whole, so every native in it ends up in the program, even ones it never calls. On an 8-bit machine that can cost more room than you have. To help, `program.h` defines `CROFT_USES_` and the native's name for each native the program calls, such as `#define CROFT_USES_keyboard_key`. Wrap a native in `#ifdef` with its name, and a program that doesn't call it leaves it out:

```c
#ifdef CROFT_USES_keyboard_key
int keyboard_key(void)
{
    /* ... */
}
#endif
```

Croft only sees calls made from Croft adapters. It can't see one native calling another, or your own helpers, so keep that C outside every `#ifdef` or wrap it in all the natives that call it, as in `#if defined(CROFT_USES_text_tile) || defined(CROFT_USES_text_show)`.

## C that calls the program

C outside the program can call into it too, such as a host that runs Snake as WebAssembly and asks for the score after each step. Put `@extern` above a function to let it:

```croft
// The points for `eaten` pieces of food and `steps` survived.
@extern
fn points(eaten: Int & Range(0, 60), steps: Int & Range(0, 999)): Int {
  eaten * 10 + steps
}

fn main() {}
```

An `@extern` function is always kept in `program.c`, with its prototype in `program.h`, even when nothing in Croft calls it. Its C name is its module's name and its own joined by `_`, so `scoring_points` in a package called `scoring`. It takes each whole number as a `croft_int` and returns its result through `out`:

```c
void scoring_points(croft_int p_eaten, croft_int p_steps, croft_int *out);
```

C can pass it any number, so it checks every argument against its parameters' constraints. A call from C that doesn't fit, such as `scoring_points(200, 40, &earned)`, stops the program with the same message a call from Croft would, `points: eaten must satisfy Range(0, 60)`.

`program.c` has its own `main`, so a host with its own `main` builds `program.c` with `-Dmain=croft_program_main` and calls that first if the program needs starting.

`@extern` only goes on a plain function with a body and no type parameters, so you can't use it on a `@port`, `@adapter` or `@task` function or a [named signature](22-named-signatures.md):

```
error: `@extern` can't go on a `@port` function: C outside the program can only call a plain function with a body, such as `fn beep(...) { ... }`
```

`@extern` doesn't let other modules use the function, so add `@export` for that. `@export` on its own doesn't make a function callable from C either.
