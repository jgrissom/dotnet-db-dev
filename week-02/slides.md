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

# Week 2 — The Mistakes the Compiler Can't Catch

**What people type, and what your program does about it**

- Git: getting a file out that should not have gone in
- The git buttons in VS Code
- An answer that is nothing at all
- An answer that is not a number
- **Your lab:** the desk answers the phone, and nobody can crash it

---

<!-- _footer: '🖥️ Demo §2 · a commit I did not want' -->

## Have you pushed it?

**No** — undo the commit. Nobody else ever saw it.

```bash
git reset HEAD~1
```

**Yes** — take the file out, commit, and push again.

<br>

If it was a password, **change the password** as well.

---

<!-- _footer: '🖥️ Demo §2 · this time I push it' -->

## Ignored is not untracked

**`.gitignore`** keeps **new** files out.

It does nothing to a file that is **already in** the repository.

<br>

```bash
git rm -r --cached .     # stop keeping everything. Your disk is untouched
git add .                # add it back, without the ignored files
```

---

<!-- _footer: '🖥️ Demo §4 · the source control view' -->

## The buttons are the commands

| In the view | The command |
|---|---|
| the **Changes** list | `git status` |
| **+** | `git add` |
| the message box and **✓ Commit** | `git commit -m "..."` |
| **Sync Changes** | `git pull`, then `git push` |

---

<!-- _footer: '🖥️ Demo §6 · the temperature' -->

## An error, a warning, a crash

**Error** — the compiler can't build it. Nothing runs.

**Warning** — it built. The compiler found a risk.

**Crash** — it was running, and somebody typed `41 F`.

<br>

The compiler finishes **before** anybody types.

**So your program has to check what they typed.**

---

<!-- _footer: '🖥️ Demo §8 · wrap' -->

## Tonight, three things

**`.gitignore`** keeps new files out. It does not take old ones out.

**A warning** is worth reading.

**What a person types** — only your program can check that.

<br>

**Homework:** your station's request line, a README, and three commits.
