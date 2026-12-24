# Native C and @extern

Croft code reaches the outside world through [ports](16-ports-and-adapters.md), and an adapter can fill a port with C written by hand. This chapter covers both directions: Croft calling C with `native`, and C calling Croft through `@extern`. It also covers the C an adapter names in its decorator: the files a target builds, the assembly it builds with them, the C libraries they call, and C for one machine.

## Calling C

`native` calls a C function by its own name, and only an [adapter](16-ports-and-adapters.md#filling-a-port) can use it, so every call to C goes through a port. Snake's terminal screen hands each of its ports to C:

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

## The header

Croft calls each native by its own name, as plain C, so you declare it yourself in a header beside the C file the adapter names. Croft copies every `.h` in that folder beside the C it writes, and `program.c` includes each one after `program.h`. Snake's `terminal.h` declares the natives its adapters call:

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

`terminal.c` includes it too, so the C compiler checks that each function matches its declaration:

```c
#include <stdio.h>
#include "program.h"
#include "terminal.h"
```

C only needs `program.h` when it uses one of Croft's names, such as an enum's numbers or a record's struct, and a header that names one includes `program.h` itself. Keep headers to portable C89, with types such as `int`, `long`, `double`, `char` and `unsigned char` and no `<stdint.h>`, so the same header builds on every machine.

A native that no header declares is an error from `croft check`, which says where it looked and gives a line to paste:

```
error: no header declares `native keyboard_key`: Croft looked in `terminal.h`, beside the C files the adapter names. Declare it in a header beside its C file, such as `int keyboard_key(void);`
```

## What C is given

Each value reaches C as a plain C value, and C gives its result back the way any C function does. Snake only needs a few kinds, so some of the examples below fill the ports of an `arcade` module, whose adapters call C in `cabinet.c`.

### Nothing

A port that gives nothing back is a `void` function in C, and one that takes nothing has `void` in its brackets:

```c
void text_clear(void);
```

### Flags

A `Bool` goes either way as an `int`. Any number but 0 that C gives back is `true`:

```c
int keyboard_ready(void);
```

### Whole numbers

A whole number goes as whatever type the header gives it, since C converts what Croft passes, so one header builds for every target. `int` holds -32768 to 32767 on every machine, and `long` holds any `Int`:

```c
void text_score(int points);
long clock_ticks(void);
```

Pick a type that holds all of the port's `Range`, which is `Range(0, 999)` for `points` here. Croft doesn't check that the header's type is wide enough, and C turns a number that doesn't fit into a different one without any warning.

### Floats

A `Float` is a `double`:

```c
double sound_fade(double level);
```

### Enums

A plain enum, whose variants carry no fields, goes as its variant's number, 0 for the first, and C gives one back the same way. `program.h` names each number with a `#define` of the module's name, the enum's and the variant's joined by `_`, such as `snake_Key_Up`, which `keyboard_key` gives back:

```c
int keyboard_key(void)
{
    int c = getchar();
    int rest = c;

    while (rest != '\n' && rest != EOF) {
        rest = getchar();
    }
    switch (c) {
    case 'w': return snake_Key_Up;
    case 's': return snake_Key_Down;
    case 'a': return snake_Key_Left;
    case 'd': return snake_Key_Right;
    case 'q': case EOF: return snake_Key_Quit;
    default: return snake_Key_Nothing;
    }
}
```

`text_tile` takes a `Tile` the same way, and its `shown` keeps the order of `Tile`'s variants, so a tile's number picks its character:

```c
void text_tile(int column, int row, int tile)
{
    static const char shown[] = ".o@*";

    cells[row][column] = shown[tile];
    if (column + 1 > used_columns) {
        used_columns = column + 1;
    }
    if (row + 1 > used_rows) {
        used_rows = row + 1;
    }
}
```

A number C gives back is checked to be one of the enum's variants, so a `match` on it can't be handed one that isn't. When it isn't, the program stops and says which native gave it back.

An enum whose variants carry fields goes by pointer, as a record does.

### Strings

A string goes as a C string, ended with a NUL. A string C gives back is a `const char *`:

```c
void text_over(const char *message, int points);
const char *player_name(void);
```

[Strings and their Length](#strings-and-their-length) says how Croft copies them each way.

### Bytes

`Bytes` go as a pointer to their first byte, and the adapter passes how many there are as an argument of its own. C gives `Bytes` back by writing them at `out`, which has room for `room`, and saying how many it wrote:

```c
long tape_sum(const unsigned char *data, long length);
long tape_header(unsigned char *out, long room);
```

### Records, lists and maps

A record, list, map or set goes as a `const` pointer to its type in `program.h`. One that C gives back is written through a pointer called `out`, after the other parameters:

```c
long screen_area(const arcade_Box *box);
void screen_grown(const arcade_Box *box, arcade_Box *out);
```

## Strings and their Length

A Croft string keeps its length beside its characters, with no NUL after them, so Croft copies each string it passes into room for its most length and a NUL. The most length comes from the `Length` on the port's parameter, as on Snake's `over`:

```croft
@adapter(snake.over, native: "terminal.c")
fn over(message: String & Length(0, 40), points: Int & Range(0, 999)) {
  native text_over(message, points)
}
```

So `text_over` is given its message in room for 41 characters, and prints it as it would any C string:

```c
void text_over(const char *message, int points)
{
    printf("%s. Final score %d\n", message, points);
}
```

The copy only lasts for the call, so C that wants the string afterwards copies it again. When the port's parameter has no `Length`, `croft check` asks for one:

```
error: `message` is passed to `native text_over` as a C string, so Croft needs its most length to copy it: write `message: String & Length(0, 64)` on the port `snake.over`
```

A string literal written in the call is passed as it is, with no copy:

```croft
@adapter(arcade.title, native: "cabinet.c")
fn title() {
  native screen_title("Sam and the Scientists")
}
```

A Croft string can hold a NUL, which would end a C string early. When C must see every byte, as it must for a file's path, the adapter passes the string's bytes and its length instead, as `std.files` does with `native croft_files_exists(path.to_bytes(), path.length())`.

A string C gives back is copied into the port's result, up to the result's `Length`, and cut there. A null pointer gives the empty string. The text has to stay where it is until the native returns, so give back a literal or a `static` buffer, never a local array:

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

### Keeping a string from C

An adapter can keep a string from C in a `let` with a `Length` of its own before it makes the result. The `let` gets room for its whole `Length`, so `text` holds all of the 95-character message of the day:

```croft
@adapter(arcade.motd, native: "cabinet.c")
fn motd(): Option<String & Length(0, 120)> {
  let text: String & Length(0, 120) = native motd_text()

  if native motd_off() {
    None
  }

  Some(text)
}
```

```c
static const char motd[] = "Free play all weekend on every cabinet in the hall, and the high score table is wiped on Monday";

const char *motd_text(void)
{
    return motd;
}
```

A program that prints `motd()` prints the whole line:

```
Free play all weekend on every cabinet in the hall, and the high score table is wiped on Monday
```

The same goes for any place with a `Length` of its own: an argument whose parameter has one, a field of a record, a single-value type or an enum's variant, `Some`, `Ok` and a list item. Passed to a function whose parameter is `String & Length(0, 120)`, the string arrives whole:

```croft
fn length_of(text: String & Length(0, 120)): Int {
  text.length()
}

@adapter(arcade.motd_length, native: "cabinet.c")
fn motd_length(): Int {
  length_of(native motd_text())
}
```

`motd_length()` gives back 95:

```
95
```

A string longer than the place's `Length` is cut at it, as a port's result is. A `let` of `Length(0, 20)` keeps the first 20 characters:

```croft
@adapter(arcade.headline, native: "cabinet.c")
fn headline(): String & Length(0, 20) {
  let text: String & Length(0, 20) = native motd_text()
  text
}
```

```
Free play all weeken
```

Only the most length cuts a string. A string shorter than the least length stops the program with the place's message, so C that gives back `"SM"` for a `let text: String & Length(3, 3)` in the adapter for `initials` prints:

```
initials: let text must satisfy Length(3, 3)
```

### Strings from C in 0.20.0

Croft 0.20.0 kept a string from C anywhere but the port's result in a shared buffer of 32 characters, so `motd()` above printed `Free play all weekend on every c`. A program written for 0.20.0 that keeps a string or `Bytes` from C in a `let`, an argument, a field, `Some`, `Ok` or a list needs Croft 0.20.1, which gives each the room of its own `Length`.

## Bytes

`Bytes` don't end with anything, so C needs their length as well as their first byte. The adapter passes it with `length()`:

```croft
@adapter(arcade.checksum, native: "cabinet.c")
fn checksum(data: Bytes): Int {
  native tape_sum(data, data.length())
}
```

```c
long tape_sum(const unsigned char *data, long length)
{
    long total = 0;
    long index;

    for (index = 0; index < length; index++) {
        total += data[index];
    }
    return total;
}
```

A native that gives back `Bytes` takes two more parameters after the others: where the bytes go and how much room there is, which is as much as the port's result keeps. It gives back how many it wrote, and a number below 0 gives no bytes. It must never write past `room`:

```croft
@adapter(arcade.header, native: "cabinet.c")
fn header(): Bytes & Length(0, 17) {
  native tape_header()
}
```

```c
/* A tape's header is 17 bytes: its type, its name and three numbers. */
long tape_header(unsigned char *out, long room)
{
    long count = 0;

    while (count < 17 && count < room) {
        out[count] = (unsigned char) tape_next();
        count++;
    }

    return count;
}
```

`Bytes` from C kept in a `let`, an argument, a field, `Some`, `Ok` or a list item get the room of that place's `Length`, and `room` is that `Length` too. Here `room` is 120, so `tape_motd` writes all 95 bytes of the message:

```croft
@adapter(arcade.header, native: "cabinet.c")
fn header(): Option<Bytes & Length(0, 120)> {
  let data: Bytes & Length(0, 120) = native tape_motd()

  if native motd_off() {
    None
  }

  Some(data)
}
```

```c
long tape_motd(unsigned char *out, long room)
{
    long count = (long) strlen(motd);

    if (count > room) {
        count = room;
    }

    memcpy(out, motd, (size_t) count);
    return count;
}
```

A program that prints how many bytes the `Some` holds prints:

```
95 bytes
```

Croft 0.20.0 gave these only 64 bytes of room, so the same program printed `64 bytes` there.

## Records

A record goes to C as a pointer to its struct in `program.h`, named after its module and itself, so `arcade`'s `Box` is an `arcade_Box`. C reads its fields by their Croft names:

```croft
@adapter(arcade.area, native: "cabinet.c")
fn area(box: Box): Int {
  native screen_area(box)
}

@adapter(arcade.grown, native: "cabinet.c")
fn grown(box: Box): Box {
  native screen_grown(box)
}
```

```c
long screen_area(const arcade_Box *box)
{
    return box->wide * box->high;
}

void screen_grown(const arcade_Box *box, arcade_Box *out)
{
    out->wide = box->wide * 2;
    out->high = box->high * 2;
}
```

A list, map or set goes the same way, as the struct `program.h` has for it.

A record C writes is checked once C has written it, against every constraint its fields have, as a value made in Croft would be. `Box`'s `high` is `Int & Range(0, 191)`, so if `screen_grown` writes 200 into it, the program stops there and says which field:

```
Box: high must satisfy Range(0, 191)
```

`high` is held in an `unsigned char`, since its `Range` fits one, so C can't write anything past 255 into it at all. The same goes for the records in a list, map or set C writes.

## Making a Result

C has no way to make a `Result` or an `Option`, so a native can't give one back. C gives back a plain value, and the adapter's body makes the `Result` from it. A `native` call whose value would be a `Result` is an error that shows how:

```
error: `native clock_ticks` can't give back `Result<Int, NoCard>`: C gives back a plain value, and the adapter's body makes the `Result` from it, such as `let value: Int = native clock_ticks()` followed by `Ok(value)`
```

C can give back a number that says how it went, which the adapter turns into the error:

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

### Bytes in a Result

When C gives back something else as well, such as the bytes it read, the adapter keeps that in a `let` and asks a second native how it went. A `let` in an adapter can take its `Length` from a parameter when the adapter's result takes its `Length` from the same one, as [Sizes and Length](18-sizes-and-length.md#a-result-as-long-as-a-parameter) explains, and it then gets as much room as the result:

```croft
@adapter(arcade.load, native: "cabinet.c")
fn load(most: Int & Range(1, 64)): Result<Bytes, Silent> & Length(0, most) {
  let data: Bytes & Length(0, most) = native tape_read(most)

  if native tape_silent() {
    Err(Silent)
  }

  Ok(data)
}
```

```c
long tape_read(long most, unsigned char *out, long room);
int tape_silent(void);
```

C's `room` is never more than `most`, and `data` is made in the result itself, so its bytes are never copied. `std.files`'s `read`, `read_part` and `read_from` keep what they read the same way.

## Adapters written where they're called

An adapter whose body is one `native` call, passing numbers, flags, enums, records and literal strings and giving back no string or `Bytes`, costs no function of its own. Croft writes the call to C where the port is called, so Snake's `draw` calls `text_tile` itself:

```c
text_tile(v_column, v_row, t_2);
```

An adapter that copies a string stays a function, since the copy would grow every place that calls it. So does one that gives back a string or `Bytes`, or that has more in its body than the call.

A call that leaves the adapter something to check, such as a column that may be past its `Range`, keeps the adapter's function for that check. Then every call to it calls the function, even one whose arguments need no check, since writing the `native` call in place takes each string apart and reads each field again at every call, which costs more than calling the function that's there anyway.

## Names in C

A native keeps its own name in C, so Croft keeps its own C names clear of yours. Croft names an adapter in C after its module and itself, so the adapter `setup` in a module `screen` is `screen_setup`. When that's also a native the program calls, or a name that a header `program.c` includes declares, as a function, a variable, a type, a macro or an enum's constant, Croft calls its own `croft_own_screen_setup` instead:

```croft
// Copies its string, so it stays a function, which would be `screen_setup`.
@adapter(main.setup, native: "screen.c")
fn setup(name: String & Length(0, 32)) {
  native screen_setup(name)
}
```

The same goes for a module's constants, state and types. Only an [`@extern`](#c-that-calls-the-program) function keeps its C name whatever a header declares, since C outside the program calls it by that name.

## Naming the C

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

`program.c` includes the ones that declare a native the program calls. So a header that only one machine can build, such as one that includes `<SDL.h>`, can sit beside C for other machines, and their builds leave it out.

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

## Naming the assembly

An adapter names its assembly files with `assembly:`, the way it names its C with `native:`. Air's map on the Commodore 64 is drawn by C that calls routines in three `.s` files:

```croft
@adapter(screen.draw_map,
  native: ["core.c", "c64.c", "c64_colours.c"],
  assembly: ["c64_cells.s", "c64_sprites.s", "c64_map.s"])
fn draw_map(view: MapView, map: String) {
  native air_draw_map(
    view.area.column,
    view.area.row,
    view.area.width,
    view.area.height,
    view.map_columns,
    view.camera_x,
    view.camera_y,
    map.to_bytes(),
    map.length()
  )
}
```

`assembly:` takes one path in quotes or a list of them, and the paths follow the same [rules](#paths) as those in `native:`. Each is read from the folder of the adapter's `.croft` file, has to stay inside the project, and has to be there, or `croft check` says so at its string. A file ends in `.s`, `.S` or `.asm`. A file in the wrong list is an error that says which list it goes in:

```
error: native file `beep.s` is assembly: `native:` names only `.c` files, so put it in `assembly:`, as in `@adapter(sound.beep, assembly: "beep.s")`
```

```
error: assembly file `beep.c` is C: `assembly:` names only `.s`, `.S` and `.asm` files, so put it in `native:`, as in `@adapter(sound.beep, native: "beep.c")`
```

An assembly file can't share its name without the ending with a C file the target builds, since both would build to the same object file. That goes for Croft's own C too, and cc65 and z88dk write `program.s` from `program.c` on the way:

```
error: assembly file `program.s` has the same name as Croft's own `program.c`, and both would build to `program.o` in each target's folder: rename it
```

Two files of your own that would build to one object file, such as `c64.c` and `c64.s`, are reported by `croft compile`, which says which two they are.

### Building the assembly

`croft compile` copies the assembly of every adapter the target takes into `target/croft/<target>/`, beside the C, along with every `.h` and `.inc` in the folder of each assembly file, so an `.s` can include a file of shared names. A build script can then build everything in that one folder, without knowing where a [package](24-packages.md) that holds the assembly was fetched to.

A package's assembly and `.inc` files are copied with the package's name in front, as [its C and headers are](24-packages.md#packages-with-ports-and-native-c), and Croft doesn't change the names a file includes. So a package names its `.inc` files with its name in front too. A file called `beeper_names.inc` keeps its name, and `.include "beeper_names.inc"` finds it in a program that uses `beeper` and in the package's own build. A file called `names.inc` would be copied as `beeper_names.inc`, so `.include "names.inc"` would only build in the package's own targets. `croft_uses.inc` is Croft's own, so it's always included by that name.

`croft run` and `croft size` give the assembly files to the target's `cc` along with the C. Each compiler Croft builds with hands a file like that to its machine's assembler: `cl65` runs ca65 on a `.s`, `zcc` runs z80asm on a `.asm`, and gcc, clang and `m68k-atari-mint-gcc` run gas on a `.s`, or on a `.S` after C's preprocessor. So the target's `cc` stays the one place that says how its machine is built. `croft check` doesn't read the assembly, and the assembler says whether a file suits its machine.

### Calling the assembly

An adapter's body is the same whatever a native is written in. It calls `native some_function()`, Croft writes an ordinary C call, and the linker finds the function by its name. The header that declares the native says how it's called, so Croft doesn't need to know which language its body is in. There are two ways to use that.

The first is for C to call the assembly. The native is a C function, and its C calls routines in the `.s`. Air does this: `air_draw_map` in `c64.c` sets the variables that `c64_map.s` reads and calls `air_c64_fill_letters` in it. It's the easier way when a routine needs a lot of setting up, or shares variables with the C.

The second is for the native to be the assembly. The routine follows the C compiler's calling convention, and a header beside the assembly declares it. An adapter can name only `assembly:`, as this one does:

```croft
@adapter(sound.beep, assembly: "beep.s")
fn beep(pitch: Int & Range(0, 255)) {
  native beep_now(pitch)
}
```

```c
/* beep.h, beside beep.s */
void __fastcall__ beep_now(unsigned char pitch);
```

Croft copies the headers beside each assembly file as it does those beside C, so `program.c` includes `beep.h`, and the call to `beep_now` builds. For cc65, the routine is the C name with `_` in front, and `__fastcall__` brings the last argument in A:

```asm
; beep.s: plays a note on the SID's first voice.
        .include "croft_uses.inc"

.ifdef CROFT_USES_beep_now
        .export _beep_now
_beep_now:
        sta $d401       ; the pitch, as the voice's frequency
        lda #$0f
        sta $d418       ; full volume
        lda #$09
        sta $d405       ; a short attack and decay
        lda #$11
        sta $d404       ; a triangle wave, with the gate on
        rts
.endif
```

Each compiler has its own convention. cc65 passes the last argument in A and X with `__fastcall__`, and the rest on its own stack. zsdcc passes arguments on the stack, or one in HL, or DEHL for a `long`, with `__z88dk_fastcall`, and gives the result back in L, HL or DEHL. gcc on the ST passes them on the stack and gives the result back in d0. Bytes and whole numbers are easy to take straight in assembly. Strings, `Bytes` and records arrive as pointers to Croft's own layout, so they're usually easier to take in C first.

### Leaving out routines the program doesn't call

A target builds each assembly file its adapters name whole, as it does each C file, so a routine is in the program whether it calls it or not. To leave out the routines a program doesn't call, a target that builds assembly gets a file called `croft_uses.inc` beside its C. It names each native the program calls, like the [`CROFT_USES_` defines](#leaving-out-natives-the-program-doesnt-call) in `program.h`, but in the syntax of the assembler the target's `cc` runs. For the program above, built with `cc = "cl65 -t c64"`, it's this:

```asm
; The natives the program calls, so assembly can leave out the rest with `.ifdef`.
CROFT_USES_air_draw_map = 1
CROFT_USES_beep_now = 1
```

Croft tells the assembler from the first word of `cc`:

| `cc` | Assembler | A line in `croft_uses.inc` | Including it |
|---|---|---|---|
| `cl65` | ca65 | `CROFT_USES_beep_now = 1` | `.include "croft_uses.inc"`, then `.ifdef` and `.endif` |
| `zcc` | z80asm | `DEFC CROFT_USES_beep_now = 1` | `INCLUDE "croft_uses.inc"`, then `IFDEF` and `ENDIF` |
| gcc, clang, a cross-compiler such as `m68k-atari-mint-gcc`, or no `cc` | gas | `.set CROFT_USES_beep_now, 1` | `.include "croft_uses.inc"`, then `.ifdef` and `.endif` |

A target whose `cc` is a compiler Croft doesn't know gets no `croft_uses.inc`, since Croft can't tell which syntax its assembler takes, so an assembly file that includes it stops at the missing file. A target that builds no assembly gets none either. A native counts as called in the same way as for `program.h`, so a routine that only another routine calls has to be kept outside every `.ifdef`, or inside those of all the natives that call it.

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

An adapter with no machine tables builds the same C on every target, whatever its `machine` says.

### Natives written before 0.20

Before 0.20, `program.h` declared each native from the calls, with Croft's own types such as `croft_int` and `croft_string_view`, and a native wrote its result through a last `out` pointer even when it had none to give, as `croft_unit *out`. `program.h` also named a type for each whole number, such as `text_tile_column`. Those names are gone, and a header that still declares a native that way is an error that quotes it and shows the plain declaration:

```
error: `terminal.h` declares `text_over` the way natives were written before Croft 0.20: `void text_over(croft_string_view message, text_over_points points, croft_unit *out);`. A native now takes plain C values and gives back its result, so declare it as `void text_over(const char *message, long points);` and change its C to match
```

The parameter names come from the adapter's arguments. Use any whole-number type that holds the port's `Range`, as Snake's `int points` does.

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
int keyboard_key(void)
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

Since C calls it by that name, Croft can't give it another one. A header beside an adapter's C that declares the same name is an error from `croft check`:

```
error: `points` is `@extern`, so C outside the program calls it by its C name, `scoring_points`, and `host.h` declares `scoring_points` too. Croft can't give an `@extern` function another C name, so rename `points` or the `scoring_points` in `host.h`
```

`@extern` goes on a function with a body and no type parameters, and not on a `@port`, `@adapter` or `@task` function or a [named signature](22-named-signatures.md):

```
error: `@extern` can't go on a `@port` function: C outside the program can only call a plain function with a body, such as `fn beep(...) { ... }`
```

`@extern` doesn't let other modules use the function: write `@export` above it too for that. And `@export` alone doesn't make a function callable from C. An exported function is built like any other, and left out of `program.c` when nothing calls it, as are the functions a [standard module](17-standard-modules.md) or a [package](24-packages.md) exports that the program never calls.
