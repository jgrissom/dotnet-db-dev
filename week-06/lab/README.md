# Week 6 Lab — The Hour 📻

It's 4 AM at **KDXR 88.1, "The Owl."** An hour of radio is not only songs. It's a song, then the station saying its own name, then an ad that Pham's Bakery paid for, then the weather. Those are four different kinds of things, and they all go out in one hour, in order.

Your desk has a list for that hour. Right now only one thing on it can say what it is, and the desk says the hour is zero minutes long.

Tonight you fix the songs, add the station ident and the ad, and write the loop that puts all of it on the air.

**"The desk" is the program you work on in these labs.** It's what the DJ runs in the terminal during a shift. When a step says *run the desk*, it means run that program. **The hour** is the list of what goes on the air from 4 to 5 AM.

**In class this lab comes in five blocks**, one after each part of the demo. Each block ends at a note that says *In class, stop here*. **In-class target: all five checks green.** Working at home? Ignore the stop notes and carry straight on.

> [!NOTE]
> **Missed week 5, or didn't finish the lab?** You're not behind. Tonight's folder comes with everything it needs, including a finished switchboard.

## The tasks

**Run the checks after every task, before you start the next one.** Each task turns exactly one more check green, so the number tells you where you are.

**Commit every time a check goes green.** It's three clicks in the Source Control view, and each task gives you the message to paste. Nobody collects this lab. It's practice for the homework, where [your commits are graded](../homework.md#commit-as-you-go).

| # | Check | What to do |
|---|-------|------------|
| 1 | `TheDeskStillAnswers` | Copy the week in, and look at the hour. Nothing to write. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `ASongKnowsHowToBeScheduled` | [A song says what it is](../lecture-notes.md#keeping-a-promise), and what the DJ reads. **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `TheIdentIsAnItemToo` | The station ident [makes the same promise](../lecture-notes.md#a-promise-you-already-keep). **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `AndSoIsTheAd` | So does the ad, and [its count goes down](../lecture-notes.md#the-same-method-four-different-jobs). **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `TheHourRunsItself` | [One loop adds up the hour](../lecture-notes.md#a-class-that-holds-a-list-of-a-promise), and one loop puts it on the air. **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

**Check:** `Check1_TheDeskStillAnswers`

Nothing to write in this one. You copy the week in, commit it, and look at the hour.

#### Part 1: copy the week in

**1. Check that you have both folders.** `dotnet-db-coursework` is open in VS Code, and `dotnet-db-starters` sits next to it on your machine. Missing one? [Make the coursework folder](../../week-01/setup-guide.md#then-make-the-folder-that-repo-will-hold), or [clone the starters](../../week-01/setup-guide.md#then-clone-the-starters), then come back.

**2. Get this week from the starters repo.** `` Ctrl+` `` opens the terminal at the top of your repo, which is where every command runs.

```bash
git -C ../dotnet-db-starters pull
```

**3. Copy this week in — one command, from the same terminal:**

```bash
cp -r ../dotnet-db-starters/week-06 .
```

The `.` on the end means **right here** — the top of your repo. Same line on Mac and Windows.

> [!CAUTION]
> **Run it once.** If a `week-06` folder is already there, this replaces what's inside it — **your own work included, without asking**.

<details>
<summary><b>Command didn't work, or you need a do-over?</b> Your file manager does the same job — and it asks first.</summary>

1. Open `dotnet-db-starters`, and find the folder **`week-06`**.
2. **Copy** it (⌘C / Ctrl+C) — **not a drag**, which *moves* it out of the clone.
3. Open `dotnet-db-coursework` → **Paste**.

</details>

It appears in your VS Code Explorer immediately:

```
dotnet-db-coursework/      ← your VS Code window, all semester
├─ week-01/
├─ …
├─ week-05/
└─ week-06/                ← the folder you just copied in
   ├─ Lab/                 ← the desk — tonight's work happens in here
   └─ Lab.Checks/          ← the lab's checks — read-only, never edit
```

**4. Save it with the buttons, before you change anything.** Open the Source Control view. Then:

- Hold the mouse over the word **Changes** and click the **+**. That stages every file.
- Click in the message box and paste this:

  ```text
  week 6: starter
  ```

- Click **✓ Commit**, then **Sync Changes**.

> [!NOTE]
> **The view is empty, or Sync has nowhere to go?** Your repository from week 1's homework isn't set up — [its Part 2](../../week-01/homework.md#part-2--put-it-under-git-before-you-write-anything-graded) does that. **The buttons are the same commands you already know**, so the terminal does the same job whenever they misbehave:
>
> ```bash
> git add .
> git commit -m "week 6: starter"
> ```
>
> ```bash
> git push
> ```

**5. Reload the window.** Open the Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>), type `reload`, and choose **`Developer: Reload Window`**.

VS Code looked for the projects in this folder when you opened it, and `week-06` wasn't here yet. Reloading makes it look again.

**6. Run the checks:**

```bash
dotnet test week-06/Lab.Checks
```

**1 / 5.** Check 1 is the first five weeks, which came in finished. The other four are tonight.

> [!CAUTION]
> **Every command names its week.** It's `dotnet test week-06/Lab.Checks` and `dotnet run --project week-06/Lab`, with the week in front. Forget the week and you'll get `MSB1003`. Add the week and go again.

> [!NOTE]
> **In class, stop here.** Part 2 comes after the next part of the demo. Working at home? Carry straight on.

#### Part 2: look at the hour

**7. Run the desk:**

```bash
dotnet run --project week-06/Lab
```

Type your name when it asks `DJ on duty:`. The desk draws the hour:

```
╭─────────┬──────────────────────────────────────────────┬────────╮
│ KIND    │ CUE                                          │ LENGTH │
├─────────┼──────────────────────────────────────────────┼────────┤
│ ?       │ (nothing to cue)                             │ 3:47   │
│ ?       │ (nothing to cue)                             │ 4:12   │
│ WEATHER │ clear, four below, wind out of the northwest │ 0:45   │
│ ?       │ (nothing to cue)                             │ 5:31   │
╰─────────┴──────────────────────────────────────────────┴────────╯
4 items - 0:00 on the clock.
```

The three rows with a question mark are songs. The **CUE** column is what the DJ reads when that row comes up, and a song doesn't have one yet. The weather row is the only one that says what it is.

**8. Type `a`.** That's supposed to put the hour on the air. Nothing goes out. Then type `q` to end the shift.

**9. Open `week-06/Lab/IScheduleItem.cs` and read it.** It isn't a class. It's an **interface**: a list of [what a thing has to be able to answer](../lecture-notes.md#an-interface-is-a-promise) before it can go in the hour. It asks for four things: `Kind`, `Cue`, `Seconds` and `Play()`.

**10. Open `week-06/Lab/WeatherBed.cs` and find all four of them.** Then look at the first line of the class, `public class WeatherBed : IScheduleItem`. The colon is where the class promises to have them. This class came in finished, so you can use it as an example all night.

**That's all of Task 1. Don't write any code yet.** This table is for reference: it shows which files the later tasks use.

| File | When you use it |
|---|---|
| `week-06/Lab/Song.cs` | **Task 2.** One song. It already makes the promise, and two of its answers are blank |
| `week-06/Lab/StationId.cs` | **Task 3.** The station saying its own name |
| `week-06/Lab/Ad.cs` | **Task 4.** An ad somebody paid for |
| `week-06/Lab/Hour.cs` | **Task 5.** The class that holds the hour. `Add`, `Count` and `All` come finished |
| `week-06/Lab/Program.cs` | **Tasks 3 and 4 turn on one line each.** Change nothing else in it |
| `week-06/Lab/IScheduleItem.cs`, `week-06/Lab/WeatherBed.cs` | **Read them, never edit them.** They're finished |
| `week-06/Lab/DeskLog.cs`, `PhoneCall.cs`, `MeterReading.cs` | **Never edit them.** Your instructor finishes them during the demo, and Tasks 2, 3 and 5 each start by copying in the new versions |
| `week-06/Lab/Broadcast.cs`, `Rotation.cs`, `Caller.cs`, `Switchboard.cs` | **Never edit them.** They're finished |
| `week-06/Lab.Checks/` | **Never edit it.** You run it at the end of every task |

> [!NOTE]
> **In class, stop here.** Task 2 comes after the next part of the demo. Working at home? Carry straight on.

### Task 2 in full

**Check:** `Check2_ASongKnowsHowToBeScheduled`

This task has two parts. First you copy in the files your instructor just finished. Then you make a song say what it is.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's four files into your lab:**

```bash
cp ../dotnet-db-starters/demo/week-06/ILogEntry.cs week-06/Lab/
cp ../dotnet-db-starters/demo/week-06/PhoneCall.cs week-06/Lab/
cp ../dotnet-db-starters/demo/week-06/MeterReading.cs week-06/Lab/
cp ../dotnet-db-starters/demo/week-06/DeskLog.cs week-06/Lab/
```

> [!NOTE]
> **Working at home? Copy one more file:**
>
> ```bash
> cp ../dotnet-db-starters/demo/week-06/TowerCheck.cs week-06/Lab/
> ```
>
> Your instructor writes this one later in the class, and the finished `DeskLog.cs` uses it.

**3. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-06/Lab --no-incremental
```

**4. Run the desk.** Type your name, then `l` for the log, then `q`:

```bash
dotnet run --project week-06/Lab
```

```
  00:40  CALL   Dorothy called the desk
  01:00  METER  transmitter at 4950 watts
  01:25  CALL   Teodoro called the desk
  02:05  CALL   Dorothy called the desk
```

The log is what happened on the desk tonight. The calls and the meter readings are in one list now, in order. *(Working at home, your copy is the finished one, so the first line is a check of the tower lights.)*

#### Part 2: a song says what it is

**5. Open `week-06/Lab/Song.cs` and find the comment `TODO — Task 2`.** Two lines are under it:

```csharp
    public string Kind => "?";

    public string Cue => "(nothing to cue)";
```

**6. Change `Kind` so it says what a song is, in one word.** Use `SONG`.

**7. Change `Cue` so it gives the title and the artist.** Use a `$"..."` string with `Title` and `Artist` in it.

⚠️ **Change only those two lines.** The interface asks for four things, and `Song` already has the other two. `Seconds` and `Play()` have been in this file since week 4.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

`week-06/Lab/WeatherBed.cs` has the same two lines with its own answers. Here they are for a song:

```csharp
public string Kind => "SONG";

public string Cue => $"{Title} - {Artist}";
```

</details>

[The notes explain what a class has to do once it makes the promise](../lecture-notes.md#keeping-a-promise).

**8. Save the file, then run the desk.** Type your name, then `q`:

```bash
dotnet run --project week-06/Lab
```

```
│ SONG    │ Nightjar - The Lamplighters                  │ 3:47   │
│ SONG    │ Slack Water - Marguerite Vance               │ 4:12   │
│ WEATHER │ clear, four below, wind out of the northwest │ 0:45   │
│ SONG    │ Long Way Round - The Ferrymen                │ 5:31   │
╰─────────┴──────────────────────────────────────────────┴────────╯
4 items - 0:00 on the clock.
```

**Three rows changed, and you didn't touch the loop that draws them.** That loop is in `Program.cs`, and it never mentions a song.

> [!NOTE]
> **Your words can be different from these.** The checks want a title and an artist in a song's cue. They don't compare your wording to this page.

**9. Run the checks:**

```bash
dotnet test week-06/Lab.Checks
```

**2 / 5.** Checks 1 and 2 are green.

**10. Commit it**, with the same three clicks as in Task 1:

```text
week 6 lab: a song knows how to be scheduled
```

> [!NOTE]
> **In class, stop here.** Task 3 comes after the next part of the demo. Finished early? Open `week-06/Lab/PhoneCall.cs` and `week-06/Lab/MeterReading.cs`, and find the three things [`ILogEntry` asks for](../lecture-notes.md#one-list-one-loop) in each one. Working at home? Carry straight on.

### Task 3 in full

**Check:** `Check3_TheIdentIsAnItemToo`

At the top of every hour, the station has to say its own name on the air. That's called the **station ident**. It takes twelve seconds, and it isn't a song. So it's a class of its own.

#### Part 1: copy in your instructor's files

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's two files into your lab:**

```bash
cp ../dotnet-db-starters/demo/week-06/TowerCheck.cs week-06/Lab/
cp ../dotnet-db-starters/demo/week-06/DeskLog.cs week-06/Lab/
```

**3. Rebuild the desk so it uses the new files:**

```bash
dotnet build week-06/Lab --no-incremental
```

(Working at home, you copied these at Task 2. Copying them again changes nothing.)

**4. Run the desk.** Type your name, then `l`, then `q`:

```bash
dotnet run --project week-06/Lab
```

```
  00:05  TOWER  tower lights are on
  00:40  CALL   Dorothy called the desk
  01:00  METER  transmitter at 4950 watts
```

**5. Open `week-06/Lab/TowerCheck.cs` and read it.** It's a new kind of thing for the log. You're about to write a new kind of thing for the hour, the same way.

#### Part 2: write the ident

**6. Open `week-06/Lab/StationId.cs`. Make the promise.** Put `: IScheduleItem` after the class name:

```csharp
public class StationId : IScheduleItem
```

**7. Build it now, before you write anything else:**

```bash
dotnet build week-06/Lab
```

```
error CS0535: 'StationId' does not implement interface member 'IScheduleItem.Kind'
error CS0535: 'StationId' does not implement interface member 'IScheduleItem.Cue'
error CS0535: 'StationId' does not implement interface member 'IScheduleItem.Seconds'
error CS0535: 'StationId' does not implement interface member 'IScheduleItem.Play()'
```

**Those four errors are your to-do list.** Each one names something the class promised and doesn't have yet.

**8. Write the four of them**, inside the class, where the `TODO — Task 3` comment is:

- **`Kind`** is one word: `IDENT`. It has to be different from a song's.
- **`Cue`** is what the DJ says. The class already has that in `Words`, so `Cue` hands back `Words`.
- **`Seconds`** is always `12`.
- **`Play()`** counts how many times the ident has been on the air. It needs a number to count with. Make a property called `TimesAired` with `{ get; private set; }`, and have `Play()` add one to it. It's the same pair as `PlaysTonight` and `Play()` in `Song.cs`.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public int TimesAired { get; private set; }

public string Kind => "IDENT";

public string Cue => Words;

public int Seconds => 12;

public void Play()
{
    TimesAired++;
}
```

</details>

[The notes explain why `Cue => Words` is enough](../lecture-notes.md#a-promise-you-already-keep).

**9. Turn it on.** Open `week-06/Lab/Program.cs` and find the line that starts `// hour.Add(new StationId`. Delete the `//` and the space after it. Now the hour has an ident in it.

**10. Save both files, then run the desk.** Type your name, then `q`:

```bash
dotnet run --project week-06/Lab
```

```
│ IDENT   │ KDXR 88.1, The Owl                           │ 0:12   │
│ SONG    │ Nightjar - The Lamplighters                  │ 3:47   │
│ SONG    │ Slack Water - Marguerite Vance               │ 4:12   │
│ WEATHER │ clear, four below, wind out of the northwest │ 0:45   │
│ SONG    │ Long Way Round - The Ferrymen                │ 5:31   │
╰─────────┴──────────────────────────────────────────────┴────────╯
5 items - 0:00 on the clock.
```

**There's a new row at the top, and the loop that draws the rows didn't change.**

**11. Run the checks:**

```bash
dotnet test week-06/Lab.Checks
```

**3 / 5.** Checks 1, 2 and 3 are green.

**12. Commit it:**

```text
week 6 lab: the ident is an item too
```

### Task 4 in full

**Check:** `Check4_AndSoIsTheAd`

Pham's Bakery paid for **three** ads tonight. Every time the ad goes on the air, there's one fewer left.

**1. Open `week-06/Lab/Ad.cs`. Make the promise**, the same way as in Task 3: put `: IScheduleItem` after the class name.

**2. Build it, and read the to-do list:**

```bash
dotnet build week-06/Lab
```

It's the same four errors, for `Ad` this time.

**3. Write the four of them**, inside the class, where the `TODO — Task 4` comment is:

- **`Kind`** is one word that no other kind uses: `AD`.
- **`Cue`** has to give the sponsor's name, and how many are left. The class has `Sponsor`, `Copy` (the words of the ad) and `Remaining`.
- **`Seconds`** is always `30`.
- **`Play()`** takes one off `Remaining`.

⚠️ **`Remaining` never goes below zero.** The bakery paid for three. So `Play()` asks `if (Remaining > 0)` before it takes one off.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

`\"` puts a quotation mark inside a string.

```csharp
public string Kind => "AD";

public string Cue => $"{Sponsor} - \"{Copy}\" ({Remaining} left)";

public int Seconds => 30;

public void Play()
{
    if (Remaining > 0)
    {
        Remaining--;
    }
}
```

</details>

[The notes compare the four `Play()` methods](../lecture-notes.md#the-same-method-four-different-jobs).

**4. Turn it on.** In `week-06/Lab/Program.cs`, find the line that starts `// hour.Add(new Ad`, and delete the `//` and the space after it.

**5. Save both files, then run the desk.** Type your name, then `q`:

```bash
dotnet run --project week-06/Lab
```

```
│ IDENT   │ KDXR 88.1, The Owl                           │ 0:12   │
│ SONG    │ Nightjar - The Lamplighters                  │ 3:47   │
│ AD      │ Pham's Bakery - "open at five" (3 left)      │ 0:30   │
│ SONG    │ Slack Water - Marguerite Vance               │ 4:12   │
│ WEATHER │ clear, four below, wind out of the northwest │ 0:45   │
│ SONG    │ Long Way Round - The Ferrymen                │ 5:31   │
╰─────────┴──────────────────────────────────────────────┴────────╯
6 items - 0:00 on the clock.
```

**Six rows, and four different classes.** The clock still says `0:00`. That's Task 5.

**6. Run the checks:**

```bash
dotnet test week-06/Lab.Checks
```

**4 / 5.** Only check 5 is left.

**7. Commit it:**

```text
week 6 lab: and so is the ad
```

> [!NOTE]
> **In class, stop here.** Task 5 comes after the next part of the demo. Finished early? Try item 1 of [⭐ Done early?](#-done-early), or help the person next to you. Working at home? Carry straight on.

### Task 5 in full

**Check:** `Check5_TheHourRunsItself`

The hour has everything in it. In this task it adds up how long it is, and then it goes on the air.

#### Part 1: copy in your instructor's file

**1. Get the newest files from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**2. Copy your instructor's `DeskLog.cs` over yours:**

```bash
cp ../dotnet-db-starters/demo/week-06/DeskLog.cs week-06/Lab/
```

**3. Rebuild the desk so it uses the new file:**

```bash
dotnet build week-06/Lab --no-incremental
```

**4. Run the desk.** Type your name, then `l`, then `q`. Read the line under the log:

```bash
dotnet run --project week-06/Lab
```

```
Transmitter: 4900 watts at the last reading.
```

That number comes from `LastWatts`, at the bottom of `DeskLog.cs`.

#### Part 2: how long is the hour?

**5. Open `week-06/Lab/Hour.cs` and find `public int TotalSeconds => 0;`.** It answers zero every time, so the clock says `0:00`.

**6. Replace that line with a property that has a loop in it.** `=> 0` has no room for a loop, so it becomes `get { ... }`:

- Start with `int total = 0;`.
- Go through everything in the hour: `foreach (IScheduleItem item in _items)`.
- Inside the loop, add `item.Seconds` to the total.
- After the loop, hand the total back.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public int TotalSeconds
{
    get
    {
        int total = 0;

        foreach (IScheduleItem item in _items)
        {
            total += item.Seconds;
        }

        return total;
    }
}
```

</details>

[The notes have another loop in the same shape](../lecture-notes.md#a-class-that-holds-a-list-of-a-promise).

**7. Save the file, then run the desk.** Type your name, then `q`. Read the line under the table:

```bash
dotnet run --project week-06/Lab
```

```
6 items - 14:57 on the clock.
```

**That's 14 minutes and 57 seconds of radio.**

#### Part 3: put it on the air

**8. In `week-06/Lab/Hour.cs`, find `public List<string> Run()`.** It hands back an empty list. That's why typing `a` puts nothing on the air. The desk prints one line for each string in the list.

**9. Replace `return new List<string>();` with these steps, in this order:**

- **Make a list to fill:** `List<string> aired = new List<string>();`
- **Go through everything in the hour**, with the same `foreach` as before. The next two steps go inside the loop.
- **Play it:** `item.Play();`
- **Add its line to the list.** The line is the `Kind`, then ` - `, then the `Cue`: `aired.Add($"{item.Kind} - {item.Cue}");`
- **After the loop, hand the list back:** `return aired;`

⚠️ **Call `Play()` before you read `Cue`.** An ad's cue says how many are left. If you read it first, the desk prints the count from before the ad went out.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

```csharp
public List<string> Run()
{
    List<string> aired = new List<string>();

    foreach (IScheduleItem item in _items)
    {
        item.Play();
        aired.Add($"{item.Kind} - {item.Cue}");
    }

    return aired;
}
```

</details>

[The notes explain why the list is made before the loop](../lecture-notes.md#making-a-list-to-hand-back).

**10. Save the file, then run the desk.** Type your name, then `a`, then `q`:

```bash
dotnet run --project week-06/Lab
```

```
  ON AIR  IDENT - KDXR 88.1, The Owl
  ON AIR  SONG - Nightjar - The Lamplighters
  ON AIR  AD - Pham's Bakery - "open at five" (2 left)
  ON AIR  SONG - Slack Water - Marguerite Vance
  ON AIR  WEATHER - clear, four below, wind out of the northwest (read)
  ON AIR  SONG - Long Way Round - The Ferrymen
```

**Six things went on the air, from one loop.** The ad says `2 left`, and the weather says it's been read. Each class did its own `Play()`, and your loop never says which class it's playing.

**11. Run the checks:**

```bash
dotnet test week-06/Lab.Checks
```

**5 / 5.** 🎉

**12. Commit it:**

```text
week 6 lab: the hour runs itself
```

> [!NOTE]
> **In class:** if your lab is done, [start the homework](../homework.md#part-1--catch-up-then-branch) while your instructor is in the room. Do Part 1 before you leave. [Now try to break it](#now-try-to-break-it) and [⭐ Done early?](#-done-early) are there if you want more.

---

## Now try to break it

Your hour works. Spend a few minutes trying to break it:

```bash
dotnet run --project week-06/Lab
```

- Type `a` four times. What does the ad say the fourth time? Is that what a station should do?
- Type `r`, call as `Dorothy`, and ask for song **2**. Then type `h`. Where did her song go, and how long is the hour now?
- Type `r`, then a name, and then only <kbd>Enter</kbd> when it asks for the song.
- Type `m`, and then a word where the desk wants a number.
- Type `r` and call as `Ray`. Then type `l`. Where is his call in the log?

> [!TIP]
> **Found something odd?** Decide whether it's a mistake in your code, or a question about what the desk *should* do. Both are worth finding.

## ⭐ Done early?

1. **A jingle.** Write a `Jingle` class: six seconds long, with a name. Make it an `IScheduleItem`, and add one to the hour in `Program.cs`. [Nothing else should have to change](../lecture-notes.md#a-new-kind-costs-one-class).
2. **Your own interface.** A caller can ask for a song. They can't ask for an ad or the weather. Write an interface called `IRequestable` with one member, and put it on `Song` and nothing else. [The notes show how one is written](../lecture-notes.md#an-interface-is-a-promise). The homework has you write one too, so this is good practice.
3. **Only the songs.** Give `Hour` a `Songs()` that hands back just the songs. [You need `is` for this one](../lecture-notes.md#when-one-kind-is-different).
4. **Too long.** Give `Hour` a `bool Overruns` that says whether it's longer than 3600 seconds.
5. **The longest thing in the hour.** Give `Hour` a `LongestItem()`. What should it hand back when the hour is empty? In **week 9** that whole loop becomes one line.

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `MSB1003: Specify which project` | You're at the top of your repo and didn't name the week. `dotnet test week-06/Lab.Checks`. |
| `CS0535: '...' does not implement interface member` | You made the promise, and that member isn't written yet. There's one error for each. [Use it as a to-do list](../lecture-notes.md#keeping-a-promise). |
| `CS0246: The type or namespace name 'TowerCheck' could not be found` | You have the newer `DeskLog.cs`, and it uses a file you haven't copied. Run Task 3's step 2. |
| `CS0246: The type or namespace name 'ILogEntry' could not be found` | One of the four files in Task 2's step 2 didn't get copied. Run all four lines again. |
| `CS1503: ... cannot convert from 'Ad' to 'IScheduleItem'` | You turned the line on in `Program.cs`, and the class hasn't made the promise. Put `: IScheduleItem` after the class name. |
| `CS0501: 'Ad.Play()' must declare a body` | You copied `void Play();` out of the interface. [In a class it needs braces and code](../lecture-notes.md#an-interface-is-a-promise). |
| `CS0161: ... not all code paths return a value` | A `return` is inside the loop, and it goes after it. |
| `CS1525` or `CS1002` near `TotalSeconds` | You put a loop after `=>`. [It has to be `get { ... }`](../lecture-notes.md#a-class-that-holds-a-list-of-a-promise). |
| The desk doesn't show what your instructor's files should do | The copy landed but the old build is still running. `dotnet build week-06/Lab --no-incremental`, then run it again. |
| `cp: ... No such file or directory` | The file isn't in your starters clone yet. Run the `git -C ../dotnet-db-starters pull` line again. In class, your instructor may still be pushing it. |
| The songs still say `?` | `Kind` still says `"?"` in `Song.cs`, or the file isn't saved. |
| The clock still says `0:00` | `TotalSeconds` still says `=> 0`. That's Task 5, Part 2. |
| `a` puts nothing on the air | `Run()` still hands back an empty list. That's Task 5, Part 3. |
| The ident or the ad isn't in the table | Its line in `Program.cs` still has `//` in front of it. |
| The ad says `-1 left` | `Play()` takes one off without asking first. It needs `if (Remaining > 0)`. |
| The ad says `3 left` when it goes on the air | You read `Cue` before you called `Play()`. Swap the two lines. |
| `dotnet test` passes but the hour looks wrong | Run the desk again and read the table. The checks never look at `Program.cs`. |
| Red squiggles on code you copied in | VS Code hasn't seen the new files yet. **`Developer: Reload Window`.** If `dotnet build week-06/Lab` works, your code is fine. |
| Not sure why the log needed an interface at all | [One list holds one type](../lecture-notes.md#one-list-holds-one-type-and-that-is-the-problem), and [a list of `object` can't answer anything](../lecture-notes.md#object-holds-anything-and-promises-nothing). |

**Prev:** [Week 5 Lab — The Switchboard](../../week-05/lab/) · **Next:** [Week 6 Homework — Two Kinds of Rows](../homework.md)
