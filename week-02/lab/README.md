# Week 2 Lab — The Caller Line 📻

It's 2:04 AM at **KDXR 88.1, "The Owl."** The desk you finished last week is running, and then the phone lights up. Everything a caller says gets typed in by a tired human, and the day shift's code believes every word of it.

**"The desk" is the program you work on in these labs.** It's what the DJ runs in the terminal during a shift. When a step says *run the desk*, it means run that program.

**In class this lab comes in four blocks**, one after each part of the demo. Each block ends at a note that says *In class, stop here*. **In-class target: all five green, and a desk you can't crash.** Working at home? Ignore the stop notes and carry straight on.

> [!NOTE]
> **Missed week 1, or didn't finish the lab?** You're not behind. Tonight's folder comes with `Broadcast.cs` **already finished**, and all of tonight's work is in a different file.

## The tasks

**Run the checks after every task, before you start the next one.** Each task turns exactly one more check green, so the number tells you where you are.

**Commit every time a check goes green.** It's three clicks in the Source Control view, and each task gives you the message to paste. Nobody collects this lab. It's practice for the homework, where your commits are graded.

| # | Check | What to do |
|---|-------|------------|
| 1 | `TheDeskSurvivedTheWeek` | Copy the week in, take some calls, and crash the desk by typing. Nothing to write. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `TheLineCanBeDead` | A name for every caller, even [the ones who give none](../lecture-notes.md#readline-and-null). **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `TheMarkerHasToBeReal` | Is what the DJ typed [really a mile marker](../lecture-notes.md#parse-believes-tryparse-asks)? **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `RayCanSayAnything` | Fix the method that crashed in Task 1. ⚠️ It ships **already wrong**. **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `EveryCallGetsAnAnswer` | The line the DJ reads on air, built from your own method. **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

**Check:** `Check1_TheDeskSurvivedTheWeek`

Nothing to write in this one. You copy the desk in, save it, take some calls, and crash it.

**1. Check that you have both folders.** `dotnet-db-coursework` is open in VS Code, and `dotnet-db-starters` sits next to it on your machine. Missing one? [Make the coursework folder](../../week-01/setup-guide.md#then-make-the-folder-that-repo-will-hold), or [clone the starters](../../week-01/setup-guide.md#then-clone-the-starters), then come back.

**2. Get this week from the starters repo.** `` Ctrl+` `` opens the terminal at the top of your repo, which is where every command runs.

```bash
git -C ../dotnet-db-starters pull
```

**3. Copy this week in — one command, from the same terminal:**

```bash
cp -r ../dotnet-db-starters/week-02 .
```

The `.` on the end means **right here** — the top of your repo. Same line on Mac and Windows.

> [!CAUTION]
> **Run it once.** If a `week-02` folder is already there, this replaces what's inside it — **your own work included, without asking**.

<details>
<summary><b>Command didn't work, or you need a do-over?</b> Your file manager does the same job — and it asks first.</summary>

1. Open `dotnet-db-starters`. It holds nothing but week folders — find **`week-02`**.
2. **Copy** it (⌘C / Ctrl+C) — **not a drag**, which *moves* it out of the clone.
3. Open `dotnet-db-coursework` → **Paste**.

</details>

It appears in your VS Code Explorer immediately. That one folder is the whole week:

```
dotnet-db-coursework/      ← your VS Code window, all semester
├─ week-01/                ← last week, untouched
└─ week-02/                ← the folder you just copied in
   ├─ Lab/                 ← the desk — tonight's work happens in here
   ├─ Lab.Checks/          ← the lab's checks — read-only, never edit
   ├─ Homework/            ← your station — the homework builds this
   └─ Homework.Checks/     ← the homework's checks — read-only, never edit
```

**4. Save it with the buttons, before you change anything.** Open the Source Control view. Then:

- Hold the mouse over the word **Changes** and click the **+**. That stages every file.
- Click in the message box and paste this:

  ```text
  week 2: starter
  ```

- Click **✓ Commit**, then **Sync Changes**.

Look through the list before you commit. There's no `bin/` and no `obj/` in it, because the `.gitignore` you wrote in week 1 covers this folder too.

> [!NOTE]
> **The view is empty, or Sync has nowhere to go?** Your repository from week 1's homework isn't set up — [its Part 2](../../week-01/homework.md#part-2--put-it-under-git-before-you-write-anything-graded) does that. **The buttons are the same commands you already know**, so the terminal does the same job whenever they misbehave:
>
> ```bash
> git add .
> git commit -m "week 2: starter"
> ```
>
> ```bash
> git push
> ```

**5. Run the desk and take two calls:**

```bash
dotnet run --project week-02/Lab
```

Type your name when it asks `DJ on duty:`. Then the phone lights up.

- **First call:** at *Who's calling?* type `Dorothy`. At *What do they want to hear?* type `something with strings`.
- **Second call:** at *Who's calling?* type `ray`. The desk asks where he is. Type `240`.

You should see these three lines among the questions:

```
  On the line: 
  On air: 
  Log: Ray at mile 240 - 160 to go on his stretch.
```

The first two are blank after the colon. Those lines come from methods you haven't written yet. Ray's line works, because the day shift already wrote that method.

**6. Now crash it.** The desk is still running and the phone is ringing. At *Who's calling?* type `ray` again. This time, answer the way Ray talks:

```
somewhere past the truck stop
```

💥 The whole desk stops:

```
Unhandled exception. System.FormatException: The input string 'somewhere past the truck stop' was not in a correct format.
```

**Read the message before you do anything else.** `FormatException` is the kind of crash. Then it quotes exactly what you typed. The lines under it say where: `CallerLine.WhereIsRay`, in `CallerLine.cs`, line 48.

**7. Open `week-02/Lab/CallerLine.cs` and find the line that crashed.** It appears once in the file. Don't change it yet:

```csharp
        int marker = int.Parse(typed ?? "");
```

**8. Run the checks:**

```bash
dotnet test week-02/Lab.Checks
```

**1 / 5.** Check 1 is last week's desk, which came in finished. The other four are tonight.

**That's all of Task 1. Don't write any code yet.** This table is for reference: it shows which files the later tasks use.

| File | When you use it |
|---|---|
| `week-02/Lab/CallerLine.cs` | **Tasks 2 to 5.** One method per task, and this is the only file you write in |
| `week-02/Lab/Broadcast.cs` | **Never edit it.** It's last week's desk, finished |
| `week-02/Lab/Program.cs` | **Never edit it.** It's what a person sees. Your instructor changes it during the demo, and Tasks 2, 3 and 5 each start by copying in the new version |
| `week-02/Lab/Weather.cs` | **Never edit it.** It's your instructor's, and you don't have it yet. Task 2 has you copy it in |
| `week-02/Lab.Checks/` | **Never edit it.** You run it at the end of every task |
| `week-02/Homework/`, `Homework.Checks/` | **Not tonight's lab.** They're where the homework starts |

> [!CAUTION]
> **Every command names its week.** It's `dotnet test week-02/Lab.Checks` and `dotnet run --project week-02/Lab`, with the week in front. Forget the week and you'll get `MSB1003`. Add the week and go again.

> [!NOTE]
> **In class, stop here.** Task 2 comes after the next part of the demo. Finished early? Crash the desk one more way: call in as `ray` and press <kbd>Enter</kbd> without typing anything. Working at home? Carry straight on.

### Task 2 in full

**Check:** `Check2_TheLineCanBeDead`

This task has two parts. First you copy in the files your instructor just finished. Then you write `CallerName`.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-02/Program.cs week-02/Lab/
```

> [!CAUTION]
> **This replaces your `Program.cs`.** That's fine, because you haven't changed it. If you ever do change it, a later copy erases your changes without asking.

**3. Copy the new file, `Weather.cs`, next to it:**

```bash
cp ../dotnet-db-starters/demo/week-02/Weather.cs week-02/Lab/
```

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-02/Lab --no-incremental
```

**5. Open `week-02/Lab/Weather.cs` and read the method `Sky`.** It handles an answer that is missing, empty, or only spaces, and gives all three the same reply. Your method for this task works the same way. Don't change this file.

#### Part 2: write `CallerName`

At the moment every caller comes up with no name: `On the line:` and then nothing. The method that gives a caller a name is `CallerName`, and right now it returns an empty string.

**6. Open `week-02/Lab/CallerLine.cs` and find `CallerName`.** It's the method under the comment `TODO — Task 2`. It's given `typed`, which is whatever the DJ typed. `typed` can be `null`, which means there was no answer at all.

**7. Replace the `return "";` inside that method.** There's another `return "";` lower down, in `TakeRequest`. Leave that one alone. Your code needs to do two things, in this order:

- If `typed` is null, empty or only spaces, return exactly `some night owl`. The question to ask is `string.IsNullOrWhiteSpace(typed)`.
- Otherwise, return the name without the spare spaces. That's `typed.Trim()`.

**The order matters.** `Trim()` on `null` is a crash, so check for a missing name first.

Your method should give these answers:

```
"  Bex  "   →  Bex
""          →  some night owl
"   "       →  some night owl
null        →  some night owl
```

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static string CallerName(string? typed)
{
    if (string.IsNullOrWhiteSpace(typed))
    {
        return "some night owl";
    }
    return typed.Trim();
}
```

</details>

[The notes explain what `null` is and why the order matters](../lecture-notes.md#readline-and-null).

**8. Save the file, then run the desk:**

```bash
dotnet run --project week-02/Lab
```

Type your name. The desk now asks `What's the sky doing?` before the phone rings. That's your instructor's question, so answer it however you like. (Working at home, it also asks for the temperature.) Then take two calls:

| At *Who's calling?* | At *What do they want to hear?* | You should see |
|---|---|---|
| **press Enter, type nothing** | anything | `On the line: some night owl` |
| `  Bex  ` — **type the spaces** | anything | `On the line: Bex` |

The `On air:` line is still blank. That line comes from `TakeRequest`, which is Task 5. Type `q` to end the shift.

**9. Run the checks:**

```bash
dotnet test week-02/Lab.Checks
```

**2 / 5.** Checks 1 and 2 are green.

**10. Commit it**, with the same three clicks as in Task 1:

```text
week 2 lab: every caller gets a name
```

> [!NOTE]
> **In class, stop here.** Task 3 comes after the next part of the demo. Finished early? Try **a method of your own** under [🚀 Done early?](#-done-early). Working at home? Carry straight on.

### Task 3 in full

**Check:** `Check3_TheMarkerHasToBeReal`

You copy in your instructor's new files, then you write a method that answers a yes or no question about what Ray said.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-02/Program.cs week-02/Lab/
```

**3. Copy your instructor's `Weather.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-02/Weather.cs week-02/Lab/
```

(Working at home, you copied both finished files at Task 2. Copying them again changes nothing.)

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-02/Lab --no-incremental
```

**5. Open `week-02/Lab/Weather.cs` and read the method `Temperature`.** Look at the line that starts with `if`. It asks whether the text is a number, and then whether the number makes sense. Your method asks the same two questions about a mile marker.

#### Part 2: write `IsOnTheStretch`

Ray drives the same stretch of interstate every night. It runs from **mile 1 to mile 400**.

**6. Open `week-02/Lab/CallerLine.cs` and find `IsOnTheStretch`.** It's the method under the comment `TODO — Task 3`. It's given `typed`, the answer the DJ typed when Ray said where he was.

**7. Replace the `return false;` inside that method.** Return `true` only if all three of these are true:

- the text is a whole number. That's `int.TryParse(typed, out int marker)`. When it's true, the number is in `marker`
- `marker` is at least 1
- `marker` is at most 400

Join them with `&&`, which means *and*. Put the `TryParse` first, because `marker` isn't filled in until it has run.

Your method should give these answers:

```
"240"        →  true
"  240  "    →  true
"0"          →  false
"9000"       →  false
"240.5"      →  false
"tumbleweed" →  false
null         →  false
```

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static bool IsOnTheStretch(string? typed)
{
    return int.TryParse(typed, out int marker) && marker >= 1 && marker <= 400;
}
```

</details>

[The notes show `TryParse` and explain what `out` does](../lecture-notes.md#parse-believes-tryparse-asks).

**8. Save the file, then run the checks.** There's no point running the desk this time. **Nothing calls `IsOnTheStretch` yet**, so the desk behaves exactly as it did before, and Ray can still crash it. Task 4 fixes that.

```bash
dotnet test week-02/Lab.Checks
```

**3 / 5.** Checks 1, 2 and 3 are green.

**9. Commit it:**

```text
week 2 lab: the marker has to be real
```

### Task 4 in full

**Check:** `Check4_RayCanSayAnything`

This is the method that crashed your desk in Task 1. A real mile marker should still get the line it gets now. Anything else should get this line, exactly:

```
Ray's out there somewhere. He'll call back.
```

**1. In `week-02/Lab/CallerLine.cs`, find `WhereIsRay`.** It's under the comment that starts `✅ Task 4`. It has two lines of code:

```csharp
        int marker = int.Parse(typed ?? "");
        return $"Ray at mile {marker} - {400 - marker} to go on his stretch.";
```

**2. Replace the first line with an `if`.** The question inside the `if` is the whole expression you returned in Task 3: `TryParse`, at least 1, at most 400. You need it again here, because this time you need the number as well as the yes or no.

**3. Move the second line inside the `if`, in braces.** Don't change its wording.

**4. Under the `if`, return Ray's standard line.** That's the answer for words, for nothing at all, and for a number that isn't on his stretch.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static string WhereIsRay(string? typed)
{
    if (int.TryParse(typed, out int marker) && marker >= 1 && marker <= 400)
    {
        return $"Ray at mile {marker} - {400 - marker} to go on his stretch.";
    }
    return "Ray's out there somewhere. He'll call back.";
}
```

</details>

**5. Save the file, then run the desk:**

```bash
dotnet run --project week-02/Lab
```

Type your name and answer the two weather questions however you like. Then call in as `ray` three times:

| At *Where's he at?* | You should see |
|---|---|
| `240` | `Log: Ray at mile 240 - 160 to go on his stretch.` |
| `9000` | `Log: Ray's out there somewhere. He'll call back.` |
| `somewhere past the truck stop` | `Log: Ray's out there somewhere. He'll call back.` |

**The last one is the exact sentence that crashed the desk in Task 1.** Now it gets an answer, and the phone rings again. `9000` is a real number, and the range check is what catches it. Type `q` to end the shift.

**6. Run the checks:**

```bash
dotnet test week-02/Lab.Checks
```

**4 / 5.** Only check 5 is still red. If check 4 is red, read its message. It shows what it asked your method and what came back.

**7. Commit it:**

```text
week 2 lab: Ray can say anything
```

> [!NOTE]
> **In class, stop here.** Task 5 comes after the next part of the demo. Finished early? Try **the hours Ray has left** under [🚀 Done early?](#-done-early). Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_EveryCallGetsAnAnswer`

This is the last one. You copy in your instructor's new files, then you write the line the DJ reads on air.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-02/Program.cs week-02/Lab/
```

**3. Copy your instructor's `Weather.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-02/Weather.cs week-02/Lab/
```

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-02/Lab --no-incremental
```

**5. Open `week-02/Lab/Weather.cs` and read the method `Report`.** It builds one sentence by calling the other two methods. It doesn't check for a missing answer, because `Sky` and `Temperature` already do. Your method for this task uses `CallerName` the same way.

#### Part 2: write `TakeRequest`

The `On air:` line is still blank. `TakeRequest` builds it, from a name and a request. It should read like this:

```
For Dorothy: something with strings.
```

**6. In `week-02/Lab/CallerLine.cs`, find `TakeRequest`.** It's the last method in the file, under the comment `TODO — Task 5`. It's given `name` and `request`, exactly as the DJ typed them, and either one can be `null`.

**7. Replace the `return "";` inside it with these three steps:**

- Make a `string` called `track`, and set it to `dealer's choice`. That's what the station plays when a caller doesn't ask for anything.
- If `request` is **not** null, empty or only spaces, set `track` to the request without its spare spaces. The question is the one from Task 2 with a `!` in front, which means *not*: `!string.IsNullOrWhiteSpace(request)`.
- Return the sentence with a `$"..."` string: `For`, the name, a colon, the track, a period. **For the name, call `CallerName(name)`.** Don't trim it again here.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public static string TakeRequest(string? name, string? request)
{
    string track = "dealer's choice";
    if (!string.IsNullOrWhiteSpace(request))
    {
        track = request.Trim();
    }
    return $"For {CallerName(name)}: {track}.";
}
```

</details>

**8. Save the file, then run the desk:**

```bash
dotnet run --project week-02/Lab
```

Type your name and answer the two weather questions. Then take these four calls:

| At *Who's calling?* | At *What do they want to hear?* | You should see |
|---|---|---|
| `Dorothy` | `something with strings` | `On air: For Dorothy: something with strings.` |
| `  Bex  ` — **type the spaces** | `that one again` | `On air: For Bex: that one again.` |
| **press Enter, type nothing** | **press Enter, type nothing** | `On air: For some night owl: dealer's choice.` |
| `Pham's Bakery` | **press Enter, type nothing** | `On air: For Pham's Bakery: dealer's choice.` |

**Look at the second one.** You didn't write any trimming for the name in `TakeRequest`. `CallerName` did it.

**9. Try to break it.** Keep taking calls. Leave answers blank, type only spaces, let Ray say anything. Every call should get an answer, and the phone should keep ringing until you type `q`. **The Owl stays on the air.** 🦉

When you type `q`, read what the desk prints. It tells you how many calls you took. It can't tell you who called, or what they wanted.

**10. Run the checks:**

```bash
dotnet test week-02/Lab.Checks
```

**5 / 5.**

**11. Commit it:**

```text
week 2 lab: the desk survives its callers
```

> [!NOTE]
> **That's the lab.** In class, use the rest of the block to start [the homework](../homework.md). Its Part 1 is what you just finished, and its Part 2 uses the same tools on your own station. Your lab commits don't count toward the homework. [It asks for its own three](../homework.md#part-3--repo-hygiene-graded).

## Rules

> [!IMPORTANT]
> - **Never edit `Lab.Checks`** — it's how you know you're done.
> - **Don't touch `Broadcast.cs`.** It came in finished, and check 1 goes red if it changes.
> - Don't rename `CallerLine` or its methods. The checks find them by name.
> - Don't change `Program.cs` until all five checks are green. Tasks 2, 3 and 5 each replace it with your instructor's copy.
> - Don't write in `Weather.cs`. It's your instructor's.
> - **Three pieces of text are checked exactly:** `some night owl`, `dealer's choice`, and `Ray's out there somewhere. He'll call back.` Copy them from this page.

## 🆘 Stuck?

- **`FormatException` when you run the desk** — in Task 1, that's supposed to happen. If it still happens after Task 4, there's an `int.Parse` left in `CallerLine.cs`. Search the file for `int.Parse(` and replace it with [the `TryParse` version](../lecture-notes.md#parse-believes-tryparse-asks).
- **`NullReferenceException` in `CallerName`** — `Trim()` ran before the check for a missing name. [Check first, then trim.](../lecture-notes.md#readline-and-null)
- **Check 2 wants `"some night owl"` exactly** — capitals and spelling count.
- **Check 3 fails on `"9000"`** — it's a number, but it isn't on the stretch. Add the range check after the `&&`.
- **Check 3 fails on `"0"`** — the stretch starts at mile **1**. Use `>= 1`.
- **Check 4 fails on `"9000"`** — `WhereIsRay` asks whether it's a number and doesn't check the range. Use the whole question from Task 3.
- **Check 5 says the spare spaces came along** — the name didn't go through `CallerName`. Call it.
- **`error CS0103: The name 'marker' does not exist in the current context`** — you wrote `out marker` without its type. It has to be `out int marker`, [as the notes show](../lecture-notes.md#parse-believes-tryparse-asks).
- **`error CS0103: The name 'Weather' does not exist in the current context`** — you have the new `Program.cs` without the file it calls. Run the `Weather.cs` copy line under [Task 2](#task-2-in-full), then build again.
- **The copy line says `No such file or directory`, or that it cannot find the path** — the file isn't in your starters clone yet. Run the `git -C ../dotnet-db-starters pull` line again; in class, your instructor may still be pushing.
- **The desk doesn't show your instructor's new questions** — the copy landed but the old build is still running. `dotnet build week-02/Lab --no-incremental`, then run it again.
- **`MSB1003: Specify which project or solution file to use`** — the command ran without its week in front. It's always `dotnet test week-02/Lab.Checks`.
- The [troubleshooting appendix](../lecture-notes.md#appendix-troubleshooting) covers the rest.

## 🚀 Done early?

None of these are checked.

**After Task 5:**

- ⭐ **Make the warning come back.** This is the one to do first.
  1. In `WhereIsRay`, add this as the first line of the method: `int test = int.Parse(typed);`
  2. Save, and build: `dotnet build week-02/Lab --no-incremental`
  3. Read the warning: `CS8604: Possible null reference argument`. The compiler sees that `typed` can be null. It says nothing about words, because it can't know what somebody will type.
  4. Delete the line, save, and build again. The warning is gone.
- **Give the DJ a name too.** In `Program.cs`, change `Console.ReadLine() ?? "somebody"` to `CallerLine.CallerName(Console.ReadLine())`. Run the desk and type only spaces at `DJ on duty:`.
- **Give the desk an opinion.** In `TakeRequest`, when the track contains `freebird`, return `For {name}: no.` with the caller's name in it. `track.Contains("freebird")` is the question. Run the checks again afterwards. Dorothy still has to get her strings.

**Any time after Task 4:**

- **The hours Ray has left.** Add to his mile line how many hours it takes to drive the rest of his stretch at 65 miles an hour. The miles left and 65 are both whole numbers, so [watch what the division does](../../week-01/lecture-notes.md#whole-numbers-and-real-numbers). Writing `:F1` before the closing brace, like `{hours:F1}`, shows one decimal place.

**Any time after Task 2:**

- **A method of your own.** Add `IsRegular` to `CallerLine.cs`. It takes a name and returns `true` for the callers you decide are regulars. Put the name through `CallerName` first, so spare spaces don't matter.
