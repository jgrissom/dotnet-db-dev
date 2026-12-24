# Week 6 Homework — Two Kinds of Rows 🗂️

**20 points · due before next class**

Your project prints a list, and every row on it is one of your records. This week the list gets a **heading**. The heading comes from `Registry`, and a registry isn't one of your records. So one list has to hold two different classes, and one loop has to print them both.

It's the same work as [the lab](lab/README.md), on your own topic.

> [!TIP]
> **Keep [`lecture-notes.md`](lecture-notes.md) open in a second tab.** Every task links to the section that shows it done, and the [troubleshooting section](lecture-notes.md#-troubleshooting) names this week's errors.

> [!NOTE]
> **Nothing you wrote in weeks 4 and 5 gets renamed.** `Registry` gains three members and your record gains two. Everything they had before stays exactly as it is.

---

## Part 1 — Catch up, then branch

Work in your **project** repo's window, not the coursework one. Every command runs in that window's terminal.

> [!NOTE]
> **No project repo yet?** Do [week 4's homework](../week-04/homework.md#part-2--the-repo-before-any-code) first, and then [week 5's](../week-05/homework.md). They make the repo and the `Registry` that everything below adds to.

**1. Go back to `main`:**

```bash
git checkout main
```

**2. Get last week's merge:**

```bash
git pull
```

You merged last week's pull request on GitHub. Your computer doesn't have the merge until you pull.

**3. Make this week's branch:**

```bash
git checkout -b the-promise
```

**4. Get this week's checks from the starters repo:**

```bash
git -C ../dotnet-db-starters pull
```

**5. Take last week's checks out and copy this week's in.** Two commands, in this order:

```bash
rm -r Project.Checks
```

```bash
cp -r ../dotnet-db-starters/project/week-06/Project.Checks .
```

This replaces the checks and nothing else. Your `Project` folder isn't touched.

**6. Run the checks:**

```bash
dotnet test Project.Checks
```

**1 of 5.** Check 1 is your work from weeks 4 and 5, and it's still right. The other four are this week.

> [!WARNING]
> **5 of 5 already?** You're running last week's checks. Run both commands in step 5 again, the `rm` and then the `cp`. This week's check 2 is called `Check2_YourRecordKeepsThePromise`.

---

## Part 2 — The code

**After every task, run the program first, then the checks.** The program shows you what your code does. The checks tell you whether it's right. The checks never look at `Program.cs`.

| # | Check | What to do |
|---|---|---|
| 1 | `WeeksFourAndFiveStillHold` | **Nothing to write.** It checks that weeks 4 and 5 are still right. |
| 2 | `YourRecordKeepsThePromise` | Write the interface, and your record keeps it. **[Tasks 2 and 3 in full ↓](#tasks-2-and-3-in-full)** |
| 3 | `EachRecordWritesItsOwnLine` | Two records write two different lines. **[Tasks 2 and 3 in full ↓](#tasks-2-and-3-in-full)** |
| 4 | `TheRegistryKeepsItToo` | Your registry keeps the same promise. **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `OneListHoldsThemBoth` | `Everything` hands back one list with both in it. **[Task 5 in full ↓](#task-5-in-full)** |

**The task numbers are the check numbers.** Tasks 2 and 3 are one piece of work, so you do them together, and your count goes **1 → 3 → 4 → 5**.

> [!IMPORTANT]
> **The code on this page says `Thing`, `Name` and `Visits`.** `Thing` is your record's name. `Name` is the property that `NewItem` fills in, and `Visits` is the number your record counts. Change them to yours every time you paste something. It won't build until you do.

### Tasks 2 and 3 in full

**Checks:** `Check2_YourRecordKeepsThePromise` and `Check3_EachRecordWritesItsOwnLine`

You write an interface called `IListed`. It says what a thing has to be able to answer before it can go on your list. Then your record makes the promise and keeps it. It's the same work as in [the lab's Task 3](lab/README.md#task-3-in-full).

**1. Make a new file, `Project/IListed.cs`, and paste this in:**

```csharp
public interface IListed
{
    string Kind { get; }
    string Line();
}
```

⚠️ **Don't change anything in it.** The checks look for these exact names. [An interface has no code in it](lecture-notes.md#an-interface-is-a-promise), so the two semicolons are right.

**2. Open your record's file and make the promise.** Put `: IListed` after the class name:

```csharp
public class Thing : IListed
```

**3. Build it now, before you write anything else:**

```bash
dotnet build Project
```

```
error CS0535: 'Thing' does not implement interface member 'IListed.Kind'
error CS0535: 'Thing' does not implement interface member 'IListed.Line()'
```

**Those two errors are [your to-do list](lecture-notes.md#keeping-a-promise).** Yours have your record's name in them.

**4. Add both members inside your record's class.** These build, and their answers are wrong on purpose:

```csharp
public string Kind => "?";

public string Line()
{
    return "";
}
```

**5. Paste this at the very end of `Program.cs`**, and change `Thing` to yours:

```csharp
Console.WriteLine();

foreach (Thing row in registry.All())
{
    Console.WriteLine($"{row.Kind,-14}{row.Line()}");
}
```

**6. Run it.** Your program still asks last week's question. Press <kbd>Enter</kbd> to skip it.

```bash
dotnet run --project Project
```

The last lines are:

```
?
?
?
```

There's one row for each record, and none of them says anything. The compiler only checks that the members are there. It can't tell that the answers are no use.

**7. Go back to your record and write the real answers:**

- **`Kind`** is one word for what your record is, like `LIGHTHOUSE` or `PAYPHONE`. It's the same word for every record.
- **`Line()`** is the rest of the row. Use a `$"..."` string with this record's own facts in it. ⚠️ **It has to include the name**, or nobody can tell which record the row is about.

**Nothing else in your record changes.** You only add these two.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the property that holds this record's name. It won't build until you do.

```csharp
public string Kind => "THING";

public string Line()
{
    return $"{FILL_THIS_IN} - {Visits} visits";
}
```

</details>

**8. Run it again:**

```bash
dotnet run --project Project
```

```
CLAW MACHINE  Bowling alley - 0 visits
CLAW MACHINE  Rest stop - 1 visits
CLAW MACHINE  Pizza place - 0 visits
```

**Each record writes its own line.** *(This one is about claw machines. Yours shows your records and your facts.)*

**9. Run the checks:**

```bash
dotnet test Project.Checks
```

**3 of 5.** Checks 1, 2 and 3 are green.

**10. Commit it:**

```bash
git add .
```

```bash
git commit -m "The records know how to be listed"
```

### Task 4 in full

**Check:** `Check4_TheRegistryKeepsItToo`

Now `Registry` makes the same promise. A registry isn't one of your records. It **holds** them. [It can go on the same list anyway](lecture-notes.md#a-promise-is-not-a-parent), because it can answer the same two questions. [A class can keep as many interfaces as you like](lecture-notes.md#one-parent-as-many-promises-as-you-like).

**1. Open `Registry.cs` and put `: IListed` after the class name:**

```csharp
public class Registry : IListed
```

**2. Add its two answers inside the class:**

- **`Kind`** is a different word from your record's. `REGISTRY` works.
- **`Line()`** is the heading for your list. It says what your project is about, and how many are on file. `Topic` and `Count` have both answers.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the property that says what your project is about. It won't build until you do.

```csharp
public string Kind => "REGISTRY";

public string Line()
{
    return $"{FILL_THIS_IN} - {Count} on file";
}
```

</details>

**3. Paste this at the very end of `Program.cs`:**

```csharp
Console.WriteLine();
Console.WriteLine($"{registry.Kind,-14}{registry.Line()}");
```

**4. Run it.** The last line is your heading:

```bash
dotnet run --project Project
```

```
REGISTRY      Every claw machine I have lost money to - 3 on file
```

**5. Run the checks:**

```bash
dotnet test Project.Checks
```

**4 of 5.** Only check 5 is left.

**6. Commit it:**

```bash
git add .
```

```bash
git commit -m "The registry writes its own heading"
```

### Task 5 in full

**Check:** `Check5_OneListHoldsThemBoth`

`Everything` hands back one list with the heading in it, and then every record.

**1. In `Registry.cs`, add this method inside the class.** It isn't finished. The list it hands back is empty:

```csharp
public List<IListed> Everything()
{
    List<IListed> listing = new List<IListed>();

    return listing;
}
```

**It's a `List<IListed>`, not a list of your records.** [That type is what lets it hold both classes](lecture-notes.md#one-list-one-loop).

**2. Paste this at the very end of `Program.cs`.** There's nothing in it to change:

```csharp
Console.WriteLine();
Console.WriteLine("Everything:");

foreach (IListed row in registry.Everything())
{
    Console.WriteLine($"{row.Kind,-14}{row.Line()}");
}
```

**3. Run it.** The last line is `Everything:`, with nothing under it:

```bash
dotnet run --project Project
```

**4. Go back to `Everything` and write these two steps**, between the line that makes the list and `return listing;`:

- **Add the registry itself.** Inside a class, the word `this` means [the object the method is running on](lecture-notes.md#everything-the-registry-has-to-show). Here that's your registry.
- **Go through every record in `_items`**, and add each one to `listing`.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the word for the registry itself. It won't build until you do.

```csharp
public List<IListed> Everything()
{
    List<IListed> listing = new List<IListed>();

    listing.Add(FILL_THIS_IN);

    foreach (Thing item in _items)
    {
        listing.Add(item);
    }

    return listing;
}
```

</details>

**5. Run it again:**

```bash
dotnet run --project Project
```

```
Everything:
REGISTRY      Every claw machine I have lost money to - 3 on file
CLAW MACHINE  Bowling alley - 0 visits
CLAW MACHINE  Rest stop - 1 visits
CLAW MACHINE  Pizza place - 0 visits
```

**One loop printed two different classes.** The loop never names your record or your registry. It asks each row for its `Kind` and its `Line()`.

**6. Run the checks:**

```bash
dotnet test Project.Checks
```

**5 of 5.** 🎉

**7. Commit it:**

```bash
git add .
```

```bash
git commit -m "One list holds them both"
```

---

## Part 3 — A `Program.cs` that shows it

You've added test lines to the end of `Program.cs` three times. In this part you replace the whole file with a tidy version.

**1. Write down your three names**, and any facts you gave them. You put them back in step 3.

**2. Open `Project/Program.cs`.** Select everything in it with `⌘A` / `Ctrl+A`, and paste this over it:

```csharp
var registry = new Registry();

registry.Add(registry.NewItem("the first one"));
registry.Add(registry.NewItem("the second one"));
registry.Add(registry.NewItem("the third one"));

// Find one, and use it.
Thing? known = registry.Find("the second one");
if (known != null)
{
    known.Visit();
}

Console.Write("Take one off (Enter to skip): ");
string? name = Console.ReadLine();
if (!string.IsNullOrWhiteSpace(name))
{
    Console.WriteLine(registry.Remove(name) ? "Removed." : "Nothing by that name.");
}

Console.WriteLine();

// The heading and every record, from one loop.
foreach (IListed row in registry.Everything())
{
    Console.WriteLine($"{row.Kind,-14}{row.Line()}");
}
```

**3. Make it yours.** Change `Thing`, change `Visit` to your own method, and put your real names and facts in. ⚠️ **`Find("the second one")` has to use a name you added**, spelled the same way.

> [!CAUTION]
> **Ask for input once at most, and never in a loop.** Your program gets graded by running it with nothing typed except Enter. A `while` loop that waits for a menu choice never ends, and a program that never ends gets no points for running.

**4. Run it.** When it asks, type one of your names. That record is gone from the list, and the number in the heading is one lower:

```bash
dotnet run --project Project
```

**5. Run it again, and only press <kbd>Enter</kbd> when it asks.** Nothing comes off, and it doesn't crash. This is how it gets graded.

**6. Run the checks:**

```bash
dotnet test Project.Checks
```

**Still 5 of 5.**

**7. Commit it:**

```bash
git add .
```

```bash
git commit -m "A program that shows all of it"
```

⚠️ **Don't skip this one.** `git push` only sends what you've committed.

---

## Part 4 — The pull request

**1. Push your branch:**

```bash
git push -u origin the-promise
```

**2. Open your repo on GitHub**, and click the **Compare & pull request** button near the top.

**3. Give it a title that says what changed.** Then scroll down and read the changed files.

**4. Click `Create pull request`.**

**5. Click `Merge pull request`, then `Confirm merge`.**

> [!CAUTION]
> **Not "Squash and merge", and not "Rebase and merge".** Neither one leaves a **merge commit**, and the merge commit is how your grade knows you did this. Using one of them costs 2 points for work you did.

**6. Back in VS Code, go back to `main` and get the merge:**

```bash
git checkout main
```

```bash
git pull
```

---

## Commit as you go

**Every task ends with a commit, and so does Part 3.** That's four, and three is the minimum for the points.

⚠️ **Only the commits on this week's branch count.** Committing straight to `main` loses the points for the commits and the points for the pull request.

---

## Submitting

**One URL in Canvas: your project repo.** It's the same one as last week.

---

## Grading — 20 points

| Points | What |
|---|---|
| 2 | Weeks 4 and 5 still hold — no public fields, `All()` still copies, `Find` and `Remove` still behave, `Topic` still says something |
| 3 | `IListed` exists, and your record keeps it — a `Kind` of its own and a `Line()` that names the record it is about |
| 2 | Two different records write two different lines, and both call themselves the same `Kind` |
| 3 | `Registry` keeps `IListed` as well — a different `Kind`, a different `Line()`, and it is not a kind of record |
| 2 | `Registry.Everything()` hands back one `List<IListed>` holding the registry's own line and every record it is actually holding |
| 1 | Public project repo exists at the URL you submitted, and clones |
| 2 | The program builds and runs without crashing — even when fed nothing but Enter |
| 1 | `bin/` and `obj/` tracked **nowhere** in the project repo — the `.gitignore` holding |
| 2 | 3+ commits on **this week's branch** 👀 *(meaningful messages are a judgment call)* |
| 2 | A merge commit on `main` — this week's branch → pull request → merge |

> [!NOTE]
> **Not on 3 after Tasks 2 and 3?** Still on **1**: your `Line()` probably hands back fixed text, so every record says the same thing. On **2**: your `Kind` probably still says `"?"`. Read what the red check says.

> [!WARNING]
> **A build failure zeroes all five checks at once.** One missing semicolon and none of them can run. Run `dotnet test Project.Checks` before you push, every time.

---

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `CS0103: The name 'FILL_THIS_IN' does not exist in the current context` | You pasted a hint and the blank is still in it. Read the line above the hint, and put your own code there. |
| `CS0246: The type or namespace name 'Thing' could not be found` | You pasted a block and didn't change `Thing` to your record's name. |
| `CS0535: '...' does not implement interface member '...'` | You wrote `: IListed`, and that member isn't written yet. There's one error for each one. [Use it as a to-do list.](lecture-notes.md#keeping-a-promise) |
| `CS0246: The type or namespace name 'IListed' could not be found` | `Project/IListed.cs` isn't there, or the name is spelled differently. Capital `I`, capital `L`. |
| `CS0102: The type '...' already contains a definition for 'Kind'` | You pasted the real answers and left the first ones there. Delete the ones that say `"?"` and `""`. |
| `CS0111: Type '...' already defines a member called '...'` | You pasted the finished method and left the unfinished one there. Delete the unfinished one. |
| `CS0525: Interfaces cannot contain instance fields` | You wrote `string Kind;` in the interface. [It's `string Kind { get; }`.](lecture-notes.md#an-interface-is-a-promise) |
| `CS0501: '...' must declare a body` | A method in your **class** ends in a semicolon. In the class it needs braces and code. |
| `CS0144: Cannot create an instance of the abstract type or interface` | You wrote `new IListed()`. [Nobody makes an interface.](lecture-notes.md#an-interface-is-a-promise) Make one of your records instead. |
| `CS1503: ... cannot convert from 'Thing' to 'IListed'` | Your record doesn't make the promise. Put `: IListed` after its name. |
| `CS0161: ... not all code paths return a value` | A `return` is inside the loop, and it goes after it. |
| Every row says the same thing | `Line()` hands back fixed text. Use the record's own properties. |
| The check says my `Line()` doesn't name the record | `Line()` has to include the property that `NewItem` fills in. |
| My record and my registry have the same `Kind` | They need two different words. |
| The heading isn't on the list | `Everything` doesn't add `this`. |
| The records aren't on the list | `Everything` has no loop over `_items`. |
| The check says `Everything` hands back a list of my records | The type is `List<IListed>`, in the method's first line and where you make the list. |
| A value isn't what you think it is | Set a breakpoint and look. [Week 5's notes have the steps.](../week-05/lecture-notes.md#the-debugger-and-what-it-is-actually-for) |
| **5 of 5 before you've written anything** | You're running last week's checks. Do [Part 1](#part-1--catch-up-then-branch)'s step 5 again, both commands. |
| The checks can't find your program, or no checks run | The program isn't called `Project`, or it isn't next to `Project.Checks` at the top of your repo. |
| There's no **Compare & pull request** button | Click *Pull requests*, then *New pull request*, and choose `the-promise`. If it isn't in the list, the branch hasn't been pushed. |
| `git push` says `src refspec the-promise does not match any` | You never made the branch. Run `git checkout -b the-promise`, and push again. |
| `MSB1003: Specify which project` | The command is missing its last part. It's `dotnet run --project Project` and `dotnet test Project.Checks`. |
| It can't find `Project` at all | You're in your coursework window. This homework runs in your project's window. |

**Prev:** [Week 6 Lab — The Hour](lab/) · **Next:** [Week 7 — Unit Testing, and the Checks Stop Being Magic](../week-07/)
