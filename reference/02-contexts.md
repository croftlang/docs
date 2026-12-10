# Contexts

Everything in Croft is declared inside a context. A context is a bounded context: its own small world, where each term has its own meaning.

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

## Braces or a header

A context can be written in braces, as above. It can also be opened with a header line at the top of a file, which claims the rest of the file.

An `aggregate` header does the same for one aggregate. Here everything below the two header lines belongs to the `Voyage` aggregate in `Shipping`:

```croft
// shipping/voyage/commands.croft: a header claims the rest of the file
context Shipping
aggregate Voyage

command Steer(direction: Direction) = {
  ...
}
```

A context, or an aggregate, can be written in several parts. The compiler joins every part before checking them.

## Documenting a context

A comment directly above `context` documents it, like the one above `Shipping` earlier.

When a context is written in several files, each part can have its own `export`, and the context exports everything they name together. The comment above the part with `export` is the context's doc. The comments above the other parts describe their own file.
