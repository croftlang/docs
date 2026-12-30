# Numbers

Croft has four kinds of number: `Int` for whole numbers, `Decimal` for exact amounts such as prices, `Float` for floating point and `Bytes` for raw byte values. Whole numbers and decimals give the same answer on every machine, and they stay small and quick on an 8-bit one.

## Int

`Int` is a whole number of exactly 32 bits on every machine, from -2147483648 to 2147483647.

When the compiler knows which values an `Int` can hold, it stores it in the smallest type that fits. You tell it with a `Range`, and it also works it out from lengths and from arithmetic on numbers it already knows. Snake's score has a `Range`, so it fits in 16 bits:

```croft
@export
struct Game {
  snake: Snake
  food: Option<Position>
  score: Int & Range(0, 999)
}
```

A `let` without a type takes the `Range` of the value you give it, but a `let mut` doesn't. Either way, you'll always get the answer 32 bits would give.

## Dividing

`/` rounds toward zero, and `%` has the sign of the number being divided. So `half(-7)` is -3, and `rest(-7)` is -1:

```croft
fn half(n: Int): Int {
  n / 2
}

fn rest(n: Int): Int {
  n % 2
}
```

## When the answer doesn't fit

Arithmetic whose answer doesn't fit in 32 bits is a mistake, and so is `/` or `%` by zero. When the values are known, `croft check` will give you an error, even through calls to other functions:

```croft
fn cells(columns: Int, rows: Int): Int {
  columns * rows
}

fn huge(): Int {
  cells(100000, 100000)
}
```

```
error: `cells(100000, 100000)` works out `100000 * 100000`, which gives 10000000000 and doesn't fit in 32 bits
```

Otherwise the program stops with "a whole number doesn't fit in 32 bits" or "division by zero". If you'd rather handle it yourself, use `checked_add`, `checked_subtract` or `checked_multiply`, covered [below](#more-from-stdnumbers).

## Decimal

`Decimal<2>` is a fixed-point number with two decimal places. It's exact, so it's the one to use for money, and it works on machines without floating point. You import it from [std.numbers](17-standard-modules.md#stdnumbers).

It stores a whole number of hundredths in 32 bits, so it holds up to 21474836.47. A literal such as `2.50` is a `Decimal` wherever one is expected, and an `Int` works anywhere a `Decimal` does:

```croft
import { Decimal } from std.numbers

fn with_tax(price: Decimal<2> & Range(0, 999.99)): Decimal<2> {
  price * 1.20
}
```

Adding and subtracting are exact. Multiplying and dividing round half to even, so `10.00 / 3` is 3.33. Where a `Decimal` is expected, whole numbers become a `Decimal` first, so `10 / 4` there is 2.50, while anywhere else it's 2.

`to_string` shows both places, and `round` returns an `Int`:

```croft
let price: Decimal<2> = 4
let shown = price.to_string() // "4.00"
let whole = price.round() // 4, an Int
```

## Float

`Float` is a floating-point number, for sums where a little rounding doesn't matter. A literal such as `2.5` is a `Float`, and so is a whole number you write next to one, so `x * 2` and `0 < x` both work:

```croft
const WIDTH: Float = 10

fn middle(x: Float): Float {
  (x + WIDTH) / 2
}
```

That only applies to numbers you write out. Unlike a `Decimal`, a `Float` doesn't accept an `Int` you've named, and the compiler will give you an error:

```croft
fn spread(count: Int): Float {
  count
}
```

```
error: expected `Float`, found `Int`: write `count.to_float()` to use it as a `Float`
```

`round` returns the nearest whole number as an `Int`, with a half rounding to the even one, and `floor` returns the largest whole number that isn't above it:

```croft
let nearest = 2.5.round() // 2
let below = (-2.5).floor() // -3
```

You can write a `Float` with an exponent, as in C, such as `1.5e-3` or `1e9`. On z88dk a `Float` has 32 bits, so a build for a z88dk target stops at a whole number used as a `Float` that it can't hold exactly, such as `16777217`.

## More from std.numbers

[std.numbers](17-standard-modules.md#stdnumbers) has these functions. You import each one by name. As with arithmetic, `croft check` gives you an error for a mistake when it knows the values, and otherwise the program stops.

`max` and `min` return the larger or smaller of two numbers of the same type:

```croft
import { max, min } from std.numbers

fn shrink(snake: Snake): Snake {
  { ..snake, growing: max(snake.growing - 1, 0) }
}
```

`abs` returns how far an `Int` is from zero:

```croft
let gap = abs(2 - 5) // 3
```

`sign` returns -1, 0 or 1:

```croft
let way = sign(-4) // -1
```

`clamp(value, low, high)` keeps a number from `low` to `high`:

```croft
let column = clamp(45, 0, 39) // 39
```

`pow(base, exponent)` raises a whole number to a power. An exponent below zero is a mistake:

```croft
let kilobyte = pow(2, 10) // 1024
```

`sqrt` returns the square root of a `Float`. A number below zero is a mistake:

```croft
let side = sqrt(9.0) // 3.0
```

`checked_add`, `checked_subtract` and `checked_multiply` return `None` when the answer doesn't fit in 32 bits, where `+`, `-` and `*` would stop the program:

```croft
fn area(width: Int, height: Int): Int {
  checked_multiply(width, height).unwrap_or(0)
}
```

## Bits

You can write numbers in hex or binary, and group the digits with `_`. The bit operators work on `Int` and bind tighter than comparisons, so `flags & REEFER != 0` tests the bit as you'd expect. You can shift by 0 to 31.

```croft
const REEFER: Int = 1 << 4
const MASK: Int = 0b0001_1111
const SCREEN: Int = 0x4000

fn is_reefer(flags: Int): Bool {
  flags & REEFER != 0
}

fn flip(flags: Int): Int {
  ~flags & MASK
}
```

## Bytes

`Bytes` holds values from 0 to 255. You write it as a list of numbers wherever `Bytes` is expected:

```croft
let header: Bytes = [0x44, 0x4E, 1]
```

It has `length`, `is_empty`, `get`, `set`, `add` and `slice`, and `+` joins two together.

`add_u16` and `get_u16` write and read a number from 0 to 65535 in two bytes, low byte first, as the Z80 and 6502 store them. For machines that put the high byte first, such as the 68000, use `add_u16_be` and `get_u16_be`:

```croft
let tape = header.add_u16(6912) // 0x1B00 as 00 1B, low byte first
let size = tape.get_u16(3) // Some(6912)
```

A `Bytes` in a struct field or a port's result needs a `Length`. See [Sizes and Length](18-sizes-and-length.md) for more information.

[std.text](17-standard-modules.md#stdtext) turns text into `Bytes` and back, and [std.encoding](17-standard-modules.md#stdencoding) handles hex, base64 and CRC checksums.
