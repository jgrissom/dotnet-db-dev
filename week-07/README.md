# Week 7 — Unit Testing, and the Checks Stop Being Magic

Students have fixed bugs all semester by running the program and looking at the screen. This week they write the check down, as a **unit test**: a method that calls their code and checks the answer. For every bug they write the test first, watch it fail, and then fix the code. They also find out that the course's own checks have been unit tests since week 1. **The demo works on KDXR, the same station as the lab.** The instructor fixes a ticket drawing live, in short segments, and pushes the files after two of them; students copy them in and fix four more bugs on the same desk.

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, the xUnit syntax, **troubleshooting appendix** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-db-dev/week-07/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *How do you know it's right?* — a ticket drawing with two bugs, fixed live in short segments, each followed by the lab task it practices; [clickable cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-07/demo/script.html) |
| In&nbsp;class,&nbsp;between&nbsp;demo&nbsp;segments | 🧪&nbsp;[lab/⁠](lab/) | *The update* — 5 checks, 1/5 green out of the box, four bugs to fix, and a `Lab.Tests` project that is the student's own (answer key in the private repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[starters&nbsp;repo⁠](https://github.com/jgrissom/dotnet-db-starters) | The lab folder, and **`project/week-07/Project.Checks`** — the checks the grader runs against your own project, byte-for-byte |
| Assigned&nbsp;at&nbsp;wrap-⁠up | 📤&nbsp;[homework.md](homework.md) | A test project of their own, four tests, and a fix for the bug that the last one finds (20 pts) |

## What students walk out with

**A way to know that code is right, and to keep knowing it.** They can make a test project, connect it to their code, and write a test in three parts: set it up, do the thing, check the answer. They can read a failure: the name, `Expected` and `Actual`, and the line.

They can fix a bug in the right order. The test comes first and fails, so they know that it can see the bug. Then they fix the code, and the same test passes. And when a test passes the first time, they know to make it fail once.

They can open any `*.Checks` folder in the course and read it.

> [!IMPORTANT]
> **From this week on, students have test projects of their own.** The lab folder holds three projects now: `Lab`, `Lab.Checks`, and `Lab.Tests`, which is theirs. Their project repo gets a `Project.Tests` that stays for the rest of the semester. There are only **two** course checks this week, and most of the points are for tests the student writes.

> [!NOTE]
> **The ticket drawing is for this week only.** It isn't in week 8's starter. The four files the students fix carry on.

## 📋 Before class, don't forget

- ⚠️ **Your `dotnet-db-coursework` where week 6 left it**, clean and pushed. The cue sheet's §0 checks it, and says how to put it back if you've rehearsed
- ⚠️ **A starters clone you can push to, next to it**, with nothing in `demo/week-07/`. You push to it twice tonight
- **Rehearse §2.** Making the test project is seven short commands in a row
- **A browser tab on the lab README**

**Prev:** [Week 6 — One Loop, Four Kinds of Things](../week-06/) · **Next:** [Week 8 — File I/O, and the Night Stops Being Gone](../week-08/)
