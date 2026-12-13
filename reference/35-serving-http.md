# Serving HTTP

`Std.Http` has a `Server` port for answering requests, beside the `Http` port for making them. A server is a service that listens on a port and starts a [task](34-tasks-and-channels.md) for each connection, so one slow client never holds up the rest.

## A server

This one answers every request with a line of plain text.

```croft
context Tracking {
  export { Site }
  import { Connection, Request, Response } from Std.Http
  import { to_bytes } from Std.Text

  service Site {
    export { run }
    calls { Console }
    calls { Server } from Std.Http

    // Listens on port 8080 and starts a task for each connection.
    fn run() = {
      match Server.listen(8080) {
        Ok(_) -> Console.print("listening on port 8080")
        Err(_) -> Console.print("can't listen on port 8080")
      }
      loop {
        match Server.accept() {
          Some(connection) -> spawn serve(connection)
          None -> break
        }
      }
    }

    // Answers each request on `connection` until the client closes it.
    fn serve(connection: Connection) = loop {
      match Server.read(connection) {
        Some(request) -> Server.respond(request, page(request))
        None -> break
      }
    }
  }

  // The tracking page for `request`.
  fn page(request: Request): Response = Response {
    status: 200,
    headers: ["content-type": "text/plain"],
    cookies: [],
    body: ("Tracking " + request.path).to_bytes(),
  }
}

domain Shipping {
  contexts { Tracking }
  import { Site } from Tracking
} = {
  Site.run()
}
```

The domain starts the server. The [project file](30-project-file.md) picks the `SocketServer` adapter, which uses the machine's sockets, and says how many connections to serve at once with `tasks`.

```toml
[target.desktop]
tasks = 64

[target.desktop.adapters]
Server = "SocketServer"
```

```
$ curl localhost:8080/voyages/12
Tracking /voyages/12
```

The page itself is a plain [function](19-functions.md). It can't call ports, so it can't pause, and it's easy to test on its own.

## Listening and accepting

`listen` starts listening on a port, on every network interface. It fails with `PortInUse` when another program has the port, or `CantListen` for any other reason.

```croft
Server.listen(8080)?
```

`accept` waits for the next connection and gives it back as a `Connection`. It gives back `None` when the server isn't listening.

```croft
let next = Server.accept() // Some(connection), or None
```

## Reading requests

`read` waits for the next request on a connection and gives it back as a `Request`. It gives back `None` once the client has closed the connection, which is when the task's loop ends.

```croft
let next = Server.read(connection) // Some(request), or None
```

A `Request` has the `connection` it came on, its `method` (`Get`, `Head`, `Post`, `Put`, `Patch`, `Delete` or `Options`), its `path` and `query`, its `headers` and its `body`.

```croft
if request.method == Get && request.path == "/voyages" {
  ...
}
```

The query is everything after the `?`, as the client sent it. Header names are in lower case, and a header sent more than once is kept once, with its values joined by `, `. A request keeps up to 16 headers. It leaves out one whose name is longer than 64 characters or whose value is longer than `HEADER_LENGTH`, which is 256 unless the target's `header_length` says otherwise, so a long `user-agent` or `cookie` arrives whole.

```croft
let agent = request.headers.get("user-agent").unwrap_or("someone")
```

## Answering

`respond` answers a request with a `Response`: its `status`, its `headers`, its `cookies`, each sent as a `set-cookie` header, and its `body`.

```croft
Server.respond(request, Response { status: 404, headers: [:], cookies: [], body: [] })
```

The status must be from 100 to 599. `SocketServer` adds the `content-length` itself.

A connection stays open for the next request unless the client asks to close it. Each request on it gets its answer in turn.

## A body in parts

A `Response`'s body holds up to `BODY_LENGTH` bytes, 16384 unless the target says otherwise. A longer body goes out in parts. `begin` sends the status, headers and cookies with the response's body as the first part, and says how long the whole body will be. Each `send` sends the next part.

```croft
// Sends a manifest of 38 bytes in three parts.
fn manifest(request: Request) = {
  Server.begin(request, text("12 containers\n"), 38)
  Server.send(request, "8 bulk loads\n".to_bytes())
  Server.send(request, "3 mailbags\n".to_bytes())
}
```

Other tasks get a turn between parts, and the task only ever holds one part. The parts must add up to the length you gave. A body that ends up longer or shorter than that closes the connection, since the client can't tell where the next answer would start.

## Sending a file

`send_file` sends a response's status, headers and cookies, then a file as the body. The file's bytes never pass through the program: `SocketServer` uses the machine's own `sendfile` where it has one, so a large file costs no more memory than a small one.

```croft
// Sends the handbook straight from its file, or 404 when it's missing.
fn handbook(request: Request) = match Server.send_file(request, text(""), "public/handbook.txt") {
  Ok(_) -> Unit
  Err(NoFile) -> Server.respond(request, missing())
  Err(NotAFile) -> Server.respond(request, missing())
}
```

It fails with `NoFile` when there's no file the program may read at the path, and with `NotAFile` for a folder or anything else that isn't a file. Either way it fails before anything is sent, so you can still answer some other way.

A path that comes from a request needs checking before it reaches `send_file`, or `/../../etc/passwd` walks out of your folder. A [constraint](09-constraints.md) keeps the check in one place:

```croft
// A request's path that stays inside the folder.
constraint SafePath(path: String) =
  path.starts_with("/") && !path.contains("..") && !path.contains("\\")
```

## What the adapter answers for you

Some requests never reach your code. `SocketServer` answers them itself, then closes the connection.

| Status | When |
| ------ | ---- |
| 400 | The request is broken. |
| 408 | The client was too slow to send it. |
| 413 | Its body is longer than the target's `bytes_length`. |
| 414 | Its path or query is longer than `path_length` or `query_length`. |
| 431 | Its headers take more than 8 KB. |
| 501 | Its method isn't one Croft knows, or its body is sent in chunks. |
| 505 | It isn't HTTP/1.0 or 1.1. |

When a check fails inside a task, that task ends and its connection gets a 500 if nothing was sent yet. A connection whose task never reads from it, because the task failed first, is closed once the request timeout has passed. The other connections carry on either way.

## Settings

A target's `server` table in the project file sets how patient the server is and how large its requests and responses can be.

```toml
[target.desktop.server]
request_timeout = 30
idle_timeout = 60
send_timeout = 30
body_length = 16384
path_length = 1024
query_length = 1024
header_length = 256
processes = 1
```

| Setting | Default | What it sets |
| ------- | ------- | ------------ |
| `request_timeout` | 30 | Seconds a client gets to send a whole request. |
| `idle_timeout` | 60 | Seconds a connection waits for the next request. |
| `send_timeout` | 30 | Seconds a client gets to take an answer. |
| `body_length` | 16384 | Bytes a `Response`'s body holds, the value of `BODY_LENGTH`. |
| `path_length` | 1024 | Characters a `Request`'s path holds. |
| `query_length` | 1024 | Characters a `Request`'s query holds. |
| `header_length` | 256 | Characters a header's value holds, in a request, a response or the client's requests, the value of `HEADER_LENGTH`. |
| `processes` | 1 | How many processes serve, or `"cores"` for one on each core. |

A task that serves a connection keeps its request and its response in its slot, so these sizes are paid once for each slot. A server that only needs short URLs and small pages can lower them and serve more connections in the same memory. `croft size` shows what they come to.

## Every core

Tasks take turns on one core. To use more, set `processes`:

```toml
[target.desktop.server]
processes = "cores"
```

`Server.listen` opens the port, then starts that many worker processes, which each carry on from there with their own tasks and memory. They share nothing, the same as tasks. On Linux, the kernel spreads connections between them. Other machines let them take turns at one listening socket.

The process that started them stays in `listen` and only looks after them. When a worker ends because of a signal, such as a crash or being killed, it starts another in its place. When it's told to stop, it stops them all.

Everything before `listen` runs once, and everything after it runs in each worker. So `listening on port 8080` above is printed once by each.
