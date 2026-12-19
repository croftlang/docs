# Numbers

Croft has whole numbers, exact decimals, floating-point numbers and bytes. A sum of whole numbers or decimals gives the same answer on every machine, and stays small and quick on an 8-bit one.

## Int

`Int` is a whole number of exactly 32 bits on every machine, from -2147483648 to 2147483647.

Where the compiler knows which values an `Int` can hold, it keeps it in the smallest type that holds them. It knows from a `Range` on a field, parameter, `let` or loop counter, from the `Range` on the result of a function or port operation, from a length, or from arithmetic on those.

A `let` without a type, that nothing changes with `set`, holds only what its value can be. So it takes the `Range` of the call it's given, and arithmetic on it that can't go past 32 bits isn't checked:

```croft
port Dice {
  fn roll(): Int where Range(1, 6)
}

service Game {
  export { score }
  calls { Dice }

  // `rolled` is from 1 to 6, so `rolled * 1000` always fits.
  fn score(): Int = {
    let rolled = Dice.roll()
    rolled * 1000
  }
}
```

`croft check` knows it too, so a `match` on `rolled` needs no `_` once each of 1 to 6 has an arm, as [Body expressions](21-body-expressions.md#numbers) shows.

A `let` that's changed with `set` takes no `Range` from its value, so it can be set to any whole number. To keep it to a `Range`, write one, as in `let passed: Int where Range(1, 4) = Screen.frames_since_last_draw()`, and each `set` is checked against it.

When every value fits in 16 bits, the arithmetic is done in 16 bits, which is what 8-bit machines do fastest. The answer is always the one 32 bits would give.

## Dividing

`/` rounds toward zero, and `%` has the sign of the number divided.

```croft
// half(-7) is -3, and rest(-7) is -1
fn half(n: Int): Int = n / 2

fn rest(n: Int): Int = n % 2
```

## When the answer doesn't fit

Arithmetic with no answer in 32 bits is a mistake. That means:

- `+`, `-` or `*` going past 32 bits
- `-` of the lowest number, or dividing it by -1
- `/` or `%` by zero

Where the values are known, `croft check` reports it, through calls to functions as well.

```croft
fn grow(n: Int): Int = n * 1000

// an error: `grow(5000000)` works out `5000000 * 1000`, which gives 5000000000 and doesn't fit in 32 bits
fn grown(): Int = grow(5000000)
```

Otherwise the program stops with "a whole number doesn't fit in 32 bits" or "division by zero".

## Decimal

`Decimal<2>` is a fixed-point number with two decimal places. It is exact, and works on machines without floating point. It comes from Std.Numbers.

```croft
import { Decimal } from Std.Numbers
```

It keeps a whole number of hundredths in the same 32 bits, so it holds up to 21474836.47. An answer past that is a mistake in the same way as for `Int`, and stops the program with "a decimal doesn't fit in 32 bits".

A literal such as `2.50` is a `Decimal` wherever one is expected, and an `Int` works anywhere a `Decimal` does.

```croft
fn with_tax(price: Decimal<2> where Range(0, 999.99)): Decimal<2> = price * 1.20
```

Adding and subtracting are exact. Multiplying and dividing round half to even.

```croft
// 10.00 / 3 is 3.33; 0.05 / 2 rounds to 0.02, the even neighbour
fn share(total: Decimal<2>, people: Int): Decimal<2> = total / people
```

`to_string` shows both places, and `round` gives back an `Int`.

```croft
let price: Decimal<2> = 4
price.to_string() // "4.00"
price.round() // 4, an Int
```

That sample also shows that a `let` can name its type.

Where a `Decimal` is expected, every whole number in a sum is made a `Decimal` before the arithmetic. That goes for an `Int` you've named as well as a number you write out, so `10 / 4` there is 2.50, and an average of two counts keeps its places. Anywhere else it's a sum of `Int`s, which gives 2.

```croft
let share: Decimal<2> = 10 / 4 // 2.50
let count = 10 / 4 // 2, an Int

fn average(total: Int, orders: Int): Decimal<2> = total / orders
```

A `Decimal` has no remainder, so `%` still works on whole numbers there, and its answer is made a `Decimal` afterwards.

A whole number made a `Decimal<2>` has to fit in 21474836.47, which is less than an `Int` holds. So `30000 * 1000` is 30000000 as an `Int`, but it doesn't fit where a `Decimal<2>` is expected. `croft check` reports that when it knows the numbers, and otherwise the program stops with "a decimal doesn't fit in 32 bits".

```croft
// an error: `30000 * 1000` gives 30000000.00, which doesn't fit in 32 bits as a `Decimal<2>`
fn total(): Decimal<2> = 30000 * 1000
```

## Float

`Float` is a floating-point number, for sums where a little rounding doesn't matter. A literal such as `2.5` is one. A whole number such as `10` works anywhere a `Float` does, too.

```croft
const WIDTH: Float = 10

fn middle(x: Float): Float = (x + WIDTH) / 2
```

A whole number next to a `Float` is one as well, so `x * 2`, `2 * x` and `0 < x` all work when `x` is a `Float`.

Where a `Float` is expected, every whole number in a sum is a `Float`, so `10 / 4` there is 2.5. Anywhere else it's a sum of `Int`s, which gives 2.

```croft
let ratio: Float = 10 / 4 // 2.5
let count = 10 / 4 // 2, an Int
```

This only goes for a number you write out. An `Int` you've named is still an `Int`, so it can't go where a `Float` does, and a `Float` can't go where an `Int` does. That's where a `Float` differs from a `Decimal`, which takes a named `Int` too and works out `total / orders` with its places.

```croft
// an error: expected `Float`, found `Int`: write `count.to_float()` to use it as a `Float`
fn spread(count: Int): Float = count
```

These three methods change one into the other.

`to_float` gives the same number as a `Float`.

```croft
fn place(x: Int, width: Int): Float = 2.0 * x.to_float() / width.to_float()
```

On z88dk a number further from 0 than 16777216 can come out a little nearer 0, because a 32-bit `Float` can't hold every whole number that big.

`round` gives the nearest whole number as an `Int`. A half rounds to the even one, as it does for a `Decimal`, so `2.5` gives 2 and `-1.5` gives -2.

```croft
fn nearest(x: Float): Int = x.round()
```

`floor` gives the largest whole number that isn't above it, as an `Int`. So `2.5` gives 2 and `-2.5` gives -3.

```croft
fn below(x: Float): Int = x.floor()
```

A whole number past 32 bits is a mistake, as it is for `+`. Where the value is known, `croft check` reports it.

```croft
// an error: `3000000000.0.round()` gives 3000000000, which doesn't fit in 32 bits
fn big(): Int = 3000000000.0.round()
```

Otherwise the program stops with "a whole number doesn't fit in 32 bits". So does an infinity, or a `Float` that isn't a number, such as the answer to `0.0 / 0.0`.

A `Float` can end in an exponent, as in C: an `e`, then the power of 10 to multiply by. So `1.5e-3` is 0.0015, `6.02E23` is 602000000000000000000000 and `2.5e+00` is 2.5. A number written with an exponent is always a `Float`, so `1e9` is one even without a point.

```croft
const SOLAR_MASS: Float = 3.94784176043574344e+01
const SMALL: Float = 1.5e-3
const BILLION: Float = 1e9
```

A `Float` holds up to about 1.8e308, and `croft check` reports a literal past that.

```croft
// an error: `1e400` is too large for a `Float`, which holds up to about 1.8e308
const HUGE: Float = 1e400
```

On z88dk a `Float` has 32 bits, and 24 of them hold its digits, so it can't hold every whole number past 16777216. Building for a target whose `cc` is z88dk's `zcc` stops at a whole number used as a `Float` that it can't hold exactly, such as `16777217`. Write `16777217.0` or `1.6777217e7` instead if the nearest `Float` will do.

## More from Std.Numbers

Std.Numbers also has `clamp`, `pow`, `sign` and `sqrt`, listed with the [standard contexts](24-standard-contexts.md).

A `pow` past 32 bits is a mistake, as `*` is. So are an exponent below zero and a `clamp` whose low is above its high. `croft check` reports them when the values are known, and otherwise the program stops.

`sqrt` gives the square root of a `Float`. The square root of a number below zero is a mistake, as dividing by zero is, and `croft check` reports it when the number is known.

```croft
import { sqrt } from Std.Numbers

fn distance(x: Float, y: Float): Float = sqrt(x * x + y * y)

// an error: `sqrt(-1.0)` has a number below zero
fn odd(): Float = sqrt(-1.0)
```

Otherwise the program stops with "sqrt's number is below zero".

`checked_add`, `checked_subtract` and `checked_multiply` give an `Option<Int>` instead: `None` when the answer doesn't fit in 32 bits, where `+`, `-` and `*` would stop the program.

## Bits

Numbers can be written in hex or binary, and `_` can group the digits.

```croft
const REEFER: Int = 1 << 4
const MASK: Int = 0b0001_1111
const SCREEN: Int = 0x4000
```

Bit operators work on `Int` and bind tighter than comparisons, so `flags & REEFER != 0` tests the bit, as you'd hope.

```croft
fn is_reefer(flags: Int): Bool = flags & REEFER != 0

fn flip(flags: Int): Int = ~flags & MASK
```

Shifts go from 0 to 31. Where the amount is known, `croft check` reports one outside that, through calls to functions as well.

```croft
fn flag(bit: Int): Int = 1 << bit

// an error: `flag(40)` can't shift by 40, only by 0 to 31, in `1 << 40`
fn far(): Int = flag(40)
```

An amount only known while the program runs stops it with "shift by less than 0 or more than 31" when it's outside that.

## Bytes

`Bytes` holds values from 0 to 255, written as a list of numbers.

```croft
let header: Bytes = [0x44, 0x4E, 1]
```

It has `length`, `get`, `set`, `add` and `slice`, and `+` joins two together.

A byte known to be outside 0 to 255, in a list or given to `add` or `set`, is an error from `croft check`. One found only while the program runs stops it.

`add_u16` and `get_u16` write and read a number in two bytes, the low byte first.

```croft
let tape = header.add_u16(6912) // 0x1B00 as 00 1B, low byte first
tape.get_u16(3) // Some(6912)
```

For machines that keep the high byte first, such as the 68000, use `get_u16_be` and `add_u16_be`.

## How much a Bytes holds

A `Bytes` with a `Length` keeps room for that many values, however many that is.

One without, such as a field, a `let` that `set` changes, or an HTTP response's body, keeps room for the target's `bytes_length`. That is 64 unless [croft.toml](30-project-file.md) says otherwise, so one long `Length` doesn't make every `Bytes` as long.

A longer value going into one stops the program.

A `Bytes` parameter borrows what it is given rather than copying it, and takes as many values as any other `Bytes`: as many as its `Length` says, or `bytes_length` without one. A longer value stops the program at the call. The operations a standard adapter does in C, such as `Files.write`, take one of any length, and so does a [constraint](09-constraints.md), which reads what it checks where it is.

[Std.Encoding](24-standard-contexts.md) writes `Bytes` as hex or base64 and reads them back, and gives their CRC-16 or CRC-32.
