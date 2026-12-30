# Serving HTTP

You can write a web server in Croft with the ports in [std.http](17-standard-modules.md#stdhttp), the same module you use to make requests. The server listens on a port and starts a [task](20-tasks-and-channels.md) for each connection, so one slow client doesn't hold up the rest.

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

// The page for `request`: the best score.
fn page(request: Request): Response {
  Response {
    status: 200,
    headers: ["content-type": "text/plain"],
    cookies: [],
    body: "Best score: 2\n".to_bytes()
  }
}
```

On a desktop target, `std.socket_server` fills these ports using the machine's sockets, so you don't need any lines for them in the adapters table. You can set how many connections to serve at once with `tasks = 64` under `[target.desktop]` in the [project file](19-project-file.md).

`page` is a pure [function](09-functions.md). It can't call ports, so it's easy to test on its own.

## Listening and accepting

`listen(port_number)` starts listening on every network interface. It returns `PortInUse` when another program already has the port, or `CantListen` for anything else. `accept()` waits for the next connection and returns `None` when the server isn't listening, so the loop above ends straight away if `listen` failed.

## Reading requests

`read(connection)` waits for the next request on a connection and returns `None` once the client has closed it. A `Request` has the `connection` it came on, its `method`, `path`, `query`, `headers` and `body`. The method is a `Method`: `Get`, `Head`, `Post`, `Put`, `Patch`, `Delete` or `Options`. Header names are always lower case.

## Answering

`respond(request, response)` answers a request with a `Response`, which has a `status`, `headers`, `cookies` and a `body`. `std.socket_server` adds `content-length` for you, and the connection stays open for the next request unless the client asks to close it. A `Response` body holds up to `BODY_LENGTH` bytes, 16384 unless the target changes it. For a longer body, `begin(request, response, length)` sends the first part and the whole body's length, and each `send(request, bytes)` sends the next part. The parts must add up to the length you gave `begin`.

## Sending a file

`send_file(request, response, path)` sends the response's status, headers and cookies, then a file as the body, without the file's bytes passing through your program. The response's own body must be empty.

```croft
import { Request, Response, respond, send_file } from std.http

// Sends the rules straight from their file, or 404 when they're missing.
@io
fn rules(request: Request) {
  let found = Response { status: 200, headers: ["content-type": "text/plain"], cookies: [], body: [] }

  match send_file(request, found, "public/rules.txt") {
    Ok(_) -> Unit
    Err(_) -> respond(request, Response { status: 404, headers: [:], cookies: [], body: [] })
  }
}
```

It returns `NoFile` when there's no file your program can read at that path, and `NotAFile` for a folder. Either way nothing has been sent yet, so you can still answer some other way. If the path comes from a request, check it first, or `/../../etc/passwd` walks out of your folder. A [constraint](07-constraints.md) keeps that check in one place.

## What the adapter answers for you

Some requests never reach your code. `std.socket_server` answers them itself, then closes the connection:

| Status | When |
| ------ | ---- |
| 400 | The request is broken. |
| 408 | The client was too slow to send it. |
| 413 | Its body is longer than `REQUEST_BODY_LENGTH`. |
| 414 | Its path or query is longer than `PATH_LENGTH` or `QUERY_LENGTH`. |
| 431 | Its headers take more than 8 KB. |
| 501 | Its method isn't one Croft knows, or its body is sent in chunks. |
| 505 | It isn't HTTP/1.0 or 1.1. |

If a check fails inside a task, that task ends and its client gets a 500, as long as nothing was sent yet. The other connections carry on.

## Settings

You can set how patient the server is, and how large requests and responses can be, in the target's `server` table, such as `[target.desktop.server]`:

| Setting | Default | What it sets |
| ------- | ------- | ------------ |
| `request_timeout` | 30 | Seconds a client gets to send a whole request. |
| `idle_timeout` | 60 | Seconds a connection waits for the next request. |
| `send_timeout` | 30 | Seconds a client gets to take an answer. |
| `body_length` | 16384 | Bytes a `Response`'s body holds, the value of `BODY_LENGTH`. |
| `path_length` | 1024 | Characters a `Request`'s path holds, the value of `PATH_LENGTH`. |
| `query_length` | 1024 | Characters a `Request`'s query holds, the value of `QUERY_LENGTH`. |
| `header_length` | 256 | Characters a header's value holds, the value of `HEADER_LENGTH`. |
| `processes` | 1 | How many processes serve, or `"cores"` for one on each core. |

A request's body is 64 bytes unless you raise `std.http.REQUEST_BODY_LENGTH` with the target's other [constants](18-sizes-and-length.md#sizes-a-target-sets):

```toml
[target.desktop.constants]
"std.http.REQUEST_BODY_LENGTH" = 4096
```

Each task keeps its request and response in its own slot, so you pay for these sizes once per slot. Run `croft size` to see what they come to.

Tasks take turns on one core. To use more, set `processes = "cores"`. `listen` then starts a worker process for each core, each with its own tasks and memory. Everything before `listen` runs once, and everything after it runs in every worker. If a worker crashes, the first process starts another in its place.
