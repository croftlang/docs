# Numbers

Croft has whole numbers, exact decimals, floating-point numbers and bytes. A sum of whole numbers or decimals gives the same answer on every machine, and stays small and quick on an 8-bit one.

## Int

`Int` is a whole number of exactly 32 bits on every machine, from -2147483648 to 2147483647.

Where the compiler knows which values an `Int` can hold, it keeps it in the smallest type that holds them. It knows from a `Range` on a field, parameter, `let` or loop counter, from the `Range` on the result of a function or port, from a length, or from arithmetic on those. Snake's score has a `Range`, so it fits in 16 bits:

```croft
@export
struct Game {
  snake: Snake
  food: Option<Position>
  score: Int & Range(0, 999)
}
```

A plain `let` without a type holds only what its value can be. So it takes the `Range` of the call it's given, and arithmetic on it that can't go past 32 bits isn't checked. Snake's `across` gives back `Int & Range(-1, 1)`, so `step` below can only be -1, 0 or 1, and a `match` on it needs no `_` once each of those has an arm:

```croft
// An arrow for the way the snake is heading across the grid.
fn arrow(direction: Direction): String {
  let step = across(direction)

  match step {
    -1 -> "<"
    0 -> "|"
    1 -> ">"
  }
}
```

A `let mut` that's assigned to takes no `Range` from its value, so it can be given any whole number. To keep it to a `Range`, write one, as in `let mut points: Int & Range(0, 999) = game.score`, and each assignment is checked against it.

A parameter without a `Range` holds only what its calls pass it. So when every call passes a number the compiler knows the values of, it knows the parameter's too, and works with it as it would with a `Range`:

```croft
import { min } from std.numbers

// Every call passes a `from` from 0 to 752 and a `step` from 1 to 4, so
// `from + step` isn't checked, and it's added up in 16 bits.
fn towards(from: Int, to: Int, step: Int): Int {
  min(from + step, to)
}

fn walked(x: Int & Range(0, 752), passed: Int & Range(1, 4)): Int {
  towards(x, 752, passed)
}
```

`@export` doesn't change this, since a call from another module is in sight too. An `@extern` function can be called from C outside the program, so its parameters only get the `Range`s written on them. So do the parameters of a function used as a value, a `@task` function and a function taking a `Next`, since some of their calls can't be seen.

When every value fits in 16 bits, the arithmetic is done in 16 bits, which is what 8-bit machines do fastest. The answer is always the one 32 bits would give.

## Dividing

`/` rounds toward zero, and `%` has the sign of the number divided. So `half(-7)` is -3, and `rest(-7)` is -1:

```croft
fn half(n: Int): Int {
  n / 2
}

fn rest(n: Int): Int {
  n % 2
}
```

## When the answer doesn't fit

Arithmetic with no answer in 32 bits is a mistake. That means:

- `+`, `-` or `*` going past 32 bits
- `-` of the lowest number, or dividing it by -1
- `/` or `%` by zero

Where the values are known, `croft check` reports it, through calls to functions as well:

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

Otherwise the program stops with "a whole number doesn't fit in 32 bits" or "division by zero".

## Decimal

`Decimal<2>` is a fixed-point number with two decimal places. It's exact, and works on machines without floating point. It comes from [std.numbers](17-standard-modules.md#stdnumbers):

```croft
import { Decimal } from std.numbers
```

It keeps a whole number of hundredths in the same 32 bits, so it holds up to 21474836.47. An answer past that is a mistake in the same way as for `Int`, and stops the program with "a decimal doesn't fit in 32 bits".

A literal such as `2.50` is a `Decimal` wherever one is expected, and an `Int` works anywhere a `Decimal` does:

```croft
import { Decimal } from std.numbers

fn with_tax(price: Decimal<2> & Range(0, 999.99)): Decimal<2> {
  price * 1.20
}
```

Adding and subtracting are exact. Multiplying and dividing round half to even, so `share(10.00, 3)` is 3.33, and `share(0.05, 2)` rounds to 0.02, the even neighbour:

```croft
import { Decimal } from std.numbers

fn share(total: Decimal<2>, people: Int): Decimal<2> {
  total / people
}
```

`to_string` shows both places, and `round` gives back an `Int`:

```croft
let price: Decimal<2> = 4
let shown = price.to_string() // "4.00"
let whole = price.round() // 4, an Int
```

Where a `Decimal` is expected, every whole number in a sum is made a `Decimal` before the arithmetic. That goes for an `Int` you've named as well as a number you write out, so `10 / 4` there is 2.50, and an average of two counts keeps its places. Anywhere else it's a sum of `Int`s, which gives 2:

```croft
import { Decimal } from std.numbers

fn average(total: Int, orders: Int): Decimal<2> {
  total / orders
}

fn split(): Int {
  let share: Decimal<2> = 10 / 4 // 2.50
  let count = 10 / 4 // 2, an Int

  count
}
```

A `Decimal` has no remainder, so `%` still works on whole numbers there, and its answer is made a `Decimal` afterwards.

A whole number made a `Decimal<2>` has to fit in 21474836.47, which is less than an `Int` holds. So `30000 * 1000` is 30000000 as an `Int`, but it doesn't fit where a `Decimal<2>` is expected:

```croft
import { Decimal } from std.numbers

fn total(): Decimal<2> {
  30000 * 1000
}
```

```
error: `30000 * 1000` gives 30000000.00, which doesn't fit in 32 bits as a `Decimal<2>`
```

When `croft check` doesn't know the numbers, the program stops with "a decimal doesn't fit in 32 bits".

## Float

`Float` is a floating-point number, for sums where a little rounding doesn't matter. A literal such as `2.5` is one. A whole number such as `10` works anywhere a `Float` does, too:

```croft
const WIDTH: Float = 10

fn middle(x: Float): Float {
  (x + WIDTH) / 2
}
```

A whole number next to a `Float` is one as well, so `x * 2`, `2 * x` and `0 < x` all work when `x` is a `Float`.

Where a `Float` is expected, every whole number in a sum is a `Float`, so `10 / 4` there is 2.5. Anywhere else it's a sum of `Int`s, which gives 2.

That only goes for a number you write out. An `Int` you've named is still an `Int`, so it can't go where a `Float` does, and a `Float` can't go where an `Int` does. That's where a `Float` differs from a `Decimal`, which takes a named `Int` too and works out `total / orders` with its places:

```croft
fn spread(count: Int): Float {
  count
}
```

```
error: expected `Float`, found `Int`: write `count.to_float()` to use it as a `Float`
```

Three methods change one into the other. `to_float` gives the same number as a `Float`:

```croft
// Where a column sits across a screen 2.0 wide.
fn place(column: Int): Float {
  2.0 * column.to_float() / COLUMNS.to_float()
}
```

On z88dk a number further from 0 than 16777216 can come out a little nearer 0, because a 32-bit `Float` can't hold every whole number that big.

`round` gives the nearest whole number as an `Int`. A half rounds to the even one, as it does for a `Decimal`, so 2.5 gives 2 and -1.5 gives -2. `floor` gives the largest whole number that isn't above it, as an `Int`, so 2.5 gives 2 and -2.5 gives -3:

```croft
fn nearest(x: Float): Int {
  x.round()
}

fn below(x: Float): Int {
  x.floor()
}
```

A minus sign written in front of a number applies after its methods, so `-2.5.floor()` is `-(2.5.floor())`, which is -2. Put the number in a `let` or in brackets, `(-2.5).floor()`, to floor -2.5.

A whole number past 32 bits is a mistake, as it is for `+`. Where the value is known, `croft check` reports it:

```croft
fn big(): Int {
  3000000000.0.round()
}
```

```
error: `3000000000.0.round()` gives 3000000000, which doesn't fit in 32 bits
```

Otherwise the program stops with "a whole number doesn't fit in 32 bits". So does an infinity, or a `Float` that isn't a number, such as the answer to `0.0 / 0.0`.

A `Float` can end in an exponent, as in C: an `e`, then the power of 10 to multiply by. So `1.5e-3` is 0.0015, `6.02E23` is 602000000000000000000000 and `2.5e+00` is 2.5. A number written with an exponent is always a `Float`, so `1e9` is one even without a point:

```croft
const SOLAR_MASS: Float = 3.94784176043574344e+01
const SMALL: Float = 1.5e-3
const BILLION: Float = 1e9
```

A `Float` holds up to about 1.8e308, and `croft check` reports a literal past that:

```croft
const HUGE: Float = 1e400
```

```
error: `1e400` is too large for a `Float`, which holds up to about 1.8e308
```

On z88dk a `Float` has 32 bits, and 24 of them hold its digits, so it can't hold every whole number past 16777216. Building for a target whose `cc` is z88dk's `zcc` stops at a whole number used as a `Float` that it can't hold exactly, such as `16777217`. Write `16777217.0` or `1.6777217e7` instead if the nearest `Float` will do.

## More from std.numbers

[std.numbers](17-standard-modules.md#stdnumbers) also has `max`, `min`, `abs`, `clamp`, `pow`, `sign` and `sqrt`. Snake keeps its growth below 10 with `min`, and never lets it go below 0 with `max`:

```croft
import { max, min } from std.numbers

@export
fn grow(snake: Snake): Snake {
  { ..snake, growing: min(snake.growing + GROWTH, 9) }
}

fn shrink(snake: Snake): Snake {
  { ..snake, growing: max(snake.growing - 1, 0) }
}
```

A `pow` past 32 bits is a mistake, as `*` is. So are an exponent below zero and a `clamp` whose low is above its high. `croft check` reports them when the values are known, and otherwise the program stops.

`sqrt` gives the square root of a `Float`. The square root of a number below zero is a mistake, as dividing by zero is, and `croft check` reports it when the number is known:

```croft
import { sqrt } from std.numbers

fn distance(x: Float, y: Float): Float {
  sqrt(x * x + y * y)
}

fn odd(): Float {
  sqrt(-1.0)
}
```

```
error: `sqrt(-1.0)` has a number below zero
```

Otherwise the program stops with "sqrt's number is below zero".

`checked_add`, `checked_subtract` and `checked_multiply` give an `Option<Int>` instead: `None` when the answer doesn't fit in 32 bits, where `+`, `-` and `*` would stop the program.

## Bits

Numbers can be written in hex or binary, and `_` can group the digits:

```croft
const REEFER: Int = 1 << 4
const MASK: Int = 0b0001_1111
const SCREEN: Int = 0x4000
```

Bit operators work on `Int` and bind tighter than comparisons, so `flags & REEFER != 0` tests the bit, as you'd hope. Between two values, `&` is always the bit operator. It only attaches a constraint after a type.

```croft
const REEFER: Int = 1 << 4
const MASK: Int = 0b0001_1111

fn is_reefer(flags: Int): Bool {
  flags & REEFER != 0
}

fn flip(flags: Int): Int {
  ~flags & MASK
}
```

Shifts go from 0 to 31. Where the amount is known, `croft check` reports one outside that, through calls to functions as well:

```croft
fn flag(bit: Int): Int {
  1 << bit
}

fn far(): Int {
  flag(40)
}
```

```
error: `flag(40)` can't shift by 40, only by 0 to 31, in `1 << 40`
```

An amount only known while the program runs stops it with "shift by less than 0 or more than 31" when it's outside that.

## Bytes

`Bytes` holds values from 0 to 255, written as a list of numbers where `Bytes` is expected:

```croft
let header: Bytes = [0x44, 0x4E, 1]
```

It has `length`, `is_empty`, `get`, `set`, `add` and `slice`, and `+` joins two together.

A byte known to be outside 0 to 255, in a list or given to `add` or `set`, is an error from `croft check`. One found only while the program runs stops it.

`add_u16` and `get_u16` write and read a number from 0 to 65535 in two bytes, the low byte first, as the Z80 and 6502 keep them:

```croft
let header: Bytes = [0x44, 0x4E, 1]
let tape = header.add_u16(6912) // 0x1B00 as 00 1B, low byte first
let size = tape.get_u16(3) // Some(6912)
```

For machines that keep the high byte first, such as the 68000, use `get_u16_be` and `add_u16_be`.

A `Bytes` is kept in as many values as it can need, as a string is: a literal holds as many as it has, `add` one more, `+` as many as both. A `Bytes` in a struct's field or a port's result says its `Length`. [Sizes and Length](18-sizes-and-length.md) has the rules.

[std.text](17-standard-modules.md#stdtext) turns text into `Bytes` with `to_bytes` and back with `to_text`, and [std.encoding](17-standard-modules.md#stdencoding) writes them as hex or base64 and reads them back, and gives their CRC-16 or CRC-32.
