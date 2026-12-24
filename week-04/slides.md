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

# Week 4 — OOP With a Reason

**Who is allowed to change this?**

- A list only its own class can change
- A property that can say no
- A number everybody can read, and one class can move
- **Your lab:** the same three, on the songs in the rotation
- **Your project:** a topic you pick, a repository, and a pull request

---

<!-- _footer: '🖥️ Demo §4 · a count that only a call can move' -->

## Which one do I write?

| Who can change it? | Write |
|---|---|
| anybody, to any value | `{ get; set; }` |
| anybody, but not to a bad value | a `set` with an `if` |
| nobody, once it is made | `{ get; }` |
| only this class | `{ get; private set; }` |

**Never a public field.** It has nowhere to put a rule.

---

<!-- _footer: '🖥️ Demo §5 · your own topic' -->

## Finish this sentence

> ### "Each one of my ___ has many ___."

Lighthouses have many **visits**.

Albums have many **tracks**.

Claw machines have many **attempts**.

⚠️ **Can't finish it? Pick another topic tonight.**

---

<!-- _footer: '🖥️ Demo §5 · your own topic' -->

## One program, all semester

**Next:** find one, take one out · interfaces · tests

**Then:** a file · questions · a database

**After that:** a second table · what to do when things go wrong

**The last week:** you present it.

<br>

Your topic. Your repository. **Public.**

---

<!-- _footer: '🖥️ Demo §6 · a pull request' -->

## How work gets into `main`

1. **Branch**, and commit your work there
2. **Push** the branch
3. **Open a pull request**, and read what changed
4. **Merge pull request** (the plain button)
5. `git checkout main`, then **`git pull`**

<br>

Steps 3 and 4 happen on GitHub. Step 5 brings it back to you.

---

<!-- _footer: '🖥️ Demo §7 · wrap' -->

## Tonight, three things

**A field** lets anybody write anything.

**A property** lets the class decide.

**New work** goes on a branch, and gets into `main` through a pull request.

<br>

**Homework:** your record, your registry, and your first merge.
