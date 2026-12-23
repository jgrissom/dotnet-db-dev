# Week 1 Lab — KDXR Signs On 📻

It's 11:58 PM and you're the overnight DJ at **KDXR 88.1, "The Owl."** The sign-on sequence runs off this terminal, the way it has since 1987, and four of its five pieces are missing.

**"The desk" is the program you work on in these labs.** It's what the DJ runs in the terminal during a shift. When a step says *run the desk*, it means run that program.

**In class this lab comes in five blocks**, one after each part of the demo. Each block ends at a note that says *In class, stop here*. **In-class target: all five green.** Working at home? Ignore the stop notes and carry straight on.

> [!NOTE]
> **The C# here is not the hard part, and you'll know that within five minutes.** What's new is the loop: run the checks, read what they say, change one thing, run them again. That loop is how every week of this course works, and it's what you're actually practicing tonight.

## The tasks

**Run the checks after every task, before you start the next one.** Each task turns exactly one more check green, so the number tells you where you are — and if it *doesn't* go up by one, the thing you just changed is the thing to look at, not the task you were about to start. Each task below ends with the number you should see.

| # | Check | What to do |
|---|-------|------------|
| 1 | `TheStationIsOnTheAir` | Copy the week in, run the desk, and read what you were handed. Nothing to write. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `TheSignOnGreetsTheDj` | Return the line the DJ sees at the top of their shift, using [a `$"..."` string](../lecture-notes.md#putting-values-into-text). **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `TheClockCountsDownToSunrise` | Minutes until 6:00 AM, from an hour and a minute. **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `TheHoursIncludeThePartHours` | Minutes into hours — ⚠️ [and this one has a trap in it](../lecture-notes.md#whole-numbers-and-real-numbers). **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `TheOwlKnowsWhenItsLate` | Is a given hour inside the overnight block? **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

Nothing to write in this one. You copy the desk in, run it, and read its code.

**1. Check that you have both folders.** `dotnet-db-coursework` is open in VS Code, and `dotnet-db-starters` sits next to it on your machine. Both come from the setup guide. Missing one? [Make the coursework folder](../setup-guide.md#then-make-the-folder-that-repo-will-hold), or [clone the starters](../setup-guide.md#then-clone-the-starters), then come back.

**`dotnet-db-coursework` is the only folder you will ever open, all sixteen weeks.**

**2. Copy this week in.** One command, from the terminal.

`` Ctrl+` `` opens the terminal standing at the top of your repo, which is where every command in this course runs.

```bash
cp -r ../dotnet-db-starters/week-01 .
```

The `.` on the end means **right here** — the top of your repo, empty until now. Nothing to find, nothing to drag. Same line on Mac and Windows.

> [!CAUTION]
> **Run it once.** If a `week-01` folder is already there, this replaces what's inside it — **your own work included, without asking**.

<details>
<summary><b>Command didn't work, or you need a do-over?</b> Your file manager does the same job — and it asks first.</summary>

1. Open `dotnet-db-starters`. It holds nothing but week folders — find **`week-01`**.
2. **Copy** it (⌘C / Ctrl+C) — **not a drag**, which *moves* it out of the clone.
3. Open `dotnet-db-coursework` (empty right now) → **Paste**.

</details>

It appears in your VS Code Explorer immediately. That one folder is the whole week — tonight's lab, its checks, and the homework's starting point:

```
dotnet-db-coursework/      ← your VS Code window, all semester
└─ week-01/                ← the folder you just copied in
   ├─ Lab/                 ← the desk — tonight's work happens in here
   ├─ Lab.Checks/          ← the lab's checks — read-only, never edit
   ├─ Homework/            ← your own station — the homework builds this
   └─ Homework.Checks/     ← the homework's checks — read-only, never edit
```

You're copying *out* of the clone and working on the copy — never inside the clone itself, or next week's `git pull` fights your edits. Your lab work isn't graded, but it's the worked example your homework is built on, so it lives in your repo where you can find it.

**3. Run the desk.** Type any DJ name when it asks who's on duty:

```bash
dotnet run --project week-01/Lab
```

There's a blank space where the greeting should be, and then it prints:

```
Local time is 2:15 AM.
Overnight block: False
0 minutes until sunrise.
0 hours on air so far tonight.
```

The time is right: it's 2:15 in the morning. The other three lines are wrong. It is the overnight block, sunrise is hours away, and the station has been on air for a while. And nobody greeted you. **That's four things to fix, and each of the next four tasks fixes one.**

> [!CAUTION]
> **Every command names its week.** Your terminal always stands at the top of your repo — so it's `dotnet test week-01/Lab.Checks` and `dotnet run --project week-01/Lab`, week first. Forget the week and you'll get `MSB1003` — it just means the command couldn't see a project from the top; add the week and go again.

**4. Run the checks:**

```bash
dotnet test week-01/Lab.Checks
```

**1 / 5.** Check 1 is green because the desk you just copied in already has its call sign. The other four are tonight.

> [!IMPORTANT]
> **That's a lot of output, and most of it isn't for you.** Every failing check prints its message and then a **stack trace** — the `at Lab.Checks…` lines. Ignore the trace. **The part written for you is the sentence right after the check's name**, and it tells you what's wrong and what to write instead.
>
> **Every check is listed, the green ones included, in task order** — so the list reads top to bottom in the same order as the tasks below.
>
> ⚠️ **Read the count at the bottom, not the words above it.** The last lines say `Test Run Failed.`, then `Passed: 1` and `Failed: 4`. **Nothing is broken and your code built fine** — `Test Run Failed` only means checks are still red, which is exactly where you're supposed to be right now. **`Passed:` is the number to watch**, and it goes up by one every time you finish a task.

**5. Open `week-01/Lab/Broadcast.cs` and read it.** Nothing in the signatures will surprise you — [they're the same words you've been writing](../lecture-notes.md#methods-and-what-the-words-in-front-of-them-mean):

```csharp
public static string SignOn(string djName)
```

`CallSign()` is done for you. It's the one to copy the shape from.

⚠️ **What's worth noticing before you start:** all of tonight's work happens in `Broadcast.cs` and none of it in `Program.cs`. That isn't a filing preference — it's the only reason the checks can see your work at all.

**That's all of Task 1. Don't write any code yet.** This table is for reference: it shows which files the later tasks use.

| File | When you use it |
|---|---|
| `week-01/Lab/Broadcast.cs` | **Tasks 2 to 5.** You fill in one method per task, and this is the only file you write in |
| `week-01/Lab/Program.cs` | **Never edit it.** It prints what a person sees. Your instructor adds to it during the demo, and Tasks 2, 4 and 5 each start by copying in the new version |
| `week-01/Lab/Playlist.cs` | **Never edit it.** It's your instructor's, and you don't have it yet. Task 5 has you copy it in (Task 2, if you're working at home) |
| `week-01/Lab.Checks/` | **Never edit it.** You run it at the end of every task |
| `week-01/Homework/`, `Homework.Checks/` | **Not tonight's lab.** They're where the homework starts |

> [!NOTE]
> **Notice what the checks never look at: your output.** They call your methods and inspect what comes back. That's why `Broadcast.cs` exists separately from `Program.cs` — and it's the shape [every homework this term asks for](../lecture-notes.md#where-your-code-has-to-live). Put a method in `Program.cs` instead and nothing can reach it, `public` or not.

> [!NOTE]
> **In class, stop here.** Task 2 comes after the next part of the demo. Working at home? Carry straight on.

### Task 2 in full

**Check:** `Check2_TheSignOnGreetsTheDj`

This task has two parts. First you copy in the file your instructor just finished. Then you write your first method.

#### Part 1: copy in your instructor's file

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-01/Program.cs week-01/Lab/
```

> [!CAUTION]
> **This replaces your `Program.cs`.** That's fine, because you haven't changed it. If you ever do change it, a later copy erases your changes without asking.

**3. Only if you're working at home, copy a second file.** In class, skip this step. The file isn't there until Task 5.

```bash
cp ../dotnet-db-starters/demo/week-01/Playlist.cs week-01/Lab/
```

**4. Rebuild the desk so it uses the new file:**

```bash
dotnet build week-01/Lab --no-incremental
```

**5. Run the desk, and type your name when it asks `DJ on duty:`**

```bash
dotnet run --project week-01/Lab
```

Look between `0 hours on air so far tonight.` and `Keep it quiet out there.` These four lines are new:

```
Show:          The Owl
Frequency:     88.1 FM
Songs queued:  8
Request line:  True
```

**You didn't write those four lines, and you don't change them.** Your instructor wrote them in the demo, and they came in with the file you copied. (Working at home, you'll also see `That's 5.375 minutes a song.` and `Fills the hour: False` under them.)

**6. Read the code that prints them.** Open `week-01/Lab/Program.cs` and find the comment `// Tonight's music.` Under it are four variables: `showName`, `frequency`, `songsQueued` and `requestLineOpen`. Under those are four `Console.WriteLine` lines, one for each variable. Don't change anything. Close the file when you've read it.

#### Part 2: write `SignOn`

When you typed your name, the desk didn't greet you. It printed a blank line where the greeting goes. The method that makes the greeting is `SignOn`, and right now it returns an empty string.

**7. Open `week-01/Lab/Broadcast.cs` and find this line.** It's inside `SignOn`, and it appears only once in the file:

```csharp
        return "";
```

**8. Replace that one line with this one, then save the file:**

```csharp
        return $"{CallSign()} 88.1 The Owl - you're on with {djName}.";
```

The greeting has to contain **the station's call sign** and **the DJ's name**, so keep `{CallSign()}` and `{djName}`. The other words are yours to change. Make it sound like 3 AM.

Two things to notice in that line:

- **The `$` before the quote** makes C# replace `{djName}` with the name. Without the `$`, the desk prints `{djName}` exactly as you see it here. [More on `$"..."` strings](../lecture-notes.md#putting-values-into-text).
- **`{CallSign()}` calls the method above** to get `KDXR`. Don't type `KDXR` yourself. If the station ever changes its call sign, only `CallSign` has to change.

**9. Run the desk again and type your name:**

```bash
dotnet run --project week-01/Lab
```

The blank line is now your greeting. If you typed `Jo` and kept the wording above, it reads:

```
KDXR 88.1 The Owl - you're on with Jo.
```

**10. Run the checks:**

```bash
dotnet test week-01/Lab.Checks
```

**2 / 5.** Checks 1 and 2 are green. Three lines are still wrong. Task 3 fixes `0 minutes until sunrise.`, Task 4 fixes `0 hours on air so far tonight.`, and Task 5 fixes `Overnight block: False`.

### Task 3 in full

**Check:** `Check3_TheClockCountsDownToSunrise`

The desk says `0 minutes until sunrise.` It should say how many minutes are left until 6:00 AM. The method that works that out is `MinutesUntilSunrise`, and right now it always returns 0.

**1. Open `week-01/Lab/Broadcast.cs` and find `MinutesUntilSunrise`.** It's the method under the comment `TODO — Task 3`. It's given the time as two whole numbers, `hour` and `minute`.

**2. Replace the `return 0;` inside that method.** There's another `return 0;` lower down, in `HoursOnAir`. Leave that one alone. Your code needs to do two things:

- Turn the time into **minutes past midnight**: the hour times 60, plus the minutes. 2:15 is 2 × 60 + 15, which is 135.
- Subtract that from **360** and return the result. 360 is 6:00 AM in minutes past midnight.

Your method should give these answers:

```
2:15 AM  →  225
0:00     →  360
5:59     →  1
```

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static int MinutesUntilSunrise(int hour, int minute)
{
    int nowInMinutes = (hour * 60) + minute;
    return 360 - nowInMinutes;
}
```

</details>

**3. Save the file, then run the desk and type your name:**

```bash
dotnet run --project week-01/Lab
```

`0 minutes until sunrise.` has changed to:

```
225 minutes until sunrise.
```

**4. Run the checks:**

```bash
dotnet test week-01/Lab.Checks
```

**3 / 5.** Checks 1, 2 and 3 are green. If check 3 is still red, read its message. It shows the time it tried, the answer it wanted and the answer your method gave.

> [!NOTE]
> **In class, stop here.** Task 4 comes after the next part of the demo. Finished early? Try **a second greeting** under [🚀 Done early?](#-done-early), or help the person next to you. Working at home? Carry straight on.

### Task 4 in full

**Check:** `Check4_TheHoursIncludeThePartHours`

This task has two parts again. You copy in your instructor's new `Program.cs`, then you fix the hours.

#### Part 1: copy in your instructor's file

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-01/Program.cs week-01/Lab/
```

**3. Rebuild the desk so it uses the new file:**

```bash
dotnet build week-01/Lab --no-incremental
```

**4. Run the desk and type your name:**

```bash
dotnet run --project week-01/Lab
```

There's one new line, just under `Request line:  True`:

```
That's 5.375 minutes a song.
```

That's the line your instructor fixed in the demo. You don't change it. (Working at home, you've had this line since Task 2.)

#### Part 2: write `HoursOnAir`

The desk still says `0 hours on air so far tonight.` The station has been on air for 330 minutes, which is five and a half hours. In this part you'll make the same mistake your instructor made in the demo, see what catches it, and then fix it.

**5. Open `week-01/Lab/Broadcast.cs` and find `HoursOnAir`.** It's the method under the comment `TODO — Task 4`. It's given a number of minutes as an `int`.

**6. Replace the `return 0;` inside that method with this line, and save.** It's wrong on purpose:

```csharp
        return minutes / 60;
```

**7. Run the desk and type your name:**

```bash
dotnet run --project week-01/Lab
```

```
5 hours on air so far tonight.
```

It should be 5.5. The program built with no error and no warning, and the half hour is missing. `minutes` and `60` are both whole numbers, so C# does whole-number division and drops the remainder. [The notes explain why](../lecture-notes.md#whole-numbers-and-real-numbers).

**8. Run the checks:**

```bash
dotnet test week-01/Lab.Checks
```

**Still 3 / 5.** Find check 4 in the output and read its message. It starts like this:

```
330 minutes is five and a half hours. HoursOnAir(330) returned 5.
```

**9. Fix it. Change `60` to `60.0`, and save:**

```csharp
        return minutes / 60.0;
```

`60.0` is a `double`. When either side of a division is a `double`, C# keeps the decimals.

**10. Run the desk and type your name:**

```bash
dotnet run --project week-01/Lab
```

```
5.5 hours on air so far tonight.
```

**11. Run the checks:**

```bash
dotnet test week-01/Lab.Checks
```

**4 / 5.** Only check 5 is still red.

> [!NOTE]
> **In class, stop here.** Task 5 comes after the next part of the demo. Finished early? Try **a second greeting** under [🚀 Done early?](#-done-early). Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_TheOwlKnowsWhenItsLate`

This is the last one. You copy in your instructor's two files, then you write a method that answers a yes or no question.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-01/Program.cs week-01/Lab/
```

**3. Copy the new file, `Playlist.cs`, next to it:**

```bash
cp ../dotnet-db-starters/demo/week-01/Playlist.cs week-01/Lab/
```

(Working at home, you copied both files at Task 2. Copying them again changes nothing.)

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-01/Lab --no-incremental
```

**5. Open `week-01/Lab/Playlist.cs` and read the method `FillsTheHour`.** It answers a yes or no question, so it returns a `bool`, which is `true` or `false`. Your method for this task works the same way. Don't change this file.

#### Part 2: write `IsOvernight`

The desk says `Overnight block: False`, and it's 2:15 in the morning. The overnight block runs from 10:00 PM to 6:00 AM. On a 24-hour clock, that's hours 22 and 23, then hours 0 to 5.

**6. Open `week-01/Lab/Broadcast.cs` and find `IsOvernight`.** It's the method under the comment `TODO — Task 5`. It's given an `hour` from 0 to 23.

**7. Replace the `return false;` inside that method.** An hour is overnight if **either** of these is true:

- it's 22 or later
- it's before 6

You need three pieces of C#: `>=` means *at least*, `<` means *less than*, and `||` means *or*.

Your method should give these answers:

```
22, 23, 0, 1, 3, 5   →  true
6, 9, 12, 17, 21     →  false
```

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
return hour >= 22 || hour < 6;
```

</details>

**8. Save the file, then run the desk and type your name:**

```bash
dotnet run --project week-01/Lab
```

Read every line from the greeting down. If you typed `Jo` and kept the greeting from Task 2, you see:

```
KDXR 88.1 The Owl - you're on with Jo.

Local time is 2:15 AM.
Overnight block: True
225 minutes until sunrise.
5.5 hours on air so far tonight.
```

**All four things that were wrong at the start are fixed, and you fixed every one.** Your instructor's lines about tonight's music come after them. The Owl is on the air. 🦉

**9. Run the checks:**

```bash
dotnet test week-01/Lab.Checks
```

**5 / 5.**

> [!NOTE]
> **In class, stop here.** If there's time left in the block, do the first item under [🚀 Done early?](#-done-early). **Your work is only on this machine so far.** The last part of tonight puts it on GitHub. Those steps are in the homework, not on this page: [Part 2 of the homework](../homework.md#part-2--put-it-under-git-before-you-write-anything-graded).

## Rules

> [!IMPORTANT]
> - **Never edit `Lab.Checks`** — it's how you know you're done, and next week it's how I know too.
> - Don't rename `Broadcast`, or its methods. The checks find them by name.
> - Don't change `Program.cs` until all five checks are green. Tasks 2, 4 and 5 each replace it with your instructor's copy.
> - Don't write in `Playlist.cs`. It's your instructor's.

## 🆘 Stuck?

- **`error CS1002: ; expected`** — a missing semicolon, and about half the time it's on the line *above* the one named.
- **`error CS0161: not all code paths return a value`** — a method that promises a `string` has a route through it that returns nothing. Usually a `return` inside an `if` with nothing after it.
- **`error CS0029: Cannot implicitly convert type 'string' to 'int'`** — the type in front of the method name and the thing you're returning don't match.
- **The sign-on prints `{djName}` literally** — missing `$` before the opening quote.
- **Check 2 passes for Marisol but the message mentions Ford** — the name is typed into the text instead of coming from the parameter. A method has to work for every value it's handed.
- **Check 4 says you returned 5** — [whole ÷ whole = whole](../lecture-notes.md#whole-numbers-and-real-numbers). Put `.0` on one side.
- **Check 5 is never true** — you have `&&` where you need `||`.
- **The copy line says `No such file or directory`, or that it cannot find the path** — the file isn't in your starters clone yet. Run the `git -C ../dotnet-db-starters pull` line again; in class, your instructor may still be pushing.
- **`error CS0103: The name 'Playlist' does not exist in the current context`** — you have the finished `Program.cs` without the file it calls. Run the `Playlist.cs` copy line under [Task 2](#task-2-in-full), then build again.
- **The desk doesn't show your instructor's new lines** — the copy landed but the old build is still running. `dotnet build week-01/Lab --no-incremental`, then run it again.
- **`MSB1003: Specify which project or solution file to use`** — the command ran without its week in front. From the top it is always `dotnet test week-01/Lab.Checks` — week first, then the project.
- **`dotnet test` says it can't find `Lab.Checks`** — same cause, same fix.
- The [troubleshooting appendix](../lecture-notes.md#appendix-troubleshooting) covers the rest.

## 🚀 Done early?

None of these are checked.

**After Task 5:**

- ⭐ **See why your methods go in `Broadcast.cs`.** This is the one to do first.
  1. Cut the whole `HoursOnAir` method out of `Broadcast.cs`.
  2. Paste it at the very bottom of `Program.cs`, and delete the word `public` from it. C# doesn't allow `public` there.
  3. In `Program.cs`, change `Broadcast.HoursOnAir(330)` to `HoursOnAir(330)`. Save both files.
  4. Run the desk. It still says `5.5 hours on air so far tonight.`
  5. Run the checks. They don't even build: `error CS0117: 'Broadcast' does not contain a definition for 'HoursOnAir'`. The method works, but the checks can't reach it inside `Program.cs`.
  6. Undo all of it in both files (<kbd>⌘Z</kbd> / <kbd>Ctrl+Z</kbd>), save, and run the checks again. You should be back to **5 / 5**.
- **Print the sunrise countdown as hours and minutes**, like `3 hours and 45 minutes until sunrise.` `225 / 60` gives you the hours, and `225 % 60` gives you the minutes left over. This time, dropping the remainder is what you want.

**Any time after Task 3:**

- **Write a second greeting.** Add a new method to `Broadcast.cs` called `LateSignOn`, which takes the DJ's name and the hour, and says something different before 3 AM. Leave `SignOn` as it is, because check 2 calls it with only a name. To see yours, call it from `Program.cs`. If you still have Task 4 or 5 to do, their copy step replaces `Program.cs`, so you'd have to add that call again.
