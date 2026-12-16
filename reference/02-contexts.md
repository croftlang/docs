# Contexts

Everything in Croft is declared inside a context. A context is a bounded context: its own small world, where each term has its own meaning.

> **In DDD terms:** contexts are bounded contexts, and the `contexts` list in the [domain](29-domain.md) is the context map that says which ones depend on which. In other languages a context is closest to a module or namespace, but its edges are stricter. Other contexts see only what it exports, which never includes an aggregate, and they can only import from it when the context map allows it.

## Publishing and using terms

A context exports the terms other contexts may import.

```croft
// A ship on one voyage, and the containers it carries.
context Shipping {
  export {
    VoyageId,
    ContainerId,
    Position,
    Voyage.ContainerEmptied
  }
}
```

Another context imports only what it needs, with `import { ... } from`. When another name reads better, give the term an alias with `as`.

```croft
context Billing {
  import {
    ContainerId,
    Voyage.ContainerEmptied as ContainerEmptied
  } from Shipping
}
```

Inside `Billing`, the event is now called `ContainerEmptied`. The alias takes the place of its own name, so `Voyage.ContainerEmptied` no longer works there.

An alias can be in any case, and is used just like the term's own name. Here `Parsing` exports a service called `Parser`, and `Reading` calls it `parser`:

```croft
context Reading {
  import { Parser as parser } from Parsing

  service Counts {
    fn letters(): Int = parser.count("abc")
  }
}
```

A context's `export` goes first by convention, straight under its opening line, and `croft fmt` moves it there. The compiler reads it anywhere in the context, and a context can list `export` more than once, with the lists joining.

A name can be exported only once. A [service](27-services.md#what-a-service-exports) has an `export` of its own, listing the operations other code may call, and it works the same way: what a context or a service doesn't export stays private to it. `Parsing`'s `Parser` above has to export `count`, as well as `Parsing` exporting `Parser`.

An aggregate is never exported, nor is anything inside it except its events. Other contexts know it by its identity, and its errors through an enum its own context exports, as [Handling failure](17-handling-failure.md) shows. Its repository can't be exported either, and neither can anything whose fields or signature hold the aggregate. Export a service that works with it, and pass its identity instead.

## Braces or a header line

A context can be written in braces, as above. It can also be declared with a header line: a line at the top of a file, such as `context Shipping`, with no braces. Everything below it belongs to it, to the end of the file.

```croft
// shipping/shipping.croft
context Shipping

export { Display, Navigation }

identity VoyageId for Voyage: Int

enum Direction { North, East, South, West }

port Display {
  fn clear()
  fn show(text: String where Length(0, 32), row: Int where Range(0, 23))
}
```

A service, an aggregate or an adapter can have a header line too. It comes after the context's, and a file has at most one of them. Here everything below the two header lines belongs to the `Voyage` aggregate in `Shipping`:

```croft
// shipping/voyage/commands.croft
context Shipping
aggregate Voyage

command Steer(direction: Direction) = {
  set heading = direction
}
```

A service's header line works the same way, with its `calls` on the next line if it has any:

```croft
// shipping/navigation.croft
context Shipping
service Navigation
calls { Display }

fn start(voyage_id: VoyageId) = {
  Display.clear()
  Display.show("Voyage under way", 0)
}
```

And so does an adapter's, which names its port as well. Its fields and operations follow:

```croft
// platform/counting.croft
// Counts what it's asked to show, for tests.
context Platform
import { Display } from Shipping
adapter CountingDisplay for Display

shown: Int = 0

fn clear() = {
  set shown = 0
}
```

Inside a braced context, a service, aggregate or adapter must be braced too. Ports, repositories, values and everything else are always braced.

Each of the four can be split across files by starting each file with the same header lines. The compiler joins every part before checking them, so a split aggregate or adapter is checked as one. This file adds the other operation of `CountingDisplay`, and every part of an adapter must name the same port:

```croft
// platform/counting-show.croft
context Platform
import { Display } from Shipping
adapter CountingDisplay for Display

fn show(text, row) = {
  set shown = shown + 1
}
```

## Documenting a context

A comment directly above `context` documents it, like the one above `Shipping` earlier.

When a context is written in several files, each part can have its own `export`, and the context exports everything they name together. The comment above the part with `export` is the context's doc. The comments above the other parts describe their own file.
