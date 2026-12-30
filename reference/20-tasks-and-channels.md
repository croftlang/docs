# Tasks and channels

Tasks let your program do several things side by side, such as serving every client of a server at once, or reading the keyboard while a game keeps the screen up to date. Channels are how tasks pass values to each other.

Tasks share nothing. Each one has its own copy of everything it works on, and the only way to hand a value to another task is through a channel, so you'll never need a lock or hunt for a data race. If you've used Go, channels will feel familiar, but Croft's tasks can't share memory the way goroutines can.

## Starting a task

You start a task with the `spawn` keyword, which only takes a function with `@task` above it. `spawn` doesn't wait for the task to finish, but a task can't outlive the function that spawned it, so `main` below waits at its end for both of its tasks. This `main` starts two tasks: one reads keys, and the other moves round Snake's 10 by 6 grid with them.

```croft
import { print, read_line } from std.console

enum Key { Up, Down, Left, Right }

channel keys: Channel<Key> & Length(0, 4)

fn main() {
  spawn read_keys()
  spawn follow()
}

@task
fn read_keys() {
  loop {
    match read_line() {
      Some(line) -> send_key(line)
      None -> break
    }
  }
}

// ...

// Moves across a 10 by 6 grid with each key, until no task is left to send one.
@task
fn follow() {
  let mut column: Int & Range(0, 9) = 2
  let mut row: Int & Range(0, 5) = 2

  loop {
    match keys.receive() {
      Some(Key.Up) -> {
        row = row - 1
      }
      // ...
      None -> break
    }

    print("At {column}, {row}")
  }
}
```

## The rules for tasks

If you `spawn` a function without `@task`, the compiler will give you an error:

```
error: `spawn` only starts a function with `@task` above it, such as `spawn answer(request)`
```

Any `@io` function can spawn a task, and a `@task` function counts as `@io` without you writing it. A task doesn't return anything, so it handles its own errors, and it can't spawn tasks of its own or reach a module's `let mut`.

## Taking turns

Tasks take turns on one core. A task runs until it's about to call a port, and a port call that has to wait, such as a read from a quiet client, gives up its turn until it's ready. [Pure functions](09-functions.md) never pause, since they can't call ports. [std.time](17-standard-modules.md#stdtime)'s `wait` gives up a task's turn for a set time.

## Task slots

Each target has a fixed number of task slots, which you set with `tasks` in the [project file](19-project-file.md). It's 16 if you don't set it:

```toml
[target.desktop]
tasks = 64
```

When every slot is in use, `spawn` waits until a running task finishes, then starts the new one.

## Channels

A channel is a queue of messages that tasks pass to each other. You declare one in a module with the `channel` keyword, as `keys` is above, with the message type in brackets and the number of messages it can hold after that. If you leave the `Length` out, the compiler tells you what to write:

```
error: a channel holds a fixed number of messages: write how many after its type, as in `channel counts: Channel<Int> & Length(0, 8)`
```

A message that holds a string or list needs a `Length` inside the brackets too, as in `Channel<String & Length(0, 32)>`. See [Sizes and Length](18-sizes-and-length.md) for more information.

`send` adds a message at the back, and waits if the channel is full. `receive` takes the message at the front as an [option](11-options.md), and waits if the channel is empty. It returns `None` once no task is left that could send, which is how `follow` above knows to stop, so you never close a channel yourself. A function that uses a channel needs `@io`.

## When a task fails a check

A check that fails inside a task, such as a value outside its `Range`, ends only that task. Its message is printed, its slot is freed and the other tasks carry on, but the program exits with status 1 at the end. If you type `w` three times, `follow` above moves off the top of the grid:

```
At 2, 1
At 2, 0
follow: let row must satisfy Range(0, 5)
```
