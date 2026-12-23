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

The Owl runs midnight to 6:00 AM. Given the time as an hour and a minute, return how many minutes are left until sunrise.

```
2:15 AM  →  225
0:00     →  360
5:59     →  1
```

Two steps: turn the time you were given into **minutes past midnight**, then subtract that from **360**, which is what 6:00 AM is worth.

> [!TIP]
> If your answer is off by a multiple of 59, that's the order of operations — the hour has to be multiplied by 60 *before* the minutes are added. Brackets make it obvious: `(hour * 60) + minute`.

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

Now run the desk and read that line:

```bash
dotnet run --project week-01/Lab
```

`0 minutes until sunrise` has become **`225 minutes until sunrise`**. Second lie, gone.

Then let the checks agree with you:

```bash
dotnet test week-01/Lab.Checks
```

**3 / 5.**

> [!NOTE]
> **In class, stop here.** Task 4 comes after the next part of the demo. Finished early? Try the sunrise item under [🚀 Done early?](#-done-early), or help the person next to you. Working at home? Carry straight on.

### Task 4 in full

**Check:** `Check4_TheHoursIncludeThePartHours`

**First, bring in your instructor's code.** Pull the starters clone, then copy the file in:

```bash
git -C ../dotnet-db-starters pull
```

```bash
cp ../dotnet-db-starters/demo/week-01/Program.cs week-01/Lab/
```

Then rebuild, so the desk picks the new code up:

```bash
dotnet build week-01/Lab --no-incremental
```

Your desk now prints `That's 5.375 minutes a song.` That's the line your instructor just fixed. **Now the same mistake is waiting in your own method.**

Given minutes already broadcast, return how many **hours** that is — including the part hours.

```
330 minutes  →  5.5
90 minutes   →  1.5
60 minutes   →  1
```

> [!CAUTION]
> **This is the one you watched break during the demo.** The obvious answer is wrong, it's wrong *silently*, and there is no error and no warning of any kind:
>
> ```csharp
> return minutes / 60;      // 330 minutes -> 5.   Not 5.5.
> ```
>
> Both sides are whole numbers, so C# does whole-number division and drops the remainder — **before** the answer ever becomes a `double`. [The full explanation is in the notes](../lecture-notes.md#whole-numbers-and-real-numbers), and the fix is one character:
>
> ```csharp
> return minutes / 60.0;
> ```

The remainder is gone before the `double` ever gets involved — silently, every time. It's the most common silent wrong answer in early C#, which is why it's a whole check.

> [!TIP]
> **Stuck? Write what you can, then run the checks and *read* check 4.** It doesn't just say you're wrong — it names the call it made, what came back, and the one character that makes the difference. **It says something different depending on how far you've got**, so run it again after each change.

Run the desk:

```bash
dotnet run --project week-01/Lab
```

**`5.5 hours on air so far tonight`** — with `minutes / 60` it would say `5`, and nothing would warn you it was wrong.

The checks are what notice:

```bash
dotnet test week-01/Lab.Checks
```

**4 / 5.**

> [!NOTE]
> **In class, stop here.** Task 5 comes after the next part of the demo. Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_TheOwlKnowsWhenItsLate`

**First, bring in your instructor's code.** Pull the starters clone, then copy two files in:

```bash
git -C ../dotnet-db-starters pull
```

```bash
cp ../dotnet-db-starters/demo/week-01/Program.cs week-01/Lab/
```

```bash
cp ../dotnet-db-starters/demo/week-01/Playlist.cs week-01/Lab/
```

Then rebuild, so the desk picks the new code up:

```bash
dotnet build week-01/Lab --no-incremental
```

`Playlist.cs` is new: it's the class your instructor just moved the minutes-a-song rule into, and `Program.cs` now calls it. (Working at home, you copied both at Task 2. Copying them again changes nothing.) **Open `week-01/Lab/Playlist.cs` and read `FillsTheHour`** — it answers a yes or no question and hands back a `bool`, which is what your Task 5 method does too.

The overnight block runs **22:00 through 05:59**. Return `true` when the hour you're given (0–23) is inside it.

```
22, 23, 0, 1, 3, 5   →  true
6, 9, 12, 17, 21     →  false
```

The block **wraps past midnight**, which makes this more interesting than it looks — an hour counts if it's late enough **or** early enough. The syntax you need: **`>=`** is *at least*, **`<`** is *less than*, and **`||`** is *or* — true when either side is true.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
return hour >= 22 || hour < 6;
```

</details>

Check the two boundaries when you're done: **6 is not overnight, and 22 is.** Off-by-one at a boundary is the way this one usually fails.

One last run — and this time read the whole thing top to bottom:

```bash
dotnet run --project week-01/Lab
```

`Overnight block: True`, the DJ greeted by name, `225 minutes until sunrise`, `5.5 hours on air`. **Every line that lied when you started now tells the truth, and you made each one true.** The music lines under them are your instructor's. The Owl is on the air. 🦉

Now make it official:

```bash
dotnet test week-01/Lab.Checks
```

**5 / 5.**

> [!NOTE]
> **In class, stop here** — or, if there's time left in the block, start on [🚀 Done early?](#-done-early). The first item is the one to do. **Your work isn't saved anywhere but this machine yet.** The last part of tonight puts it on GitHub.

## Rules

> [!IMPORTANT]
> - **Never edit `Lab.Checks`** — it's how you know you're done, and next week it's how I know too.
> - Don't rename `Broadcast`, or its methods. The checks find them by name.
> - `Program.cs` is fine as it is. If you want to play with it, finish the checks first — the copy at the start of Tasks 2, 4 and 5 replaces it.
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

You will be. These are real, and the first one is the most useful thing you can do tonight.

- ⭐ **Prove the split to yourself.** Cut `HoursOnAir` out of `Broadcast.cs`, paste it at the bottom of `Program.cs`, mark it `public static`, and run the checks. Watch check 4 stop being able to find it *at all* — `public` doesn't help, and neither does anything else. Then put it back. That's five minutes and it's the idea the whole course rests on.
- **Break check 4 the silent way.** Change `60.0` back to `60`, run, and read the failure message — not the number, the message. It's telling you the same thing the minutes-a-song line told you in the demo, and it's the shape of every failure message you'll get this term.
- **Make the sign-on know what time it is.** Feed `SignOn` an hour as well as a name, and have it say something different before 3 AM than after.
- **Print the sunrise countdown as hours and minutes** instead of a lump of minutes. `/` and `%` together will do it. ⚠️ Watch the `/` — you now know exactly what it does to whole numbers.
- **Add a method of your own** — `Broadcast.NextTrackIn(int minutes)`, or a station ident that changes with the hour. Nothing checks it. That's rather the point.
