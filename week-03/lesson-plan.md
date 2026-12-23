# Week 3 — Lesson Plan

**Topic:** Collections — `List<T>`, `foreach`, `Dictionary<K,V>` — and **Spectre.Console**, the first NuGet package. Then what happens to all of it when the program ends
**Session length:** 3h 45m

> Until now a program held one of everything. Tonight the desk holds as many calls as come in, and finds things by name. Three things go wrong on purpose, and each one is the reason for the tool that comes next: an array runs out of room, columns stop lining up, and a dictionary is asked for a name it doesn't have. At the end the program is run again, and what was typed in is gone. **Nothing in this week fixes that.**

## 🎯 The payoff moment — the demo's

**The same program, run twice, with no code changed.** In §6 the instructor plays one record and ends the shift:

```
4 records played tonight.
```

Then runs it again and quits:

```
3 records played tonight.
```

**It only works if the instructor stops talking after the second run.** Then ask why three came back. Somebody will find it: those three are lines of code in `Program.cs`, and nothing in the code says *Paper Boats*.

## 🎯 The payoff moment — the lab's

**A student works a whole shift, runs the desk again, and reads a line they wrote ten minutes ago:**

```
KDXR - Nobody called. Not one person.
```

They took the calls themselves, and they saw all of them in the table.

⚠️ **Circulate for this one, and don't fix anything.** Some students will think they broke it. Ask *"Where were those calls kept?"*

## Learning objectives

By the end of this session, students can:

1. Say why an array's size is a guess, and use `List<T>` with `Add`, `Count` and `foreach`.
2. Hold a list of a type they wrote, and say what the angle brackets are for.
3. Use a `Dictionary<K,V>` to look something up by name, and to count.
4. Say that **reading** a missing key crashes and **storing** under a new key doesn't, and use `TryGetValue`.
5. Go through every entry of a dictionary with `foreach`, and remember the highest one.
6. Add a package with `dotnet add package`, point at the line it wrote, and say why a wiped computer doesn't matter.
7. Say why a table that measures its text is better than a column width typed into the code.
8. Say where the data in a collection is kept, and what happens to it when the program ends.

> [!NOTE]
> **Objectives 4 and 8 are the week.** If the night runs short, protect *A name that isn't there* in §5, and all of §6.

## Materials

- `slides.md` / `slides.html` — the deck, six slides
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-db-dev/week-03/demo/script.html))
- ⚠️ **Your `dotnet-db-coursework` where week 2 left it** — `week-01`, `week-02`, everything pushed. §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to it.** §0 tests a push
- ⚠️ **The package already downloaded.** §0 has the command
- **A browser tab on the lab README**

## The chunked night, on one station

Each demo segment is followed by the lab task that practices it. **The demo keeps a log of the records played while the lab keeps a log of the calls** — the same techniques, on different things.

| You write | They write, in `RequestLog.cs` | The technique |
|---|---|---|
| `MusicLog.Play` | `Log` | build one thing, put it in a list, hand it back |
| `RecordShelf.Find` | `TimesCalled` | `TryGetValue`, with an answer ready for a missing name |
| storing a shelf under a title | the count inside `Log` | storing under a name, old or new |
| `RecordShelf.CountOn` | `TheRegular` | look at every entry, and remember something |

- **After §3 and §5 you push your files to `demo/week-03/` in the starters repo.** Tasks 2 and 3 each open with the student pulling and copying them in. Students never edit those files in this lab, so a copy cannot overwrite their work.
- ⚠️ **Nothing in the lab waits on a push.** Their tasks are all in `RequestLog.cs`. If a push stalls, they start the task and copy your files when they land. With every push copied in, their check count does not move.
- **Push only what you just ran.** Each push comes right after the segment's last run.
- **Every lab block ends at an "In class, stop here" note** in the README.
- **This week's starter is unchanged by the demo**, and your three new files are for this week only. Week 4's starter does not have them.

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **Welcome** *(slide 1, demo §1)*. The theme slide, read aloud, and how the night works. |
| 0:05 | 10 min | **Three calls, three runs** *(slide 2, demo §2)*. The question from the homework reading, answered by the room. No code. |
| 0:15 | 17 min | **Lab A: Task 1** — copy the week in, commit it, take three calls, and see two empty tables. **1 / 5.** |
| 0:32 | 24 min | 💥 **As many as you need** *(demo §3)*. An array with room for three crashes on the fourth record. An array with room for a hundred says a hundred. Then a list, a list of a class, and a `foreach`. **Push #1.** |
| 0:56 | 17 min | **Lab B: Task 2** — copy your files in, then `Log`. |
| 1:13 | 26 min | 💥 **Columns that line up** *(slide 3, demo §4)*. Columns made by counting characters, until a longer title is typed. `dotnet add package`, the line it writes, and a table that measures. |
| 1:39 | 10 min | **☕ Break** |
| 1:49 | 26 min | 💥 **Finding it by name** *(slide 4, demo §5)*. A dictionary of shelves. A title that isn't there crashes the desk. `TryGetValue`. Then a loop over every entry. **Push #2.** |
| 2:15 | 28 min | 🎯 **Lab C: Tasks 3 and 4** — count the callers, answer for a stranger, and find who called the most. |
| 2:43 | 10 min | **☕ Break** |
| 2:53 | 12 min | 🎯 **Run it again** *(slide 5, demo §6)*. No code changes. Four records, then three. |
| 3:05 | 30 min | **Lab D: Task 5, then lose the night** — the sign-off, a real shift, and one more run. **5 / 5.** The rest of the block starts the homework, with you in the room. |
| 3:35 | 10 min | **Wrap-up** *(slide 6, demo §7)*. Three things. The homework, and the two parts the checks can't tell them about. Next week they pick their own topic. |

> [!NOTE]
> **The table sums to exactly 225 minutes: 113 at the front of the room in seven segments, 92 of lab in four blocks, and two breaks.** If the night runs long, take it from the colors at the end of §4 and from the end of Lab D. **Do not take it from §6 or Lab C.**

## Instructor notes

- 🎯 **§2 has no code, and it is easy to rush.** Ask the question and wait. The room says what is missing before you show them the tool for it.
- ⚠️ **In §3, let `100` print before you say anything.** Somebody will suggest a bigger array. Showing it is better than arguing with it.
- ⚠️ **In §4, don't say the columns look bad.** They look fine with four short titles. The long title is what makes the point.
- 🎯 **§5 has the mistake they will make in the next half hour.** Storing under a new name is fine and reading one crashes, and the two lines look alike. Highlight both.
- ⚠️ **Say once that Spectre only draws.** Its own way of asking a question works by hand and crashes when the homework is graded. The homework says it too.
- **`static` will be asked about.** *"One copy, and it lasts as long as the program runs"* is enough tonight. Week 5 has the rest.
- **The `public` fields in `Spin` and `Call` are there on purpose.** Week 4 starts with what they cost. If somebody asks, say so and move on.
- ⚠️ **Don't teach a way to save the data.** *"With what you know tonight, you can't"* is the true answer. Name week 8 and week 10, and stop.
- **Two pieces of text in the lab are checked exactly**, and the README's Rules say so: `nobody yet`, and `Nobody called. Not one person.`
- **No debugger tonight.** It gets its own segment in week 5.

## What could go wrong

| If | Then |
|---|---|
| The first build waits a long time | It is downloading the package. Say so. §0 has you do it before class |
| Many first runs at once are slow in Lab A | It happens once on each computer. Send them back to read the task while it finishes |
| A student gets `NU1101` | Their computer can't reach the internet. They work with a neighbor, and it downloads once they are online |
| `dotnet add` says *Could not find any project* | The project's name is missing. It goes before the word `package` |
| *"Why not `new string[1000]`?"* | *"Then the desk says a thousand records. It is still a guess, and it still doesn't know how many you used."* |
| *"Is a dictionary just a faster list?"* | *"They answer different questions. A list keeps everything, in order. A dictionary keeps one entry for each name."* Point at the two tables in the lab |
| `TheRegular` returns the wrong person | There is a `return` inside the loop, or `most` never changes |
| A student's copy command says it cannot find the files | Your push has not landed, or they have not pulled. They start the task; the copy can wait |
| `CS0103` about `RecordShelf` or `MusicLog` | They have the new `Program.cs` without the file it calls. The lab's 🆘 list has the fix |
| A student says the last run broke their program | It didn't, and more than one person is thinking it. Say so to the whole room |
| The lab is finished early | The homework, or the first item under *Done early?* |
