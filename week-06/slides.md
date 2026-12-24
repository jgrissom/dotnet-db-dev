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


# Week 6 — One Loop, Four Kinds of Things

**Interfaces: one list that holds several kinds of things**

- why a list of `object` holds everything and says nothing
- an **interface**: what a thing has to be able to answer
- a new kind of thing, and the loop doesn't change
- **your lab:** one loop puts a whole hour on the air

.NET Database Development · Week 6 of 16

---

<!-- _footer: '🖥️ Demo §3 · an interface' -->

## An interface is a promise

```csharp
public interface ILogEntry
{
    string Time { get; }
    string Kind { get; }
    string Line();
}
```

- no code inside: `Line();` ends in a semicolon
- you never write `new ILogEntry()`
- a class makes the promise with a colon: `PhoneCall : ILogEntry`
- then **the class** writes all three

---

<!-- _footer: '🖥️ Demo §5 · what an interface is not' -->

## A promise is not a parent

`PhoneCall : ILogEntry` says what a call **can do**,
not what it **is**.

- one **parent** class at most — you get all of its code
- as many **interfaces** as you like — you get no code

> **Don't ask what two classes are.**
> **Ask what the program needs them to do.**

---

<!-- _footer: '🖥️ Demo §5 · what an interface is not' -->

## Four words people use

**Encapsulation** — a class protects its own data. `private set`

**Abstraction** — code knows only what it needs: three members

**Polymorphism** — one call, several answers. `entry.Line()`

**Inheritance** — a class with a parent. We haven't needed it

---

<!-- _footer: '🖥️ Demo §6 · when one kind is different' -->

## When one kind is different

```csharp
foreach (ILogEntry entry in _log)
{
    if (entry is MeterReading reading)
    {
        watts = reading.Watts;
    }
}
```

Only a meter reading has `Watts`. So **ask first**.

Writing `is` for every class? The interface is missing something.

---

<!-- _footer: '🖥️ Demo §7 · wrap' -->

## Tonight, in one picture

**a class** — what a thing is

**an interface** — what a thing can answer

**`List<ILogEntry>`** — holds every class that made the promise

**`is`** — asks for the one that's different

Week 7: you write the checks.
