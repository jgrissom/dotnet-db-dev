# Week 3 Lab — The Night's Log 📻

It's 2 AM at **KDXR 88.1, "The Owl."** Last week you made the desk survive its callers. At the end of your shift it could tell you how many calls you took, and nothing about any of them.

Tonight the desk remembers. It keeps every call in a list, and it counts who calls the most.

**"The desk" is the program you work on in these labs.** It's what the DJ runs in the terminal during a shift. When a step says *run the desk*, it means run that program.

**In class this lab comes in four blocks**, one after each part of the demo. Each block ends at a note that says *In class, stop here*. **In-class target: all five green, and then lose the whole night on purpose.** Working at home? Ignore the stop notes and carry straight on.

> [!NOTE]
> **Missed week 2, or didn't finish the lab?** You're not behind. Tonight's folder comes with `CallerLine.cs` **already finished**, and all of tonight's work is in a new file.

## The tasks

**Run the checks after every task, before you start the next one.** Each task turns exactly one more check green, so the number tells you where you are.

**Commit every time a check goes green.** It's three clicks in the Source Control view, and each task gives you the message to paste. Nobody collects this lab. It's practice for the homework, where your commits are graded.

| # | Check | What to do |
|---|-------|------------|
| 1 | `TheDeskStillAnswers` | Copy the week in, take three calls, and see what the desk can't tell you. Nothing to write. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `TheNightIsKept` | [Keep every call in a list](../lecture-notes.md#listt--the-collection-that-grows). **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `TheDeskKnowsItsRegulars` | Count the callers, and [answer for somebody who never called](../lecture-notes.md#reading-a-key-that-isnt-there-is-a-crash). **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `TheDeskKnowsWhoWontStop` | [Go through the dictionary](../lecture-notes.md#walking-a-dictionary) and find who called the most. **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `TheShiftAddsUp` | The line the desk signs off with. Then lose the night. **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

**Check:** `Check1_TheDeskStillAnswers`

Nothing to write in this one. You copy the week in, commit it, take three calls, and look at what the desk doesn't know.

**1. Check that you have both folders.** `dotnet-db-coursework` is open in VS Code, and `dotnet-db-starters` sits next to it on your machine. Missing one? [Make the coursework folder](../../week-01/setup-guide.md#then-make-the-folder-that-repo-will-hold), or [clone the starters](../../week-01/setup-guide.md#then-clone-the-starters), then come back.

**2. Get this week from the starters repo.** `` Ctrl+` `` opens the terminal at the top of your repo, which is where every command runs.

```bash
git -C ../dotnet-db-starters pull
```

**3. Copy this week in — one command, from the same terminal:**

```bash
cp -r ../dotnet-db-starters/week-03 .
```

The `.` on the end means **right here** — the top of your repo. Same line on Mac and Windows.

> [!CAUTION]
> **Run it once.** If a `week-03` folder is already there, this replaces what's inside it — **your own work included, without asking**.

<details>
<summary><b>Command didn't work, or you need a do-over?</b> Your file manager does the same job — and it asks first.</summary>

1. Open `dotnet-db-starters`. It holds nothing but week folders — find **`week-03`**.
2. **Copy** it (⌘C / Ctrl+C) — **not a drag**, which *moves* it out of the clone.
3. Open `dotnet-db-coursework` → **Paste**.

</details>

It appears in your VS Code Explorer immediately:

```
dotnet-db-coursework/      ← your VS Code window, all semester
├─ week-01/
├─ week-02/
└─ week-03/                ← the folder you just copied in
   ├─ Lab/                 ← the desk — tonight's work happens in here
   ├─ Lab.Checks/          ← the lab's checks — read-only, never edit
   ├─ Homework/            ← your station — the homework builds this
   └─ Homework.Checks/     ← the homework's checks — read-only, never edit
```

**4. Save it with the buttons, before you change anything.** Open the Source Control view. Then:

- Hold the mouse over the word **Changes** and click the **+**. That stages every file.
- Click in the message box and paste this:

  ```text
  week 3: starter
  ```

- Click **✓ Commit**, then **Sync Changes**.

> [!NOTE]
> **The view is empty, or Sync has nowhere to go?** Your repository from week 1's homework isn't set up — [its Part 2](../../week-01/homework.md#part-2--put-it-under-git-before-you-write-anything-graded) does that. **The buttons are the same commands you already know**, so the terminal does the same job whenever they misbehave:
>
> ```bash
> git add .
> git commit -m "week 3: starter"
> ```
>
> ```bash
> git push
> ```

**5. Run the desk.** The first run waits a few seconds, because it downloads the package that draws the tables. That happens once.

```bash
dotnet run --project week-03/Lab
```

Type your name when it asks `DJ on duty:`. Then take these three calls:

| At *Who's calling?* | At *What do they want to hear?* |
|---|---|
| `Dorothy` | `something with strings` |
| `Bex` | `that one again` |
| `Dorothy` | `the slow one` |

At the next *Who's calling?* type `q`. The desk ends your shift with this:

```
── the night so far ─────────────────────────────────────
╭───┬────────┬────────╮
│ # │ CALLER │ ON AIR │
╰───┴────────┴────────╯
╭─────┬───────╮
│ WHO │ CALLS │
╰─────┴───────╯
most calls tonight: 

KDXR - 
Keep it quiet out there.
```

The line at the top stretches to fit your terminal, so yours may be longer.

**You took three calls, and both tables are empty.** The desk has nowhere to keep a call. The two blanks, after `most calls tonight:` and after `KDXR -`, come from methods you haven't written yet.

**6. Run the checks:**

```bash
dotnet test week-03/Lab.Checks
```

**1 / 5.** Check 1 is the first two weeks, which came in finished. The other four are tonight.

**That's all of Task 1. Don't write any code yet.** This table is for reference: it shows which files the later tasks use.

| File | When you use it |
|---|---|
| `week-03/Lab/RequestLog.cs` | **Tasks 2 to 5.** One method per task, and this is the only file you write in |
| `week-03/Lab/Call.cs` | **Never edit it.** One call: who called, and the line the DJ read on air |
| `week-03/Lab/CallerLine.cs` | **Never edit it.** It's last week's lab, finished. Tasks 2 and 3 call its methods |
| `week-03/Lab/Broadcast.cs` | **Never edit it.** It's week 1's lab, finished |
| `week-03/Lab/Program.cs` | **Never edit it.** It's what a person sees. Your instructor changes it during the demo, and Tasks 2 and 3 each start by copying in the new version |
| `Spin.cs`, `MusicLog.cs`, `RecordShelf.cs` | **Never edit them.** They're your instructor's, and you don't have them yet. Tasks 2 and 3 have you copy them in |
| `week-03/Lab.Checks/` | **Never edit it.** You run it at the end of every task |
| `week-03/Homework/`, `Homework.Checks/` | **Not tonight's lab.** They're where the homework starts |

> [!CAUTION]
> **Every command names its week.** It's `dotnet test week-03/Lab.Checks` and `dotnet run --project week-03/Lab`, with the week in front. Forget the week and you'll get `MSB1003`. Add the week and go again.

> [!NOTE]
> **In class, stop here.** Task 2 comes after the next part of the demo. Finished early? Open `week-03/Lab/RequestLog.cs` and read the two lines that declare `Tonight` and `Regulars`. Working at home? Carry straight on.

### Task 2 in full

**Check:** `Check2_TheNightIsKept`

This task has two parts. First you copy in the files your instructor just finished. Then you write `Log`.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-03/Program.cs week-03/Lab/
```

> [!CAUTION]
> **This replaces your `Program.cs`.** That's fine, because you haven't changed it. If you ever do change it, a later copy erases your changes without asking.

**3. Copy the two new files next to it, `Spin.cs` first:**

```bash
cp ../dotnet-db-starters/demo/week-03/Spin.cs week-03/Lab/
```

```bash
cp ../dotnet-db-starters/demo/week-03/MusicLog.cs week-03/Lab/
```

**4. Only if you're working at home, copy one more file.** In class this file doesn't exist yet, so skip this step.

```bash
cp ../dotnet-db-starters/demo/week-03/RecordShelf.cs week-03/Lab/
```

**5. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-03/Lab --no-incremental
```

**6. Open `week-03/Lab/MusicLog.cs` and read the method `Play`.** It makes one record, puts it on the end of a list, and hands back a line of text. Your method for this task has the same three steps. Don't change this file.

#### Part 2: write `Log`

**7. Open `week-03/Lab/RequestLog.cs`.** Near the top, the list is already there for you:

```csharp
    public static List<Call> Tonight = new List<Call>();
```

It's a list of `Call` objects, and it starts empty. [The type in the angle brackets says what the list holds.](../lecture-notes.md#what-the-angle-brackets-are-for) A `Call` holds a caller's name and the line the DJ read on air.

**8. Find `Log`.** It's the method under the comment `TODO — Task 2`. It's given `caller` and `request`, exactly as the DJ typed them.

**9. Replace the `return "";` inside `Log`.** There are more of them lower down, in `TheRegular` and `SignOff`. Leave those alone. Your code needs four lines, in this order:

- Make a `string` called `name`, and set it to `CallerLine.CallerName(caller)`. That's last week's method, and it cleans up the name.
- Make a `string` called `onAir`, and set it to `CallerLine.TakeRequest(caller, request)`. That's the line the DJ reads.
- Put a new call on the end of the list. Adding to a list is `Tonight.Add( ... )`, and making a call is `new Call(name, onAir)`.
- Return `onAir`.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static string Log(string? caller, string? request)
{
    string name = CallerLine.CallerName(caller);
    string onAir = CallerLine.TakeRequest(caller, request);

    Tonight.Add(new Call(name, onAir));

    return onAir;
}
```

</details>

[The notes explain why the line is built once and used twice](../lecture-notes.md#build-it-once-keep-it-hand-it-back).

**10. Save the file, then run the desk:**

```bash
dotnet run --project week-03/Lab
```

Type your name, take the same three calls, then `q`:

| At *Who's calling?* | At *What do they want to hear?* | You should see |
|---|---|---|
| `Dorothy` | `something with strings` | `On air: For Dorothy: something with strings.` |
| `Bex` | `that one again` | `On air: For Bex: that one again.` |
| `Dorothy` | `the slow one` | `On air: For Dorothy: the slow one.` |

At the end of the shift, your instructor's music log prints first. **Your first table is under it, and it has rows in it:**

```
╭───┬─────────┬──────────────────────────────────────╮
│ # │ CALLER  │ ON AIR                               │
├───┼─────────┼──────────────────────────────────────┤
│ 1 │ Dorothy │ For Dorothy: something with strings. │
│ 2 │ Bex     │ For Bex: that one again.             │
│ 3 │ Dorothy │ For Dorothy: the slow one.           │
╰───┴─────────┴──────────────────────────────────────╯
```

**11. Run the checks:**

```bash
dotnet test week-03/Lab.Checks
```

**2 / 5.** Checks 1 and 2 are green.

**12. Commit it**, with the same three clicks as in Task 1:

```text
week 3 lab: the desk keeps the night
```

> [!NOTE]
> **In class, stop here.** Task 3 comes after the next two parts of the demo. Finished early? At *Who's calling?* type `p` and play a record of your own. Working at home? Carry straight on.

### Task 3 in full

**Check:** `Check3_TheDeskKnowsItsRegulars`

Some people call every night. This task counts how many times each person has called. You copy in your instructor's new files, then you go back into `Log`, and then you write `TimesCalled`.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-03/Program.cs week-03/Lab/
```

**3. Copy the new file, `RecordShelf.cs`, next to it:**

```bash
cp ../dotnet-db-starters/demo/week-03/RecordShelf.cs week-03/Lab/
```

(Working at home, you copied both at Task 2. Copying them again changes nothing.)

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-03/Lab --no-incremental
```

**5. Open `week-03/Lab/RecordShelf.cs` and read the method `Find`.** It looks for a title in a dictionary. If the title isn't there, it has an answer ready and doesn't crash. Your `TimesCalled` works the same way.

#### Part 2: count the caller in `Log`

**6. Open `week-03/Lab/RequestLog.cs` and look at the second collection near the top:**

```csharp
    public static Dictionary<string, int> Regulars = new Dictionary<string, int>();
```

The key is a caller's name. The value is how many times that person has called tonight. [The notes show how a dictionary works.](../lecture-notes.md#dictionarykv--finding-things-by-name)

**7. In `Log`, add an `if` and an `else` between the `Tonight.Add` line and the `return`.** There are two cases:

- **They have called before.** The question is `Regulars.ContainsKey(name)`. If it's true, their number goes up by one: `Regulars[name] = Regulars[name] + 1;`
- **This is their first call.** In the `else`, store a 1 for them: `Regulars[name] = 1;` There's no entry under that name yet, and this line creates it.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

This goes inside `Log`, just above `return onAir;`.

```csharp
    if (Regulars.ContainsKey(name))
    {
        Regulars[name] = Regulars[name] + 1;
    }
    else
    {
        Regulars[name] = 1;
    }
```

</details>

#### Part 3: write `TimesCalled`

**8. Find `TimesCalled`.** It's under the comment `TODO — Task 3`. It's given `caller`, and it hands back how many times that person has called.

**9. Replace the `return 0;` inside it.** Your code needs three steps:

- Clean the name first, the same way `Log` does: `string name = CallerLine.CallerName(caller);`
- Ask the dictionary for the number: `Regulars.TryGetValue(name, out int calls)`. It goes inside an `if`. When it's true, the number is in `calls`, so return `calls`.
- Under the `if`, return `0`. Somebody who has never called has called zero times.

⚠️ **Don't write `return Regulars[name];`.** It works for Dorothy, and it crashes for anybody who hasn't called yet.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static int TimesCalled(string? caller)
{
    string name = CallerLine.CallerName(caller);

    if (Regulars.TryGetValue(name, out int calls))
    {
        return calls;
    }
    return 0;
}
```

</details>

[The notes explain why reading a missing name crashes](../lecture-notes.md#reading-a-key-that-isnt-there-is-a-crash).

**10. Save the file, then run the desk:**

```bash
dotnet run --project week-03/Lab
```

Type your name and take the same three calls: `Dorothy`, `Bex`, `Dorothy`. **On Dorothy's second call, the desk notices:**

```
  that's call number 2 tonight from Dorothy.
```

Type `q`. **The second table has filled in:**

```
╭─────────┬───────╮
│ WHO     │ CALLS │
├─────────┼───────┤
│ Dorothy │ 2     │
│ Bex     │ 1     │
╰─────────┴───────╯
```

**Compare your two tables.** The first one has three rows, and the second has two. There were three calls, and they came from two people. The list keeps every call. The dictionary keeps one entry for each person. [Here they are side by side.](../lecture-notes.md#list-or-dictionary)

**11. Run the checks:**

```bash
dotnet test week-03/Lab.Checks
```

**3 / 5.** Checks 1, 2 and 3 are green.

**12. Commit it:**

```text
week 3 lab: the desk knows its regulars
```

### Task 4 in full

**Check:** `Check4_TheDeskKnowsWhoWontStop`

Who called the most tonight? A dictionary can't answer that by name. You have to look at every entry and remember the highest one you've seen.

**1. Open `week-03/Lab/RecordShelf.cs` and read the method `CountOn`.** It makes a variable before the loop, changes it inside the loop, and returns it after the loop. Your method has the same three parts.

**2. In `week-03/Lab/RequestLog.cs`, find `TheRegular`.** It's under the comment `TODO — Task 4`.

**3. Replace the `return "";` inside it with these steps:**

- **Before the loop, make two variables.** A `string` called `best`, set to exactly `nobody yet`. An `int` called `most`, set to `0`.
- **Go through the dictionary:** `foreach (KeyValuePair<string, int> entry in Regulars)`. In each entry, `entry.Key` is the name and `entry.Value` is the number of calls.
- **Inside the loop, compare.** If `entry.Value` is higher than `most`, set `most` to `entry.Value` and `best` to `entry.Key`.
- **After the loop, return `best`.**

**Why `nobody yet`?** If nobody has called, the dictionary is empty and the loop never runs. Then the method returns whatever `best` was set to at the start.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static string TheRegular()
{
    string best = "nobody yet";
    int most = 0;

    foreach (KeyValuePair<string, int> entry in Regulars)
    {
        if (entry.Value > most)
        {
            most = entry.Value;
            best = entry.Key;
        }
    }

    return best;
}
```

</details>

**4. Save the file, then run the desk.** Take the same three calls: `Dorothy`, `Bex`, `Dorothy`. Then `q`:

```bash
dotnet run --project week-03/Lab
```

The line under your tables has an answer now:

```
most calls tonight: Dorothy
```

**5. Run the checks:**

```bash
dotnet test week-03/Lab.Checks
```

**4 / 5.** Only check 5 is still red. If check 4 is red, read its message. It shows what it asked your method and what came back.

**6. Commit it:**

```text
week 3 lab: the desk knows who won't stop
```

> [!NOTE]
> **In class, stop here.** Task 5 comes after the next part of the demo. Finished early? Try **count the requests** under [🚀 Done early?](#-done-early). Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_TheShiftAddsUp`

This is the last one, and there's nothing to copy in. You write the line the desk signs off with, and then you lose the night.

**1. In `week-03/Lab/RequestLog.cs`, find `SignOff`.** It's the last method in the file, under the comment `TODO — Task 5`.

**2. Replace the `return "";` inside it.** There are two cases:

- **Nobody called.** If `Tonight.Count` is `0`, return exactly `Nobody called. Not one person.`
- **Somebody did.** Return one sentence with three facts in it. With tonight's three calls, it could read like this:

  ```
  3 calls from 2 people. Dorothy would not stop.
  ```

  The wording is yours. The check looks for the three facts, and each one is already there to ask for:
  - how many calls: `Tonight.Count`
  - how many different people: `Regulars.Count`
  - who called the most: `TheRegular()`. You wrote it in Task 4, so call it

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static string SignOff()
{
    if (Tonight.Count == 0)
    {
        return "Nobody called. Not one person.";
    }

    return $"{Tonight.Count} calls from {Regulars.Count} people. {TheRegular()} would not stop.";
}
```

</details>

**3. Save the file, then run the desk:**

```bash
dotnet run --project week-03/Lab
```

Take `Dorothy`, `Bex`, `Dorothy` once more, then `q`. Your sentence is after `KDXR -`:

```
most calls tonight: Dorothy

KDXR - 3 calls from 2 people. Dorothy would not stop.
Keep it quiet out there.
```

**4. Run the checks:**

```bash
dotnet test week-03/Lab.Checks
```

**5 / 5.**

**5. Commit it:**

```text
week 3 lab: the shift adds up
```

**6. Now work a real shift.** Run the desk again and take four or five calls. Repeat a caller, leave a name blank, play a record with `p`. Then `q`, and read your whole night back:

```bash
dotnet run --project week-03/Lab
```

**7. Run it one more time, and type `q` before anybody calls:**

```bash
dotnet run --project week-03/Lab
```

```
╭───┬────────┬────────╮
│ # │ CALLER │ ON AIR │
╰───┴────────┴────────╯
╭─────┬───────╮
│ WHO │ CALLS │
╰─────┴───────╯
most calls tonight: nobody yet

KDXR - Nobody called. Not one person.
```

**Nothing is broken, and you did nothing wrong.** Every call from the last shift is gone. They were only in the program's memory, and a program's memory lasts until the program ends.

**Look at the music log above your tables.** Three records are in it, every time you run the desk. Those three are lines of code in `Program.cs`, and that code runs again at every start. Your callers were typed in, so no line of code brings them back.

Nothing in this week fixes that. [The notes have the whole explanation](../lecture-notes.md#and-then-its-gone). In **week 8** your list gets a file, and it's still there the next day. In **week 10** it goes into a database. Until then, it's fine to be annoyed.

> [!NOTE]
> **That's the lab.** In class, use the rest of the block to start [the homework](../homework.md). Its Part 1 is what you just finished, and its Part 2 uses the same tools on your own station. Your lab commits don't count toward the homework. [It asks for its own three](../homework.md#part-3--repo-hygiene-graded).

## Rules

> [!IMPORTANT]
> - **Never edit `Lab.Checks`** — it's how you know you're done.
> - **Don't touch `Broadcast.cs`, `CallerLine.cs` or `Call.cs`.** They came in finished, and check 1 goes red if the first two change.
> - Don't rename `RequestLog`, its methods, or the two collections, `Tonight` and `Regulars`. The checks find them by name.
> - Don't change `Program.cs` until all five checks are green. Tasks 2 and 3 each replace it with your instructor's copy.
> - Don't write in `Spin.cs`, `MusicLog.cs` or `RecordShelf.cs`. They're your instructor's.
> - **Two pieces of text are checked exactly:** `nobody yet` and `Nobody called. Not one person.` Copy them from this page.

## 🆘 Stuck?

- **The first run fails with `NU1101`, or a network error** — the computer couldn't reach the internet to download Spectre.Console. It downloads as soon as you're online. In class, work with a neighbor until then.
- **`error CS0246: The type or namespace name 'Spectre' could not be found`** — the download didn't finish. Run the command again.
- **`KeyNotFoundException`** — you *read* a name that isn't in the dictionary. [Use `TryGetValue`.](../lecture-notes.md#reading-a-key-that-isnt-there-is-a-crash) Storing with `Regulars[name] = 1` is fine.
- **Check 3 says the count is 1 when it should be 3** — the `else` runs every time. Check that the question is `Regulars.ContainsKey(name)`, and that the first branch adds one to the old number.
- **Check 3 says `"  Dorothy  "` has a different count** — `TimesCalled` didn't clean the name. Start it with `CallerLine.CallerName(caller)`.
- **Check 4 gets `nobody yet` when people have called** — `best` never changes. Both variables are made **before** the `foreach`, and both change inside the `if`.
- **Check 4 gets the wrong person** — `most` isn't being updated, or there's a `return` inside the loop. The method has to see everybody before it answers.
- **Check 5 says `⏸ BLOCKED`** — that isn't a failure. `SignOff` uses `TheRegular`, so finish Task 4 first.
- **`error CS0103: The name 'MusicLog' does not exist in the current context`** (or `RecordShelf`) — you have the new `Program.cs` without the file it calls. Run that file's copy line under [Task 2](#task-2-in-full) or [Task 3](#task-3-in-full), then build again.
- **The copy line says `No such file or directory`, or that it cannot find the path** — the file isn't in your starters clone yet. Run the `git -C ../dotnet-db-starters pull` line again; in class, your instructor may still be pushing.
- **The desk doesn't show your instructor's changes** — the copy landed but the old build is still running. `dotnet build week-03/Lab --no-incremental`, then run it again.
- **`MSB1003: Specify which project or solution file to use`** — the command ran without its week in front. It's always `dotnet test week-03/Lab.Checks`.
- **Everything you typed is gone when you run it again** — that's the end of Task 5. Nothing is broken.
- The [troubleshooting appendix](../lecture-notes.md#appendix-troubleshooting) covers the rest.

## 🚀 Done early?

None of these are checked.

**After Task 5:**

- ⭐ **Redraw the desk.** `Program.cs` is yours to change once all five checks are green. The owl at the top is three `const string` lines. Change the bird, the colors, or the borders: `TableBorder.Heavy`, `TableBorder.Double`, `BoxBorder.Double`. No check looks at what your program prints. ⚠️ Keep the drawing in a `const string`. Typed straight into a `$"..."`, C# reads `{o,o}` as a variable called `o`, and the project stops building.
- **Print the busiest caller first.** The second table shows people in the order they first called. Go through the dictionary once for the highest count, and print that person at the top.
- **Let the DJ ask about somebody.** Your instructor's `f` key finds a record. Add a `w` key beside it that asks for a name and prints `RequestLog.TimesCalled(name)`.

**Any time after Task 4:**

- ⭐ **Count the requests.** Add a second dictionary to `RequestLog`, `Dictionary<string, int> Songs`, and count what people asked for as well as who asked. Then write `MostRequested()`. It's `TheRegular` on a different dictionary. In week 9 a loop like that becomes one line.
- **Give Teodoro his line.** He calls every week, and asks for the same song for the same name: *for Junie, again*. Take his call.
