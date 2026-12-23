# Week 2 Homework

**Due:** before the start of Week 3's class.
**Submit via Canvas:** the URL of your **private** `dotnet-db-coursework` repo — same URL as last week. (Submitting it again just confirms which repo I grade.)

## Part 1 — Finish the lab (nobody collects this)

[The lab](lab/README.md) ends with all five checks green, and a desk you can't crash by typing:

```bash
dotnet test week-02/Lab.Checks
```

```
Test Run Successful.
Total tests: 5
     Passed: 5
```

> [!IMPORTANT]
> **Didn't get all five in class? Finish them first.** The lab's Tasks 2 to 5 are the guided version of what Part 2 asks you to do on your own station, with the same tools.

## Part 2 — Your station answers the phone (graded)

Last week you invented a station. **This week it gets a request line:** a greeting, a name for callers who won't give one, and a call-in contest that can survive any answer a human gives it.

> [!TIP]
> **Keep [`lecture-notes.md`](lecture-notes.md) open while you work.** Every requirement links to the section that shows it done, and the [troubleshooting appendix](lecture-notes.md#appendix-troubleshooting) names this week's actual crashes.

### Set it up

There's almost nothing to set up — the `week-02` folder you copied in for the lab **already contains your homework's starting point**: a `Homework` project waiting to become your station, and `Homework.Checks` beside it.

**1. Get back to your coursework window.** Still open on `dotnet-db-coursework` from the lab? You're there. Otherwise: **VS Code → File → Open Folder → `dotnet-db-coursework` → Open**, then the terminal with **`` Ctrl+` ``** — it opens standing at the top, where every command below runs.

> [!NOTE]
> **No `week-02` folder inside it?** You haven't copied the week in yet — [do Task 1 of the lab first](lab/README.md#task-1-in-full). It's one copy out of `dotnet-db-starters` and it brings the whole week in, this homework's starting point included.

**2. Carry your `Station` class forward** — [one copy command](lecture-notes.md#carrying-a-class-forward), from the terminal:

```bash
cp week-01/Homework/Station.cs week-02/Homework/
```

**Commit that before you write anything new.** It takes two seconds and it buys something specific: **a line in your history between *what I carried forward* and *what I wrote this week*.** Open your repo in week 9 and you can still tell them apart — and if the copy went to the wrong place, you find out now, against a clean history, instead of untangling it from an hour of new work.

*(It's the same move week 1 made, committing the lab before you built your station.)*

```bash
git add .
```

```bash
git commit -m "week 2: station carried forward"
```

> [!NOTE]
> **No week 1 `Station.cs` to copy?** Type the minimum and move on — the file is `week-02/Homework/Station.cs`, the call sign rules are [week 1's](../week-01/homework.md) (four capitals, starting K or W), and this is the whole file:
> ```csharp
> public static class Station
> {
>     public static string CallSign()
>     {
>         return "KRVN";   // yours, not mine
>     }
> }
> ```

> [!CAUTION]
> **The folder names are still not suggestions.** The checks find your project by the name `Homework`, `Homework.Checks` stays *beside* it (never inside), and I run the same checks against your repo. Rename anything and nothing can find your work.

### Write it

**3. Make a `Switchboard` class in its own file.** In the Explorer, right-click the `week-02/Homework` folder → *New File…* → name it `Switchboard.cs`. ⚠️ **Put every method inside the class, and none in `Program.cs`**, because the checks can't call a method written on its own there. This is the whole file. **The blanks in it fail on purpose:** paste it as it is and two checks stay red. The blanks are where your station shows up, and each one says which check it fails:

```csharp
public static class Switchboard
{
    // TODO — Task 2. This one ships written. Read it: the call sign is CALLED,
    //   not retyped, which is the only reason it still works after week 1.
    public static string Greeting()
    {
        return $"{Station.CallSign()} request line, what'll it be?";
    }

    // TODO — Task 3. Fails Check3_ACallerCanBeNobody until the blank is filled.
    public static string CallerName(string? typed)
    {
        if (string.IsNullOrWhiteSpace(typed))
        {
            return "";   // ← invent your station's word for a caller who won't say.
                         //   Blank fails the check, on purpose.
        }
        return typed.Trim();
    }

    // TODO — Task 4. Fails Check4_TheContestCantBeCrashed.
    public static int LuckyCallerNumber()
    {
        return 0;   // ← your contest's number, 1 to 100. Zero fails, on purpose.
    }

    // TODO — Task 4. Fails Check4_TheContestCantBeCrashed.
    public static bool IsWinner(string? typed)
    {
        // Parse what they typed — the tool that never throws — then compare it
        // with LuckyCallerNumber(). The notes show it done; so does the lab's Task 3.
        return false;
    }
}
```

**Every command in this assignment runs from your terminal in `dotnet-db-coursework`, naming the week.** **Tasks 1 to 4 only run the checks.** Nothing in `Program.cs` calls your methods yet, so running the program would only show the placeholder line it came with. After Task 4 you replace `Program.cs`, and then you run it.

| # | Check | What to do |
|---|---|---|
| 1 | `TheStationCameForward` | *(already green — you carried `Station.cs` over in **Set it up**)* **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `TheGreetingSaysWhoYouAre` | Paste the shape above. The greeting ships written — read why. **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `ACallerCanBeNobody` | Your station's word for a caller who won't say. **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `TheContestCantBeCrashed` | The lucky number, and a comparison that can't be crashed. **[Task 4 in full ↓](#task-4-in-full)** |

**The count goes `1 → 2 → 3 → 4`** — you start at 1, because carrying your station forward already earned one.

### Task 1 in full

**Check:** `Check1_TheStationCameForward`

**Nothing new to write.** You did this in **Set it up**: `Station.cs` is now in `week-02/Homework/`, and your call sign came with it.

```bash
dotnet test week-02/Homework.Checks
```

**1 of 4.** ⚠️ **Still 0?** The copy didn't land — re-read Set it up, step 2. Everything below builds on that file being there.

### Task 2 in full

**Check:** `Check2_TheGreetingSaysWhoYouAre`

Paste the `Switchboard` shape above into `week-02/Homework/Switchboard.cs`. **`Greeting()` arrives finished** — this task is about reading it, not writing it.

- It must contain **your call sign**, and it gets it [by calling `Station.CallSign()`](lecture-notes.md#carrying-a-class-forward) rather than retyping the letters.
- ⚠️ **That is the whole reason it still works.** You wrote the call sign once, last week, in another file — and this week's greeting picks it up without knowing what it says. Retype the letters here instead and you now have two places that claim to know your station's name.

```bash
dotnet test week-02/Homework.Checks
```

**2 of 4.**

**Commit it:**

```bash
git add .
```

```bash
git commit -m "week 2: switchboard"
```

### Task 3 in full

**Check:** `Check3_ACallerCanBeNobody`

`CallerName(string? typed)` returns the name your station puts against a call.

- A real name comes back **trimmed**.
- `null`, empty, or whitespace-only gets **your invented no-name default** — non-blank, the same answer for all three, [and it must not crash](lecture-notes.md#readline-and-null).
- **The no-name default is a writing assignment as much as a code one.** *"a voice in the dark"*, *"the 2 AM mystery"*, *"caller unknown"* — it's your station's house style. It just can't be blank.

```bash
dotnet test week-02/Homework.Checks
```

**3 of 4.**

### Task 4 in full

**Check:** `Check4_TheContestCantBeCrashed`

**Two methods, one check** — a lucky number nobody can win is not a contest.

`LuckyCallerNumber()` returns your contest's winning caller number, **1 to 100**.

`IsWinner(string? typed)` returns `true` only when the typed text parses to exactly that number.

- Build it [on `TryParse`](lecture-notes.md#parse-believes-tryparse-asks), so words, blanks and `null` lose **without throwing**.
- ⚠️ **`IsWinner` works the winning number out from `LuckyCallerNumber()`.** Type the number in twice and the two can disagree — and the check says so by name. Same single-source-of-truth rule as last week's sign-off countdown.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

This is the second method. Replace `FILL_THIS_IN` with a call to your method that returns the winning number. It won’t build until you do.

```csharp
public static bool IsWinner(string? typed)
{
    return int.TryParse(typed, out int number) && number == FILL_THIS_IN;
}
```

</details>

```bash
dotnet test week-02/Homework.Checks
```

**4 of 4.**

**Commit it:**

```bash
git add .
```

```bash
git commit -m "week 2: the contest holds"
```

### Then make it answer

**`week-02/Homework/Program.cs` opens the line.** The starter ships it with a placeholder line — replace the whole file with this. Small on purpose; every decision lives in `Switchboard.cs`:

```csharp
Console.WriteLine(Switchboard.Greeting());

Console.Write("Who's calling? ");
string caller = Switchboard.CallerName(Console.ReadLine());

Console.Write("And what caller number are you? ");
string? claimed = Console.ReadLine();

if (Switchboard.IsWinner(claimed))
{
    Console.WriteLine($"{caller}, you're caller {Switchboard.LuckyCallerNumber()} - you win.");
}
else
{
    Console.WriteLine($"Not this time, {caller}.");
}
```

> [!IMPORTANT]
> **Your program gets run with nobody typing.** The grader answers every prompt by pressing Enter and then goes quiet — so `ReadLine` hands your code empty strings and then `null`. Built like the above, that's fine: a blank caller gets your default, a blank number loses the contest, the program exits cleanly. **[No loops that re-ask until the input is valid](lecture-notes.md#ask-once-answer-gracefully)** — a program that won't take no for an answer never finishes, and 2 of tonight's points are "runs cleanly when fed nothing but Enter."

The program first — it's the half the checks never look at:

```bash
dotnet run --project week-02/Homework
```

**Each method has one call that proves it works.** Take these four, one per run — the answers are yours, so I can only tell you what should *happen*:

| At *Who's calling?* | At *what caller number* | What should happen |
|---|---|---|
| your own name | your lucky number | the greeting says **your call sign**, and you **win** |
| `  spaces round it  ` | any number | the name comes back **trimmed** |
| **press Enter, type nothing** | **press Enter, type nothing** | **your** no-name default, and you lose — **no crash** |
| any name | `abc` | you lose — **no crash** |

⚠️ **Row three is the one worth two points.** Read on:

> [!IMPORTANT]
> **Now run it the way I will run it: press Enter at every prompt and type nothing else.** That is exactly what the grader does — it answers each question with a bare newline and then stops typing. **If your program crashes on that, it scores 0 for "builds and runs" no matter how green your checks are.** A program that only survives sensible answers has not been tested; it's been humored.

If anything does crash, [the appendix names it](lecture-notes.md#appendix-troubleshooting).

Then let the checks have their say:

```bash
dotnet test week-02/Homework.Checks
```

**Commit again once it survives everything you threw at it:**

```bash
git add .
```

```bash
git commit -m "week 2: the request line holds"
```

## Part 3 — Repo hygiene (graded)

⚠️ **Not optional, and not the end of the homework: 3 of tonight's 20 points live in this part** — the README is 1 and the commits are 2. It's about ten minutes.

**Hygiene is scored every week from now on** — and because your `.gitignore` has been guarding the door since your very first commit, most of it is already true. Tonight adds a README and the commit habit.

**You're already standing where all of this happens.** Your window is the top of the repo — the Explorer can make files at the root, and the terminal is where every `git` command runs. Nothing to open, nothing to change.

> [!NOTE]
> **Never connected this folder to GitHub at all?** Do [week 1's Part 2](../week-01/homework.md#part-2--put-it-under-git-before-you-write-anything-graded) first — it makes the repo, connects it, and adds me as a collaborator. Then come back here.

**1. Check your repo with two commands.** If you ran these in class, run them again now.

What's changed but not saved:

```bash
git status
```

And what's tracked that never should have been:

```bash
git ls-files -i -c --exclude-standard
```

`status` should be quiet (or list only tonight's real work), and the second command should print **nothing** — it asks git one question, *is anything committed that my `.gitignore` says to ignore?*, so a `bin/`, an `obj/` or a stray `.user` file would all turn up here. If something *did* slip in, [the eviction drill from the demo](lecture-notes.md#the-eviction-when-its-already-pushed) fixes it with three commands and a push.

**2. A `README.md` at the repo root** — [who you are, what this is, a line per week](lecture-notes.md#a-readme-for-your-repo). In the Explorer, **click the empty space below the file list first** so it lands at the root, then New File → `README.md`. Then commit it — from the Source Control view if you like; the buttons are the verbs now:

```
week 2: readme
```

**3. Three or more commits touching `week-02/Homework/`**, with messages that mean something. ⚠️ **Only commits that change your homework project count** — tonight's lab commits don't, so this measures the graded work. **If you followed the parts above you already have four** — station carried forward, switchboard, the contest, the request line. *(The README commit is a good habit but it lives at the repo root, so it doesn't count toward the three.)* `week 2 lab`, `switchboard working`, `readme` tells a story; `a`, `b`, `asdf` doesn't. I read these. (A good habit: commit whenever something works — right after the setup, and again when a check goes green — so you always have a working version to go back to.)

```bash
git push
```

## Part 4 — Check it before you submit ✅

Same terminal, same place it's been all night. **One last run first**, because two points ride on it and no check will ever tell you:

```bash
dotnet run --project week-02/Homework
```

**Then the checks — these are the same ones I run.**

```bash
dotnet test week-02/Homework.Checks
```

```
Test Run Successful.
Total tests: 4
     Passed: 4
```

Then look at your repo **on GitHub** the way I will: no `bin/` or `obj/` anywhere, a README on the front page, and a commit history that says what happened.

## 🆘 Stuck?

- **`error CS0103: The name 'FILL_THIS_IN' does not exist in the current context`** — you pasted one of the *Show me the shape* hints and its blank is still there. The sentence above the hint says what goes in it.
- **The checks can't find `Station`** — it didn't make the trip. `Station.cs` goes **inside** `Homework/`, next to `Program.cs`, and the class stays `public` and spelled `Station`.
- **The checks can't find `Switchboard`** — same rules: `public`, exact spelling, and the file inside `Homework/`.
- **`NullReferenceException` in `CallerName`** — `.Trim()` before the nothing-test. [Test first.](lecture-notes.md#readline-and-null)
- **`FormatException` in `IsWinner`** — that's `int.Parse` believing a caller. [`TryParse` asks.](lecture-notes.md#parse-believes-tryparse-asks)
- **Check 3 says your defaults disagree** — `null`, `""` and `"   "` must all get the same answer; `IsNullOrWhiteSpace` makes that automatic.
- **Check 4 says the right number loses** — `IsWinner` compares against a typed-in number instead of `LuckyCallerNumber()`, and they disagree.
- **A generated file shows up tracked on GitHub** — something slipped past the ignore file at some point. [The eviction drill](lecture-notes.md#the-eviction-when-its-already-pushed) clears it in three commands.
- **`fatal: not a git repository`** — your terminal wandered out of the repo (a leftover `cd`?). Close it and open a fresh one (`` Ctrl+` ``) — it starts back at the top, where git lives.
- The [troubleshooting appendix](lecture-notes.md#appendix-troubleshooting) covers the rest.

## 📊 Grading (20 pts)

| Item | Points | Checked by |
|------|--------|------------|
| Your `Station` class came forward — call sign still four capitals, K or W | 2 | `dotnet test` |
| `Greeting()` names your station — built by calling `Station.CallSign()` | 2 | `dotnet test` |
| `CallerName()` trims real names and has a default for nobody — nothing crashes | 3 | `dotnet test` |
| `IsWinner()` survives any answer — your number wins, lies lose, nothing throws | 4 | `dotnet test` |
| Private coursework repo still reachable (same URL as week 1) | 1 | your repo |
| The program builds and runs without crashing — even when fed nothing but Enter | 2 | your repo |
| `bin/` and `obj/` tracked **nowhere** in the repo — the `.gitignore` holding | 3 | your repo |
| 3+ commits touching `week-02/Homework/` 👀 | 2 | your repo |
| `README.md` at the repo root that says whose repo this is 👀 | 1 | your repo |

*The explain-it standard applies — I ask a couple of people in person each week. This week's likely questions: "you add a file's name to `.gitignore` after you committed the file — why is it still in your repository?", "what does `IsWinner` return for `null`, and where in your code does that get decided?", and "why can't your program loop until the caller types a real number?"*

## 📖 Reading for next week (~10 min)

Week 3 is **collections** — the station starts keeping a list, and you find out what it costs to keep one in memory.

- Go look at [GitHub's official `.gitignore` for Visual Studio](https://github.com/github/gitignore/blob/main/VisualStudio.gitignore). It's several hundred lines. Yours is four, and both are correct — answer for yourself: **what would have to be true about a project for it to need all the rest?**
- Then, in your own week 2 program: take three calls in a row by running it three times. **Where are the first two calls while the third one is happening?** Write your answer down and bring it. (It's a trick question. That's the point.)
