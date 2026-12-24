# Week 5 Lab — The Switchboard 📻

It's 3 AM at **KDXR 88.1, "The Owl."** The switchboard is the panel the calls come in on. It has one line for each person who called tonight, and it says how many times they called. Dorothy has called three times. Bex called once. Teodoro called once.

The switchboard says all three of them called **five** times.

Tonight you give every caller a count of their own. Then you teach the switchboard to find a caller by name, and to know what to do when there's nobody by that name.

**"The desk" is the program you work on in these labs.** It's what the DJ runs in the terminal during a shift. When a step says *run the desk*, it means run that program. **A cart** is one song on the desk, and **the rotation** is the list of carts loaded for the night.

**In class this lab comes in six blocks**, one after each part of the demo. Each block ends at a note that says *In class, stop here*. **In-class target: all five checks green.** Working at home? Ignore the stop notes and carry straight on.

> [!NOTE]
> **Missed week 4, or didn't finish the lab?** You're not behind. Tonight's folder comes with everything it needs, and all of tonight's work is in two files.

## The tasks

**Run the checks after every task, before you start the next one.** Each task turns exactly one more check green, so the number tells you where you are.

**Commit every time a check goes green.** It's three clicks in the Source Control view, and each task gives you the message to paste. Nobody collects this lab. It's practice for the homework, where [your commits are graded](../homework.md#commit-as-you-go).

| # | Check | What to do |
|---|-------|------------|
| 1 | `TheDeskStillAnswers` | Copy the week in, and look at the switchboard. Nothing to write. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `EveryCallerKeepsTheirOwnCount` | [Take the `static` off](../lecture-notes.md#what-static-actually-says), and give every caller a count of their own. **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `TheSwitchboardFindsARegular` | [`Find` hands back the caller, or nothing](../lecture-notes.md#nothing-at-all). **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `TheDeskTakesACallFromAnybody` | [`Take` works for a caller who's on the board, and for one who isn't](../lecture-notes.md#null-is-an-answer-not-a-failure). **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `AndRemembersWhatTheyAskedFor` | [A caller keeps the song they asked for](../lecture-notes.md#a-class-that-holds-another-class). **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

**Check:** `Check1_TheDeskStillAnswers`

Nothing to write in this one. You copy the week in, commit it, and look at the switchboard.

#### Part 1: copy the week in

**1. Check that you have both folders.** `dotnet-db-coursework` is open in VS Code, and `dotnet-db-starters` sits next to it on your machine. Missing one? [Make the coursework folder](../../week-01/setup-guide.md#then-make-the-folder-that-repo-will-hold), or [clone the starters](../../week-01/setup-guide.md#then-clone-the-starters), then come back.

**2. Get this week from the starters repo.** `` Ctrl+` `` opens the terminal at the top of your repo, which is where every command runs.

```bash
git -C ../dotnet-db-starters pull
```

**3. Copy this week in — one command, from the same terminal:**

```bash
cp -r ../dotnet-db-starters/week-05 .
```

The `.` on the end means **right here** — the top of your repo. Same line on Mac and Windows.

> [!CAUTION]
> **Run it once.** If a `week-05` folder is already there, this replaces what's inside it — **your own work included, without asking**.

<details>
<summary><b>Command didn't work, or you need a do-over?</b> Your file manager does the same job — and it asks first.</summary>

1. Open `dotnet-db-starters`, and find the folder **`week-05`**.
2. **Copy** it (⌘C / Ctrl+C) — **not a drag**, which *moves* it out of the clone.
3. Open `dotnet-db-coursework` → **Paste**.

</details>

It appears in your VS Code Explorer immediately:

```
dotnet-db-coursework/      ← your VS Code window, all semester
├─ week-01/
├─ week-02/
├─ week-03/
├─ week-04/
└─ week-05/                ← the folder you just copied in
   ├─ Lab/                 ← the desk — tonight's work happens in here
   └─ Lab.Checks/          ← the lab's checks — read-only, never edit
```

**4. Save it with the buttons, before you change anything.** Open the Source Control view. Then:

- Hold the mouse over the word **Changes** and click the **+**. That stages every file.
- Click in the message box and paste this:

  ```text
  week 5: starter
  ```

- Click **✓ Commit**, then **Sync Changes**.

> [!NOTE]
> **The view is empty, or Sync has nowhere to go?** Your repository from week 1's homework isn't set up — [its Part 2](../../week-01/homework.md#part-2--put-it-under-git-before-you-write-anything-graded) does that. **The buttons are the same commands you already know**, so the terminal does the same job whenever they misbehave:
>
> ```bash
> git add .
> git commit -m "week 5: starter"
> ```
>
> ```bash
> git push
> ```

**5. Reload the window.** Open the Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>), type `reload`, and choose **`Developer: Reload Window`**.

VS Code looked for the projects in this folder when you opened it, and `week-05` wasn't here yet. Reloading makes it look again. You use the debugger later tonight, and it can only run projects VS Code knows about.

**6. Run the checks:**

```bash
dotnet test week-05/Lab.Checks
```

**1 / 5.** Check 1 is the first four weeks, which came in finished. The other four are tonight.

> [!CAUTION]
> **Every command names its week.** It's `dotnet test week-05/Lab.Checks` and `dotnet run --project week-05/Lab`, with the week in front. Forget the week and you'll get `MSB1003`. Add the week and go again.

> [!NOTE]
> **In class, stop here.** Part 2 comes after the next part of the demo. Working at home? Carry straight on.

#### Part 2: look at the switchboard

**7. Run the desk:**

```bash
dotnet run --project week-05/Lab
```

Type your name when it asks `DJ on duty:`. The desk draws two tables. The one at the top is the switchboard:

```
╭─────────┬───────┬───────────╮
│ CALLER  │ CALLS │ ASKED FOR │
├─────────┼───────┼───────────┤
│ Dorothy │ 5     │ -         │
│ Bex     │ 5     │ -         │
│ Teodoro │ 5     │ -         │
╰─────────┴───────┴───────────╯
3 on the switchboard.
```

The table under it is the rotation. That one is your instructor's tonight. Type `q` to end the shift.

**8. Open `week-05/Lab/Program.cs` and find the five lines that end in `.Calls();`.** They're the calls that came in before your shift. Dorothy has three, Bex has one and Teodoro has one. That's five calls from three people, and every row is showing all five.

**9. Open `week-05/Lab/Caller.cs` and find the line `private static int _calls;`.** This is the count, and it has the word `static` on it. There is one `_calls` for the whole program, and [all three callers add to it](../lecture-notes.md#the-word-you-have-been-typing-to-make-the-error-go-away).

**That's all of Task 1. Don't write any code yet.** This table is for reference: it shows which files the later tasks use.

| File | When you use it |
|---|---|
| `week-05/Lab/Caller.cs` | **Tasks 2 and 5.** One person who called |
| `week-05/Lab/Switchboard.cs` | **Tasks 3 and 4.** The class that holds the callers. `Add`, `Count` and `All` come finished. They're the same three members you wrote for the rotation in week 4 |
| `week-05/Lab/Rotation.cs` | **Never edit it.** Your instructor finishes it during the demo, and Tasks 2, 3 and 5 each start by copying in the new version |
| `week-05/Lab/Program.cs` | **Never edit it.** It's what a person sees |
| `week-05/Lab/Song.cs`, `week-05/Lab/Broadcast.cs` | **Never edit them.** They're finished |
| `week-05/Lab.Checks/` | **Never edit it.** You run it at the end of every task |

> [!NOTE]
> **In class, stop here.** Task 2 comes after the next part of the demo. Working at home? Carry straight on.

### Task 2 in full

**Check:** `Check2_EveryCallerKeepsTheirOwnCount`

This task has two parts. First you copy in the file your instructor just finished. Then you give every caller a count of their own.

#### Part 1: copy in your instructor's file

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Rotation.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-05/Rotation.cs week-05/Lab/
```

> [!CAUTION]
> **This replaces your `Rotation.cs`.** That's fine, because you haven't changed it. If you ever do change it, a later copy erases your changes without asking.

**3. Rebuild the desk so it uses the new file:**

```bash
dotnet build week-05/Lab --no-incremental
```

**4. Run the desk.** Type your name, then `p` to play a cart, then `q`:

```bash
dotnet run --project week-05/Lab
```

```
│ Nightjar       │ 3:47   │ 1     │
│ Slack Water    │ 4:12   │ 0     │
│ Long Way Round │ 5:31   │ 0     │
╰────────────────┴────────┴───────╯
1 plays tonight.
```

Each cart has its own count, and the total under the table is right. *(Working at home, your copy is the finished file, so a list of carts left unplayed comes after the total.)* The switchboard still says 5, 5 and 5. You fix that now.

#### Part 2: a count for each caller

**5. Open `week-05/Lab/Caller.cs` and find the comment `TODO — Task 2`.** Three things are under it:

```csharp
    private static int _calls;

    public int CallsTonight => _calls;

    public void Calls()
    {
        _calls++;
    }
```

**6. Delete the line `private static int _calls;`.**

**7. Change `CallsTonight` so it keeps a number of its own.** Take off `=> _calls;` and put `{ get; private set; }` there instead. Everybody can read it, and only this class can change it.

**8. Change the one line inside `Calls()`.** It says `_calls++;`, and there is no `_calls` any more. Make it `CallsTonight++;`.

⚠️ **Keep the names `CallsTonight` and `Calls` the way they are.** `Program.cs` and the checks use them.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

`week-05/Lab/Song.cs` has the same pair with different names, `PlaysTonight` and `Play()`. Here it is with the caller's names:

```csharp
public int CallsTonight { get; private set; }

public void Calls()
{
    CallsTonight++;
}
```

</details>

[The notes explain what `static` says](../lecture-notes.md#what-static-actually-says).

**9. Save the file, then run the desk.** Type your name, then `q`:

```bash
dotnet run --project week-05/Lab
```

```
╭─────────┬───────┬───────────╮
│ CALLER  │ CALLS │ ASKED FOR │
├─────────┼───────┼───────────┤
│ Dorothy │ 3     │ -         │
│ Bex     │ 1     │ -         │
│ Teodoro │ 1     │ -         │
╰─────────┴───────┴───────────╯
3 on the switchboard.
```

**Three people, and three different counts.**

**10. Run the checks:**

```bash
dotnet test week-05/Lab.Checks
```

**2 / 5.** Checks 1 and 2 are green.

**11. Commit it**, with the same three clicks as in Task 1:

```text
week 5 lab: every caller keeps their own count
```

> [!NOTE]
> **In class, stop here.** The debugger comes after the next part of the demo. Finished early? Try item 1 of [⭐ Done early?](#-done-early), or help the person next to you. Working at home? Carry straight on.

### The debugger, on your own caller

There's no check for this one, and nothing to write. You watch your Task 2 code run, one caller at a time.

**1. Set a breakpoint.** Open `week-05/Lab/Caller.cs` and find the line `CallsTonight++;` inside `Calls()`. Click in the narrow strip just left of its line number. A red dot appears.

**2. Press <kbd>F5</kbd>.** If it asks which debugger, choose **`.NET 5+ and .NET Core`**.

**3. A list of projects appears. Type `week-05`, then choose `Lab`.** Every line in that list ends in a long path that runs off the box, so they look alike until you type. *(No `week-05` in the list? Do Task 1's step 5, the reload, and press <kbd>F5</kbd> again.)* **If nothing starts after you choose `Lab`, press <kbd>F5</kbd> again.**

**4. The program stops on the red dot, before that line runs.** *(If the desk waits at `DJ on duty:` instead, type a name there and press <kbd>Enter</kbd>.)* In the **Run and Debug** view, find the **Variables** pane and open `this`:

```text
Name          "Dorothy"
CallsTonight  0
```

**5. Click `Step Over` on the debug toolbar.** That runs one line. Dorothy's `CallsTonight` becomes `1`.

**6. Click `Continue`.** It stops on the same line again. Read `this` at every stop, and keep clicking `Continue`:

| Stop | `this` is | `CallsTonight`, before the line runs |
|---|---|---|
| 1 | Dorothy | 0 |
| 2 | Dorothy | 1 |
| 3 | Dorothy | 2 |
| 4 | Bex | 0 |
| 5 | Teodoro | 0 |

**It's one line of code, and it changes a different caller's count each time `this` is a different caller.** With `static` on, there was one count, and it wasn't inside any of them.

**7. Click the red dot to take the breakpoint off, then click `Stop`** on the debug toolbar if it's still showing.

> [!TIP]
> **A `.vscode` folder has appeared in your Explorer.** VS Code made it. It remembers which project <kbd>F5</kbd> runs. If <kbd>F5</kbd> ever runs the wrong week, delete that folder and press <kbd>F5</kbd> again.
>
> **The keys do the same as the toolbar:** `Continue` is <kbd>F5</kbd>, `Step Over` is <kbd>F10</kbd>, `Stop` is <kbd>Shift</kbd>+<kbd>F5</kbd>.

[The notes have the whole routine](../lecture-notes.md#the-debugger-and-what-it-is-actually-for), for the next time you need it.

> [!NOTE]
> **In class, stop here.** Task 3 comes after the next part of the demo. Working at home? Carry straight on.

### Task 3 in full

**Check:** `Check3_TheSwitchboardFindsARegular`

`Find` takes a name and hands back the caller with that name. When nobody has that name, it hands back nothing.

#### Part 1: copy in your instructor's file

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Rotation.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-05/Rotation.cs week-05/Lab/
```

**3. Rebuild the desk so it uses the new file:**

```bash
dotnet build week-05/Lab --no-incremental
```

(Working at home, you copied the finished file at Task 2. Copying it again changes nothing.)

**4. Run the desk.** Type your name. Type `n`, then `Nightjar`. Type `n` again, then `Nightjr`, spelled wrong. Then `q`:

```bash
dotnet run --project week-05/Lab
```

```
  On air: Nightjar (asked for by name)
```

```
  No cart by that name. Nothing played.
```

**5. Open `week-05/Lab/Rotation.cs` and read its `Find`.** Yours does the same thing for callers. Don't change this file.

#### Part 2: write `Find`

**6. Open `week-05/Lab/Switchboard.cs` and find the comment `TODO — Task 3`.** Under it is `Find`. Right now all it does is `return null;`. **Leave that line where it is.** `null` means *nothing*, and it's the right answer when nobody matches.

**7. Above `return null;`, write a loop that goes through the callers:** `foreach (Caller caller in _callers)`.

**8. Inside the loop, ask whether this is the one.** The question is `caller.Name == name`. When it's true, hand that caller back with `return caller;`.

⚠️ **`return null;` has to stay after the loop.** Inside the loop, it gives up on the first caller who doesn't match.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public Caller? Find(string name)
{
    foreach (Caller caller in _callers)
    {
        if (caller.Name == name)
        {
            return caller;
        }
    }

    return null;
}
```

</details>

[The notes explain the question mark in `Caller?`](../lecture-notes.md#nothing-at-all).

**There's nothing new to see on the desk yet.** You've written `Find`, and no line in the program uses it. Task 4 does.

**9. Save the file, then run the checks:**

```bash
dotnet test week-05/Lab.Checks
```

**3 / 5.** Checks 1, 2 and 3 are green.

**10. Commit it:**

```text
week 5 lab: the switchboard finds a regular
```

### Task 4 in full

**Check:** `Check4_TheDeskTakesACallFromAnybody`

`Take` is what the desk uses when somebody calls. It has to work for a caller who is already on the board, and for somebody new.

**1. See what's wrong first.** Run the desk. Type your name, then `r`, then `Dorothy`, then `q`:

```bash
dotnet run --project week-05/Lab
```

```
  Line 1: Dorothy asks for Nightjar
```

```
│ Dorothy │ 3     │ -         │
│ Bex     │ 1     │ -         │
│ Teodoro │ 1     │ -         │
╰─────────┴───────┴───────────╯
3 on the switchboard.
```

Dorothy just called, and her count is still 3.

**2. In `week-05/Lab/Switchboard.cs`, find the comment `TODO — Task 4`.** Under it, `Take` says `return new Caller(name);`. It makes a new caller every time, and never puts them on the board. That's why Dorothy's count didn't move.

**3. Replace that one line with these five steps, in this order:**

- **Look for the caller first**, and keep the answer: `Caller? caller = Find(name);`
- **Ask whether there was one:** `if (caller == null)`. The next two steps go inside that `if`.
- **Make the new caller**, and put them in the same variable: `caller = new Caller(name);`
- **Put them on the board:** `Add(caller);`
- **After the `if`, count the call:** `caller.Calls();`. Then hand the caller back: `return caller;`

⚠️ **Count the call after the `if`, not inside it.** Inside, only new callers get counted.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public Caller Take(string name)
{
    Caller? caller = Find(name);

    if (caller == null)
    {
        caller = new Caller(name);
        Add(caller);
    }

    caller.Calls();
    return caller;
}
```

</details>

[The notes explain why the `if` comes first](../lecture-notes.md#null-is-an-answer-not-a-failure).

**4. Save the file, then run the desk.** Type your name. Type `r`, then `Dorothy`. Type `r` again, then `Ray`. Then `q`:

```bash
dotnet run --project week-05/Lab
```

```
│ Dorothy │ 4     │ -         │
│ Bex     │ 1     │ -         │
│ Teodoro │ 1     │ -         │
│ Ray     │ 1     │ -         │
╰─────────┴───────┴───────────╯
4 on the switchboard.
```

**Dorothy went from 3 to 4, and Ray is on the board with 1.**

**5. Run the checks:**

```bash
dotnet test week-05/Lab.Checks
```

**4 / 5.** Only check 5 is left. *(Still 3? Read what check 4 says. It names the kind of caller that went wrong.)*

**6. Commit it:**

```text
week 5 lab: the desk takes a call from anybody
```

> [!NOTE]
> **In class, stop here.** Task 5 comes after the next part of the demo. Finished early? Try item 2 of [⭐ Done early?](#-done-early), or help the person next to you. Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_AndRemembersWhatTheyAskedFor`

The ASKED FOR column has said `-` all night. In this task, a caller keeps the song they asked for.

#### Part 1: copy in your instructor's file

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Rotation.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-05/Rotation.cs week-05/Lab/
```

**3. Rebuild the desk so it uses the new file:**

```bash
dotnet build week-05/Lab --no-incremental
```

**4. Run the desk.** Type your name, then `p`, then `q`. Read the last lines:

```bash
dotnet run --project week-05/Lab
```

```
1 plays tonight.
Left unplayed:
  Slack Water
  Long Way Round
```

That list comes from `Unplayed`, at the bottom of `Rotation.cs`.

#### Part 2: remember the song

**5. Open `week-05/Lab/Caller.cs` and find `public Song? Favorite => null;`.** It's under the first `TODO — Task 5` comment. It can't keep a song. Every time somebody reads it, it answers `null`.

**6. Change it so it keeps one.** Take off `=> null;` and put `{ get; private set; }` there instead, the same as `CallsTonight`. Leave the type as `Song?`. A caller who hasn't asked for anything yet has no song, and `null` is the right answer for them.

**7. Under the second `TODO — Task 5` comment, fill in `Asks`.** It needs one line: `Favorite = song;`.

⚠️ **Don't count the call in `Asks`.** `Take` already counted it. Counting it here too would add two for every call.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public Song? Favorite { get; private set; }

public void Asks(Song song)
{
    Favorite = song;
}
```

</details>

[The notes explain why the caller keeps the song, and not only its title](../lecture-notes.md#a-class-that-holds-another-class).

**8. Save the file, then run the desk.** Type your name. Type `r`, then `Dorothy`. Type `r` again, then `Ray`. Then `q`:

```bash
dotnet run --project week-05/Lab
```

```
│ Dorothy │ 4     │ Nightjar    │
│ Bex     │ 1     │ -           │
│ Teodoro │ 1     │ -           │
│ Ray     │ 1     │ Slack Water │
╰─────────┴───────┴─────────────╯
4 on the switchboard.
```

Bex and Teodoro still have a `-`. They called before your shift, and nobody wrote down what they wanted. `Program.cs` prints that dash when `Favorite` is `null`, and [the notes show the line that does it](../lecture-notes.md#asking-before-you-use-it).

**9. Run the checks:**

```bash
dotnet test week-05/Lab.Checks
```

**5 / 5.** 🎉 A caller keeps one song, the last one they asked for. In week 12, every caller gets a list of all their requests.

**10. Commit it:**

```text
week 5 lab: and remembers what they asked for
```

> [!NOTE]
> **In class:** if your lab is done, [start the homework](../homework.md#part-1--catch-up-then-branch) while your instructor is in the room. Do Part 1 before you leave. [Now try to break it](#now-try-to-break-it) and [⭐ Done early?](#-done-early) are there if you want more.

---

## Now try to break it

Your switchboard works. Spend a few minutes trying to break it:

```bash
dotnet run --project week-05/Lab
```

- Call as `Dorothy` five more times, with `r`. Do you ever get a second Dorothy?
- Call as `dorothy`, all lower case. What happens? Is that what a desk should do?
- Press `r`, and then only <kbd>Enter</kbd> when it asks for the caller.
- Call as `[hold music]`, with the square brackets.
- Press `n`, and type a cart's name in lower case.
- Call as Bex twice. Which song does the switchboard keep?

> [!TIP]
> **Found something odd?** Decide whether it's a mistake in your code, or a question about what the desk *should* do. Both are worth finding.

## ⭐ Done early?

1. **`Regular`.** Add a property to `Caller` that says whether a caller has called three times or more. It works its answer out when somebody asks, like `Length` in `Song.cs`.
2. **No blank names.** `Take` puts anybody on the board. Make it refuse a blank name, and decide what it hands back when it does.
3. **Busiest of the night.** Give `Switchboard` a `Caller? Busiest()`. What should it hand back when nobody has called at all?
4. **The total.** Give `Switchboard` a `TotalCalls` that adds up every caller's count. It's [the same loop as your instructor's `TotalPlays`](../lecture-notes.md#where-the-total-actually-goes). In **week 9** that whole loop becomes one line.
5. **`static`, used correctly.** [The notes name two that are right](../lecture-notes.md#when-static-is-right). Find a third one in `week-05/Lab`, and say why it's right. Then read [two names, one object](../lecture-notes.md#two-names-one-object), and say what `Switchboard.All()` protects and what it doesn't.

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `MSB1003: Specify which project` | You're at the top of your repo and didn't name the week. `dotnet test week-05/Lab.Checks`. |
| The desk doesn't show what your instructor's file should do | The copy landed but the old build is still running. `dotnet build week-05/Lab --no-incremental`, then run it again. |
| `cp: ... demo/week-05/Rotation.cs: No such file or directory` | The file isn't in your starters clone yet. Run the `git -C ../dotnet-db-starters pull` line again. In class, your instructor may still be pushing it. |
| `CS0176: ... cannot be accessed with an instance reference` | The word `static` is still on it, so [it belongs to the class and not to one caller](../lecture-notes.md#what-static-actually-says). Take the word off. |
| `CS0120: An object reference is required` | You named the class where you needed one caller: `Caller.CallsTonight`. It's asking **which one**. |
| Every caller shows the same number | `CallsTonight` is still reading the `static` field. Do Task 2's steps 6 and 7. |
| `CS0103: The name '_calls' does not exist` | The field is gone, and a line still uses it. Look at `CallsTonight` and at the line inside `Calls()`. |
| `CS0200: ... cannot be assigned to -- it is read only` | `Favorite` still says `=> null`, so it has nowhere to keep a song. Do Task 5's step 6. **Nothing builds until you do, so all five checks fail.** |
| `CS8603: Possible null reference return` | Your `Find` returns `null` but its type has no `?`. It's `Caller?`, not `Caller`. |
| `CS8602: Dereference of a possibly null reference` | You used something that might be nothing. [Ask first, then use it](../lecture-notes.md#asking-before-you-use-it). It's [a warning, so the program still runs](../lecture-notes.md#the-warning-that-was-already-there), and then it can crash. |
| `CS8604: Possible null reference argument` | You handed something that might be nothing to a method. [Ask first, then use it](../lecture-notes.md#asking-before-you-use-it). |
| `NullReferenceException` when you press `r` | `Take` handed back nothing. When `Find` answers `null`, `Take` has to make a new caller. |
| `Find` only ever turns up the first caller | `return null;` is inside the loop. It goes after it. |
| You get a second Dorothy when she calls | `Take` isn't asking `Find` first, or `Add` is outside the `if`. |
| Dorothy goes up by two for one call | `Asks` is counting the call too. Only `Take` counts it. |
| ASKED FOR stays `-` after a request | `Asks` is still empty. It needs `Favorite = song;`. |
| Breakpoints never stop | Command Palette → **`Developer: Reload Window`**, then <kbd>F5</kbd>. `.NET: Restart Language Server` does not fix it. |
| <kbd>F5</kbd>'s project list has no `week-05` in it, or there are red squiggles on code you copied in | VS Code hasn't seen the new folder yet. **`Developer: Reload Window`.** If `dotnet build week-05/Lab` works, your code is fine. |
| `dotnet test` passes but the board still looks wrong | Run the desk again and read the switchboard. If you copied `Rotation.cs` in and didn't rebuild, do that step first. |
| Not sure when to take an item off a list | [Taking one off the books](../lecture-notes.md#taking-one-off-the-books) shows the homework's `Remove`. |

**Prev:** [Week 4 Lab — The Rotation That Fights Back](../../week-04/lab/) · **Next:** [Week 5 Homework — Find One, or Find Nothing](../homework.md)
