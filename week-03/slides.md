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

# Week 3 — Collections, and Losing Everything at Midnight

**Programs that hold more than one of something**

- A list: as many as you need
- Your first package, and a table that measures your text
- A dictionary: find it by name
- Where all of it goes when the program ends
- **Your lab:** the desk remembers who called

---

<!-- _footer: '🖥️ Demo §2 · three calls, three runs' -->

## Where are the first two calls?

**Run 1** held one call, and ended.

**Run 2** held one call, and ended.

**Run 3** is holding one call.

<br>

The three calls **never existed at the same time**.

---

<!-- _footer: '🖥️ Demo §4 · a package' -->

## A package belongs to the project

```xml
<PackageReference Include="Spectre.Console" Version="0.57.2" />
```

That line is in the **`.csproj`**, so it is in your **repository**.

<br>

Build the project on any computer, and `dotnet` downloads the package if it is missing.

Nothing to install again on a computer that gets wiped.

---

<!-- _footer: '🖥️ Demo §5 · looking at every entry' -->

## List or dictionary?

| | `List<Spin>` | `Dictionary<string, string>` |
|---|---|---|
| finds things by | position | **key** |
| the same one twice | kept twice | **one entry per key** |
| `Add` / store | goes on the end | goes under its key |
| ask for one that isn't there | crashes | crashes: use `TryGetValue` |

---

<!-- _footer: '🖥️ Demo §6 · run it again' -->

## Memory lasts as long as the program

**Came back:** three records written in `Program.cs`. That code runs every time.

**Gone:** the record somebody typed.

<br>

**Week 8** — your list gets a file.

**Week 10** — it goes into a database.

---

<!-- _footer: '🖥️ Demo §7 · wrap' -->

## Tonight, three things

**A list** keeps everything, in order.

**A dictionary** keeps one entry for each name. Reading a name that isn't there crashes.

**Both are gone** when the program ends.

<br>

**Homework:** your station keeps its calls. **Bring:** two or three topic ideas.
