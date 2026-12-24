# Week 4 Homework — Your Own Topic 🚀

**20 points · due before next class**

Last week you were asked to bring two or three ideas for something you'd want to keep a list of. Now one of them becomes a program, and you'll still be working on it in the last week of the semester.

From here on, every homework adds to **this same program**: finding things (5), interfaces (6), tests (7), a save file (8), questions (9), a database (10), changing and removing (11), a second related thing (12), and what happens when things go wrong (13). In week 16 you present it.

**In class you start with Parts 1, 2 and 3**, while your instructor is in the room to help with the setup. Parts 4 and 5 are yours to finish at home.

> [!TIP]
> **Keep [`lecture-notes.md`](lecture-notes.md) open in a second tab.** Every task links to the section that shows it done, and the [troubleshooting section](lecture-notes.md#-troubleshooting) names this week's errors.

---

## Part 1 — Pick your topic

Take the ideas you brought and [pick one](lecture-notes.md#picking-a-topic). **Pick the odd one.** A list of every claw machine you have lost money to is a better project than a list of products. It's more fun to present in week 16, and nobody else in the room will have it.

> [!IMPORTANT]
> **Your topic has to pass one test, and it matters in week 12.** Finish this sentence out loud before you decide:
>
> > **"Each one of my ___ has many ___."**
>
> | Topic | Each one has many… |
> |---|---|
> | Lighthouses | **visits** — the date, what the light was doing |
> | Claw machines | **attempts** — the date, what you were going for, how much you fed it |
> | Albums | **tracks** |
> | Trails | **hikes** — the date, the weather, how long it took |
> | Arcade cabinets | **high scores** — who, when, how many |
>
> In week 12 the second blank becomes a second table. If you can't fill it in, **pick a different topic now**.

**Then decide two more things, and write them down:**

- **What one of them is called**, as a C# class name: `Lighthouse`, `ClawMachine`, `Album`. One word, singular, starting with a capital. This is called your **record**.
- **Three facts about each one.** Its name, and at least two more that make it worth looking up.

---

## Part 2 — The repo, before any code

This is your **second** repo. Your coursework repo is private. This one is **public**, because it's the one you can show people.

**1. Make it on GitHub.** Click *New repository*, name it after your topic (`claw-machines`, `lighthouse-log`), choose **Public**, and leave everything else off: no README, no .gitignore, no license. You want it empty. Leave that page open, because you need it in step 9.

**2. Make the folder, and open it in its own window.** In VS Code: **File → New Window**, then **File → Open Folder**. In the window that opens, go to the folder that holds `dotnet-db-coursework`. Click **New Folder**, name it after your topic, and open it.

⚠️ **The new folder goes next to `dotnet-db-coursework`, not inside it.** They are two separate repos.

> [!IMPORTANT]
> **You have two windows from here on.** The coursework window has the labs in it. This one has your project. Each window's terminal opens in its own repo, so you never have to `cd` between them.

**3. Open the terminal in the new window** with `` Ctrl+` ``. Every command in this homework runs there.

**4. Make the program:**

```bash
dotnet new console -o Project -f net10.0
```

The `-f net10.0` at the end picks .NET 10, the version the checks use. It matters if your computer has a newer one too.

> [!CAUTION]
> **It has to be called `Project`, exactly, with a capital P.** The checks load your program by that name. Your *repo* can be called anything you like.

**5. Make the `.gitignore`.** Add a new file at the top of the repo, **not** inside `Project`. Name it `.gitignore`, and paste [the same four lines as in week 1](../week-01/lecture-notes.md#the-gitignore-written-before-your-first-commit):

```
bin/
obj/
*.user
.DS_Store
```

**6. Copy the checks in:**

```bash
cp -r ../dotnet-db-starters/project/week-04/Project.Checks .
```

Your repo now looks like this, and it keeps this shape all semester:

```
claw-machines/          ← the top of your project repo
├─ Project/             ← your program
├─ Project.Checks/      ← the checks — read-only, never edit
└─ .gitignore
```

> [!NOTE]
> **The copy says `No such file or directory`, or that it cannot find the path?** The starters folder has to be next to this one, and up to date. Get the newest files with `git -C ../dotnet-db-starters pull`. If there's no `dotnet-db-starters` folder at all, [clone it](../week-01/setup-guide.md#then-clone-the-starters).

**7. Run the checks once:**

```bash
dotnet test Project.Checks
```

**0 of 5.** Nothing is wrong. You haven't written anything for them to check.

**8. Make the first commit:**

```bash
git init
```

```bash
git add .
```

```bash
git commit -m "The project, empty"
```

**9. Connect it to GitHub.** On the empty repo's page there's a line that starts with `git remote add origin`. Copy that line from the page and run it. It has your own address in it, and it looks like this:

```
git remote add origin https://github.com/YOU/claw-machines.git
```

**10. Push it:**

```bash
git push -u origin main
```

Refresh the page on GitHub. `Project`, `Project.Checks` and `.gitignore` are there, and there is no `bin` or `obj`.

> [!NOTE]
> **Why push an empty project?** If your GitHub login has a problem, you find out now, with help in the room. The other way to find out is late at night, with finished work you can't submit.

---

## Part 3 — A branch

`main` is the version that works. From now on you don't write new code on it. New work goes on [a branch, and gets into `main` through a pull request](lecture-notes.md#branch-pull-request-merge).

```bash
git checkout -b the-registry
```

Look at the bottom left corner of VS Code. It said `main`, and now it says `the-registry`. Everything in Part 4 happens on this branch.

> [!NOTE]
> **In class, this is as far as you have to get.** Time left? Go on to Part 4 while there's somebody to ask.

---

## Part 4 — The code

You write two classes, both in the `Project` folder: your record, and a `Registry` that holds all of them. They're the same ideas as [the lab](lab/README.md), on your own topic. The notes have [a finished record](lecture-notes.md#and-here-is-the-record-it-hands-back), about lighthouses, to compare with.

### Write it

**1. Make your record.** Add a new file inside `Project`, named after your record: `ClawMachine.cs`, `Album.cs`. Paste this into it:

```csharp
public class Thing
{
    // TODO — Task 2. Turn these three public fields into properties.
    // TODO — Task 3. One property turns away a bad value.
    // TODO — Task 4. One property that only this class can change.
    public string Name;
    public string Note;
    public int Number;

    public Thing(string name)
    {
        Name = name;
        Note = "";
    }
}
```

**2. Make the registry.** Add another new file inside `Project`, named `Registry.cs`. Paste this into it:

```csharp
public class Registry
{
    private readonly List<Thing> _items = new List<Thing>();

    // TODO — Task 1. Say what your project is about, in words.
    public static string Topic => "your topic here";

    public Thing NewItem(string name) => new Thing(name);

    public void Add(Thing item)
    {
        _items.Add(item);
    }

    public int Count => _items.Count;

    public List<Thing> All()
    {
        // TODO — Task 5. Hand back a copy, never the list itself.
        return _items;
    }
}
```

### And a `Program.cs` that runs

**3. Open `Project/Program.cs`.** Select everything in it with `⌘A` / `Ctrl+A`, and paste this over it:

```csharp
var registry = new Registry();

registry.Add(new Thing("the first one"));
registry.Add(new Thing("the second one"));
registry.Add(new Thing("the third one"));

Console.WriteLine(Registry.Topic);
Console.WriteLine($"{registry.Count} on file.");
Console.WriteLine();

foreach (Thing item in registry.All())
{
    Console.WriteLine(item.Name);
}
```

**4. Change `Thing` to the name of your record, everywhere, in all three files.** `Thing` is a placeholder. In each file, open Find and Replace with `⌥⌘F` / `Ctrl+H`. Put `Thing` in the first box and your record's name in the second, then replace them all.

⚠️ **The checks won't notice if you skip this**, because they find your record without knowing its name. You'll notice. You keep this program all semester, and a list of `Thing` isn't about anything.

**5. Run it:**

```bash
dotnet run --project Project
```

```
your topic here
3 on file.

the first one
the second one
the third one
```

**6. Run the checks:**

```bash
dotnet test Project.Checks
```

**0 of 5.** The code you pasted runs, and none of the five checks accept it yet. Each task below turns one of them green.

> [!IMPORTANT]
> **Don't rename `Registry`, or its five members: `Topic`, `NewItem`, `Add`, `Count` and `All`.** The checks have never seen your topic, so [those names are how they find your code](lecture-notes.md#the-one-class-whose-shape-isnt-up-to-you). Everything else is yours to name.
>
> ⚠️ **`NewItem` takes one `string`, always.** The checks use it to make one of your records, and a name is all they know. If your constructor needs more than a name, give the extra ones a default, like `ClawMachine(string name, int cents = 50)`, and `NewItem` can stay as it is.

> [!CAUTION]
> **Ask for input once at most, and never in a loop.** Your program gets graded by running it with nothing typed except Enter. A `while` loop that waits for a menu choice never ends, and a program that never ends gets no points for running.

### The five checks, one at a time

**After every task, run the program first, then the checks.** The program shows you what your code does. The checks tell you whether it's right. The checks never look at `Program.cs`.

| # | Check | What to do |
|---|---|---|
| 1 | `YouPickedATopic` | Say what your project is about, in words. **[Task 1 in full ↓](#task-1-in-full)** |
| 2 | `YourRecordKeepsItsDataToItself` | Turn every public field into a property. **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `SomethingRefusesABadValue` | One property turns away a bad value. **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `OnlyYourCodeCanChangeIt` | One fact that only your record can change. **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `TheRegistryHoldsRecords` | `All()` hands back a copy. **[Task 5 in full ↓](#task-5-in-full)** |

### Task 1 in full

**Check:** `Check1_YouPickedATopic`

**1. In `Registry.cs`, find `"your topic here"`.** Replace it with what your project is about, in words. `"Every payphone still standing in the county"` says more than `"payphones"`.

**2. In `Program.cs`, change the three names** from `"the first one"` and so on to three real ones.

**3. Run it.** Your topic is the first line, and your three names are at the bottom:

```bash
dotnet run --project Project
```

**4. Run the checks:**

```bash
dotnet test Project.Checks
```

**1 of 5.**

**5. Commit it:**

```bash
git add .
```

```bash
git commit -m "The registry, and a topic"
```

### Task 2 in full

**Check:** `Check2_YourRecordKeepsItsDataToItself`

Your record has three public fields, so any line in the program can write anything into them. In this task all three become properties. You add the rules in Tasks 3 and 4, and [this table shows all four kinds](lecture-notes.md#which-one-do-i-write).

**1. In your record's file, replace the three `public` lines with three properties.** For now, all of them can use [the short form](lecture-notes.md#the-short-form-for-when-theres-no-rule): the type, the name, then `{ get; set; }`.

**2. Give them your own names.** Keep `Name`. Change `Note` and `Number` to facts about your topic, like `Location` and `CentsPerPlay`. If you rename `Note`, rename it in the constructor too. You can have more than three.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the type that property holds. It won't build until you do.

```csharp
public string Name { get; set; }
public string Note { get; set; }
public FILL_THIS_IN Number { get; set; }
```

</details>

**3. Run it.** It prints the same thing as before:

```bash
dotnet run --project Project
```

**4. Run the checks:**

```bash
dotnet test Project.Checks
```

**2 of 5.**

**5. Commit it:**

```bash
git add .
```

```bash
git commit -m "The record uses properties"
```

### Task 3 in full

**Check:** `Check3_SomethingRefusesABadValue`

At least one of your properties has to turn away a value that can't be right. A name can't be blank. A price can't be negative. **Turning it away means the old value stays.** The program doesn't crash.

**1. Pick the property.** `Name` is a good one to start with, and it's the same as `Title` in [the lab's Task 3](lab/README.md#task-3-in-full).

**2. Replace that one line with two things:**

- **A private field** with a starting value: `private string _name = "(unnamed)";`
- **A public property** with a `get` that returns the field, and a `set` with an `if` in it. The `set` stores `value` only when it passes your rule.

For text, the rule is usually `!string.IsNullOrWhiteSpace(value)`. For a number, it's usually `value >= 1` or `value >= 0`.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with your rule. It won't build until you do.

```csharp
private string _name = "(unnamed)";

public string Name
{
    get { return _name; }
    set { if (FILL_THIS_IN) { _name = value; } }
}
```

</details>

[The notes go through a property line by line](lecture-notes.md#a-property-is-a-field-with-a-doorman).

**3. See it turn something away.** In `Program.cs`, change one of your three names to `""`, and run it:

```bash
dotnet run --project Project
```

**The last lines show your starting value where that name was.** Then put the real name back. *(Your rule is on a different property? Try a bad value on that one, and print it.)*

**4. Run the checks:**

```bash
dotnet test Project.Checks
```

**3 of 5.**

**5. Commit it:**

```bash
git add .
```

```bash
git commit -m "The record turns away a bad value"
```

### Task 4 in full

**Check:** `Check4_OnlyYourCodeCanChangeIt`

At least one property has to be readable by everybody and writable by nobody outside your record. The best one is **something your record counts**: visits to a lighthouse, tries on a claw machine, times you've played an album.

**1. Add a new property to your record** that has `get;` and [`private set;`](lecture-notes.md#private-set--the-one-to-slow-down-on). Give it the type `int`.

**2. Add a method that moves it.** The method is `public void`, it's named after what happened, and it adds one to your number. It's the same pair as `PlaysTonight` and `Play` in [the lab's Task 5](lab/README.md#task-5-in-full).

⚠️ **Write both.** A `private set` with no method to move it stays at 0 forever.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the line that adds one. It won't build until you do. Rename `Visits` and `Visit` to fit your topic.

```csharp
public int Visits { get; private set; }

public void Visit()
{
    FILL_THIS_IN;
}
```

</details>

**3. Use it in `Program.cs`.** Right now the first record is made and added in one line. Give it a name of its own first, so you can call your method on it. Then print the number in the loop. With a lighthouse, those lines look like this:

```
var first = new Lighthouse("Cape Hatteras");
first.Visit();
registry.Add(first);
```

```
Console.WriteLine($"{item.Name} - {item.Visits} visits");
```

**4. Run it.** Your first record has a 1, and the others have a 0:

```bash
dotnet run --project Project
```

**5. Run the checks:**

```bash
dotnet test Project.Checks
```

**4 of 5.**

**6. Commit it:**

```bash
git add .
```

```bash
git commit -m "Only the record can move its count"
```

### Task 5 in full

**Check:** `Check5_TheRegistryHoldsRecords`

`All()` returns `_items`, which is the registry's own list. Whoever asks for it can empty it.

**1. In `Registry.cs`, find `return _items;`.** Change it to return [a new list with the same records in it](lecture-notes.md#the-class-that-holds-the-collection). It's the same line you wrote in [the lab's Task 2](lab/README.md#task-2-in-full).

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the name of your record. It won't build until you do.

```csharp
        return new List<FILL_THIS_IN>(_items);
```

</details>

**2. Run it.** It prints the same thing as before, because your program never tried to empty the list:

```bash
dotnet run --project Project
```

**3. Run the checks:**

```bash
dotnet test Project.Checks
```

**5 of 5.** 🎉

**4. Print the rest of your facts.** Your loop prints a name and a count. Add your other properties, and give each record real values for them. Run it one more time and look at it. This is the first version of the program you'll present.

**5. Commit it:**

```bash
git add .
```

```bash
git commit -m "The registry hands out a copy"
```

### Commit as you go

**Every task above ends with a commit.** Make each one when you get there. Three commits is the minimum for the points, and a commit for each task gets you past it.

---

## Part 5 — The pull request

**1. Push your branch:**

```bash
git push -u origin the-registry
```

**2. Open your repo on GitHub**, and click the **Compare & pull request** button near the top.

**3. Give it a title that says what changed.** Then scroll down and [**read the changed files**](lecture-notes.md#branch-pull-request-merge). Green lines were added, and red lines were taken away. Nobody else is checking this one, so it's your chance to catch a mistake.

**4. Click `Create pull request`.**

**5. Click `Merge pull request`, then `Confirm merge`.**

> [!CAUTION]
> **Not "Squash and merge", and not "Rebase and merge".** They're behind the arrow next to the green button. Neither one leaves a **merge commit**, and the merge commit is how your grade knows you did this. Using one of them costs 2 points for work you did.

**6. Back in VS Code, go back to `main` and get the merge:**

```bash
git checkout main
```

```bash
git pull
```

⚠️ **Don't skip the `git pull`.** The merge happened on GitHub, and your computer doesn't have it until you pull. Next week starts from `main`.

---

## Submitting

**One URL in Canvas: your new project repo.**

Your coursework repo isn't submitted any more. The labs live there, and nobody collects them.

---

## Grading — 20 points

| Points | What |
|---|---|
| 1 | `Registry.Topic` says what your project is about — in words, and not the example |
| 3 | Your record has no public fields and at least 3 properties — week 3's shape, closed |
| 3 | At least one property turns away a nonsense value instead of storing it |
| 2 | At least one property the outside world can read and cannot write |
| 3 | `Registry` keeps records — `Count` asks the list, and `All()` hands back a copy |
| 1 | Public project repo exists at the URL you submitted, and clones |
| 2 | The program builds and runs without crashing — even when fed nothing but Enter |
| 1 | `bin/` and `obj/` tracked **nowhere** in the project repo — the `.gitignore` holding |
| 2 | 3+ commits in the project repo 👀 *(meaningful messages are a judgment call)* |
| 2 | A merge commit on `main` — the branch → pull request → merge round trip, done once |

> [!WARNING]
> **A build failure zeroes all five checks at once.** One missing semicolon reads as "did nothing." Run `dotnet test Project.Checks` before you push, every time.

---

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `CS0246: The type or namespace name 'FILL_THIS_IN' could not be found` | You pasted a hint and the blank is still in it. In Task 2 it's a type, like `int`. In Task 5 it's the name of your record. |
| `CS0103: The name 'FILL_THIS_IN' does not exist in the current context` | The same thing, from Task 3 or Task 4. Task 3 needs [your rule](lecture-notes.md#a-property-is-a-field-with-a-doorman). Task 4 needs the line that adds one. |
| `CS0246: The type or namespace name 'Thing' could not be found` | You renamed the class and missed one. Search all three files for `Thing`. |
| `CS0272: ... the set accessor is inaccessible` | A line outside your record is writing to a `private set` property. [Call your method instead.](lecture-notes.md#private-set--the-one-to-slow-down-on) |
| `CS0200: Property ... cannot be assigned to -- it is read only` | [That property has no `set` at all.](lecture-notes.md#and-when-it-should-never-change-at-all) If its value has to change later, give it a `private set` and a method. |
| The program stops with `Stack overflow` | A `set` is writing to its own property: `set { Name = value; }`. [It has to write to the private field](lecture-notes.md#a-property-is-a-field-with-a-doorman): `_name = value;`. |
| `CS0102: ... already contains a definition for 'Name'` | The old line is still there next to the new property. Delete the old one. |
| Checks 3 and 4 say **Blocked** | They need properties to look at. Do Task 2 first. |
| Check 3 says every settable property *stored a nonsense value* | None of your `set`s has an `if` in it. One of them needs a rule. |
| Check 5 says the Registry *went from 2 records to 0* | `All()` hands out the real list. [Return a copy.](lecture-notes.md#the-class-that-holds-the-collection) |
| `CS5001: Program does not contain a static 'Main' method` | `Project/Program.cs` is empty. Paste [the block in Part 4](#and-a-programcs-that-runs) into it. |
| `NewItem exists, but not with the parameters the homework asks for` | [`NewItem` takes one `string`](lecture-notes.md#the-one-class-whose-shape-isnt-up-to-you), and yours takes more. Give your constructor's extra parameters a default. |
| The checks can't find your program, or no checks run | The program isn't called `Project`, or it isn't next to `Project.Checks` at the top of your repo. |
| `git push` says `src refspec main does not match any` | Either nothing is committed yet, or git named your first branch `master`. Commit first. If it still fails, run `git branch -M main` and push again. |
| `git push` says `src refspec the-registry does not match any` | You never made the branch. Run `git checkout -b the-registry`, and push again. |
| There's no **Compare & pull request** button | Click *Pull requests*, then *New pull request*, and choose `the-registry`. If it isn't in the list, the branch hasn't been pushed. |
| `NU1201: Project Project is not compatible with net10.0` | Your program was made for a newer .NET. Open `Project/Project.csproj`, change the `TargetFramework` to `net10.0`, and run the checks again. |
| `MSB1003: Specify which project` | The command is missing its last part. It's `dotnet run --project Project` and `dotnet test Project.Checks`. |
| It can't find `Project` at all | You're in your coursework window. This homework runs in your project's window. |

**Prev:** [Week 4 Lab — The Rotation That Fights Back](lab/) · **Next:** [Week 5 Homework — Find One, or Find Nothing](../week-05/homework.md)
