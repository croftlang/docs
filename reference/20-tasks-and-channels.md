# Tasks and channels

A program often has more than one thing to wait for. A server waits on every client at once, and a game might wait on the keyboard while it keeps the screen up to date. Tasks let one program do several of these things side by side, and channels let them pass values to each other.

Tasks share nothing. Each has its own copy of everything it works on, and the only way one hands a value to another is through a channel. So there are no locks to take and no data races to find.

Snake itself reads a key and draws a frame in turn, so it needs no tasks. The example here keeps the keys in a task of their own, and moves round Snake's 10 by 6 grid in another.

## Starting a task

A function with `@task` above it can be started as a task with `spawn`, which carries on without waiting for it. This `main` starts two: one reads keys, and the other follows them.

```croft
import { print, read_line } from std.console

enum Key { Up, Down, Left, Right }

// Keys waiting to be followed, up to four at a time.
channel keys: Channel<Key> & Length(0, 4)

// Starts a task that reads keys and one that follows them, then waits for
// both to finish.
fn main() {
  spawn read_keys()
  spawn follow()
}

// Sends a key for each line typed, w, a, s or d, until the input ends.
@task
fn read_keys() {
  loop {
    match read_line() {
      Some(line) -> send_key(line)
      None -> break
    }
  }
}

@io
fn send_key(line: String) {
  match key_for(line) {
    Some(key) -> keys.send(key)
    None -> print("Use w, a, s or d")
  }
}

fn key_for(line: String): Option<Key> {
  if line == "w" {
    Some(Key.Up)
  }

  if line == "s" {
    Some(Key.Down)
  }

  if line == "a" {
    Some(Key.Left)
  }

  if line == "d" {
    Some(Key.Right)
  }

  None
}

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
      Some(Key.Down) -> {
        row = row + 1
      }
      Some(Key.Left) -> {
        column = column - 1
      }
      Some(Key.Right) -> {
        column = column + 1
      }
      None -> break
    }

    print("At {column}, {row}")
  }
}
```

Given `d`, `d`, `x` and `s`, one to a line, it prints:

```
At 3, 2
At 4, 2
Use w, a, s or d
At 4, 3
```

A task can't outlive the function that spawned it. When `main` reaches its end, it waits there until `read_keys` and `follow` have both finished, so nothing is left running behind your back.

## The rules for tasks

`spawn` only starts a function with `@task` above it:

```
error: `spawn` only starts a function with `@task` above it, such as `spawn answer(request)`
```

That function can still be called the usual way too. Any `@io` function can spawn, and spawning makes a function `@io`. A `@task` function counts as `@io` without writing it.

A task gives back nothing, since nothing waits for its result, so it handles its own errors. One written with a result type is an error:

```
error: task `sum` gives back nothing, so it has no result type
```

A task can't start tasks of its own. That goes for the function `spawn` starts and for any function it calls, so all the tasks in a program are started from one place:

```
error: `nested` can't spawn tasks, because `spawn` starts it as a task and a task can't start tasks of its own
```

A task, and anything it calls, can't reach a module's `let mut`, since tasks share nothing but channels:

```
error: task `helper` reaches `total`, a module's `let mut`, but tasks share nothing but channels
```

Each task gets its own copy of every argument, strings and `Bytes` included. Changing it in the task doesn't change the caller's.

## Taking turns

Tasks take turns on one core. A task runs until it's about to call a port, in its own function or in any function it calls, then pauses so the next task gets a turn. [Pure functions](09-functions.md) never pause, since they can't call ports, so a calculation always runs to its end in one go.

When a port call has to wait, such as a read from a client that hasn't sent anything yet, the task gives up its turn and the others carry on. It gets turns again once what it's waiting for is ready. A task that's waiting costs the others nothing, however many there are, so a server can hold thousands of quiet connections.

This needs the adapter to wait through the scheduler. The standard adapters for sockets and the clock do. An adapter whose native C just blocks holds up every task while it waits.

[std.time](17-standard-modules.md#stdtime)'s `wait` gives up a task's turn for a time, so the other tasks run while it waits.

## Task slots

Each target has a fixed number of task slots, set with `tasks` in the [project file](19-project-file.md). It's 16 when the target doesn't say:

```toml
[package]
name = "keys"
version = "0.1.0"

[target.desktop]
tasks = 64
```

A slot is as big as the largest function any `spawn` starts, with every function it calls that can pause. Croft works that out when it compiles, and the program never allocates memory for a task. `croft size` counts the slots in the program's static data.

When every slot is in use, `spawn` gives the running tasks turns until one of them finishes, then starts the new one. A server with 64 slots serves 64 connections at once, and the 65th waits for a free slot.

## Channels

A channel is a queue of messages that tasks pass to each other. It's declared in a module with `channel`, the type of message in brackets after `Channel`, and how many messages it holds at once after that:

```croft
enum Key { Up, Down, Left, Right }

channel keys: Channel<Key> & Length(0, 4)
```

The `Length` is needed, since a channel is fixed in size like everything else in Croft:

```
error: a channel holds a fixed number of messages: write how many after its type, as in `channel counts: Channel<Int> & Length(0, 8)`
```

A message is kept whole in the channel, and the compiler can't see which task sent it. So a message that holds a string, `Bytes`, list, map or set says its `Length` inside the brackets, as a struct's field does:

```croft
channel lines: Channel<String & Length(0, 32)> & Length(0, 8)
```

A `send` given a longer message stops the program and says which rule it broke, unless `croft check` already saw it.

A channel's name is lowercase, and `@export` lets other modules use it. Using a channel makes a function `@io`:

```
error: `pure_send` uses `names`, a channel, so it needs `@io`
```

`send` adds a message at the back. When the channel is full, it waits until a task takes one out.

`receive` takes the message at the front, as an [option](11-options.md). When the channel is empty, it waits until a task sends one. It gives back `None` once no task is left that could send, which is how `follow` above knows to stop: `read_keys` has finished, and the channel is empty. You never close a channel yourself.

A `send` that would wait for ever, because the channel is full and no task is left that could take a message out, stops the program:

```croft
channel counts: Channel<Int> & Length(0, 2)

fn main() {
  counts.send(1)
  counts.send(2)
  counts.send(3)
}
```

```
channel `counts` is full and no task is left that can take from it
```

Each task that receives a message gets its own copy, so tasks still share nothing. A value that holds a function, through a [named signature](22-named-signatures.md), can't be sent.

## When a task fails a check

A check that fails inside a task, such as a value outside its `Range`, ends only that task. Its message is printed and its slot is freed, and the other tasks carry on. Given `w` three times, `follow` above moves off the top of the grid:

```
At 2, 1
At 2, 0
follow: let row must satisfy Range(0, 5)
```

Adapters let go of what the failed task was using. A server's connection gets a 500 if nothing was sent yet, then closes, and files the task opened are closed. Once every task has finished, a program in which one failed exits with status 1, so a script or a supervisor can tell.
