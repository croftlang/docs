# Tasks and channels

A program often has more than one thing to wait for. A server waits on every client at once, and a ship's chart waits on the radio while it keeps the display up to date. Tasks let one program do several of these things side by side, and channels let them pass values to each other.

Tasks share nothing. Each has its own copy of everything it works on, and the only way one hands a value to another is through a channel. So there are no locks to take and no data races to find.

## Starting a task

`spawn` starts a service operation as a task and carries on without waiting for it. This `start` begins two tasks: one listens to the radio, and the other marks each report on the display.

```croft
service Navigation {
  calls { Radio, Display, Reports }

  // Starts a task that listens to the radio and one that marks each
  // report on the display, then waits for both.
  fn start() = {
    spawn listen()
    spawn plot()
  }

  // Passes each report the radio hears to `Reports`.
  fn listen() = loop {
    match Radio.next_report() {
      Some(report) -> Reports.send(report)
      None -> break
    }
  }

  // Marks each report on the display, until no task is left to send one.
  fn plot() = loop {
    match Reports.receive() {
      Some(report) -> Display.mark(report.position)
      None -> break
    }
  }
}
```

A task can't outlive the operation that spawned it. When `start` reaches its end, it waits there until `listen` and `plot` have both finished, so nothing is left running behind your back.

## The rules for `spawn`

`spawn` is only allowed in services, like `loop`, because a task's whole point is to wait on the outside world.

```
only services can spawn a task; start it from a service's operation
```

The operation it starts must give back `Unit`. Nothing waits for a task's result, so a task handles its own errors.

```
`spawn` only starts an operation that gives back `Unit`, since nothing waits for its result, but `Navigation.count` gives back `Int`; have it handle its own errors
```

A task can't start tasks of its own. That goes for the operation `spawn` starts and for any operation it calls, so all the tasks in a program are started from one place.

```
`Navigation.listen` can't spawn tasks, because `spawn` starts it as a task and a task can't start tasks of its own
```

Each task gets its own copy of every argument, strings and `Bytes` included. Changing it in the task doesn't change the caller's.

## Taking turns

Tasks take turns on one core. A task runs until it's about to call a port, in its own operation or in any operation it calls, then pauses so the next task gets a turn. Plain [functions](19-functions.md) never pause, since they can't call ports, so a calculation always runs to its end in one go.

When a port call has to wait, such as a read from a client that hasn't sent anything yet, the task gives up its turn and the others carry on. It gets turns again once what it's waiting for is ready. A task that's waiting costs the others nothing, however many there are, so a server can hold thousands of quiet connections.

This needs the adapter to wait through the scheduler. The standard adapters for sockets and the clock do. An adapter whose native C just blocks holds up every task while it waits.

`Clock.wait` gives up a task's turn for a time:

```croft
Clock.wait(500) // the other tasks run for half a second
```

## Task slots

Each target has a fixed number of task slots, set with `tasks` in the [project file](30-project-file.md). It's 16 when the target doesn't say.

```toml
[target.desktop]
tasks = 64
```

A slot is as big as the largest operation any `spawn` starts, with every operation it calls that can pause. Croft works that out when it compiles, and the program never allocates memory for a task. `croft size` counts the slots in the program's static data.

In a program that spawns tasks, operations and policies keep even [large values](30-project-file.md#large-values) on the stack, since a task could call one while an earlier call of it waits for its turn. Only functions, commands and factories keep values over 64 KiB in static storage there.

When every slot is in use, `spawn` gives the running tasks turns until one of them finishes, then starts the new one. A server with 64 slots serves 64 connections at once, and the 65th waits for a free slot.

## Channels

A channel is a queue of messages that tasks pass to each other. It's declared in a context with the type of message it holds and how many it holds at once.

```croft
channel Reports: PositionReport where Length(0, 8)
```

The number is required, since a channel is fixed in size like everything else in Croft.

```
a channel holds a fixed number of values: write how many after its type, as in `channel Reports: PositionReport where Length(0, 8)`
```

A service lists a channel in `calls`, like a port, before it can send or receive.

`send` adds a message at the back. When the channel is full, it waits until a task takes one out.

```croft
Reports.send(report)
```

`receive` takes the message at the front, as an [option](33-options.md). When the channel is empty, it waits until a task sends one.

```croft
let next = Reports.receive() // Some(report), or None
```

It gives back `None` once no task is left that could send, which is how `plot` above knows to stop: `listen` has finished, and the channel is empty. You never close a channel yourself.

A `send` that would wait forever, because the channel is full and no task is left that could take a message out, stops the program:

```
channel `Reports` is full and no task is left that can take from it
```

## Messages are copies

Each task that receives a message gets its own copy, so tasks still share nothing. A message is any value, with one exception: an [aggregate](10-aggregates-and-entities.md) stays in its repository. Send its identity, and have the other task load it.

```
channel `Voyages` can't hold `Voyage`, an aggregate, which stays in its repository: send its identity instead
```

A message isn't an [event](11-events.md). Aggregates raise events for policies, and those never go through a channel.

## When a task fails a check

A check that fails inside a task, such as a value too long for its place, ends only that task. Its message is printed, the events it raised in that turn are dropped and its slot is freed. The other tasks carry on.

```
Navigation.plot: let row must satisfy Range(0, 23)
```

Adapters let go of what the failed task was using. A server's connection gets a 500 if nothing was sent yet, then closes, and files the task opened are closed. Once every task has finished, a program in which one failed exits with status 1, so a script or a supervisor can tell.
