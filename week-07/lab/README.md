# Week 7 Lab — The Update 📻

It's 4 AM at **KDXR 88.1, "The Owl."** The desk's software updated itself overnight. The release notes say it improved four things.

It broke four things. The clock leaves out a zero. Pham's Bakery gets ads it didn't pay for. Dorothy's calls don't get counted. And the desk says one thing about an ad after it plays something else.

Tonight you fix all four. For each one you **write a test first, run it and watch it fail, then fix the code and watch it pass.**

**"The desk" is the program you work on in these labs.** It's what the DJ runs in the terminal during a shift. When a step says *run the desk*, it means run that program.

**In class this lab comes in five blocks**, one after each part of the demo. Each block ends at a note that says *In class, stop here*. **In-class target: all five checks green, and a test of your own for each bug.** Working at home? Ignore the stop notes and carry straight on.

> [!NOTE]
> **Missed week 6, or didn't finish the lab?** You're not behind. Tonight's folder comes with everything it needs, including a finished hour.

> [!NOTE]
> **Looking for the log and the meter?** They were for week 6 only, so this week's desk doesn't have them. The songs, the callers and the hour are all still here.

## The tasks

**You run two test projects tonight, and they answer different questions:**

| Command | Whose tests | What it tells you |
|---|---|---|
| `dotnet test week-07/Lab.Tests` | **Yours.** You add one in each task | Does the rule you wrote down hold? |
| `dotnet test week-07/Lab.Checks` | The lab's checks. You never edit them | Is the desk fixed? It goes from 1 to 5 |

**Commit every time a check goes green.** It's three clicks in the Source Control view, and each task gives you the message to paste. Nobody collects this lab. It's practice for the homework, where [your commits are graded](../homework.md#commit-as-you-go).

| # | Check | What to do |
|---|-------|------------|
| 1 | `TheDeskStillAnswers` | Copy the week in, look for the damage, and read two tests. Nothing to write. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `TheClockPadsItsSeconds` | The clock leaves out a zero. **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `ABuyNeverGoesBelowZero` | The bakery gets free ads. **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `TakeHandsBackTheCallerOnTheBoard` | Dorothy's calls don't get counted. **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `TheDeskPrintsWhatActuallyAired` | The desk is one ad behind. **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

**Check:** `Check1_TheDeskStillAnswers`

Nothing to write in this one. You copy the week in, commit it, look for the damage, and read two tests.

#### Part 1: copy the week in

**1. Check that you have both folders.** `dotnet-db-coursework` is open in VS Code, and `dotnet-db-starters` sits next to it on your machine. Missing one? [Make the coursework folder](../../week-01/setup-guide.md#then-make-the-folder-that-repo-will-hold), or [clone the starters](../../week-01/setup-guide.md#then-clone-the-starters), then come back.

**2. Get this week from the starters repo.** `` Ctrl+` `` opens the terminal at the top of your repo, which is where every command runs.

```bash
git -C ../dotnet-db-starters pull
```

**3. Copy this week in — one command, from the same terminal:**

```bash
cp -r ../dotnet-db-starters/week-07 .
```

The `.` on the end means **right here** — the top of your repo. Same line on Mac and Windows.

> [!CAUTION]
> **Run it once.** If a `week-07` folder is already there, this replaces what's inside it — **your own work included, without asking**.

<details>
<summary><b>Command didn't work, or you need a do-over?</b> Your file manager does the same job — and it asks first.</summary>

1. Open `dotnet-db-starters`, and find the folder **`week-07`**.
2. **Copy** it (⌘C / Ctrl+C) — **not a drag**, which *moves* it out of the clone.
3. Open `dotnet-db-coursework` → **Paste**.

</details>

It appears in your VS Code Explorer immediately. **This week it holds three projects:**

```
dotnet-db-coursework/      ← your VS Code window, all semester
├─ week-01/
├─ …
├─ week-06/
└─ week-07/                ← the folder you just copied in
   ├─ Lab/                 ← the desk — four of its files have a bug
   ├─ Lab.Tests/           ← YOURS — the tests you write tonight go in here
   └─ Lab.Checks/          ← the lab's checks — read-only, never edit
```

**4. Save it with the buttons, before you change anything.** Open the Source Control view. Then:

- Hold the mouse over the word **Changes** and click the **+**. That stages every file.
- Click in the message box and paste this:

  ```text
  week 7: starter
  ```

- Click **✓ Commit**, then **Sync Changes**.

> [!NOTE]
> **The view is empty, or Sync has nowhere to go?** Your repository from week 1's homework isn't set up — [its Part 2](../../week-01/homework.md#part-2--put-it-under-git-before-you-write-anything-graded) does that. **The buttons are the same commands you already know**, so the terminal does the same job whenever they misbehave:
>
> ```bash
> git add .
> git commit -m "week 7: starter"
> ```
>
> ```bash
> git push
> ```

**5. Reload the window.** Open the Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>), type `reload`, and choose **`Developer: Reload Window`**.

VS Code looked for the projects in this folder when you opened it, and `week-07` wasn't here yet. Until you reload, you may see red squiggles under `[Fact]` and `Assert` in a file that's fine.

**6. Run the checks:**

```bash
dotnet test week-07/Lab.Checks
```

**1 / 5.** Check 1 is everything the update didn't touch. The four red ones are the four bugs.

> [!CAUTION]
> **Every command names its week.** It's `dotnet test week-07/Lab.Tests` and `dotnet run --project week-07/Lab`, with the week in front. Forget the week and you'll get `MSB1003`. Add the week and go again.

**7. Run the desk.** Type your name when it asks `DJ on duty:`, and read the hour:

```bash
dotnet run --project week-07/Lab
```

```
│ IDENT   │ KDXR 88.1, The Owl                           │ 0:12   │
│ SONG    │ Nightjar - The Lamplighters                  │ 3:47   │
│ AD      │ Pham's Bakery - "open at five" (3 left)      │ 0:30   │
│ SONG    │ Slack Water - Marguerite Vance               │ 4:12   │
│ WEATHER │ clear, four below, wind out of the northwest │ 0:45   │
│ SONG    │ Long Way Round - The Ferrymen                │ 5:31   │
╰─────────┴──────────────────────────────────────────────┴────────╯
6 items - 14:57 on the clock.
```

**There are four bugs in this program, and this screen shows none of them.**

**8. Type `a` five times.** Each `a` puts the whole hour on the air. Watch the ad's line. The fifth time, it says this:

```
  ON AIR  AD - Pham's Bakery - "open at five" (-1 left)
```

That's one of the four. The bakery can't have minus one ads left. Type `q` to end the shift.

> [!NOTE]
> **In class, stop here.** Part 2 comes after the next part of the demo. Working at home? Carry straight on.

#### Part 2: read two tests

**9. Open `week-07/Lab.Tests/DeskTests.cs` and read the test in it.** It came with the folder. It's a method with `[Fact]` on it, and one line that checks an answer. [The notes explain each part](../lecture-notes.md#a-fact-set-the-scene-do-the-thing-check-the-answer).

**10. Run it:**

```bash
dotnet test week-07/Lab.Tests
```

**1 passed.** Its name is `TheStationKnowsItsOwnName`. Yours go under it, in the same file.

**11. Open `week-07/Lab.Checks/DeskChecks.cs`, and find `Check3_ABuyNeverGoesBelowZero`.** You still can't edit this file. [You can read it now](../lecture-notes.md#the-bill-for-testable-shape). It's a class, with methods that have `[Fact]` on them.

Check 3 checks two things, and both have to be right:

- **An ad with 3 plays, played once.** There should be 2 left.
- **An ad with 1 play, played three times.** There should be 0 left, and not a number below zero.

Each `Assert.True` in it has a second part, a long string. That's the message you read when the check fails.

**That's all of Task 1. Don't write any code yet.** This table is for reference: it shows which files the later tasks use.

| File | When you use it |
|---|---|
| `week-07/Lab.Tests/DeskTests.cs` | **Tasks 2 to 5.** Every test you write tonight goes in this file |
| `week-07/Lab/Broadcast.cs` | **Task 2.** One line is wrong |
| `week-07/Lab/Ad.cs` | **Task 3.** One line is missing |
| `week-07/Lab/Switchboard.cs` | **Task 4.** One method is wrong |
| `week-07/Lab/Hour.cs` | **Task 5.** Two lines are in the wrong order |
| `week-07/Lab/Drawing.cs` | **Never edit it.** Your instructor fixes it during the demo, and Tasks 2 and 3 each start by copying in the new version |
| Everything else in `week-07/Lab/` | **Never edit it.** It's finished, and the update didn't touch it |
| `week-07/Lab.Checks/` | **Never edit it.** You run it at the end of every task |

> [!NOTE]
> **In class, stop here.** Task 2 comes after the next part of the demo. Working at home? Carry straight on.

### Task 2 in full

**Check:** `Check2_TheClockPadsItsSeconds`

This task has two parts. First you copy in the files your instructor just finished. Then you write a test for the clock, and fix it.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's two files into your lab.** One is the drawing, and the other is its test:

```bash
cp ../dotnet-db-starters/demo/week-07/Drawing.cs week-07/Lab/
cp ../dotnet-db-starters/demo/week-07/DrawingTests.cs week-07/Lab.Tests/
```

**3. Rebuild so it uses the new files:**

```bash
dotnet build week-07/Lab.Tests --no-incremental
```

**4. Run your test project:**

```bash
dotnet test week-07/Lab.Tests
```

**2 passed.** Yours has your instructor's test in it now. Keep `week-07/Lab.Tests/DrawingTests.cs` open while you write your own.

#### Part 2: test the clock, then fix it

**5. See the bug.** Run the desk and type your name. Then type `r`, then `Dorothy`, then `2`. Then type `h` to see the hour again, and read the last line. Then type `q`:

```bash
dotnet run --project week-07/Lab
```

```
7 items - 19:9 on the clock.
```

**It should say `19:09`.** Every other time on the screen has two digits after the colon.

You only see this bug when the seconds are under ten. Ask for song 1 or 3 instead, and the clock looks right. The bug is still there. A test can ask about the same time on every run.

**6. Write the test.** One method makes every time on this desk: `Broadcast.Clock`. You give it a number of seconds, and it gives you the text. In `week-07/Lab.Tests/DeskTests.cs`, put this under the `TODO — Task 2` comment:

```csharp
    [Fact]
    public void TheClockPadsItsSeconds()
    {
        Assert.Equal("?", Broadcast.Clock(?));
    }
```

**7. Fill in the two question marks.** It won't build until you do.

- **The second one is a number of seconds.** Use `605`. That's ten minutes and five seconds, so the seconds are under ten.
- **The first one is what the clock should say for that number.** [What you expect goes first](../lecture-notes.md#the-assert-family).

⚠️ **The number matters.** A test that asks about `893` passes with the bug still in, because 893 is `14:53` and that already has two digits. [Picking the right value is the hard part](../lecture-notes.md#what-a-test-cannot-see).

**8. Run your tests. This one should fail:**

```bash
dotnet test week-07/Lab.Tests
```

```
   Assert.Equal() Failure: Strings differ
Expected: "10:05"
Actual:   "10:5"
```

**That's what you want.** The test can see the bug. [Read it one line at a time](../lecture-notes.md#reading-a-failure): what you expected, then what the code said. If yours passed, check that you used `605`.

**9. See it happen in the debugger.** You don't need the debugger to write or run a test. It's a good way to see *why* one fails. It takes about three minutes, and it doesn't change any code.

1. Open `week-07/Lab/Broadcast.cs` and find `public static string Clock`.
2. Click just left of the line number on `return $"{seconds / 60}:{seconds % 60}";`. A red dot appears. The program will stop there.
3. Go back to `DeskTests.cs`. Just above `public class DeskTests`, click **Debug All Tests**. If you see **Debug Test** above your own test, that works too.
4. The debugger stops at your red dot. In the **Variables** pane on the left, `seconds` is `605`.
5. Open the **Debug Console**, next to the Terminal tab at the bottom (<kbd>⇧⌘Y</kbd> / <kbd>Ctrl⇧Y</kbd>). Type this and press Enter:

   ```
   $"{seconds / 60}:{seconds % 60}"
   ```

   It answers `"10:5"`. That's the bug.
6. Now try the fix, before you put it in the code. Type this and press Enter:

   ```
   $"{seconds / 60}:{seconds % 60:00}"
   ```

   It answers `"10:05"`. The `:00` means *use at least two digits, and put a zero in front if you need one*.
7. Press **Stop** (<kbd>⇧F5</kbd> / <kbd>Shift+F5</kbd>). Then click the red dot to remove it.

**10. Fix the code.** Open `week-07/Lab/Broadcast.cs` and search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd>. There's one hit:

```text
[scheduler update]
```

The update marked every line it changed with that comment. Make `Clock` look like this:

```csharp
    public static string Clock(int seconds)
    {
        return $"{seconds / 60}:{seconds % 60:00}";
    }
```

**11. Save both files, then run the desk.** Type the same things as in step 5: your name, `r`, `Dorothy`, `2`, `h`, `q`:

```bash
dotnet run --project week-07/Lab
```

```
7 items - 19:09 on the clock.
```

**12. Run your tests again:**

```bash
dotnet test week-07/Lab.Tests
```

**3 passed.** You didn't change the test. You changed the code.

**13. Run the checks:**

```bash
dotnet test week-07/Lab.Checks
```

**2 / 5.** Checks 1 and 2 are green.

**14. Commit it**, with the same three clicks as in Task 1:

```text
week 7 lab: the clock pads its seconds
```

> [!NOTE]
> **In class, stop here.** Task 3 comes after the next part of the demo. Finished early? Try item 2 of [⭐ Done early?](#-done-early), or help the person next to you. Working at home? Carry straight on.

### Task 3 in full

**Check:** `Check3_ABuyNeverGoesBelowZero`

Pham's Bakery paid for three ads tonight. The desk will play more than that.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's two files into your lab:**

```bash
cp ../dotnet-db-starters/demo/week-07/Drawing.cs week-07/Lab/
cp ../dotnet-db-starters/demo/week-07/WinnerTests.cs week-07/Lab.Tests/
```

**3. Rebuild so it uses the new files:**

```bash
dotnet build week-07/Lab.Tests --no-incremental
```

**4. Run your test project:**

```bash
dotnet test week-07/Lab.Tests
```

**4 passed.** `WinnerTests.cs` is the test your instructor wrote for the second bug.

#### Part 2: test the ad, then fix it

**5. See the bug.** Run the desk and type your name. Type `a` five times, and watch the ad's line. Then type `q`:

```bash
dotnet run --project week-07/Lab
```

The last three times, it says these:

```
  ON AIR  AD - Pham's Bakery - "open at five" (1 left)
  ON AIR  AD - Pham's Bakery - "open at five" (0 left)
  ON AIR  AD - Pham's Bakery - "open at five" (-1 left)
```

**6. Write the test**, under the `TODO — Task 3` comment in `DeskTests.cs`. [It has three parts](../lecture-notes.md#a-fact-set-the-scene-do-the-thing-check-the-answer), like the ones your instructor wrote:

- **Set it up.** Make an ad that's paid for **one** play, and keep it in a variable:

  ```csharp
  Ad ad = new Ad(sponsor: "Pham's Bakery", copy: "open at five", runs: 1);
  ```

- **Do the thing.** Play it **twice**, with `ad.Play();`. The bakery paid for the first one and not the second.
- **Check the answer.** Use `Assert.Equal`. The ad's `Remaining` should be `0`.

Start it with `[Fact]` and `public void`, and name it after the rule it checks. `ABuyStopsAtZero` is one good name. Yours can be different.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
[Fact]
public void ABuyStopsAtZero()
{
    Ad ad = new Ad(sponsor: "Pham's Bakery", copy: "open at five", runs: 1);

    ad.Play();
    ad.Play();

    Assert.Equal(0, ad.Remaining);
}
```

</details>

**7. Run your tests. This one should fail:**

```bash
dotnet test week-07/Lab.Tests
```

```
Expected: 0
Actual:   -1
```

**8. Fix the code.** Open `week-07/Lab/Ad.cs` and search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd>. There's one hit:

```text
[scheduler update]
```

`Play()` takes one off without asking if there are any left. Make it look like this:

```csharp
    public void Play()
    {
        if (Remaining > 0)
        {
            Remaining--;
        }
    }
```

[The notes explain why the test comes before the fix](../lecture-notes.md#red-then-green).

**9. Save both files, then run the desk.** Type your name, `a` five times, then `q`:

```bash
dotnet run --project week-07/Lab
```

```
  ON AIR  AD - Pham's Bakery - "open at five" (0 left)
  ON AIR  AD - Pham's Bakery - "open at five" (0 left)
```

It stops at zero and stays there.

**10. Run your tests again:**

```bash
dotnet test week-07/Lab.Tests
```

**5 passed.**

**11. Run the checks:**

```bash
dotnet test week-07/Lab.Checks
```

**3 / 5.** Checks 1, 2 and 3 are green.

**12. Commit it:**

```text
week 7 lab: a buy never goes below zero
```

### Task 4 in full

**Check:** `Check4_TakeHandsBackTheCallerOnTheBoard`

This bug is the hardest one to see, because the desk looks like it's working.

**1. See the bug.** Run the desk and type your name. Type `r`, then `Dorothy`, then `2`. Then type `c` for the switchboard, and `q`:

```bash
dotnet run --project week-07/Lab
```

```
│ CALLER  │ CALLS │ ASKED FOR │
├─────────┼───────┼───────────┤
│ Dorothy │ 3     │ -         │
│ Bex     │ 1     │ -         │
│ Teodoro │ 1     │ -         │
```

Dorothy just called and asked for a song. **Her row still says 3 calls, and there's no song.**

When somebody calls, the desk asks the switchboard for that caller with `Take`. The update changed `Take` so it makes a **new** `Caller` every time, with the same name. The call and the song went to that new one, and the Dorothy on the switchboard never changed.

**2. Write the test**, under the `TODO — Task 4` comment in `DeskTests.cs`. It has the same three parts:

- **Set it up.** Make a `Switchboard` in a variable called `board`. Make a `Caller` named `"Dorothy"` in a variable called `dorothy`. Put her on the board with `board.Add(dorothy);`.
- **Do the thing.** Call `board.Take("Dorothy")`, and keep the answer in a variable called `took`.
- **Check the answer.** `Assert.Same(dorothy, took);` asks if [these two are the same object](../lecture-notes.md#the-assert-family). Under it, `Assert.Equal(1, dorothy.CallsTonight);` checks that her call was counted.

`TakeHandsBackTheCallerOnTheBoard` is one good name.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
[Fact]
public void TakeHandsBackTheCallerOnTheBoard()
{
    Switchboard board = new Switchboard();
    Caller dorothy = new Caller("Dorothy");
    board.Add(dorothy);

    Caller took = board.Take("Dorothy");

    Assert.Same(dorothy, took);
    Assert.Equal(1, dorothy.CallsTonight);
}
```

</details>

**3. Run your tests. This one should fail:**

```bash
dotnet test week-07/Lab.Tests
```

```
   Assert.Same() Failure: Values are not the same instance
Expected: Caller { CallsTonight = 0, Favorite = null, Name = "Dorothy" }
Actual:   Caller { CallsTonight = 1, Favorite = null, Name = "Dorothy" }
```

**Read those two lines.** Both names are Dorothy, and the number of calls is different. So there are two Dorothys, and the call went to the wrong one.

**4. Fix the code.** Open `week-07/Lab/Switchboard.cs` and search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd>. There's one hit:

```text
[scheduler update]
```

`Take` should look for the caller first, and only make a new one when nobody has that name. Replace the whole `Take` method with this:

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

**5. Save both files, then run the desk.** Type the same things as in step 1: your name, `r`, `Dorothy`, `2`, `c`, `q`:

```bash
dotnet run --project week-07/Lab
```

```
│ Dorothy │ 4     │ Slack Water │
```

Her fourth call is on her own row, and so is the song.

**6. Run your tests again:**

```bash
dotnet test week-07/Lab.Tests
```

**6 passed.**

**7. Run the checks:**

```bash
dotnet test week-07/Lab.Checks
```

**4 / 5.** Checks 1 to 4 are green.

**8. Commit it:**

```text
week 7 lab: take hands back the caller on the board
```

> [!NOTE]
> **In class, stop here.** Task 5 comes after the break. Finished early? Try item 1 of [⭐ Done early?](#-done-early), or help the person next to you. Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_TheDeskPrintsWhatActuallyAired`

**1. See the bug.** Run the desk and type your name. Type `a` once, then `q`:

```bash
dotnet run --project week-07/Lab
```

```
  ON AIR  IDENT - KDXR 88.1, The Owl
  ON AIR  SONG - Nightjar - The Lamplighters
  ON AIR  AD - Pham's Bakery - "open at five" (3 left)
  ON AIR  SONG - Slack Water - Marguerite Vance
  ON AIR  WEATHER - clear, four below, wind out of the northwest
  ON AIR  SONG - Long Way Round - The Ferrymen
```

**Two of those lines are wrong.** The bakery paid for three ads and one just played, so it should say `(2 left)`. And the weather was just read on the air, so its line should end with `(read)`.

It's one bug. The desk writes each line down *before* it plays the item, and it should do that after. The loop is in `Hour.Run()`.

**2. Write the test**, under the `TODO — Task 5` comment in `DeskTests.cs`. The setup is bigger this time, because you need an hour with an ad in it. Here are the first two parts:

```csharp
Hour hour = new Hour();
Ad ad = new Ad(sponsor: "Pham's Bakery", copy: "open at five", runs: 3);
hour.Add(ad);

List<string> aired = hour.Run();
```

**The check is yours:**

- `Run()` hands back a list of lines. **`aired[0]` is the first line**, and the ad is the only thing in this hour, so that's the ad's line. [The notes have another test that works this way](../lecture-notes.md#asserting-on-something-a-method-hands-back).
- **Use `Assert.Contains`.** It takes two things: the piece of text you're looking for, then the whole line.
- **Decide which piece of text to look for.** The bakery paid for three, and one just played. What should the line say?

`TheDeskPrintsWhatAired` is one good name.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
[Fact]
public void TheDeskPrintsWhatAired()
{
    Hour hour = new Hour();
    Ad ad = new Ad(sponsor: "Pham's Bakery", copy: "open at five", runs: 3);
    hour.Add(ad);

    List<string> aired = hour.Run();

    Assert.Contains("(2 left)", aired[0]);
}
```

</details>

**3. Run your tests. This one should fail:**

```bash
dotnet test week-07/Lab.Tests
```

```
   Assert.Contains() Failure: Sub-string not found
String:    "AD - Pham's Bakery - "open at five" (3 le"···
Not found: "(2 left)"
```

The message cuts the line short, and you can still see the `3`.

**4. Fix the code.** Open `week-07/Lab/Hour.cs` and search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd>. There's one hit:

```text
[scheduler update]
```

The two lines under that comment are in the wrong order. Swap them, so the item plays first:

```csharp
            item.Play();
            aired.Add($"{item.Kind} - {item.Cue}");
```

**5. Save both files, then run the desk.** Type your name, `a`, then `q`:

```bash
dotnet run --project week-07/Lab
```

```
  ON AIR  IDENT - KDXR 88.1, The Owl
  ON AIR  SONG - Nightjar - The Lamplighters
  ON AIR  AD - Pham's Bakery - "open at five" (2 left)
  ON AIR  SONG - Slack Water - Marguerite Vance
  ON AIR  WEATHER - clear, four below, wind out of the northwest (read)
  ON AIR  SONG - Long Way Round - The Ferrymen
```

Both lines are right now.

**6. Run your tests again:**

```bash
dotnet test week-07/Lab.Tests
```

**7 passed.** Five are in your file, and two came from your instructor.

**7. Run the checks:**

```bash
dotnet test week-07/Lab.Checks
```

**5 / 5.** All green.

**8. Commit it:**

```text
week 7 lab: the desk prints what aired
```

## Now try to break it

Your desk works, and you have tests that say so. Spend a few minutes trying to break both.

**First the desk:**

```bash
dotnet run --project week-07/Lab
```

- Type `a` six times. Where does the bakery's count stop?
- Type `r` and call as `Dorothy`. Then type `r` again and call as `dorothy`, with a small d. Type `c`. How many rows does she have? Is that a bug? The database weeks come back to this one.
- Type `d`, then a name that isn't on the switchboard. Then type `w` and a number that's too big.

**Then your tests:**

1. Open `week-07/Lab/Broadcast.cs`, and take the `:00` back out of `Clock`. Save it.
2. Run `Lab.Tests`, then `Lab.Checks`. Does your test catch it? Does check 2?
3. Put the `:00` back, and run both again.

> [!TIP]
> **Did your test miss it?** Then it isn't checking what you think it is. [Make every test fail once](../lecture-notes.md#make-it-fail-once), so you know that it can.

## ⭐ Done early?

1. **A test for the weather.** Make a `WeatherBed`, and check that `Aired` is false. Play it once, and check that `Aired` is true and that its `Cue` has `(read)` in it. This one passes the first time, so [make it fail once](../lecture-notes.md#make-it-fail-once).
2. **A test for sunrise.** `Broadcast.MinutesUntilSunrise` takes an hour and a minute. Write a test that asks about 4:30, and another that asks about midnight.
3. **One test, two bugs.** Make an hour with an ad in it that's paid for one play. Run the hour twice. Check the ad's `Remaining`, and check the lines. Which of tonight's bugs would this test have caught?
4. **Keep these tests.** In **week 9** you rewrite loops like the ones in `Hour` as one line each. Tests like these tell you if the new line does the same job as the old loop.

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `MSB1003: Specify which project` | You're at the top of your repo and didn't name the week. `dotnet test week-07/Lab.Tests`. |
| **Your test passes and the bug is still there** | It asks about a value the bug gets right, like `893` for the clock. [Pick one the bug gets wrong](../lecture-notes.md#what-a-test-cannot-see), and see it fail before you fix anything. |
| Your new test isn't in the list | It's missing its `[Fact]`, or the file isn't saved. |
| `Total tests` is one or two lower than this page says | You skipped the `cp` lines in Task 2 or Task 3. Your own tests are fine without them. |
| `CS1001: Identifier expected` | There's still a `?` in the clock test. Fill in both. |
| `CS0246: The type or namespace name 'FactAttribute' could not be found` | You're writing the test in a file in `Lab/`. Tests go in `week-07/Lab.Tests/DeskTests.cs`. |
| `CS0106: The modifier 'public' is not valid for this item` | You pasted a test inside another test. Each one goes after the closing `}` of the one before it. |
| Red squiggles under `Assert` or `[Fact]`, but `dotnet test` works | VS Code hasn't seen the new project yet. **`Developer: Reload Window`.** Your code is fine. |
| `Expected` shows the wrong value and `Actual` shows the right one | The two parts of your `Assert.Equal` are swapped. [What you expect goes first](../lecture-notes.md#the-assert-family). |
| `Assert.Same() Failure` after you fixed Task 4 | `Take` still makes a `new Caller` when it already found one. Only the `if` should make one. |
| Your Task 5 test still fails after the fix | Look at what else is in your hour. If you added a song first, `aired[0]` is the song. |
| Your test passes and the check fails | Your test asks an easier question than the check does. Read the check's message. It says what it asked. |
| The check passes and your test fails | Read your own assert first. [A test can be wrong too](../lecture-notes.md#what-a-test-cannot-see). |
| `dotnet test` passes but the desk looks wrong | Run the desk again and read the screen. No test looks at `Program.cs`. |
| The debugger never stops | Check that the red dot is on the `return` line. If it is, run **`Developer: Reload Window`** and try again. |
| `cp: ... No such file or directory` | The file isn't in your starters clone yet. Run the `git -C ../dotnet-db-starters pull` line again. In class, your instructor may still be pushing it. |
| Your instructor's test fails after you copy it in | The old build is still running, or `Drawing.cs` didn't get copied. Run both `cp` lines and the `dotnet build` line again. |

**Prev:** [Week 6 Lab — The Hour](../../week-06/lab/) · **Next:** [Week 7 Homework — Your Own Suite](../homework.md)
