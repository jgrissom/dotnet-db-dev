# Week 6 — Lesson Plan

**Topic:** Interfaces and polymorphism — one list that holds several kinds of things, one loop that asks all of them the same questions, and what to do when one kind is different.
**Session length:** 3h 45m

> Every list students have written since week 3 has held one type. Tonight the desk needs a list that holds several. The two obvious ways both fail on screen: two lists can't be read in order, and a list of `object` can't say anything. The answer is a kind of type students have never written, one with no code in it.

## 🎯 The payoff moment — the demo's

**A new kind of thing goes in the log, and the loop that prints the log does not change.** In §4 the instructor highlights the loop, asks what has to change in it, writes a `TowerCheck` class, adds one to the list, and runs it:

```
  00:05  TOWER  tower lights are on
  00:40  CALL   Dorothy called the desk
  01:00  METER  transmitter at 4950 watts
```

Then the loop is highlighted again. Nothing in it changed.

⚠️ **§2 is what makes it land.** The room has to have watched the same loop print `PhoneCall`, `MeterReading`, `PhoneCall`, with no errors and no warnings, before an interface looks like an answer to anything.

## 🎯 The payoff moment — the lab's

**One loop, and six things go on the air.** The lab starts with a desk where typing `a` puts nothing on the air. At the end of Task 5:

```
  ON AIR  IDENT - KDXR 88.1, The Owl
  ON AIR  SONG - Nightjar - The Lamplighters
  ON AIR  AD - Pham's Bakery - "open at five" (2 left)
  ON AIR  SONG - Slack Water - Marguerite Vance
  ON AIR  WEATHER - clear, four below, wind out of the northwest (read)
  ON AIR  SONG - Long Way Round - The Ferrymen
```

Four classes, and the loop names none of them.

⚠️ **Circulate at Task 1, Part 2 and make sure they type `a` and see nothing happen.** A student who skips it has nothing to compare Task 5 with.

## Learning objectives

By the end of this session, students can:

1. Say why a `List<T>` holds one type, and why two lists can't be put in one order.
2. Say what a `List<object>` can and can't do, and why it prints class names.
3. Write an interface, and say what each part of it means.
4. Make an existing class keep an interface by adding to it, and use `CS0535` as a to-do list.
5. Write one loop over a list of an interface, and add a new class to it without changing the loop.
6. Say why `PhoneCall : ILogEntry` doesn't mean a phone call *is a kind of* log entry, and why a class has one parent and any number of interfaces.
7. Use `is` to reach the one kind that's different, and say when too many of them is a warning sign.

> [!NOTE]
> **Objectives 4 and 5 are the week.** Objective 6 is the one that gets tested later: in the homework, the student's `Registry` and their record keep the same interface.

## Materials

- `slides.md` / `slides.html` — the deck, six slides
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-db-dev/week-06/demo/script.html))
- ⚠️ **Your `dotnet-db-coursework` where week 5 left it** — `week-01` to `week-05`, everything pushed. §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to it**, with nothing in `demo/week-06/`. §0 tests a push
- **A browser tab on the lab README** (`week-06/lab/README.md` on GitHub) — it is the projector screen for Lab A–E

## The chunked night, on one station

Each demo segment is followed by the lab task that practices it. **The demo works on the desk's log while the lab works on the hour** — the same idea, on two different lists.

- **After §3, §4 and §6 you push your finished files to `demo/week-06/` in the starters repo.** Part 1 of Tasks 2, 3 and 5 is the student pulling and copying them in. Students never write in those files, so a copy can never overwrite their work.
- ⚠️ **Nothing in the lab waits on a push.** Their tasks are in `Song.cs`, `StationId.cs`, `Ad.cs` and `Hour.cs`. If a push stalls, they start the task and copy your files when they land. With every push copied in, their check count does not move.
- **Push only what you just ran.** Each push comes right after the segment's last run, so nothing broken reaches the room.
- **Your own table shows a question mark for every song all night.** The starter ships it that way, and fixing it is the students' work. Say so once, in Lab A.
- **`IScheduleItem` and `WeatherBed` come finished in the starter.** Students read a working interface in Lab B, before they see one written in §3.
- **Every lab block ends at an "In class, stop here" note** in the README. Lab E has no stop; it absorbs what is left, and anyone finished starts the homework. *Now try to break it* and *⭐ Done early?* stay optional.

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **One list, several kinds of things** *(slide 1, demo §1)*. The theme slide, read aloud. You work on the log; they work on the hour. |
| 0:05 | 10 min | **Lab A: Task 1, Part 1**, together. Copy week 6 in, commit it, reload the window, run the checks. **1 / 5.** |
| 0:15 | 20 min | 💥 **A log that is really two lists** *(demo §2)*. The times go from 3:30 back to 1:00. One `List<object>` fixes the order, and prints the name of each class. **Leave it broken.** |
| 0:35 | 8 min | **Lab B: Task 1, Part 2.** Run the desk: three rows say `?`, and one doesn't. Read the interface, and the class that keeps it. No code. |
| 0:43 | 22 min | 🎯 **An interface** *(slide 2, demo §3)*. `ILogEntry`, the promise, two `CS0535` errors for three members, two classes that keep it, and one loop that prints both. **Push #1.** |
| 1:05 | 17 min | **Lab C: Task 2** — copy your files in, then a song says what it is. |
| 1:22 | 10 min | **☕ Break** |
| 1:32 | 13 min | 🎯 **A new kind of entry** *(demo §4)*. *"What do I have to change in this loop?"* One new class, and the loop is untouched. **Push #2.** |
| 1:45 | 33 min | 🎯 **Lab D: Tasks 3 and 4** — copy your files in, then the station ident and the ad. **Circulate hard at Task 3's first build.** |
| 2:18 | 10 min | **☕ Break** |
| 2:28 | 8 min | **What an interface is not** *(slides 3–4, demo §5)*. A promise is not a parent. Four words people use. No code. |
| 2:36 | 14 min | 💥 **When one kind is different** *(slide 5, demo §6)*. `entry.Watts` doesn't build, `is` does, and the desk shows the last reading. **Push #3.** Done, defined. |
| 2:50 | 45 min | 🎯 **Lab E: Task 5, then try to break it.** The hour adds itself up and goes on the air. Finished students start the homework's Part 1. |
| 3:35 | 10 min | **Wrap-up** *(slide 6, demo §7)*. Four lines in one picture. Project repo URL, the branch line, the checks-copy line. |

> [!NOTE]
> **The table sums to exactly 225 minutes: 92 of demo in seven segments, 113 of lab in five blocks, and two breaks.** If the night runs long, take it from Lab E's last ten minutes. **Do not take it from §2** (the break) **or Lab D**. If the demo runs fast, the time goes to Lab E.

## Instructor notes

- 🎯 **In §2, ask *"what's wrong with this log?"* and wait.** The answer is in the TIME column, and somebody will find it. Then the `Ray` call shows it again with a line they just watched get added.
- ⚠️ **Do not fix §2's second break before Lab B.** The log prints class names, and you leave it that way. In Lab B, students read an interface that already works. §3 then writes one.
- 🎯 **§3's build is the beat to protect.** Add `: ILogEntry`, and build before writing anything else. The interface asks for three things and the compiler lists two. Ask which one isn't on the list, and why. Students do the same thing twice in Lab D.
- ⚠️ **If you paste the finished members before you build, the to-do list never appears.** The sheet's order is the point.
- 🎯 **In §4, ask the question before you write the class.** *"What do I have to change in this loop?"* Leave the loop highlighted while they think.
- **§5 has no code, and it should take eight minutes.** It covers objective 6, and the homework depends on it: a `Registry` is not a kind of record, and both go in one list.
- ⚠️ **Inheritance gets one sentence and no editor.** This course doesn't use it. If somebody wants more, the notes have the comparison.
- **§6's error comes first on purpose.** `entry.Watts` is what most people write, and the compiler's message says what's missing. `is` then answers a question the room already has.
- ⚠️ **`LastWatts` keeps the last reading in list order.** The list is in time order because entries are added as they happen, so the last one is the newest.
- **You commit four times, silently:** the starter in Lab A, then once before each push. Each push is one block with one Copy button.
- **The log, the meter and the tower check are for this week only.** Next week's starter doesn't have them. The wrap has a line that tells the room, and next week's lab page says it too.
- **Lab D is the block to circulate in.** Two new classes, and both start with a build that fails on purpose. A student who sees four red errors may think they broke something. Say it out loud once: four errors is what you should see.
- ⚠️ **Say the checks-copy line at the wrap.** A student who skips it runs last week's checks and sees 5 of 5 before writing anything.

## What could go wrong

| If | Then |
|---|---|
| A push is rejected or asks you to sign in | §0's push test was skipped. Sign in, push, and tell the room to start the task; their work does not need your files. |
| `cp: … demo/week-06/ILogEntry.cs: No such file` on a student's machine | Their pull ran before your push landed. They run the pull line again. |
| `CS0246: … 'ILogEntry' could not be found` on a student's machine | They copied some of the four files in Task 2 and missed one. They run all four `cp` lines again. |
| ⚠️ **`CS0246: … 'TowerCheck' could not be found`** on a student's machine | They ran Task 2's copy after your second push, so they have the newer `DeskLog.cs` without the class it uses. Task 3's step 2 copies `TowerCheck.cs`. The *Working at home?* note in Task 2 says the same thing. |
| A student's log still prints the old way after copying your files in | The copy kept an old file time and nothing rebuilt. The README's `dotnet build week-06/Lab --no-incremental` line fixes it; they skipped it. |
| Your build in §3 has no errors | You pasted the members before you built, or `PhoneCall.cs` isn't saved. |
| §6's build says something other than `CS1061` | The `foreach` was pasted under `return 0;` instead of over it. Delete the `return 0;`. |
| `CS1503` in the lab | They turned on a line in `Program.cs` before the class made the promise. Put `: IScheduleItem` after the class name. |
| A student's ad says `3 left` after it aired | `Run()` reads `Cue` before it calls `Play()`. Swap the two lines. It's in the lab's 🆘 table. |
| A student's ad goes to `-1 left` | `Play()` has no `if (Remaining > 0)`. Check 4 catches it. |
| Somebody asks why the interface isn't a parent class | A parent gives you code, and you can only have one. Nothing here shares any code. §5 has the slide. |
| Somebody asks why not one class with a `Type` property | Then one class needs `Watts`, `Who` and `LightsOn`, and two of the three are empty on every entry. |
| Somebody writes `is` for every kind in `Run()` | It works and it's the long way. Ask what happens when a fifth kind arrives: they have to come back and change the loop. |
| The lab finishes early | *⭐ Done early?* is real. Item 1 (a `Jingle`) is the week's idea done alone. Item 5 (`LongestItem`) is the loop that becomes one line in week 9. |
