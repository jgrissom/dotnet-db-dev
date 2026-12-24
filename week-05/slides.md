---
marp: true
theme: gaia
class: invert
paginate: true
style: |
  section pre {
    background: #151b23;
    border-radius: 8px;
  }
  section pre code {
    background: transparent;
    color: #e6edf3;
  }
  section pre .hljs-keyword { color: #ff7b72; }
  section pre .hljs-string { color: #a5d6ff; }
  section pre .hljs-title, section pre .hljs-title.function_ { color: #d2a8ff; }
  section pre .hljs-comment { color: #9198a1; font-style: italic; }
  section pre .hljs-attr, section pre .hljs-attribute { color: #79c0ff; }
  section pre .hljs-number, section pre .hljs-literal { color: #79c0ff; }
  section pre .hljs-built_in { color: #ffa657; }
  section pre .hljs-name { color: #7ee787; }
  section footer { color: #9fb2c1; font-size: 0.6em; opacity: 0.85; }
---

<!-- _paginate: false -->


# Week 5 — How Many Are There?

**What does a variable actually hold?**

- what `static` really says — and when it is the right word
- the debugger: watching an object get made
- a search that can come back with **nothing**
- a copy of a list is not a copy of what is in it
- **your lab:** a switchboard that can tell three callers apart

.NET Database Development · Week 5 of 16

---

<!-- _footer: '🖥️ Demo §3 · what static says' -->

## What `static` actually says

**This member belongs to the class, not to any one object.**

```csharp
public int PlaysTonight { get; private set; }
//  one per song — three songs, three counts

public static int PlaysTonight { get; private set; }
//  one per PROGRAM — three songs, one count
```

`CS0120` was asking a question: **which one do you mean?**

---

<!-- _footer: '🖥️ Demo §3 · what static says' -->

## When `static` is right

`Broadcast.CallSign()` — the station has one call sign

`Console.WriteLine(...)` — there is one console

You have never written `new Console()`.

> **Is there exactly one in the whole program? → `static`.**
> **Is it a fact about one object? → never `static`.**

---

<!-- _footer: '🖥️ Demo §5 · a search that can come back with nothing' -->

## `Song` and `Song?`

```csharp
Song  song    // there is always one
Song? song    // there might be nothing: null
```

```csharp
if (song == null)
{
    return false;     // I decide what happens
}

song.Play();          // safe from here down
```

The compiler warned at **build** time. The crash came later.

---

<!-- _footer: '🖥️ Demo §6 · two names, one object' -->

## A copy of the list is not a copy of the carts

```
_songs == left           false
_songs[0] == left[0]     true
```

A second list. **The same three carts in it.**

- remove a cart from the copy → only the copy changes
- change a cart through the copy → **the real cart changes**

---

<!-- _footer: '🖥️ Demo §7 · wrap' -->

## Tonight, in one picture

**`static`** — one copy, for the whole program

**no `static`** — one each, and `this` says which

**two names, one object** — a copy of a list holds the same objects

**`null`** — nothing at all. Put `?` on the type, and ask before you use it

Week 6: one list, one loop, four kinds of things.
