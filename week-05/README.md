# Week 5 — How Many Are There?

Every variable is a **name**, and this week is about what is on the other end of it: an object of its own, the *same* object something else is holding too, or **nothing at all**. Students have written all three since their first C# course without being made to look at the difference. **The demo works on KDXR, the same station as the lab.** The instructor finishes the rotation live, in short segments, and pushes the file after each one; students copy it in and do the same things to the switchboard.

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, the debugger drill, **troubleshooting appendix** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-db-dev/week-05/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *How many are there?* — the rotation, finished live in seven short segments, each followed by the lab task it practices; [clickable cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-05/demo/script.html) |
| In&nbsp;class,&nbsp;between&nbsp;demo&nbsp;segments | 🧪&nbsp;[lab/⁠](lab/) | *The switchboard* — 5 checks, 1/5 green out of the box, and three people sharing one number (answer key in the private repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[starters&nbsp;repo⁠](https://github.com/jgrissom/dotnet-db-starters) | The lab folder, and **`project/week-05/Project.Checks`** — the checks the grader runs against your own project, byte-for-byte |
| Assigned&nbsp;at&nbsp;wrap-⁠up | 📤&nbsp;[homework.md](homework.md) | `Find`, `Remove`, and a record that does something (20 pts) |

## What students walk out with

**A word they can finally explain.** They can say what `static` means — one copy belonging to the class, not one per object — read `CS0120` as *"which one did you mean?"* rather than as a request for the word, and name a case where `static` is right and give the test that decides it.

They can build a class that holds another class. They can say why two variables are sometimes two names for one object, and what that means for a "copy" handed around a program. They can write a method that returns `T?`, say what the question mark tells the compiler, and check before they use it — and say what `??` and `?.` each *decide*.

And they can set a breakpoint, step, and read an object's fields as it is built — including which object `this` is.

> [!IMPORTANT]
> **This is the week two old promises come due.** Week 1 said `static` would stop being the word you add to make the error go away; weeks 1 and 2 said the full story of `null` was week 5's. Both are collected here, and neither is re-taught at intro depth — the room has *used* all of it for four weeks without being told why.

> [!NOTE]
> **The debugger gets its slot here and is assumed from now on.** Later weeks use it without teaching it again. It is the one beat in the week that depends on the editor rather than the terminal, so the cue sheet opens with a drill for proving it works before the room arrives.

## 📋 Before class, don't forget

- ⚠️ **Your `dotnet-db-coursework` where week 4 left it**, clean and pushed. The cue sheet's §0 checks it, and says how to put it back if you've rehearsed
- ⚠️ **A starters clone you can push to, next to it**, with nothing in `demo/week-05/`. You push `Rotation.cs` to it three times tonight
- ⚠️ **Watch a breakpoint actually stop, before they arrive, then delete the `.vscode` folder it made** — §0 has the drill. If it doesn't stop, `Developer: Reload Window` is the fix
- **Rehearse §2's two compiler errors in order** — the beat only works if you obey each message without hesitating
- **A browser tab on the lab README**

**Prev:** [Week 4 — OOP With a Reason, and the Semester Project](../week-04/) · **Next:** [Week 6 — One Loop, Four Kinds of Things](../week-06/)
