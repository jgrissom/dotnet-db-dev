# Week 7 — Lecture Notes

These notes explain the *why* behind the lab and the homework. The examples come from three places: the desk's **ticket drawing** (your instructor's demo), the **four broken things** on the desk (your lab), and a **claw machine registry** (a project like yours).

## The bill for testable shape

Since week 1, this course has had one rule about where code goes: **the work goes in a class, and `Program.cs` asks the questions and prints.** This week you see what the rule was for.

A **unit test** is a method that calls your code and checks the answer. It lives in a different project from the code it checks. So it can only use what one project can see in another one: public classes and their public methods.

That's why it can't check anything in `Program.cs`. A method you write there isn't in a class of yours, so no other file has a name to call it by.

Your `Registry` has been a class since week 4. You don't have to move anything before you test it.

And here is the other half. **The checks are unit tests.** Open any `Lab.Checks` or `Project.Checks` folder from this course. You'll find a class, methods marked `[Fact]`, and one `Assert` after another. This course calls them checks. Everybody else calls them unit tests.

---

## A test project

Tests go in a project of their own. You make one with `dotnet new`, the same way you made your program:

```bash
dotnet new xunit -o Project.Tests -f net10.0
```

**xUnit** is a library for writing tests, and one of the most used in .NET. `dotnet new xunit` makes a project that has it already.

Two projects can't see each other's classes until you connect them:

```bash
dotnet add Project.Tests reference Project
```

Now the test project can use the classes in `Project`.

**The test project goes next to the project it tests, never inside it.** A project builds every `.cs` file in its folder, and in every folder under it. Put `Project.Tests` inside `Project`, and your program tries to build the tests too. It fails with `CS0246`, about a `FactAttribute` you never wrote.

### The test project's csproj

The file that ends in `.csproj` holds a project's settings. The homework copies this one from `Project.Checks`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
    <!-- List every test, passed and failed, not just the failures. -->
    <VSTestLogger>console%3Bverbosity=normal</VSTestLogger>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.14.1" />
    <PackageReference Include="xunit" Version="2.9.3" />
    <PackageReference Include="xunit.runner.visualstudio" Version="3.1.4" />
  </ItemGroup>

  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\Project\Project.csproj" />
  </ItemGroup>

</Project>
```

You don't have to change anything in it. Two parts are worth knowing about:

- **`VSTestLogger`** makes the output list every test by name, passed and failed. Without it you only see the ones that failed.
- **`ProjectReference`**, at the bottom, is the line that connects it to your program.

The homework also copies a small file called `Directory.Build.rsp`. Without that file, a failed test prints twice, and the last line says the build failed when it didn't.

---

## A fact: set the scene, do the thing, check the answer

A test is a method with `[Fact]` on it, in a public class. `dotnet test` finds every method marked `[Fact]` and calls it. You never call one yourself.

Here's a whole file with one test in it, for a registry of claw machines:

```csharp
// Project.Tests/RegistryTests.cs
namespace Project.Tests;

public class RegistryTests
{
    [Fact]
    public void Check2_AddingGrowsTheCount()
    {
        Registry registry = new Registry();

        registry.Add(registry.NewItem("Bowling alley"));
        registry.Add(registry.NewItem("Rest stop"));

        Assert.Equal(2, registry.Count);
    }
}
```

**Every test has the same three parts:**

1. **Set it up.** Make the objects you need, and nothing else. This test needs one registry.
2. **Do the thing you're testing.** Here that's the two `Add` calls. Often it's one line.
3. **Check the answer.** Each `Assert` checks one thing. If they all pass, the test passes. If one fails, the test fails, and it stops there without running the rest.

**The method is always `public void`, with nothing in the parentheses.**

**Name it after the rule it checks.** The name is the first thing you read when it fails. `AddingGrowsTheCount` tells you what broke. `Test1` doesn't.

---

## The Assert family

```csharp
// each of these goes inside a test
Assert.Equal(2, registry.Count);
Assert.True(drawing.Enter(dorothy));
Assert.False(registry.Remove("nobody by this name"));
Assert.Same(dorothy, drawing.Winner(1));
Assert.Contains("(2 left)", aired[0]);
```

| | It asks | What goes where |
|---|---|---|
| **`Assert.Equal`** | Are these two values the same? | What you **expect** goes first. What the code says goes second |
| **`Assert.True`** | Is this true? | One thing, a `bool` |
| **`Assert.False`** | Is this false? | One thing, a `bool` |
| **`Assert.Same`** | Are these two the **same object**? | The one you expect goes first |
| **`Assert.Contains`** | Is this piece of text in this longer text? | The piece goes first |

**The order matters in `Assert.Equal`.** If you swap the two, the test still passes and fails at the right times. But when it fails, the message is backwards. It tells you that the right answer was the wrong one.

**`Assert.Same` is for objects.** Two callers can both be named Dorothy and be two different objects. `Same` asks if you got *that* one back. Use it for a method like `Find` or `Take`, which should hand you the object that's in the list and not a new one with the same name.

### Asserting on something a method hands back

Sometimes the thing you want to check is what a method **returned**. If it returned a list, you check one item in it:

```csharp
// inside the RegistryTests class
[Fact]
public void TheListingShowsTheRecord()
{
    Registry registry = new Registry();
    registry.Add(registry.NewItem("Bowling alley"));

    List<IListed> listing = registry.Everything();

    Assert.Contains("Bowling alley", listing[1].Line());
}
```

- **The setup has two objects.** There's a registry and a record, and `Add` puts one in the other.
- **Keep what the method hands back in a variable.** You need it on the next line.
- **Use `[ ]` to get one item.** `listing[0]` is the first item, which is the registry's heading. `listing[1]` is the record.

---

## Reading a failure

This is the drawing's test, before the bug was fixed:

```
  Failed Lab.Tests.DrawingTests.ACallerIsInTheDrawingOnce [3 ms]
  Error Message:
   Assert.Equal() Failure: Values differ
Expected: 1
Actual:   2
```

Read it in this order:

1. **The name** says which rule broke. A caller should be in the drawing once.
2. **`Expected`** is what the test asked for, and **`Actual`** is what the code said. There should be one entry, and there are two.
3. **The end of the last line** has the file and the line number of the `Assert` that failed.

---

## Make it fail once

A test that passes the first time might not be checking anything. An empty test passes. So does a test that checks the wrong value.

So make it fail one time, on purpose:

1. Run it. It passes.
2. Change what you expect to something wrong, like `Assert.Equal(3, registry.Count)`.
3. Run it. It should **fail**. Read the message.
4. Put the right answer back, and run it again.

If it didn't fail at step 3, the test isn't checking what you think it is.

---

## Red, then green

A failed test shows up in red and a passed one shows up in green. For a **bug**, always go in this order:

1. **Write the test** while the bug is still there. Check for what *should* be true.
2. **Run it, and watch it fail.** Read `Expected` and `Actual`, and make sure that they describe your bug.
3. **Fix the code.** Don't touch the test.
4. **Run it again, and watch it pass.**

**Why not fix the bug first?** Then the test passes the first time you run it, and you don't know if it would have caught the bug.

**Then keep the test.** It runs with all the others from now on. If somebody brings the bug back next month, the test fails that day.

---

## What a test cannot see

**A test only checks what you wrote down.** The lab's clock shows `10:5` when it should show `10:05`. A test that asks about 893 seconds passes with that bug in it, because `14:53` already has two digits. A test that asks about 605 fails. **Picking the value is the hard part.** Try the ones at the edge: a number under ten, a zero, an ad that has run out, the same name twice.

**A passed test doesn't mean the program is right.** It means that the things you wrote down are right.

**A test can be wrong too.** It's code. When one fails and you don't know why, read your own `Assert` first.

---

## The registry's new rule

Your homework changes one thing about how your registry works: **the same name can't go in twice.**

Right now it can. Add `Rest stop` twice, and `Count` says 2 when there's one claw machine. There's no error. Every registry in the class does this, because nothing since week 4 has told it not to.

So it's a real bug, and you can use red, then green on it.

### The guard in Add

The fix goes in `Add`, and it uses the `Find` you wrote in week 5:

```csharp
// inside Registry
public void Add(ClawMachine item)
{
    if (Find(item.Name) != null)
    {
        return;
    }

    _items.Add(item);
}
```

`item.Name` is the property that `NewItem` fills in. Yours may be called something else. It's the same one that your `Find` compares.

If `Find` hands back a record, that name is already in, and the method ends there. If it hands back `null`, the name is new, and the record goes in. An `if` that stops a method early like this is called a **guard**.

**`Add` doesn't tell anybody that it said no.** It's `void`, so it has nothing to hand back. You can only see it in the count, and that's what your test checks. The drawing's `Enter` is different. It returns a `bool`, so the desk can print *Dorothy is already in the drawing.* In week 13 you see a third way for a method to say no.

### The four facts, and their names

The homework dictates the names of your four tests, because your grade looks for them by name:

| Test | What it checks | The first time you run it |
|---|---|---|
| `Check2_AddingGrowsTheCount` | Add two, and `Count` is 2 | passes |
| `Check3_FindHandsBackTheRecordItHolds` | `Find` gives you the same object you put in | passes |
| `Check4_RemovingAStrangerSaysNo` | Removing a name nobody has says `false`, and nothing comes off | passes |
| `Check5_TheSameNameCannotRegisterTwice` | The new rule | **fails**, until you write the guard |

What goes inside each one is yours.

There's a check 5 in `Project.Checks` too, with the same name. It tests the rule from outside, and yours shows that you wrote a test for it. You need both.

---

## 🔧 Troubleshooting

| What you see | What it means |
|---|---|
| Red squiggles under `Assert` or `[Fact]`, but `dotnet test` works | VS Code hasn't seen the new project yet. Run **`Developer: Reload Window`** from the Command Palette. Your code is fine. |
| `CS0246: The type or namespace name 'FactAttribute' could not be found` | A test is in the wrong project. Either you wrote it in a file in `Lab` or `Project`, or the whole test project is inside your program's folder. |
| `CS0246: The type or namespace name 'Registry' could not be found` | The test project isn't connected to your program. Run `dotnet add Project.Tests reference Project`. |
| `No test is available in ...` | None of the methods has a `[Fact]` on it. |
| `error xUnit1000: Test classes must be public` | The class line needs `public` at the front. |
| Your test passes and you can still see the bug | It asks about a value the bug gets right. Pick one that the bug gets wrong. |
| `Expected` shows the wrong value and `Actual` shows the right one | The two parts of your `Assert.Equal` are swapped. |
| A test fails and the code looks right | Read your own `Assert`. The test may be the part that's wrong. |
| `MSB1003: Specify which project` | You didn't name a project. It's `dotnet test week-07/Lab.Tests` in your coursework window, and `dotnet test Project.Tests` in your project's window. |
| A value isn't what you think it is | Set a breakpoint and look. [Week 5's notes have the steps.](../week-05/lecture-notes.md#the-debugger-and-what-it-is-actually-for) |
