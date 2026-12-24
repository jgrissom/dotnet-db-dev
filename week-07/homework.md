# Week 7 Homework — Your Own Suite 🧪

**20 points · due before next class**

`Project.Checks` has checked your project since week 4. This week you make a test project of your own and write four tests in it. All the tests in a project together are called a **test suite**, so this one is your own suite.

Three of your tests pass right away. The fourth one finds a bug your registry probably has: [**you can add the same name twice.**](lecture-notes.md#the-registrys-new-rule) You write the test, watch it fail, and then fix it.

It's the same work as [the lab](lab/README.md), on your own topic.

> [!TIP]
> **Keep [`lecture-notes.md`](lecture-notes.md) open in a second tab.** Every task links to the section that shows it done, and the [troubleshooting section](lecture-notes.md#-troubleshooting) names this week's errors.

> [!NOTE]
> **Nothing you wrote in weeks 4 to 6 gets renamed, and nothing new goes in `Registry`.** One method changes: `Add` learns to say no.

---

## Part 1 — Catch up, branch, and bring in this week's checks

Work in your **project** repo's window, not the coursework one. Every command runs in that window's terminal.

> [!NOTE]
> **No project repo yet?** Do [week 4's homework](../week-04/homework.md#part-2--the-repo-before-any-code) first, then [week 5's](../week-05/homework.md) and [week 6's](../week-06/homework.md). They make the repo and the `Registry` that everything below tests.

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
git checkout -b red-then-green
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
cp -r ../dotnet-db-starters/project/week-07/Project.Checks .
```

This replaces the checks and nothing else. Your `Project` folder isn't touched.

**6. Run the checks:**

```bash
dotnet test Project.Checks
```

**1 of 2.** There are only two checks this week, because most of the points are for the tests you write.

- **Check 1 is green.** It's your work from weeks 4 to 6, and it's still right.
- **Check 5 is red, and it's supposed to be.** It checks the new rule. It turns green in Task 5.

> [!WARNING]
> **Five checks in the list?** You're running last week's. Run both commands in step 5 again, the `rm` and then the `cp`.

---

## Part 2 — The code

**You run two test projects this week:**

| Command | Whose tests | What to expect |
|---|---|---|
| `dotnet test Project.Tests` | **Yours.** You make it in Task 2 | 1, 2, 3, then 4 passed |
| `dotnet test Project.Checks` | The course's checks. You never edit them | 1 of 2 until Task 5, then 2 of 2 |

| # | Test | Whose | What to do |
|---|---|---|---|
| 1 | `WeeksFourToSixStillHold` | the course's | **Nothing to write.** It checks that weeks 4 to 6 are still right. |
| 2 | `Check2_AddingGrowsTheCount` | **yours** | Make `Project.Tests`, and write your first test. **[Task 2 in full ↓](#task-2-in-full)** |
| 3 | `Check3_FindHandsBackTheRecordItHolds` | **yours** | `Find` gives you the same object you put in. **[Task 3 in full ↓](#task-3-in-full)** |
| 4 | `Check4_RemovingAStrangerSaysNo` | **yours** | Removing a name nobody has changes nothing. **[Task 4 in full ↓](#task-4-in-full)** |
| 5 | `Check5_TheSameNameCannotRegisterTwice` | **both** | Write the test, watch it fail, and fix `Add`. **[Task 5 in full ↓](#task-5-in-full)** |

> [!IMPORTANT]
> **Your four tests need these exact names**, starting with `Check2_`, `Check3_`, `Check4_` and `Check5_`. Your grade looks for them by name. [What goes inside each one is yours](lecture-notes.md#the-four-facts-and-their-names).

### Task 2 in full

**Your test:** `Check2_AddingGrowsTheCount`

First you make the test project, the way your instructor did in class. Then you write one test.

**1. Make the project:**

```bash
dotnet new xunit -o Project.Tests -f net10.0
```

**2. Connect it to your program**, so the tests can use your classes. [The notes explain both commands](lecture-notes.md#a-test-project):

```bash
dotnet add Project.Tests reference Project
```

**3. Copy in two settings files from the checks project.** They make the output list every test by name. [The notes show what's in them](lecture-notes.md#the-test-projects-csproj):

```bash
cp Project.Checks/Project.Checks.csproj Project.Tests/Project.Tests.csproj
```

```bash
cp Project.Checks/Directory.Build.rsp Project.Tests/
```

**4. Delete the sample test that came with it:**

```bash
rm Project.Tests/UnitTest1.cs
```

**5. Reload the window.** Open the Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>), type `reload`, and choose **`Developer: Reload Window`**. VS Code doesn't know about the new project until you do.

**6. Make a new file, `Project.Tests/RegistryTests.cs`, and paste this in:**

```csharp
namespace Project.Tests;

public class RegistryTests
{
    [Fact]
    public void Check2_AddingGrowsTheCount()
    {
        // Set it up: a new Registry.

        // Do the thing: Add two records with two DIFFERENT names.

        // Check the answer: what should Count be?
    }
}
```

**7. Write the three parts**, one under each comment. [The notes have the same test for a different project](lecture-notes.md#a-fact-set-the-scene-do-the-thing-check-the-answer).

- **Set it up.** Make a new `Registry` in a variable called `registry`.
- **Do the thing.** Call `registry.Add(registry.NewItem("..."));` twice, with a different name each time.
- **Check the answer.** Use `Assert.Equal`. The number you expect goes first, and `registry.Count` goes second.

⚠️ **Use two different names.** After Task 5, two records with the same name won't both go in.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the number of records you added. It won't build until you do.

```csharp
[Fact]
public void Check2_AddingGrowsTheCount()
{
    // Set it up
    Registry registry = new Registry();

    // Do the thing
    registry.Add(registry.NewItem("the first one"));
    registry.Add(registry.NewItem("the second one"));

    // Check the answer
    Assert.Equal(FILL_THIS_IN, registry.Count);
}
```

</details>

**8. Run your tests:**

```bash
dotnet test Project.Tests
```

**1 passed.** An empty test passes too, so the next step makes sure that yours checks something.

**9. [Make it fail once.](lecture-notes.md#make-it-fail-once)** Change the number you expect to `3`, and run it again:

```bash
dotnet test Project.Tests
```

```
   Assert.Equal() Failure: Values differ
Expected: 3
Actual:   2
```

[Read the failure](lecture-notes.md#reading-a-failure). Then put the right number back and run it once more. **1 passed.**

**10. Commit it:**

```bash
git add .
```

```bash
git commit -m "The project gets a suite of its own"
```

### Task 3 in full

**Your test:** `Check3_FindHandsBackTheRecordItHolds`

`Find` has to give you the record that's in the registry, and not a copy with the same name. It's the same question as in [the lab's Task 4](lab/README.md#task-4-in-full).

**1. Write the test in `RegistryTests.cs`**, under your first one:

- **Set it up.** Make a new `Registry`. Make one record with `registry.NewItem("...")`, and **keep it in a variable**. Then add it.
- **Do the thing.** Call `registry.Find("...")` with the same name, and keep the answer in a variable called `found`.
- **Check the answer.** Use [`Assert.Same`](lecture-notes.md#the-assert-family). Your record goes first, and `found` goes second.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with the variable that holds the record you made. It won't build until you do.

```csharp
[Fact]
public void Check3_FindHandsBackTheRecordItHolds()
{
    Registry registry = new Registry();
    var record = registry.NewItem("the first one");
    registry.Add(record);

    var found = registry.Find("the first one");

    Assert.Same(FILL_THIS_IN, found);
}
```

</details>

**2. Run your tests:**

```bash
dotnet test Project.Tests
```

**2 passed.**

**3. Make it fail once.** Change the first part of the `Assert.Same` to `registry.NewItem("the first one")`. That's a new record with the same name. Run it, and read the failure. Then put your variable back and run it again.

**4. Commit it:**

```bash
git add .
```

```bash
git commit -m "Find hands back the record it holds"
```

### Task 4 in full

**Your test:** `Check4_RemovingAStrangerSaysNo`

When you remove a name that isn't in the registry, `Remove` should say `false`, and nothing should come off.

**1. Write the test in `RegistryTests.cs`**, under the last one:

- **Set it up.** Make a `Registry` with one record in it.
- **Do the thing.** Call `registry.Remove("...")` with a name that isn't in there, and keep the answer in a variable called `removed`.
- **Check the answer.** This one needs two lines. [`Assert.False`](lecture-notes.md#the-assert-family) checks that `removed` is false. `Assert.Equal` checks that `Count` is still what it was.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with how many records should still be there. It won't build until you do.

```csharp
[Fact]
public void Check4_RemovingAStrangerSaysNo()
{
    Registry registry = new Registry();
    registry.Add(registry.NewItem("the first one"));

    bool removed = registry.Remove("nobody by this name");

    Assert.False(removed);
    Assert.Equal(FILL_THIS_IN, registry.Count);
}
```

</details>

**2. Run your tests:**

```bash
dotnet test Project.Tests
```

**3 passed.**

**3. Make it fail once.** Change `Assert.False` to `Assert.True`, run it, and read the failure. Then put it back and run it again.

**4. Commit it:**

```bash
git add .
```

```bash
git commit -m "Removing a stranger says no"
```

### Task 5 in full

**Your test:** `Check5_TheSameNameCannotRegisterTwice`

This is [the new rule](lecture-notes.md#the-registrys-new-rule). When you add the same name twice, the registry should have **one** record. Right now it has two. **Write the test before you fix anything.**

**1. Write the test in `RegistryTests.cs`**, under the other three:

- **Set it up.** Make a new `Registry`.
- **Do the thing.** Call `registry.Add(registry.NewItem("..."));` twice, with **the same name both times**.
- **Check the answer.** Use `Assert.Equal`. How many records should there be?

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Replace `FILL_THIS_IN` with how many records there should be. It won't build until you do.

```csharp
[Fact]
public void Check5_TheSameNameCannotRegisterTwice()
{
    Registry registry = new Registry();

    registry.Add(registry.NewItem("the first one"));
    registry.Add(registry.NewItem("the first one"));

    Assert.Equal(FILL_THIS_IN, registry.Count);
}
```

</details>

**2. Run your tests. This one should fail:**

```bash
dotnet test Project.Tests
```

```
   Assert.Equal() Failure: Values differ
Expected: 1
Actual:   2
```

**3 passed and 1 failed.** [That's what you want](lecture-notes.md#red-then-green). Your test just found a real bug, and it's been in your registry since week 4.

**3. Open `Project/Registry.cs` and fix `Add`.** Before it adds anything, it should look for the name with your own `Find`. If `Find` hands back a record, that name is already in, so `Add` stops there with `return;`. [The notes show this one done](lecture-notes.md#the-guard-in-add).

⚠️ **`Add` stays `void`.** The checks look for it that way.

<details>
<summary><b>Stuck? Show me the shape</b></summary>

Change `Thing` to your record's name. Then replace `FILL_THIS_IN` with this record's name, which is `item.` and then the property that `NewItem` fills in. It won't build until you do both.

```csharp
public void Add(Thing item)
{
    if (Find(FILL_THIS_IN) != null)
    {
        return;
    }

    _items.Add(item);
}
```

</details>

**4. Run your tests again:**

```bash
dotnet test Project.Tests
```

**4 passed.** You didn't change the test. You changed the code.

**5. Run the checks:**

```bash
dotnet test Project.Checks
```

**2 of 2.** 🎉 Check 5 tests the same rule from outside your project. It also makes sure that a *different* name still goes in.

**6. Commit it:**

```bash
git add .
```

```bash
git commit -m "The same name cannot register twice: red, then green"
```

---

## Part 3 — Show it in the program

No test looks at `Program.cs`, so in this part you make the new rule show up on the screen.

**1. Open `Project/Program.cs`, and paste this right after the lines that add your records:**

```csharp
// Add called twice with the same name. The second one is refused.
registry.Add(registry.NewItem("the second one"));
Console.WriteLine($"Tried to register \"the second one\" twice - {registry.Count} on file.");
```

**2. Change `the second one` in both places** to a name your program already adds, spelled the same way.

**3. Run it.** When it asks, press <kbd>Enter</kbd> to skip:

```bash
dotnet run --project Project
```

```
Tried to register "Rest stop" twice - 3 on file.
```

The number is how many records you had before. The extra one didn't go in. *(This one is about claw machines. Yours has your name and your number.)*

**4. Commit it:**

```bash
git add .
```

```bash
git commit -m "The guard, visible in the program"
```

⚠️ **Don't skip this one.** `git push` only sends what you've committed.

---

## Part 4 — The pull request

**1. Push your branch:**

```bash
git push -u origin red-then-green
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

**Every task ends with a commit, and so does Part 3.** That's five, and three is the minimum for the points.

⚠️ **Only the commits on this week's branch count.** Committing straight to `main` loses the points for the commits and the points for the pull request.

---

## Submitting

**One URL in Canvas: your project repo.** It's the same one as last week.

---

## Grading — 20 points

| Points | What |
|---|---|
| 2 | Weeks 4–6 still hold — Topic, no public fields, All() copies, Find and Remove behave, IListed kept by record and registry, Everything() intact |
| 2 | Your test: adding two records grows Count to 2 — written by you, green in your own suite |
| 2 | Your test: Find hands back the very record the registry is holding — Assert.Same, not a lookalike |
| 2 | Your test: removing a name nobody has returns false and removes nothing |
| 4 | The same name cannot register twice — your test proves it AND my check agrees the guard is really in Add |
| 1 | Public project repo exists at the URL you submitted, and clones |
| 2 | The program builds and runs without crashing — even when fed nothing but Enter |
| 1 | `bin/` and `obj/` tracked **nowhere** in the project repo — the `.gitignore` holding |
| 2 | 3+ commits on **this week's branch** 👀 *(meaningful messages are a judgment call)* |
| 2 | A merge commit on `main` — this week's branch → pull request → merge |

> [!NOTE]
> **Your own tests are part of your grade.** `Project.Tests` gets run exactly as you wrote it, and your four tests are found by name. An empty test with the right name still gets read.

> [!WARNING]
> **A build failure zeroes all of it at once.** One missing semicolon and no test can run. Run both `dotnet test` commands before you push, every time.

---

## 🆘 Stuck?

| What you see | What it means |
|---|---|
| `CS0103: The name 'FILL_THIS_IN' does not exist in the current context` | You pasted a hint and the blank is still in it. Read the line above the hint, and put your own code there. |
| `CS0246: The type or namespace name 'Thing' could not be found` | You pasted the hint for `Add` and didn't change `Thing` to your record's name. |
| `CS0111: Type 'Registry' already defines a member called 'Add'` | You pasted the new `Add` and left the old one there. Delete the old one. |
| `CS0111: Type 'RegistryTests' already defines a member called '...'` | You pasted a finished test and left the unfinished one there. Delete the unfinished one. |
| `CS0246: The type or namespace name 'FactAttribute' could not be found`, and the file is in `Project/Project.Tests` | You made the test project inside `Project`. [It goes next to it](lecture-notes.md#a-test-project). Drag the `Project.Tests` folder to the top of your repo. |
| `CS0246: The type or namespace name 'Registry' could not be found` | The test project isn't connected to your program. Run Task 2's steps 2 and 3 again. |
| `No test is available in ...` | None of your tests has a `[Fact]` on it. |
| `error xUnit1000: Test classes must be public` | The class line needs `public` at the front: `public class RegistryTests`. |
| Red squiggles under `Assert` or `[Fact]`, but `dotnet test` works | VS Code hasn't seen the new project yet. **`Developer: Reload Window`.** Your code is fine. |
| Two of your tests fail after Task 5 | Task 2's test adds the same name twice. Give it two different names. |
| Your Task 5 test passes before you fix anything | Usually it isn't using the same name both times. Look for a small difference in the spelling. If the names match, your `Add` already refuses a name it has, so step 3 is done. Make the test fail one time, the way Task 3 did, and go on to step 4. |
| `Expected` shows the wrong value and `Actual` shows the right one | The two parts of your `Assert.Equal` are swapped. [What you expect goes first](lecture-notes.md#the-assert-family). |
| Your Task 5 test is green and check 5 is still red | `Add` is probably refusing every name. Read what check 5 says. |
| Check 1 went red in Task 5 | `Add` stopped adding. Look at the `if`: it should only `return` when `Find` hands something back. |
| **Five checks in the list** | You're running last week's checks. Do [Part 1](#part-1--catch-up-branch-and-bring-in-this-weeks-checks)'s step 5 again, both commands. |
| A value isn't what you think it is | Set a breakpoint and look. [Week 5's notes have the steps.](../week-05/lecture-notes.md#the-debugger-and-what-it-is-actually-for) |
| The checks can't find your program | The program isn't called `Project`, or it isn't next to `Project.Checks` at the top of your repo. |
| There's no **Compare & pull request** button | Click *Pull requests*, then *New pull request*, and choose `red-then-green`. If it isn't in the list, the branch hasn't been pushed. |
| `git push` says `src refspec red-then-green does not match any` | You never made the branch. Run `git checkout -b red-then-green`, and push again. |
| `MSB1003: Specify which project` | The command is missing its last part. It's `dotnet test Project.Tests` or `dotnet run --project Project`. |
| It can't find `Project` at all | You're in your coursework window. This homework runs in your project's window. |

**Prev:** [Week 7 Lab — The Update](lab/) · **Next:** [Week 8 Homework — It Survives the Night](../week-08/homework.md)
