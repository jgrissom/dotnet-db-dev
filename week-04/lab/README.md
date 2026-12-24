# Week 4 Lab — The Rotation That Fights Back 📻

It's 3 AM at **KDXR 88.1, "The Owl."** The desk has three songs loaded for tonight, and it can't show you any of them. There's also a glitch in the automation. Most nights, around 03:14, it writes nonsense into your songs.

Tonight you write the class that holds the songs. Then you make each song turn away the values that can't be right.

**"The desk" is the program you work on in these labs.** It's what the DJ runs in the terminal during a shift. When a step says *run the desk*, it means run that program. **The rotation** is the list of songs loaded for the night.

**In class this lab comes in four blocks**, one after each part of the demo. Each block ends at a note that says *In class, stop here*. **In-class target: all five green, and the glitch stopped every time.** Working at home? Ignore the stop notes and carry straight on.

> [!NOTE]
> **Missed week 3, or didn't finish the lab?** You're not behind. Tonight's folder comes with everything it needs, and all of tonight's work is in two files.

## The tasks

**Run the checks after every task, before you start the next one.** Each task turns exactly one more check green, so the number tells you where you are.

**Commit every time a check goes green.** It's three clicks in the Source Control view, and each task gives you the message to paste. Nobody collects this lab. It's practice for the homework, where your commits are graded.

| # | Check | What to do |
|---|-------|------------|
| 1 | `TheDeskStillAnswers` | Copy the week in, and try to play a song. Nothing to write. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `TheRotationKeepsItsOwnList` | [Keep a private list, and hand out a copy](../lecture-notes.md#the-class-that-holds-the-collection). **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `ABlankTitleNeverGetsIn` | [`Title` and `Artist` refuse a blank](../lecture-notes.md#a-property-is-a-field-with-a-doorman). **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `ASongCannotBeMinusSevenMinutes` | `Seconds` refuses a bad number, and [`Length` is worked out from it](../lecture-notes.md#a-property-that-isnt-stored-anywhere). **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `ThePlayCountCannotBeForged` | [Everybody can read the play count, and only playing a song moves it](../lecture-notes.md#private-set--the-one-to-slow-down-on). **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

**Check:** `Check1_TheDeskStillAnswers`

Nothing to write in this one. You copy the week in, commit it, and try to play a song.

**1. Check that you have both folders.** `dotnet-db-coursework` is open in VS Code, and `dotnet-db-starters` sits next to it on your machine. Missing one? [Make the coursework folder](../../week-01/setup-guide.md#then-make-the-folder-that-repo-will-hold), or [clone the starters](../../week-01/setup-guide.md#then-clone-the-starters), then come back.

**2. Get this week from the starters repo.** `` Ctrl+` `` opens the terminal at the top of your repo, which is where every command runs.

```bash
git -C ../dotnet-db-starters pull
```

**3. Copy this week in — one command, from the same terminal:**

```bash
cp -r ../dotnet-db-starters/week-04 .
```

The `.` on the end means **right here** — the top of your repo. Same line on Mac and Windows.

> [!CAUTION]
> **Run it once.** If a `week-04` folder is already there, this replaces what's inside it — **your own work included, without asking**.

<details>
<summary><b>Command didn't work, or you need a do-over?</b> Your file manager does the same job — and it asks first.</summary>

1. Open `dotnet-db-starters`, and find the folder **`week-04`**.
2. **Copy** it (⌘C / Ctrl+C) — **not a drag**, which *moves* it out of the clone.
3. Open `dotnet-db-coursework` → **Paste**.

</details>

It appears in your VS Code Explorer immediately:

```
dotnet-db-coursework/      ← your VS Code window, all semester
├─ week-01/
├─ week-02/
├─ week-03/
└─ week-04/                ← the folder you just copied in
   ├─ Lab/                 ← the desk — tonight's work happens in here
   └─ Lab.Checks/          ← the lab's checks — read-only, never edit
```

> [!IMPORTANT]
> **There are two folders this week, not four.** From tonight, your homework is in a second repository of its own, with a program on a topic you pick. [The homework](../homework.md) sets it up, and you start that in class.

**4. Save it with the buttons, before you change anything.** Open the Source Control view. Then:

- Hold the mouse over the word **Changes** and click the **+**. That stages every file.
- Click in the message box and paste this:

  ```text
  week 4: starter
  ```

- Click **✓ Commit**, then **Sync Changes**.

> [!NOTE]
> **The view is empty, or Sync has nowhere to go?** Your repository from week 1's homework isn't set up — [its Part 2](../../week-01/homework.md#part-2--put-it-under-git-before-you-write-anything-graded) does that. **The buttons are the same commands you already know**, so the terminal does the same job whenever they misbehave:
>
> ```bash
> git add .
> git commit -m "week 4: starter"
> ```
>
> ```bash
> git push
> ```

**5. Run the desk:**

```bash
dotnet run --project week-04/Lab
```

Type your name when it asks `DJ on duty:`. The desk shows you the rotation:

```
── in rotation ──────────────────────────────────────────
╭───┬───────┬────────┬────────┬───────╮
│ # │ TITLE │ ARTIST │ LENGTH │ PLAYS │
╰───┴───────┴────────┴────────┴───────╯
0 in rotation.
```

The line at the top stretches to fit your terminal, so yours may be longer.

**6. Type `p` to play a song.** The desk says:

```
Nothing in the rotation. Dead air is a bad look.
```

Type `q` to end the shift.

**7. Open `week-04/Lab/Program.cs` and find the three lines that start with `rotation.Add`.** They load three songs before your shift starts. The desk says there are none, because `Rotation` doesn't keep what it's given. You write that part in Task 2.

**8. Run the checks:**

```bash
dotnet test week-04/Lab.Checks
```

**1 / 5.** Check 1 is the first three weeks, which came in finished. The other four are tonight.

**That's all of Task 1. Don't write any code yet.** This table is for reference: it shows which files the later tasks use.

| File | When you use it |
|---|---|
| `week-04/Lab/Rotation.cs` | **Task 2.** The class that holds the songs |
| `week-04/Lab/Song.cs` | **Tasks 3, 4 and 5.** One song |
| `week-04/Lab/Program.cs` | **Never edit it.** It's what a person sees. Your instructor changes it during the demo, and Tasks 2, 3 and 5 each start by copying in the new version |
| `week-04/Lab/Broadcast.cs` | **Never edit it.** It's week 1's lab, finished |
| `Caller.cs`, `Switchboard.cs` | **Never edit them.** They're your instructor's, and you don't have them yet. Task 2 has you copy them in |
| `week-04/Lab.Checks/` | **Never edit it.** You run it at the end of every task |

> [!CAUTION]
> **Every command names its week.** It's `dotnet test week-04/Lab.Checks` and `dotnet run --project week-04/Lab`, with the week in front. Forget the week and you'll get `MSB1003`. Add the week and go again.

> [!NOTE]
> **In class, stop here.** Task 2 comes after the next part of the demo. Finished early? Open `week-04/Lab/Song.cs` and count the `public` fields. Working at home? Carry straight on.

### Task 2 in full

**Check:** `Check2_TheRotationKeepsItsOwnList`

This task has two parts. First you copy in the files your instructor just finished. Then you write the three members of `Rotation`.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-04/Program.cs week-04/Lab/
```

> [!CAUTION]
> **This replaces your `Program.cs`.** That's fine, because you haven't changed it. If you ever do change it, a later copy erases your changes without asking.

**3. Copy the two new files next to it, `Caller.cs` first:**

```bash
cp ../dotnet-db-starters/demo/week-04/Caller.cs week-04/Lab/
```

```bash
cp ../dotnet-db-starters/demo/week-04/Switchboard.cs week-04/Lab/
```

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-04/Lab --no-incremental
```

**5. Open `week-04/Lab/Switchboard.cs` and read it.** It has a private list, `Add`, `Count` and `All`. Your `Rotation` needs the same three members, for songs. Don't change this file.

#### Part 2: write the three members

**6. Open `week-04/Lab/Rotation.cs`.** Near the top, the private list is already there for you:

```csharp
    private readonly List<Song> _songs = new List<Song>();
```

**7. In `Add`, put the song in the list.** The method is empty now, and it needs one line. Adding to a list is `_songs.Add( ... )`, and the song you were given is called `song`.

**8. Make `Count` ask the list.** It says `0` now. Change the `0` to `_songs.Count`.

**9. In `All`, hand back a copy with the songs in it.** It hands back a new empty list now. Making a new list out of an old one is `new List<Song>( ... )`, with the old list in the parentheses.

⚠️ **Don't write `return _songs;`.** It works, and it gives your real list to anybody who asks. Then they can empty it.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public void Add(Song song)
{
    _songs.Add(song);
}

public int Count => _songs.Count;

public List<Song> All()
{
    return new List<Song>(_songs);
}
```

</details>

[The notes explain why the copy matters](../lecture-notes.md#the-class-that-holds-the-collection).

**10. Save the file, then run the desk:**

```bash
dotnet run --project week-04/Lab
```

Type your name. **Your three songs are in the table.** Your instructor's table of callers prints under it.

**11. Now type `g`.** That's the 03:14 glitch. It attacks your first song, and then it tries to empty the whole rotation. The desk tells you what happened:

```
03:14 automation glitch
  tried title -> ""   got in - now 
  tried seconds -> -400   got in - now -400
  tried the whole rotation -> wiped   refused - still 3
```

Look at the first row of the table. **The song has no title any more:**

```
│ 1 │                │ The Lamplighters │ 0:00   │ 0     │
```

Two attacks got in, because `Title` and `Seconds` are public fields, and [anybody can write to a public field](../lecture-notes.md#what-a-public-field-costs). The third one was stopped by your copy. The glitch emptied the list it was given, and that wasn't your list. Type `q`.

**12. Run the checks:**

```bash
dotnet test week-04/Lab.Checks
```

**2 / 5.** Checks 1 and 2 are green.

**13. Commit it**, with the same three clicks as in Task 1:

```text
week 4 lab: the rotation keeps its own list
```

> [!NOTE]
> **In class, stop here.** Task 3 comes after the next part of the demo. Finished early? Change `All` to `return _songs;`, run the desk, press `g`, and see how many songs are left. Then change it back. Working at home? Carry straight on.

### Task 3 in full

**Check:** `Check3_ABlankTitleNeverGetsIn`

A song with no title is no use to anybody. In this task, `Title` and `Artist` learn to turn a blank away.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-04/Program.cs week-04/Lab/
```

**3. Copy the new `Caller.cs`:**

```bash
cp ../dotnet-db-starters/demo/week-04/Caller.cs week-04/Lab/
```

(Working at home, you copied both at Task 2. Copying them again changes nothing.)

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-04/Lab --no-incremental
```

**5. Open `week-04/Lab/Caller.cs` and read `_request` and `Request`.** The first is a private field. The second is the property in front of it. Your `Title` works the same way.

#### Part 2: `Title`, then `Artist`

**6. Open `week-04/Lab/Song.cs` and find `public string Title;`.** It's under the comment `TODO — Task 3`.

**7. Replace that one line with two things:**

- **A private field called `_title`.** Set it to `"(untitled)"`. That's what a song shows when it was never given a real title.
- **A public property called `Title`.** It has a `get` that returns `_title`. It also has a `set` that stores `value` in `_title`, but only when `value` isn't blank. The question is `!string.IsNullOrWhiteSpace(value)`.

`value` is whatever somebody tried to write. You don't declare it. Inside a `set`, C# gives it to you.

**8. Do the same for `public string Artist;`.** Call its private field `_artist`. What it starts as is up to you.

**9. Leave the constructor alone.** It already says `Title = title;`. That line used to write to a field. Now it goes through your `set`, so your rule covers new songs too.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
private string _title = "(untitled)";

public string Title
{
    get { return _title; }
    set { if (!string.IsNullOrWhiteSpace(value)) { _title = value; } }
}

private string _artist = "(unknown)";

public string Artist
{
    get { return _artist; }
    set { if (!string.IsNullOrWhiteSpace(value)) { _artist = value; } }
}
```

</details>

[The notes go through a property line by line](../lecture-notes.md#a-property-is-a-field-with-a-doorman).

**10. Save the file, then run the desk.** Type your name, then `g`:

```bash
dotnet run --project week-04/Lab
```

```
  tried title -> ""   refused - still Nightjar
  tried seconds -> -400   got in - now -400
```

**The title held.** The seconds still got in. Type `q`.

⚠️ **You won't see `-400` in the table.** The table shows a length, and `Length` still says `0:00` for every song. You fix that in Task 4.

**11. Run the checks:**

```bash
dotnet test week-04/Lab.Checks
```

**3 / 5.** Checks 1, 2 and 3 are green.

**12. Commit it:**

```text
week 4 lab: the title refuses a blank
```

### Task 4 in full

**Check:** `Check4_ASongCannotBeMinusSevenMinutes`

`Seconds` gets the same treatment, with a different rule. Then `Length` stops saying `0:00`.

**1. In `week-04/Lab/Song.cs`, find `public int Seconds;`.** It's under the first `TODO — Task 4`.

**2. Replace that one line with a private field and a property:**

- The private field is an `int` called `_seconds`. It doesn't need a starting value.
- The property is called `Seconds`. Its `get` returns `_seconds`. Its `set` stores `value` only when `value >= 1`.

**Why `>= 1` and not `>= 0`?** A song that lasts zero seconds isn't a song either.

**3. Find `Length`, just below it.** It has no `set`, because nothing is stored. It gets worked out every time somebody asks.

**4. Replace the `"0:00"` with a string that has two parts, and a colon between them:**

- The minutes are `Seconds / 60`. Both numbers are whole, so C# drops the remainder, and here that's what you want.
- The seconds left over are `Seconds % 60`. Put `:00` after it inside the braces, so a 7 comes out as `07`.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
private int _seconds;

public int Seconds
{
    get { return _seconds; }
    set { if (value >= 1) { _seconds = value; } }
}

public string Length => $"{Seconds / 60}:{Seconds % 60:00}";
```

</details>

[The notes have more on a property that isn't stored](../lecture-notes.md#a-property-that-isnt-stored-anywhere).

**5. Save the file, then run the desk.** Type your name, then `g`:

```bash
dotnet run --project week-04/Lab
```

```
  tried title -> ""   refused - still Nightjar
  tried seconds -> -400   refused - still 227
  tried the whole rotation -> wiped   refused - still 3
```

**The glitch tried three things, and all three were refused.** The `LENGTH` column has real times in it now:

```
│ 1 │ Nightjar       │ The Lamplighters │ 3:47   │ 0     │
```

Type `q`.

**6. Run the checks:**

```bash
dotnet test week-04/Lab.Checks
```

**4 / 5.** Only check 5 is still red.

**7. Commit it:**

```text
week 4 lab: the length reads off seconds
```

> [!NOTE]
> **In class, stop here.** Task 5 comes after the next part of the demo. Finished early? Run the desk, type `a`, and add a song with a blank title and a length of `banana`. What does the desk keep? Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_ThePlayCountCannotBeForged`

The desk counts how many times each song has played tonight. Right now any line in the program can write any number there. When this task is done, playing the song is the only thing that can move it.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `Program.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-04/Program.cs week-04/Lab/
```

**3. Copy the new `Caller.cs`:**

```bash
cp ../dotnet-db-starters/demo/week-04/Caller.cs week-04/Lab/
```

**4. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-04/Lab --no-incremental
```

**5. Open `week-04/Lab/Caller.cs` and find `CallsTonight` and `Calls`.** One is a number everybody can read. The other is the method that adds one to it. You're about to write the same pair.

#### Part 2: `PlaysTonight` and `Play`

**6. In `week-04/Lab/Song.cs`, find `public int PlaysTonight;`.** It's under the first `TODO — Task 5`.

**7. Turn it into a property that has `get;` and `private set;`.** Everybody can read it. Only the code inside `Song` can write it.

**8. In `Play`, just below it, add one to `PlaysTonight`.** The method is empty now, and it needs one line.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public int PlaysTonight { get; private set; }

public void Play()
{
    PlaysTonight++;
}
```

</details>

[The notes explain `private set`](../lecture-notes.md#private-set--the-one-to-slow-down-on).

**9. Save the file, then run the desk.** Type your name, then `p`, then `p` again, then `q`:

```bash
dotnet run --project week-04/Lab
```

```
╭───┬────────────────┬──────────────────┬────────┬───────╮
│ # │ TITLE          │ ARTIST           │ LENGTH │ PLAYS │
├───┼────────────────┼──────────────────┼────────┼───────┤
│ 1 │ Nightjar       │ The Lamplighters │ 3:47   │ 1     │
│ 2 │ Slack Water    │ Marguerite Vance │ 4:12   │ 1     │
│ 3 │ Long Way Round │ The Ferrymen     │ 5:31   │ 0     │
╰───┴────────────────┴──────────────────┴────────┴───────╯
```

You played two songs, and two songs have a 1.

**10. Run the checks:**

```bash
dotnet test week-04/Lab.Checks
```

**5 / 5.**

**11. Commit it:**

```text
week 4 lab: nobody writes the play count
```

**12. Now try to break it.** Run the desk one more time:

```bash
dotnet run --project week-04/Lab
```

Try each of these, and look at the table after each one:

- Type `a` and add a song with no title. Then add one with no artist.
- Add a song with a length of `banana`. Then `-30`.
- Add a song called `[hold music]`, with the square brackets.
- Type `g` a few more times.

**A song you typed a bad length for shows `0:00`.** The `set` refused the bad number, so the song never got a length. The desk has nothing better to show, and it didn't keep a lie.

> [!NOTE]
> **That's the lab.** In class, the next block starts [the homework](../homework.md). It's these same ideas on a topic you pick, in a new repository.

## Rules

> [!IMPORTANT]
> - **Never edit `Lab.Checks`** — it's how you know you're done.
> - **Don't touch `Broadcast.cs`.** It came in finished, and check 1 goes red if it changes.
> - Don't rename `Rotation`, `Song`, or their members. The checks and the desk find them by name.
> - Don't change `Program.cs` until all five checks are green. Tasks 2, 3 and 5 each replace it with your instructor's copy.
> - Don't write in `Caller.cs` or `Switchboard.cs`. They're your instructor's.

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `CS0102: The type 'Song' already contains a definition for 'Title'` | The old field is still there next to your new property. Delete the line `public string Title;`. |
| `CS0103: The name '_title' does not exist in the current context` | The private field above the property is missing, or it's spelled differently. |
| The desk stops with `Stack overflow` | A `set` is writing to its own property: `set { Title = value; }`. It has to write to the private field: `_title = value;`. [Here's a finished one.](../lecture-notes.md#a-property-is-a-field-with-a-doorman) |
| `CS0272: ... the set accessor is inaccessible` | Something outside `Song` is writing to a `private set` property. That's what [`private set`](../lecture-notes.md#private-set--the-one-to-slow-down-on) is for. Call `Play()` instead. |
| `CS0200: ... cannot be assigned to -- it is read only` | Your property has a `get` and no `set`. `Title`, `Artist` and `Seconds` each need one. |
| The table is empty | `Add` is still empty, or `All` still hands back a new empty list. |
| Check 2 says the rotation went from 2 songs to 0 | `All` hands out your real list. [Return a copy](../lecture-notes.md#the-class-that-holds-the-collection): `return new List<Song>(_songs);` |
| Check 4 says you got `3:7` instead of `3:07` | The leftover seconds need two digits: `{Seconds % 60:00}`. |
| `CS0103` or `CS0246` about `Switchboard` or `Caller` | You have the new `Program.cs` without the files it uses. Run the copy lines under [Task 2](#task-2-in-full), then build again. |
| The copy line says `No such file or directory`, or that it cannot find the path | The file isn't in your starters clone yet. Run the `git -C ../dotnet-db-starters pull` line again. In class, your instructor may still be pushing. |
| The desk doesn't show your instructor's changes | The copy landed, and the old build is still running. Run `dotnet build week-04/Lab --no-incremental`, then run the desk again. |
| `MSB1003: Specify which project or solution file to use` | The command ran without its week in front. It's always `dotnet test week-04/Lab.Checks`. |

The [troubleshooting table in the notes](../lecture-notes.md#-troubleshooting) covers the rest.

## 🚀 Done early?

None of these are checked.

- ⭐ **How long is the whole rotation?** Give `Rotation` a property called `TotalSeconds` that adds up every song's `Seconds` with a loop. Print it under the table. In week 9 a loop like that becomes one line.
- **A second rule for `Artist`.** Make it refuse a name shorter than two characters, as well as a blank. Then add a song by `X`, and see what the table shows.
- **Close one more way in.** `Rotation.Add` takes any song. Make it turn away a song whose `Seconds` is still 0, so your `banana` song never gets loaded.

**Prev:** [Week 3 Lab — The Night's Log](../../week-03/lab/) · **Next:** [Week 4 Homework — Your Own Topic](../homework.md)
