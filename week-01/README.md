# Week 1 — Setup and First Contact

Setup night — but for a room that already took a C# course, setup is a *verification*, not an installation. Students leave with a verified toolchain, their work on GitHub, and the two things their last course didn't give them: **the compiler checks your types, not your program**, and **logic inside `Program.cs` can't be called, tested or graded by anyone.**

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| In&nbsp;class,&nbsp;setup&nbsp;segment | 🧭&nbsp;[setup-⁠guide.md](setup-guide.md) | Self-serve: 4 ✓-checks first, full install path for whatever failed |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, what the recap adds, **troubleshooting appendix** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-db-dev/week-01/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *KDXR signs on* — the instructor adds to the lab's own desk in short segments, each followed by the lab task it practices; [clickable cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-01/demo/script.html) |
| In&nbsp;class,&nbsp;between&nbsp;demo&nbsp;segments | 🧪&nbsp;[lab/⁠](lab/) | *KDXR signs on* — 5 `dotnet test` checks; 1/5 green out of the box (answer key in the private repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[starters&nbsp;repo⁠](https://github.com/jgrissom/dotnet-db-starters) | The **one folder students copy in** — lab, homework skeleton, and both checks projects, **byte-for-byte the ones the grader runs** |
| Assigned&nbsp;at&nbsp;wrap-⁠up | 📤&nbsp;[homework.md](homework.md) | Their own invented radio station + first push to a private repo (20 pts) |

## What students walk out with

**A verified toolchain, a repo, and the two ideas their last course didn't have room for.** They can verify the toolchain and fix what's missing; say what a project is and what the `.csproj` is for; read a C# error down to file, line and code; **explain why `43 / 8` is `5` with no error and no warning, and why casting the result doesn't fix it**; **say which of their two files a test can call, and why logic left in `Program.cs` can be neither tested nor graded**; run `dotnet test` and read a failure as instructions — and get all of it onto GitHub in a private repo with the instructor added.

> [!IMPORTANT]
> **Students have already completed an intro C# course**, through classes and objects. Types, `$"..."`, methods and classes are recap and are timed as recap. **The night's weight is on the wrong answer in §4, the move into a class in §5, and git in §6.**

## 📋 Before class, don't forget

- ⚠️ **Start with an empty `dotnet-db-coursework` folder** — no `week-01`, no `.gitignore`, no hidden `.git`. You copy the week in with the room, and §6 runs `git init` in it for the first time
- ⚠️ **No `dotnet-db-coursework` repository on your GitHub account yet.** §6 makes it live
- ⚠️ **A starters clone you can push to, next to that folder, and `demo/` in it emptied for the new term.** The cue sheet's §0 has the commands and a push test
- **Rehearse the whole demo once** — it also downloads what the first `dotnet test` needs
- Post the setup guide ahead of time and ask people to run its checks before they arrive
- **Your own `git config --global user.name`** set to something you're happy projecting
- Editor font **and** terminal sized for the back row
- ⚠️ **Do not hand out the SQL Server credentials.** They're not needed until week 10

**Next:** [Week 2 — The Mistakes the Compiler Can't Catch](../week-02/)
