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

# Week 1 — Setup and First Contact

**Setup night, and two ideas your first C# course didn't have room for**

- Check your machine has what this course needs
- A program that builds clean and prints the wrong answer
- Where your code has to live so a test can reach it
- Git and GitHub: how your work is handed in
- **Your lab:** put KDXR 88.1 on the air

---

<!-- _footer: '🖥️ Demo §1 · welcome' -->

## Sixteen weeks, one idea

**In memory** — gone when the program stops.

**In a file** — it survives. Asking it questions is hard.

**In a database** — both problems, solved.

<br>

You'll meet the first one in **week 3**.

---

<!-- _footer: '🖥️ Demo §2 · toolchain check' -->

## Toolchain check

```bash
dotnet --list-sdks   # want a 10. line
git --version
git config --global user.name
```

Plus the **C#** extension in VS Code.

<br>

**Open the setup guide.** Run the checks at the top.

Read a section only if its check failed.

---

<!-- _footer: '🖥️ Demo §4 · a wrong answer with no message' -->

## What the compiler cannot catch

```csharp
int minutesOfMusic = 43;
int songsQueued = 8;

double minutesPerSong = minutesOfMusic / songsQueued;   // 5
```

<br>

The answer is **5.375**. No error. No warning.

**The compiler checks your types. It does not check your answer.**

---

<!-- _footer: '🖥️ Demo §5 · the part that has to be right' -->

## Two files, two jobs

**`Program.cs`** — what a person sees. It asks and it prints.

**A class** — the rules. The part that has to be **right**.

<br>

A test can call a `public` method on a class.

A test **cannot** call a method written in `Program.cs`.

<br>

So the rules go in a class.

---

<!-- _footer: '🖥️ Demo §6 · a repository, and what is in it' -->

## Four commands

```bash
git init                           # start the history
git add .                          # choose what goes in the next save
git commit -m "Week 1: lab"        # make the save
git push                           # send your saves to GitHub
```

**Before the first `add`: four lines of `.gitignore`** —

so the repository only holds what a person wrote.

---

<!-- _footer: '🖥️ Demo §7 · wrap' -->

## Tonight, three things

**The compiler** checks your types — **not your answers.**

**Your rules** go in a class, where a test can call them.

**Your work** is on GitHub, with nothing the compiler wrote.

<br>

**Homework:** a station of your own. Its Part 2 is the git you just did.
