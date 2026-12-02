# Services

Services are the outer layer, where the program meets the world. A service is a named group of operations. Each operation lists the [ports](25-ports.md) it calls, loads aggregates, [issues commands](15-issuing-commands.md) and calls ports.

## A service

This one has a single operation. It applies one key press to the room, saves the room and redraws it. It finds the room through the `Rooms` [repository](26-repositories.md), which is a port too, so it goes in `calls` beside `Screen`.

```croft
service Game {
    // Applies one key press to the room, saves it and redraws it.
    fn play_turn(room_id: RoomId, pressed: Option<Key>): Result<Unit, GameError> {
        calls { Screen, Rooms }
    } = {
        let room = Rooms.find(room_id)?
        let moved = match pressed {
            Some(key) -> issue Move(direction: direction_for(key)) on room?
            None -> room
        }
        Rooms.save(moved)?
        Screen.draw_sprite(PLAYER_SPRITE, moved.player.position)
    }
}
```

The service never says which adapter fills `Screen` or `Rooms`. That's the [project file](30-project-file.md)'s job.

A service holds no state of its own, only its operations. Its name is in PascalCase and its operations' names are in snake_case.

## Calling an operation

An operation is called with its service in front, from another service's operation or from the [domain](29-domain.md).

```croft
Game.play_turn(FIRST_ROOM, pressed)?
```

Inside a service, its operations call each other by their own names. Another context calls a service it imports, which the service's own context must export.

## Calls for the whole service

When most of a service's operations call the same ports, list them once, before the first operation. An operation that lists no `calls` of its own gets these.

```croft
service Game {
    calls { Screen, Rooms }

    fn play_turn(room_id: RoomId, pressed: Option<Key>): Result<Unit, GameError> = ...

    fn redraw() {
        calls { Screen }
    } = Screen.clear()
}
```

An operation that lists its own `calls` can only narrow them. Listing a port the service doesn't list is an error.

```croft
fn greet() {
    calls { Console }   // error: `greet` calls `Console`, which `Game` doesn't list in its `calls`
} = Console.print("hello")
```

## Private operations

`fn private` makes an operation that only the other operations of its service can call.

```croft
service Game {
    calls { Console }

    fn start() = describe("A damp corridor.")

    fn private describe(text: String) = Console.print(text)
}
```

Calling it from outside is an error: `` `describe` is private to `Game`, so only its own operations can call it ``.

## Calling another operation of the same service

An operation's `calls` say every port it can reach. So one that calls another operation of its own service lists every port that one calls.

```croft
service Game {
    fn start() {
        calls { Rooms }
    } = describe(1)   // error: `start` calls `describe`, which calls `Console`: add `Console` to `start`'s `calls`

    fn private describe(id: RoomId) {
        calls { Console }
    } = Console.print("A damp corridor.")
}
```

Other services are their own business: calling `Scores.add(10)` doesn't add its ports to yours.

## A service across files

In a file with a context header, `service Game` as a header line claims the rest of the file, the way `aggregate` does. Its `calls`, if any, come on the next line.

```croft
context Dungeon
service Game
calls { Screen, Rooms }

fn play_turn(room_id: RoomId, pressed: Option<Key>): Result<Unit, GameError> = ...
```

A service can be split across files like this. Each file's `calls` apply only to the operations in that file, so what an operation can call is always written where it is.
