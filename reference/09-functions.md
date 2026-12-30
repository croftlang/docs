# Functions

Functions are where your program's work happens. You declare one with the `fn` keyword: it takes parameters, returns a result and, unless you mark it otherwise, does nothing else.

## A simple function

A function has a signature followed by a body in braces. The last line of the body is what the function returns. A comment directly above a function documents it.

```croft
// The cell at the front of the snake.
fn head(snake: Snake): Position {
  snake.body.first().unwrap_or(Position { column: 0, row: 0 })
}
```

A return type can carry [constraints](07-constraints.md), as in `Int & Range(-1, 1)`, and the compiler checks what the function returns against them. If you leave out the return type, the function returns `Unit`, which holds nothing.

## The body

A body is a block of lines that run in order. You can use `let` to name a value along the way, and a guard (an `if` with no `else`) returns its value early when its condition holds. [Body expressions](12-body-expressions.md) covers everything a body can hold.

```croft
fn tail_kept(snake: Snake): List<Position> {
  if snake.growing > 0 {
    snake.body
  }

  snake.body.take(snake.body.length() - 1)
}
```

## Calling a function

You call a function by its name, as in `tail_kept(snake)`. To call one from another module, it needs `@export`. See [Modules and imports](02-modules-and-imports.md) for more information.

You can pass arguments in the order of the parameters, as in `place(5, 0)`, or name every one of them in any order, as in `place(row: 0, column: 5)`. You can't mix the two in one call:

```
error: name every argument to `place` or none of them: `place(column: 0, row: 1)`
```

## Pure by default

Every function is pure unless it says otherwise. It returns the same result for the same arguments, and it doesn't change anything outside itself. That's a big difference from JavaScript or Python, where any function can quietly write to a file or change a global variable.

## `@io`

A function that reaches outside its arguments needs `@io` on the line above it. That covers calling a [port](16-ports-and-adapters.md), reading or changing a module's `let mut`, or using [tasks and channels](20-tasks-and-channels.md), whether it does so directly or through a function it calls. If you leave `@io` out, `croft check` points to the first call that needs it:

```
error: `draw` calls `clear`, a port, so it needs `@io`
```

A pure function can't call an `@io` one. `main` counts as `@io` without you writing it, and so do adapters and tasks.

## Decorators

Decorators go on the lines above the `fn`, and you can put several on one line with commas between them, as in `@export, @port`.

- `@export` lets other modules use the function. See [Modules and imports](02-modules-and-imports.md#exporting).
- `@io` means it reaches outside its arguments, as above.
- `@port` declares a function with no body, which an adapter fills. `@adapter(snake.pressed)` marks the function that fills `pressed`. See [Ports and adapters](16-ports-and-adapters.md).
- `@task` lets it run alongside the function that started it. See [Tasks and channels](20-tasks-and-channels.md).
- `@extern` lets C code outside the program call it. See [Native C and @extern](23-native-c-and-extern.md).
- `@constraint` makes it a constraint. See [Constraints](07-constraints.md#declaring-a-constraint).

If you need a type that holds a function, see [Named signatures](22-named-signatures.md).

## No calling itself

A function can't call itself, either directly or through other functions. Without recursion, every program's stack has a known size, which is how [`croft size`](19-project-file.md) can tell you whether your program fits the machine. If a function calls itself, you'll get this error:

```
error: function `total` calls itself, so the stack it needs has no known size, and every program's stack needs one; use a loop instead
```

A list method such as `sum`, or a [loop](14-loops.md), does the same work.
