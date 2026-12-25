# Week 7 — Lesson Plan

**Topic:** Unit testing — a test project, tests with `[Fact]` and `Assert`, red then green, and the news that the course's checks have been unit tests since week 1.
**Session length:** 3h 45m

> Students have fixed bugs all semester by running the program once and looking. Tonight they write the check down. They make a test fail against a real bug, fix the code, and watch the same test pass. They also find out that the files that check their labs are unit tests, and that they can read them.

## 🎯 The payoff moment — the demo's

**The checks are unit tests.** In §2 the instructor makes a test project, writes one test, and runs it. Then the question goes to the room: *"Where have you seen output like this before?"* The instructor opens `DeskChecks.cs` and points at the class, the `[Fact]` and the `Assert`.

> *"The checks are unit tests. They have been since week 1. We called them checks, and everybody else calls them unit tests. You can read any of these files now."*

⚠️ **The order is what makes it work.** They watch a test get written and run before the checks file opens. Lab A stops before it for the same reason. In Lab B they open the file themselves and read check 3.

## 🎯 The payoff moment — the lab's

**Their own test fails, on a bug that's hard to see on the screen.** The clock leaves out a zero, and only when the seconds are under ten. The hour as it loads says `14:57`, which looks right. Task 2 has them ask for song 2, and the clock says `19:9`. Ask for song 1 or 3 instead, and it looks fine. Their test asks about 605 seconds on every run:

```
   Assert.Equal() Failure: Strings differ
Expected: "10:05"
Actual:   "10:5"
```

⚠️ **The mistake to catch while circulating is fixing the line first.** Ask *"has your test failed yet?"*

## Learning objectives

By the end of this session, students can:

1. Say what a unit test is, and why a test can't check code in `Program.cs`.
2. Make an xUnit project with `dotnet new xunit`, connect it to the code it tests, and run it.
3. Write a test in three parts: set it up, do the thing, check the answer.
4. Use `Assert.Equal`, `Assert.True`, `Assert.False`, `Assert.Same` and `Assert.Contains`, with what they expect in the right place.
5. Read a failure: the name, `Expected` and `Actual`, and the line.
6. Go red, then green: write the test while the bug is there, watch it fail, then fix the code.
7. Make a test that passed the first time fail once, and say why.
8. Say what a check is, and read any `*.Checks` file in the course.

> [!NOTE]
> **Objectives 6 and 8 are the week.** Objective 6 comes back in every week after this one, because each of them adds a test.

## Materials

- `slides.md` / `slides.html` — the deck, five slides
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-db-dev/week-07/demo/script.html))
- ⚠️ **Your `dotnet-db-coursework` where week 6 left it** — `week-01` to `week-06`, everything pushed. §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to it**, with nothing in `demo/week-07/`. §0 tests a push
- **A browser tab on the lab README** (`week-07/lab/README.md` on GitHub) — it is the projector screen for Lab A–E

## The chunked night, on one station

Each demo segment is followed by the lab task that practices it. **The demo works on a ticket drawing while the lab works on the rest of the desk.** The drawing has two bugs and the lab has four, and all six get fixed the same way.

- **After §3 and §4 you push your finished files to `demo/week-07/` in the starters repo.** Part 1 of Tasks 2 and 3 is the student pulling and copying them in. Students never write in those files, so a copy can never overwrite their work.
- ⚠️ **Nothing in the lab waits on a push.** Their bugs are in `Broadcast.cs`, `Ad.cs`, `Switchboard.cs` and `Hour.cs`. If a push stalls, they start with the task's Part 2. With both pushes copied in, their check count does not move.
- **Push only what you just ran.** Each push comes right after the segment's last run, so nothing broken reaches the room.
- **You make your own `Lab.Tests` live.** The starter ships one, so students don't have to make it in class. You delete yours in §2 and make a new one. They make one from nothing in the homework.
- **`OvernightTests.cs` stays on your machine.** It's the first test you write, and you never push it. The numbers in the lab README count the two test files you do push.
- **Every lab block ends at an "In class, stop here" note** in the README. Lab E has no stop; it absorbs what is left, and anyone finished starts the homework. *Now try to break it* and *⭐ Done early?* stay optional.

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **How do you know it's right?** *(slide 1, demo §1)*. The theme slide, read aloud. You work on the drawing; they work on the rest of the desk. |
| 0:05 | 15 min | **Lab A: Task 1, Part 1**, together. Copy week 7 in, commit it, reload the window, run the checks. **1 / 5.** Then look for the damage on the desk. |
| 0:20 | 25 min | 🎯 **A project that checks the desk** *(slide 2, demo §2)*. Dorothy goes in the drawing twice, and you **leave it broken**. Make a test project, write one test, run it. Then the checks file. |
| 0:45 | 8 min | **Lab B: Task 1, Part 2.** Run the test that came with the folder, then read check 3 from top to bottom. No code. |
| 0:53 | 23 min | 🎯 **Red, then green** *(slides 3–4, demo §3)*. Make the first test fail on purpose. Then a test for Dorothy's two entries: red, the fix, green. **Push #1.** |
| 1:16 | 25 min | 🎯 **Lab C: Task 2** — copy your files in, then the clock. **Circulate hard.** |
| 1:41 | 10 min | **☕ Break** |
| 1:51 | 15 min | 💥 **The second bug** *(demo §4)*. The DJ picks number 1, and number 2 wins. `Assert.Same`, red, the fix, green. **Push #2.** Done, defined. |
| 2:06 | 45 min | 🎯 **Lab D: Tasks 3 and 4** — copy your files in, then the ad and the switchboard. **Task 4 is where people get stuck.** |
| 2:51 | 10 min | **☕ Break** |
| 3:01 | 34 min | **Lab E: Task 5, then try to break it.** Finished students start the homework: Part 1 and Task 2. |
| 3:35 | 10 min | **Wrap-up** *(slide 5, demo §5)*. One picture. Project repo URL, the branch line, the checks-copy line: **two checks this week, not five.** |

> [!NOTE]
> **The table sums to exactly 225 minutes: 78 of demo in five segments, 127 of lab in five blocks, and two breaks.** If the night runs long, take it from Lab E. **Do not take it from §3 or Lab C.** If the demo runs fast, the time goes to Lab E.

## Instructor notes

- 🎯 **In §2, ask *"what's wrong with this drawing?"* and wait.** The desk says four people and lists Dorothy twice. Somebody will see it.
- ⚠️ **Do not fix the drawing in §2.** Say that you could, and leave it. The fix comes in §3, after a test has failed on it.
- **The two settings files in §2 come from `Lab.Checks`.** Without them the output lists only failures, and a failure prints twice. One sentence is enough.
- 🎯 **The checks file opens after their first look at `Passed`, not before.** Ask where they've seen that output, and let them answer.
- 🎯 **In §3, ask for pass or fail before every run, and wait for an answer.** Many will say *pass* out of habit.
- ⚠️ **§3's first beat breaks a test that works.** Put the `22` back before you go on. If it stays at `21`, every count after it is one off.
- **The foreach in `Enter` is on purpose.** It's the same idea as the homework's guard in `Add`, and the homework uses `Find` for it. If somebody asks, say that both work.
- **`Assert.Same` is new in §4, and Task 4 needs it.** The failure prints both callers. Read both lines aloud, because Task 4's failure has the same two lines with the same name on both.
- **§4's last line matters.** Three passed tests mean three things are right, and not that the program is right.
- **You commit four times, silently:** the starter in Lab A, then once in each of §2, §3 and §4. Each push is one block with one Copy button.
- **The drawing is for this week only.** Next week's starter doesn't have it. The wrap has a line that tells the room, and next week's lab page says it too.
- **Task 2 has a short debugger part.** It comes between the failure and the fix, it takes about three minutes, and it changes no code.
- **What a student names a test in the lab is up to them.** The homework dictates the four names, because the grader looks for them.
- ⚠️ **Say the checks-copy line at the wrap.** This week's `Project.Checks` has two checks. A student who sees five is running last week's.

## What could go wrong

| If | Then |
|---|---|
| A push is rejected or asks you to sign in | §0's push test was skipped. Sign in, push, and tell the room to start with Part 2; their work does not need your files. |
| `cp: … demo/week-07/Drawing.cs: No such file` on a student's machine | Their pull ran before your push landed. They run the pull line again. |
| `dotnet new xunit` refuses in §2 | Your old `Lab.Tests` is still there. Run the `rm -r` line, then try again. |
| Your output only lists failures | The `.csproj` copy in §2 didn't run. Run both `cp` lines again. |
| `CS0246: … 'Broadcast' could not be found` in §2 | Your test project isn't connected. The copied `.csproj` has the reference in it, so run that `cp` line again. |
| §3's drawing test passes the first time | `Drawing.cs` is already fixed. You copied in the finished file after a rehearsal. Put the starter's copy back: `cp ../dotnet-db-starters/week-07/Lab/Drawing.cs week-07/Lab/`. |
| A student's test passes with the bug still in | Usually the clock test asks about `893`, which the bug gets right. Task 2 says to use `605`. |
| A student fixed the bug before writing the test | Let them keep the fix and write the test. Then have them take the fix out, watch the test fail, and put it back. |
| A student's test count is one or two lower than the page | They skipped your files. Their own tests are fine. |
| A copied test fails on a student's machine | `Drawing.cs` didn't get copied, or the old build is still running. Both `cp` lines, then the `dotnet build … --no-incremental` line. |
| Somebody asks if people really write the test first | For a bug, many do, because it shows that the test can catch it. For new code it varies. This course does both after tonight. |
| Somebody asks why not `Assert.True(count == 1)` | It works. When it fails it says *Expected True, Actual False*. `Assert.Equal` says *Expected 1, Actual 2*. |
| The lab finishes early | *⭐ Done early?* is real. Item 3, one test that would catch two bugs, is the one that takes some thought. |
