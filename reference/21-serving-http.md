# Serving HTTP

[std.http](17-standard-modules.md#stdhttp) has ports for answering requests, beside the ones for making them. A server listens on a port and starts a [task](20-tasks-and-channels.md) for each connection, so one slow client never holds up the rest.

## A server

This one answers with Snake's best score:

```croft
import { print } from std.console
import { to_bytes } from std.text
import { Connection, Request, Response, accept, listen, read, respond } from std.http

// Listens on port 8080 and starts a task for each connection.
fn main() {
  match listen(8080) {
    Ok(_) -> print("Listening on port 8080")
    Err(_) -> print("Can't listen on port 8080")
  }

  loop {
    match accept() {
      Some(connection) -> spawn serve(connection)
      None -> break
    }
  }
}

// Answers each request on `connection` until the client closes it.
@task
fn serve(connection: Connection) {
  loop {
    match read(connection) {
      Some(request) -> respond(request, page(request))
      None -> break
    }
  }
}

// The page for `request`: the best score, or 404 for any other path.
fn page(request: Request): Response {
  if request.path != "/" {
    Response { status: 404, headers: [:], cookies: [], body: "No such page\n".to_bytes() }
  }

  Response {
    status: 200,
    headers: ["content-type": "text/plain"],
    cookies: [],
    body: "Best score: 2\n".to_bytes()
  }
}
```

The [project file](19-project-file.md) lists `std.socket_server`, the adapter module that uses the machine's sockets, and says how many connections to serve at once with `tasks`:

```toml
[package]
name = "scores"
version = "0.1.0"

[target.desktop]
tasks = 64
adapters = ["std.socket_server"]
```

```
$ curl -i localhost:8080/
HTTP/1.1 200 OK
content-type: text/plain
content-length: 14

Best score: 2
```

The page itself is a pure [function](09-functions.md). It can't call ports, so it can't pause, and it's easy to test on its own.

## Listening and accepting

`listen(port_number)` starts listening on a port, on every network interface. It fails with `PortInUse` when another program has the port, or `CantListen` for any other reason, such as a port below 1024 without the rights for it.

`accept()` waits for the next connection and gives it back as a `Connection`. It gives back `None` when the server isn't listening, so the loop above ends straight away if `listen` failed.

## Reading requests

`read(connection)` waits for the next request on a connection and gives it back as a `Request`. It gives back `None` once the client has closed the connection, which is when the task's loop ends.

A `Request` has the `connection` it came on, its `method`, its `path` and `query`, its `headers` and its `body`. The method is a `Method`: `Get`, `Head`, `Post`, `Put`, `Patch`, `Delete` or `Options`:

```croft
import { Method, Request } from std.http

// Whether `request` asks for the table of best scores.
fn wants_scores(request: Request): Bool {
  request.method == Method.Get && request.path == "/scores"
}

// Who's asking, from the `user-agent` header.
fn agent(request: Request): String {
  request.headers.get("user-agent").unwrap_or("someone")
}
```

The query is everything after the `?`, as the client sent it. Header names are in lower case, and a header sent more than once is kept once, with its values joined by `, `. A request keeps up to 16 headers, and leaves out one whose name is longer than 64 characters or whose value is longer than `HEADER_LENGTH`.

## Answering

`respond(request, response)` answers a request with a `Response`: its `status`, its `headers`, its `cookies`, each sent as a `set-cookie` header, and its `body`. The status must be from 100 to 599, and `std.socket_server` adds the `content-length` itself. A `head` request gets the headers without the body.

A connection stays open for the next request unless the client asks to close it. Each request on it gets its answer in turn.

## A body in parts

A `Response`'s body holds up to `BODY_LENGTH` bytes, 16384 unless the target says otherwise. A longer body goes out in parts. `begin` sends the status, headers and cookies with the response's body as the first part, and says how long the whole body will be. Each `send` sends the next part:

```croft
import { to_bytes } from std.text
import { Request, Response, begin, send } from std.http

// Sends the moves of a game, 31 bytes in three parts.
@io
fn moves(request: Request) {
  let first = Response {
    status: 200,
    headers: ["content-type": "text/plain"],
    cookies: [],
    body: "Right, right\n".to_bytes()
  }

  begin(request, first, 31)
  send(request, "Down, down\n".to_bytes())
  send(request, "Left\n".to_bytes())
}
```

Other tasks get a turn between parts, and the task only ever holds one part. The parts must add up to the length you gave. A body that ends up longer or shorter than that closes the connection once it's sent, since the client can't tell where the next answer would start.

## Sending a file

`send_file(request, response, path)` sends a response's status, headers and cookies, then a file as the body. The file's bytes never pass through the program: `std.socket_server` uses the machine's own `sendfile` where it has one, so a large file costs no more memory than a small one. The response's own body must be empty:

```croft
import { NoFile, NotAFile, Request, Response, respond, send_file } from std.http

// Sends the rules straight from their file, or 404 when they're missing.
@io
fn rules(request: Request) {
  let found = Response { status: 200, headers: ["content-type": "text/plain"], cookies: [], body: [] }

  match send_file(request, found, "public/rules.txt") {
    Ok(_) -> Unit
    Err(NoFile) -> respond(request, missing())
    Err(NotAFile) -> respond(request, missing())
  }
}

fn missing(): Response {
  Response { status: 404, headers: [:], cookies: [], body: [] }
}
```

It fails with `NoFile` when there's no file the program may read at the path, and with `NotAFile` for a folder or anything else that isn't a file. Either way it fails before anything is sent, so you can still answer some other way.

A path that comes from a request needs checking before it reaches `send_file`, or `/../../etc/passwd` walks out of your folder. A [constraint](07-constraints.md) keeps the check in one place, and `or` turns a broken one into an error the caller handles:

```croft
import { contains, ends_with, starts_with } from std.text

// A request's path that stays inside the folder.
@constraint
fn SafePath(path: String): Bool {
  path.starts_with("/") && !path.contains("..") && !path.contains("\\")
}

// A path that would leave the folder.
error UnsafePath

// The file a request's path names, with `index.html` added after a `/`.
fn file_for(path: String & Length(1, 1024) & SafePath or UnsafePath): Result<String, UnsafePath> {
  if path.ends_with("/") {
    Ok(path + "index.html")
  }

  Ok(path)
}
```

## What the adapter answers for you

Some requests never reach your code. `std.socket_server` answers them itself, then closes the connection.

| Status | When |
| ------ | ---- |
| 400 | The request is broken. |
| 408 | The client was too slow to send it. |
| 413 | Its body is longer than `REQUEST_BODY_LENGTH`. |
| 414 | Its path or query is longer than `PATH_LENGTH` or `QUERY_LENGTH`. |
| 431 | Its headers take more than 8 KB. |
| 501 | Its method isn't one Croft knows, or its body is sent in chunks. |
| 505 | It isn't HTTP/1.0 or 1.1. |

So a request with a 100-byte body, more than the 64 that `REQUEST_BODY_LENGTH` allows unless the target raises it, gets:

```
HTTP/1.1 413 Content Too Large
content-length: 0
connection: close
```

When a check fails inside a task, that task ends and its connection gets a 500 if nothing was sent yet. A connection whose task never reads from it, because the task failed first, is closed once the request timeout has passed. The other connections carry on either way.

## Settings

A target's `server` table sets how patient the server is and how large its responses and requests can be:

```toml
[package]
name = "scores"
version = "0.1.0"

[target.desktop]
tasks = 64
adapters = ["std.socket_server"]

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
| `path_length` | 1024 | Characters a `Request`'s path holds, the value of `PATH_LENGTH`. |
| `query_length` | 1024 | Characters a `Request`'s query holds, the value of `QUERY_LENGTH`. |
| `header_length` | 256 | Characters a header's value holds, in a request, a response or the client's requests, the value of `HEADER_LENGTH`. |
| `processes` | 1 | How many processes serve, or `"cores"` for one on each core. |

How much a request's body holds is a constant of `std.http` that the target sets with its other [constants](18-sizes-and-length.md#sizes-a-target-sets), 64 bytes unless it says:

```toml
[package]
name = "scores"
version = "0.1.0"

[target.desktop]
tasks = 64
adapters = ["std.socket_server"]

[target.desktop.constants]
"std.http.REQUEST_BODY_LENGTH" = 4096
```

A task that serves a connection keeps its request and its response in its slot, so these sizes are paid once for each slot. A server that only needs short URLs and small pages can lower them and serve more connections in the same memory. `croft size` shows what they come to: the server above takes 1883749 bytes of static data with a `body_length` of 16384, and 966245 with 2048.

## Every core

Tasks take turns on one core. To use more, set `processes`:

```toml
[package]
name = "scores"
version = "0.1.0"

[target.desktop]
tasks = 64
adapters = ["std.socket_server"]

[target.desktop.server]
processes = "cores"
```

`listen` opens the port, then starts that many worker processes, which each carry on from there with their own tasks and memory. They share nothing, the same as tasks. On Linux, the kernel spreads connections between them. Other machines let them take turns at one listening socket.

The process that started them stays in `listen` and only looks after them. When a worker ends because of a signal, such as a crash or being killed, it starts another in its place. When it's told to stop, it stops them all.

Everything before `listen` runs once, and everything after it runs in each worker. So `Listening on port 8080` above is printed once by each.
