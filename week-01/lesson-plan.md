# Week 1 — Lesson Plan

**Topic:** Toolchain check, a wrong answer the compiler says nothing about, **where logic has to live so a test can reach it**, and work on GitHub
**Session length:** 3h 45m

> Setup night, for students who have already taken a C# course. Most of them have the SDK, VS Code and the C# extension, so setup is a check and not an install. Three things are new to them tonight: **git**, **`dotnet test`**, and the idea the rest of the course is built on — **code inside `Program.cs` cannot be called by anything, so it cannot be tested and it cannot be graded.**

## 🎯 The payoff moment — the demo's

**`43 / 8` prints `5`, and the terminal says nothing about it.** In §4 the instructor adds a line to the desk that works out the average length of a song: 43 minutes of music over 8 songs. The room predicts five point something. The desk prints:

```
That's 5 minutes a song.
```

No error, no warning, and no squiggle in the editor. Eight songs at five minutes is 40 minutes, and there are 43 minutes of music. **It only works if the instructor does not announce it** and waits for a student to say the number is wrong. Slide 4 comes after the fix, so the deck cannot give it away.

> [!IMPORTANT]
> **§4 opens with a build error (a `string` assigned to an `int`). Students have seen a build fail before.** That part is three or four minutes of reading the message properly: file, line, character, code. Its job is the contrast: a broken type promise gets a message, and a wrong answer does not.

## 🎯 The payoff moment — the lab's

**Task 4 is the demo's mistake, in the student's own method.** `HoursOnAir(330)` should be `5.5`. A student who writes `minutes / 60` builds with no warnings, runs the desk, and reads `5 hours on air so far tonight`. Then check 4 fails, and its message names what happened. They have just watched the instructor do the same thing, and now the checks catch what the compiler did not.

⚠️ **Circulate for this one and do not announce it.** When a student's desk prints `5`, ask *"is that right for 330 minutes?"* and let them say what happened.

## Learning objectives

By the end of this session, students can:

1. Check a working toolchain — `dotnet --list-sdks`, VS Code with the C# extension, git with an identity — and install whatever was missing.
2. Say what a project is, what the `.csproj` is for, and where `bin/` and `obj/` come from.
3. Explain why `43 / 8` is `5`, state that **no error and no warning was issued**, and say what that means about what a compiler checks.
4. **Say which of their files a test can call, and why logic left in `Program.cs` can be neither tested nor graded.**
5. Call a `public static` method on a class from `Program.cs`.
6. Run `dotnet test` against a checks project and read a failure message as instructions.
7. `git init`, write a `.gitignore`, stage, commit with a message that means something, and push to a private GitHub repo with a collaborator added.

> [!NOTE]
> **Objectives 4, 6 and 7 are the week.** The rest is checking or recap. If the night runs short, protect those three.

## Materials

- `slides.md` / `slides.html` — the deck, seven slides
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-db-dev/week-01/demo/script.html))
- [`setup-guide.md`](setup-guide.md) — students work through it themselves in §2
- **An empty `dotnet-db-coursework` folder open in VS Code**, with **a starters clone you can push to next to it** — §0 sets it up and tests a push
- ⚠️ **No `dotnet-db-coursework` repository on your GitHub account yet** — §6 makes it in front of the room
- ⚠️ **`demo/` in the starters repo emptied for the new term** — §0 has the two commands
- **Browser tabs on the lab README and the homework** — they are the projector screen for the lab blocks
- The school SQL Server handout is **not** needed until week 10. Don't hand it out tonight

## The chunked night, on one station

Each demo segment is followed by the lab task that practices it. **The demo works on the desk's `Program.cs` and a new `Playlist.cs` while the lab works on `Broadcast.cs`** — the same ideas, in different files of the same station.

- **After §3, §4 and §5 you push your files to `demo/week-01/` in the starters repo.** Tasks 2, 4 and 5 each open with the student pulling and copying them in. Students never edit `Program.cs` or `Playlist.cs` in this lab, so a copy cannot overwrite their work.
- ⚠️ **Nothing in the lab waits on a push.** Their tasks are all in `Broadcast.cs`, and no check looks at `Program.cs`. If a push stalls, they start the task and copy your files when they land. With every push copied in, their check count does not move.
- **Push only what you just ran.** Each push comes right after the segment's last run, so nothing broken reaches the room.
- ⚠️ **You run git commands to push before git has been taught.** §3 says so in one sentence and moves on. Git itself is §6.
- **Every lab block ends at an "In class, stop here" note** in the README. The last block is the homework's Part 2: each student makes their own repository and pushes it, with you in the room.
- **This week's starter is unchanged by the demo.** Your additions reach students only through the pushed files.

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 10 min | **Welcome** *(slides 1–2, demo §1)*. The theme slide, read aloud. Memory → file → database, and the week 3 promise. Who the course is for. |
| 0:10 | 15 min | **The paperwork** *(demo §1)*. Syllabus at pace, the Canvas tour, how grading works. Then how tonight works: pieces of demo, pieces of lab. |
| 0:25 | 20 min | **Toolchain check** *(slide 3, demo §2)*. Students work through the setup guide; you walk the room. ⚠️ The part that gets skipped is the guide's last section: the coursework folder, the starters clone, and the GitHub repository. |
| 0:45 | 10 min | **Lab A: Task 1, together** *(the lab README in the browser)*. You copy week 1 in alongside the room, run the desk and read the blank greeting and the three wrong lines, then run the checks. **1 / 5.** Stop there. |
| 0:55 | 10 min | **☕ Break** *(anyone still installing keeps going)* |
| 1:05 | 18 min | **The project, and four types** *(demo §3)*. The `.csproj`, `bin` and `obj`, `Program.cs` as the whole program. Four facts about tonight's music, four types, and `$"..."`. **Push #1.** |
| 1:23 | 18 min | **Lab B: Tasks 2 and 3** — copy your file in, then `SignOn` and `MinutesUntilSunrise`. |
| 1:41 | 18 min | 💥 **What the compiler cannot catch** *(slide 4, demo §4)*. A build error, read properly. Then `43 / 8` prints **5** with no message. Predict, wait, ask why, fix one word. **Push #2.** |
| 1:59 | 8 min | 🎯 **Lab C: Task 4** — copy your file in, then the same mistake in their own `HoursOnAir`. |
| 2:07 | 10 min | **☕ Break** |
| 2:17 | 15 min | **The part that has to be right** *(slide 5, demo §5)*. A new file, `Playlist.cs`. The dividing moves into a class and the screen does not change. A second method that hands back a `bool`. **Push #3.** |
| 2:32 | 15 min | **Lab D: Task 5, then the whole desk** — copy your files in, then `IsOvernight`. **5 / 5**, and every line on the desk true. |
| 2:47 | 28 min | **Onto GitHub** *(slide 6, demo §6)*. `git init` → one line from `git status` against a big number on the icon → `git status -u` → the four `.gitignore` lines, typed, with the number falling → `add`, `commit`, the repository made on GitHub, `push`. **Assume nobody has used git.** |
| 3:15 | 24 min | **Lab E: your own repository** — the homework's Part 2, in class: `init`, the four lines, first commit, first push. |
| 3:39 | 6 min | **Wrap-up** *(slide 7, demo §7)*. Three things in one picture. The homework. The collaborator and own-file reminders. |

> [!NOTE]
> **The table sums to exactly 225 minutes: 130 at the front of the room in seven segments (25 of it paperwork and welcome, 20 of it students working through the setup guide), 75 of lab in five blocks, and two breaks.** If the night runs long, take it from §3 — it is recap. **Do not take it from §6 or Lab E.** If the toolchain check finishes early, start Lab A early and give the minutes to Lab E.

## Instructor notes

- ⚠️ **The risk tonight is boredom more than confusion.** Types, `$"..."`, methods and classes are recap for these students. Move through them. Git is new to most of them and gets the time.
- 🎯 **Say who the course is for, in §1.** *"You have all written C#. This course is what your first course did not have room for."* It lets you move fast through the recap, and it tells the strong students in the first ten minutes that this is not a repeat.
- 🎯 **§4's wrong answer needs silence.** `That's 5 minutes a song` looks fine on the screen. Wait for a student to object. If nobody does within twenty seconds, ask *"is that right?"* Never tell them it is wrong.
- **Ask "why is it 5?" before you explain.** Someone in the room usually knows, and it is better coming from them.
- 🎯 **§5 can look like tidying up, and it is not.** Moving the rule into a class is what lets a test call it. It is why the checks can grade them at all, and why week 7 is possible. Ask where the work was done in their programs last semester; most will say `Program.cs`, all of it.
- ⚠️ **They have written classes. Do not teach what a class is.** The new fact is that code in `Program.cs` cannot be reached from outside. Why a class hides things is week 4, and what `static` means is week 5; say so in one sentence if asked.
- ⚠️ **The toolchain check still needs its time.** Somebody will be on a new laptop or a locked-down machine. Students work from the guide so that you can walk the room.
- **Lab E is the homework's Part 2, done in class on purpose.** The first push is where a sign-in prompt or a rejected branch name shows up. It is better for that to happen with you in the room than at home with finished work they cannot hand in.
- ⚠️ **In §6 you cannot add yourself as a collaborator on your own repository.** Show where the setting is, say your GitHub username, and ask for hands from anyone who has not added you.
- **No debugger tonight.** It gets its own segment in week 5.
- **Somebody will not get an install working.** Say early that this happens every term and that it gets fixed. For tonight they can sit with a neighbor.

## What could go wrong

| If | Then |
|---|---|
| Someone says *"we did all this last semester"* | Agree: *"You did, and we are not doing it again. Wait for the division."* Then make sure §4 and §5 deliver. |
| The room has passed the toolchain check and is waiting | Start Lab A early and take the break early. Give the minutes to Lab E. Don't stretch the recap. |
| `dotnet --list-sdks` says "command not found" | The terminal was open during the install. Close it **completely** and open a new one. |
| Someone has .NET 8, 9 or 11, and no 10 | Install 10 as well; they live side by side. The course needs 10, and a newer one doesn't replace it. If there is still no `10.` line, restart the machine. |
| A machine is locked down and won't install | They sit with a neighbor tonight. Sort the machine out before week 2. |
| A student's copy command says it cannot find the files | Your push has not landed, or they have not pulled. They start the task; the copy can wait. |
| Your push asks you to sign in, on the projector | §0's push test is there to prevent this. Sign in, and carry on. |
| Nobody says the `5` is wrong | Ask *"is that right?"* If it is still quiet: *"Eight songs at five minutes each. How many minutes is that?"* |
| A student's `git push` asks for a password | GitHub does not accept passwords on the command line. The homework's 🆘 section has the fix. |
| A student's Source Control number stays over a hundred after the four lines | The `.gitignore` isn't saved, has the wrong name, or is inside `Lab`. It has to be at the top of `dotnet-db-coursework`. |
| The lab is finished early | The first item under *Done early?* in the lab README. It moves a method into `Program.cs` and shows that the checks can no longer find it. |
