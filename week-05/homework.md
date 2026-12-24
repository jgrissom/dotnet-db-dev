# Week 5 Homework — Find One, or Find Nothing 🔎

**20 points · due before next class**

Your project can hold records. This week it learns to find one by name, and to take one off the list. It also has to know what to do when there's nobody by that name.

It's the same work as [the lab](lab/README.md), on your own topic.

> [!TIP]
> **Keep [`lecture-notes.md`](lecture-notes.md) open in a second tab.** Every task links to the section that shows it done, and the [troubleshooting section](lecture-notes.md#-troubleshooting) names this week's errors.

> [!NOTE]
> **Nothing you wrote last week gets renamed.** `Registry` gains two methods, `Find` and `Remove`. `Topic`, `NewItem`, `Add`, `Count` and `All` stay exactly as they are.

---

## Part 1 — Catch up, then branch

Work in your **project** repo's window, not the coursework one. Every command runs in that window's terminal.

> [!NOTE]
> **No project repo yet?** Do [week 4's homework](../week-04/homework.md#part-2--the-repo-before-any-code) first. It makes the repo and the `Registry` that everything below adds to.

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
git checkout -b find-and-remove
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
cp -r ../dotnet-db-starters/project/week-05/Project.Checks .
```

This replaces the checks and nothing else. Your `Project` folder isn't touched.

**6. Run the checks:**

```bash
dotnet test Project.Checks
```

**2 of 5.** Check 1 is last week's work, and it's still right. Check 2 is green because last week you wrote a method that moves your record's own number.

*(**1 of 5?** Your record doesn't have that method yet. Task 2 adds it.)*

> [!WARNING]
> **5 of 5 already?** You're running last week's checks. Run both commands in step 5 again, the `rm` and then the `cp`. This week's check 2 is called `Check2_YourRecordDoesSomething`.

---

## Part 2 — The code

**After every task, run the program first, then the checks.** The program shows you what your code does. The checks tell you whether it's right. The checks never look at `Program.cs`.

| # | Check | What to do |
|---|---|---|
| 1 | `LastWeeksDoorsStillHold` | **Nothing to write.** It checks that week 4's work is still right. |
| 2 | `YourRecordDoesSomething` | A method of your own moves one record's number. **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `TheRegistryCanFindOne` | `Find` hands back the record with that name. **[Tasks 3 and 4 in full ↓](#tasks-3-and-4-in-full)** |
| 4 | `AndNothingWhenThereIsnt` | `Find` hands back `null` when there isn't one. **[Tasks 3 and 4 in full ↓](#tasks-3-and-4-in-full)** |
| 5 | `AndCanTakeOneOffTheBooks` | `Remove` takes one off, and says whether it did. **[Task 5 in full ↓](#task-5-in-full)** |

**The task numbers are the check numbers.** Tasks 3 and 4 are one method, so you write them together, and your count goes **2 → 4 → 5**.

> [!IMPORTANT]
> **The code on this page says `Thing`, `Visit` and `Visits`.** `Thing` is your record's name. `Visit` is your method, and `Visits` is the number it moves. Change them to yours every time you paste something. It won't build until you do.

### Task 2 in full

**Check:** `Check2_YourRecordDoesSomething`

Your record has a number that only it can change, and a method that changes it. In this task you make sure the method moves **one** record's number and leaves the others alone.

**1. Open your record's file and look for the pair.** It's a property with `{ get; private set; }` and a `public void` method that adds one to it. **Got both? Go to step 2.**

**Missing one?** Write it now. The property is something your record counts, and the method is named after what happened: `Visit`, `Play`, `Ride`. It's the same pair as `CallsTonight` and `Calls` in [the lab's Task 2](lab/README.md#task-2-in-full).

⚠️ **Don't write `static` on either one.** [A `static` number belongs to the class](lecture-notes.md#what-static-actually-says), so every record would share it. ([Some things should be `static`](lecture-notes.md#when-static-is-right). A record's own count isn't one of them.)

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the line that adds one. It won't build until you do.

```csharp
public int Visits { get; private set; }

public void Visit()
{
    FILL_THIS_IN;
}
```

</details>

You only need the one method. [Most counts never go back down](lecture-notes.md#one-verb-is-usually-enough).

**2. Paste this at the very end of `Program.cs`**, and change the names to yours:

```csharp
Console.WriteLine();

// Call the method on one record, and look at two of them.
List<Thing> both = registry.All();
Console.WriteLine($"before:  {both[0].Visits}   {both[1].Visits}");
both[0].Visit();
Console.WriteLine($"after:   {both[0].Visits}   {both[1].Visits}");
```

**3. Run it:**

```bash
dotnet run --project Project
```

```
before:  1   0
after:   2   0
```

**The first number went up by one, and the second didn't move.** *(Your first number may not start at 1. It depends on what your program did above.)*

**4. Run the checks:**

```bash
dotnet test Project.Checks
```

**2 of 5.** Checks 1 and 2 are green.

**5. Commit it:**

```bash
git add .
```

```bash
git commit -m "The record does something"
```

### Tasks 3 and 4 in full

**Checks:** `Check3_TheRegistryCanFindOne` and `Check4_AndNothingWhenThereIsnt`

`Find` takes a name and hands back the record with that name. When there isn't one, it hands back `null`. It's the same method as in [the lab's Task 3](lab/README.md#task-3-in-full).

**1. Open `Registry.cs` and add this method inside the class.** It isn't finished. It says there's nothing by that name, every time:

```csharp
public Thing? Find(string name)
{
    return null;
}
```

⚠️ **Only change `Thing`.** The checks call `Find` with one `string`, so the name and the brackets have to stay the way they are. [The question mark says this method can hand back nothing](lecture-notes.md#nothing-at-all).

**2. Paste this at the very end of `Program.cs`.** Change `Thing`, and change the first name in quotes to a record that's on your list. Leave the second name as it is:

```csharp
Console.WriteLine();

// This one is on the registry.
Thing? known = registry.Find("a name you added above");
Console.WriteLine(known == null ? "Nothing on file by that name." : "Found it.");

// This one isn't.
Thing? missing = registry.Find("something I never added");
Console.WriteLine(missing == null ? "Nothing on file by that name." : "Found something that shouldn't be there.");
```

**3. Run it:**

```bash
dotnet run --project Project
```

```
Nothing on file by that name.
Nothing on file by that name.
```

The first answer is wrong. That record is on your list, and your program printed it a few lines higher.

**4. Go back to `Find` and put a loop above `return null;`.** Go through every record in `_items`. When one has the name you were asked for, hand it back with `return`.

- **Look at the property that `NewItem` fills in.** It's `Name`, unless you renamed it.
- **Hand back the record itself.** Don't make a new one with the same name. [A new one is a different object](lecture-notes.md#two-names-one-object), and changing it changes nothing on your list.
- **Leave `return null;` after the loop.** Inside the loop, it gives up on the first record that doesn't match.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the question: is this the one with that name? It won't build until you do.

```csharp
public Thing? Find(string name)
{
    foreach (Thing item in _items)
    {
        if (FILL_THIS_IN)
        {
            return item;
        }
    }

    return null;
}
```

</details>

[The notes have a finished one](lecture-notes.md#finding-one-or-not-finding-one), about claw machines.

**5. Run it again:**

```bash
dotnet run --project Project
```

```
Found it.
Nothing on file by that name.
```

**Both answers are right now.** [`null` is the correct answer](lecture-notes.md#null-is-an-answer-not-a-failure) for a name that isn't there.

**6. Run the checks:**

```bash
dotnet test Project.Checks
```

**4 of 5.** Only check 5 is left.

**7. Commit it:**

```bash
git add .
```

```bash
git commit -m "The registry can find one, or say there isn't one"
```

### Task 5 in full

**Check:** `Check5_AndCanTakeOneOffTheBooks`

`Remove` takes a name, and takes that record off the list. It hands back `true` when it did, and `false` when there was nothing by that name.

**1. In `Registry.cs`, add this method under `Find`.** It isn't finished either:

```csharp
public bool Remove(string name)
{
    return false;
}
```

**2. Paste this at the very end of `Program.cs`.** Change the name in quotes to the one you used for `known` in the last task:

```csharp
Console.WriteLine();
Console.WriteLine(registry.Remove("the same name you searched for")
    ? "Removed."
    : "Nothing by that name.");
Console.WriteLine($"{registry.Count} on file.");
```

**3. Run it.** With three records, the last lines are:

```bash
dotnet run --project Project
```

```
Nothing by that name.
3 on file.
```

That's wrong too. `Find` just found that record.

**4. Go back to `Remove` and write these four steps**, in place of `return false;`:

- **Look for the record**, and keep the answer. Use your own `Find`. Don't write the loop again.
- **If the answer is `null`, `return false;`.** There's nothing to take off.
- **Take the record off `_items`**, with `_items.Remove(...)`.
- **`return true;`**

⚠️ **Take it off `_items`, not off `All()`.** [`All()` hands you a copy](lecture-notes.md#a-copy-of-the-list-is-not-a-copy-of-what-is-in-it), so taking a record off that changes nothing in your registry.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the call that looks for the record. It won't build until you do.

```csharp
public bool Remove(string name)
{
    Thing? item = FILL_THIS_IN;

    if (item == null)
    {
        return false;
    }

    _items.Remove(item);
    return true;
}
```

</details>

[The notes go through it](lecture-notes.md#taking-one-off-the-books).

**5. Run it again:**

```bash
dotnet run --project Project
```

```
Removed.
2 on file.
```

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
git commit -m "And can take one off the books"
```

---

## Part 3 — A `Program.cs` that shows it

You've added test lines to the end of `Program.cs` three times. In this part you replace the whole file with a tidy version that shows everything `Registry` can do.

**1. Write down your three names**, and any facts you gave them. You put them back in step 3.

**2. Open `Project/Program.cs`.** Select everything in it with `⌘A` / `Ctrl+A`, and paste this over it:

```csharp
var registry = new Registry();

registry.Add(registry.NewItem("the first one"));
registry.Add(registry.NewItem("the second one"));
registry.Add(registry.NewItem("the third one"));

Console.WriteLine(Registry.Topic);
Console.WriteLine($"{registry.Count} on file.");
Console.WriteLine();

// Find one, and use it.
Thing? known = registry.Find("the second one");
if (known == null)
{
    Console.WriteLine("Nothing on file by that name.");
}
else
{
    known.Visit();
    Console.WriteLine($"{known.Name} - {known.Visits} visits");
}

// Look for one that isn't there.
Thing? missing = registry.Find("something I never added");
Console.WriteLine(missing == null
    ? "Nothing on file by that name."
    : "Found something that shouldn't be there.");

Console.WriteLine();
Console.Write("Take one off (Enter to skip): ");
string? name = Console.ReadLine();
if (!string.IsNullOrWhiteSpace(name))
{
    Console.WriteLine(registry.Remove(name) ? "Removed." : "Nothing by that name.");
}

Console.WriteLine();
foreach (Thing item in registry.All())
{
    Console.WriteLine($"{item.Name} - {item.Visits} visits");
}
Console.WriteLine($"{registry.Count} on file.");
```

**3. Make it yours.** Change `Thing`, `Visit` and `Visits`, put your real names in, and print the rest of your facts in the loop at the bottom. ⚠️ **`Find("the second one")` has to use a name you added**, spelled the same way.

> [!CAUTION]
> **Ask for input once at most, and never in a loop.** Your program gets graded by running it with nothing typed except Enter. A `while` loop that waits for a menu choice never ends, and a program that never ends gets no points for running.

**4. Run it.** When it asks, type one of your names. That one is gone from the list at the bottom:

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

> [!TIP]
> **Try the debugger on your own program.** It takes a minute, and nobody grades it. Open `Registry.cs` and click just left of the line number beside the `if` in `Find`, so a red dot appears. Press <kbd>F5</kbd>. If it asks which debugger, choose **`.NET 5+ and .NET Core`**. If it asks which project, choose **`Project`**. When it stops, look at `name` and `item` in the **Variables** pane. A `.vscode` folder appears, and that's fine. VS Code made it.

---

## Part 4 — The pull request

**1. Push your branch:**

```bash
git push -u origin find-and-remove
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
| 2 | Week 4 still holds — no public fields, `All()` still copies, `Topic` still says something |
| 2 | A method of yours moves a fact nothing outside the class can write — and it moves it on **that** record only |
| 3 | `Registry.Find(name)` hands back the record itself, not a copy of it |
| 3 | `Find` hands back `null` for a name nobody has — no crash, and nothing changed |
| 2 | `Registry.Remove(name)` takes that one record off and says whether it did |
| 1 | Public project repo exists at the URL you submitted, and clones |
| 2 | The program builds and runs without crashing — even when fed nothing but Enter |
| 1 | `bin/` and `obj/` tracked **nowhere** in the project repo — the `.gitignore` holding |
| 2 | 3+ commits on **this week's branch** 👀 *(meaningful messages are a judgment call)* |
| 2 | A second merge commit on `main` — this week's branch → pull request → merge |

> [!NOTE]
> **Stuck on 3 after Tasks 3 and 4?** `Find` probably has `return null;` inside the loop. It gives up after the first record, so it misses the others. Read what the red check says.

> [!WARNING]
> **A build failure zeroes all five checks at once.** One missing semicolon and none of them can run. Run `dotnet test Project.Checks` before you push, every time.

---

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `CS0103: The name 'FILL_THIS_IN' does not exist in the current context` | You pasted a hint and the blank is still in it. Read the line above the hint, and put your own code there. |
| `CS0246: The type or namespace name 'Thing' could not be found` | You pasted a block and didn't change `Thing` to your record's name. |
| `CS0111: Type 'Registry' already defines a member called 'Find'` | You pasted the finished method and left the unfinished one there. Delete the one that only says `return null;`. |
| `CS0128: A local variable or function named 'known' is already defined in this scope` | You pasted a block into `Program.cs` twice. Delete one of them. |
| `CS8603: Possible null reference return` | Your `Find` returns `null` but its type has no `?`. [It's `Thing?`, not `Thing`.](lecture-notes.md#nothing-at-all) |
| `CS8602: Dereference of a possibly null reference` | You used what `Find` handed back without asking whether there was one. [Ask first, then use it.](lecture-notes.md#asking-before-you-use-it) |
| `CS8604: Possible null reference argument` | You handed something that might be nothing to a method. [Ask first, then use it.](lecture-notes.md#asking-before-you-use-it) |
| `NullReferenceException` when you run it | `Find` handed back `null`, and the next line used it. Ask `if (known == null)` first. |
| `CS0120: An object reference is required` | You named the class where you needed one record: `Thing.Visits` instead of `item.Visits`. It's asking **which one**. |
| `CS0176: ... cannot be accessed with an instance reference` | The number or the method has `static` on it. Take the word off. |
| `CS0200: ... cannot be assigned to -- it is read only` | The property your method moves has no `set`. It needs `{ get; private set; }`. |
| Every record reports the same number | There's a `static` field behind the property. [There's one of it for the whole program](lecture-notes.md#what-static-actually-says). |
| `Registry.Find exists, but not with the parameters the homework asks for` | It takes **exactly one `string`**, like `NewItem`. If you need more to search by, write a second method with a different name. |
| `Find handed back a Thing — but not the one on the registry` | It's building a new record instead of returning the one it found. `return item;`, not `return new Thing(item.Name);` |
| `Find` only ever finds the first record | `return null;` is inside the loop. It goes after it. |
| `Find` crashes on an empty registry | It's using `_items[0]`. Use a loop, and `return null;` after it. |
| `Find` says nothing is there, but you can see it on the list | Capital letters count. `"Fenway park"` and `"Fenway Park"` are two different names in C#. Type it exactly as you added it. |
| `Remove` said true and the count didn't move | It removed from `All()` — a copy — instead of from `_items`. |
| `Remove` said true for a name nobody has | It isn't checking `Find`'s answer for `null` before it acts. |
| Checks 3, 4 and 5 are all red | Fix `Find` first. `Remove` uses it. |
| A value isn't what you think it is | Set a breakpoint and look. [The notes have the steps.](lecture-notes.md#the-debugger-and-what-it-is-actually-for) |
| Breakpoints never stop | Command Palette → **`Developer: Reload Window`**, then <kbd>F5</kbd>. |
| <kbd>F5</kbd> lists two projects and they look alike | Each one ends in a long path. Type `Project` and choose the one that isn't `Project.Checks`. |
| **5 of 5 before you've written anything** | You're running last week's checks. Do [Part 1](#part-1--catch-up-then-branch)'s step 5 again, both commands. |
| The checks can't find your program, or no checks run | The program isn't called `Project`, or it isn't next to `Project.Checks` at the top of your repo. |
| There's no **Compare & pull request** button | Click *Pull requests*, then *New pull request*, and choose `find-and-remove`. If it isn't in the list, the branch hasn't been pushed. |
| `git push` says `src refspec find-and-remove does not match any` | You never made the branch. Run `git checkout -b find-and-remove`, and push again. |
| `MSB1003: Specify which project` | The command is missing its last part. It's `dotnet run --project Project` and `dotnet test Project.Checks`. |
| It can't find `Project` at all | You're in your coursework window. This homework runs in your project's window. |

**Prev:** [Week 5 Lab — The Switchboard](lab/) · **Next:** [Week 6 — One Loop, Four Kinds of Things](../week-06/)
