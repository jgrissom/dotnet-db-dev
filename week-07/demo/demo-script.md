# Week 7 Demo — You Write the Checks 📻

**KDXR 88.1 · the overnight desk · the same station they work on**

Tonight is about unit tests. You work on the **ticket drawing**, a small new thing on the desk that has two bugs in it. The students work on four bugs that a software update put in the rest of the desk. After two of your segments you push the files you just finished, and they copy them in.

> **The shape of the night:** a drawing with a wrong answer in it, and no error → a project whose only job is to check the desk → what the checks have been all along → a test that fails on purpose → red, then green, twice. **Each demo segment is followed by the lab task that practices it.**

**Total: ~78 minutes of demo, in five short segments, and five lab blocks between them.** The lesson plan's timing table has the minutes.

---

## 0 · Before class

**The starting state, and check it before anything else:**

```text
dotnet-db-coursework/      ← open in VS Code. Where week 6 left it: week-01 to week-06, .gitignore, README.md
dotnet-db-starters/        ← a clone you can push to, next to it
```

- [ ] **Check the published sheet is current.** Open [the hosted cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-07/demo/script.html) and confirm the first line under the title says *KDXR 88.1*. If it doesn't, the Pages deploy is behind — **the markdown is the truth**; you lose checkboxes and Copy buttons, nothing else
- [ ] ⚠️ **Your own repository, clean, and on GitHub.** From the VS Code terminal of your `dotnet-db-coursework`:

  ```bash
  git status
  ```

  You want `Your branch is up to date with 'origin/main'` and `nothing to commit, working tree clean`
- [ ] ⚠️ **Rehearsed already? Put the repository back.** In the Explorer, delete `week-07`. Then:

  ```bash
  git add . && git commit -m "back to the end of week 6" && git push
  ```

- [ ] ⚠️ **Rehearsed already? Then `demo/week-07/` in the starters repo has your rehearsal files in it.** Clear it after your last rehearsal

  ```bash
  git -C ../dotnet-db-starters rm -r --quiet demo/week-07 && git -C ../dotnet-db-starters commit -m "demo: clear week 7" && git -C ../dotnet-db-starters push
  ```

  `did not match any files` means it is already empty
- [ ] ⚠️ **Update the starters clone, and prove you can push from it.** Tonight you push to it twice

  ```bash
  git -C ../dotnet-db-starters pull
  ```

  ```bash
  git -C ../dotnet-db-starters push
  ```

  `Everything up-to-date` is the answer you want
- [ ] 💡 **What *Highlight* means in this sheet:** select the code you are talking about, so the back row can see which part you mean. A word: double-click it. A phrase: drag across it. A whole line: click its line number in the left margin
- [ ] **A browser tab on the lab README** (`week-07/lab/README.md` on GitHub). It is the projector screen for every lab block tonight
- [ ] Terminal and editor fonts sized for the back row. **Make the terminal panel tall.** A failing test prints about 30 lines
- [ ] 💡 **Where to look in all that output:** the end. Each test has a line that says `Passed` or `Failed` with its name, and the totals are under them

---

## 1 · How do you know it's right?

- [ ] **Slide 1 is already up as the room settles.** It names tonight's theme. Read it to them in one go, then the line below
- [ ] 📖 **Read the slide:** *"Tonight is about unit tests. A unit test is a method that checks your code for you. We'll make a project that holds them. We'll write a test for a bug while the bug is still there, and watch it fail. Then we'll fix the bug and watch it pass. In your lab, a software update broke four things on the desk, and you do the same for each one."*
- [ ] 📖 **Then the deal for the night:** *"I work on something new, a drawing for concert tickets. You work on the rest of the desk. After two of the segments I send you my files, and the lab gives you the commands that copy them in. Lids down while I work, lids up for each lab block."*

---

## Lab A · Task 1, Part 1 — 15 minutes

- [ ] **Lids up. Put the lab README up in the browser, at *Task 1 in full*.** Do Part 1 on your own machine at the same time as the room. You need week 7 in your folder for §2
- [ ] 📖 *"Task 1, Part 1: copy week 7 in and commit it. Reload the window and run the checks. Then run the desk and look for the damage. Stop at the stop note after Part 1."*
- [ ] **Say the number when the checks finish:** *"One out of five. Check 1 is everything the update didn't touch. The four red ones are the four things it broke."*
- [ ] ⚠️ **Yours committed too?** Your own `week-07` has to be in and committed before §2
- [ ] 🎯 **Circulating:** ask *"how many of the four bugs can you see on the screen?"* The answer is one. The ad goes below zero if they type `a` enough times

---

## 2 · A project that checks the desk *(slide 2)*

- [ ] 📖 **Say what the drawing is:** *"The station is giving away two concert tickets tonight. Callers go in the drawing. At the end of the shift, the DJ picks a number, and the caller with that number wins."*

- [ ] **Run the desk: a DJ name, then `d` for the drawing, then `Dorothy`. Then `q`**

  ```bash
  dotnet run --project week-07/Lab
  ```

  ```
      1. Dorothy
      2. Bex
      3. Teodoro
      4. Dorothy
    4 people in the drawing.
  ```

- [ ] 🎯 **Ask, and wait:** *"Read the list. What's wrong with this drawing?"*
- [ ] 📖 **Then say it plainly:** *"Dorothy is in it twice. The desk says four people, and there are three. She has two chances to win and everybody else has one."*
- [ ] 📖 **Say what didn't happen:** *"There was no error and no warning. The program did exactly what the code says. The code is wrong."*
- [ ] 🎯 **Ask for hands:** *"In your labs, who has fixed a bug, run the program once to check, and never checked it again?"*
- [ ] 📖 **Say what we want:** *"I could fix this now and look at the screen to check. But next week somebody changes this class, and nobody types Dorothy twice. I want something that checks it every time."*
- [ ] ⚠️ **Leave it broken.** The fix is §3, after a test has failed on it

- [ ] 📖 **Before you make it:** *"I'm going to make a second project. Its only job is to call the code in my first project and check the answers. Yours came with this week's folder. I'm deleting mine, so you can watch one get made. You make one for your own project in the homework."*

- [ ] **Delete your copy**

  ```bash
  rm -r week-07/Lab.Tests
  ```

- [ ] **Make a new one**

  ```bash
  dotnet new xunit -o week-07/Lab.Tests -f net10.0
  ```

- [ ] 📖 *"You know dotnet new console. This is dotnet new xunit. xUnit is a library for writing tests, and it's one of the most used in .NET. So this is a test project."*

- [ ] **Connect it to the desk**

  ```bash
  dotnet add week-07/Lab.Tests reference week-07/Lab
  ```

- [ ] 📖 *"Two projects can't see each other's classes unless you say so. This line lets the test project use the classes in Lab."*

- [ ] **Copy in two settings files from the checks project.** One command each

  ```bash
  cp week-07/Lab.Checks/Lab.Checks.csproj week-07/Lab.Tests/Lab.Tests.csproj
  ```

  ```bash
  cp week-07/Lab.Checks/Directory.Build.rsp week-07/Lab.Tests/
  ```

- [ ] 📖 *"These two files are settings. They make the output list every test by name, with passed or failed next to it. The checks project already has them, so I'm using the same ones."*
- [ ] **Delete the sample test.** In the Explorer, right-click `week-07/Lab.Tests/UnitTest1.cs` → **Delete**
- [ ] ⚠️ **Reload the window.** Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>), then

  ```text
  Developer: Reload Window
  ```

  VS Code doesn't know about a project you just made until you do

- [ ] 🎞️ **GO TO SLIDE 2** — *A test is a method with [Fact] on it* · *"Here's a whole test. It's a method. The word Fact in square brackets marks it, and the test runner calls every method that has it. Inside, each line that says Assert checks one answer."*

- [ ] **Back to the editor. Make a new file in `week-07/Lab.Tests`.** Right-click the `Lab.Tests` folder in the Explorer → *New File…* → name it `OvernightTests.cs`. Paste this into it

  ```csharp
  // The station's own tests. They run every time somebody asks.
  namespace Lab.Tests;

  public class OvernightTests
  {
      // The Owl is on the air from ten at night until six in the morning.
      [Fact]
      public void TheOwlIsOnFromTenToSix()
      {
          Assert.True(Broadcast.IsOvernight(hour: 22));
          Assert.True(Broadcast.IsOvernight(hour: 5));
          Assert.False(Broadcast.IsOvernight(hour: 6));
      }
  }
  ```

- [ ] 📖 **Say what it checks:** *"IsOvernight takes an hour and says whether the Owl is on the air. The show runs from ten at night to six in the morning. This one already works, so it's a good first test."*
- [ ] 📖 **Highlight `Assert.True(`, then `Assert.False(`:** *"Assert True means: this answer should be true. Assert False means: this answer should be false."*
- [ ] 🎯 **Ask about each line before you run it. Pass or fail, and why?** Take an answer and don't confirm it. The run does that
  - **`hour: 22`:** *"First line. The hour is 22, which is ten at night. Does this line pass?"*
  - **`hour: 5`:** *"Second line. It's five in the morning. Does this line pass?"*
  - **`hour: 6`:** *"Third line. It's six in the morning, and this one says Assert False. Does this line pass?"*
  - 💡 **For you:** all three pass. At 6 the show is over, so `IsOvernight` says false, and `Assert.False` wanted false. Some people say *fail* because they see the word false

- [ ] **Run it**

  ```bash
  dotnet test week-07/Lab.Tests
  ```

  ```
    Passed Lab.Tests.OvernightTests.TheOwlIsOnFromTenToSix [2 ms]

  Test Run Successful.
  Total tests: 1
       Passed: 1
  ```

- [ ] 📖 **Settle it:** *"All three lines passed, so the test passed. On the third line, the show is over at six. IsOvernight says false, and false is what we asked for."*
- [ ] 🎯 **Point at the word `Passed` and the test's name. Ask, and wait:** *"Where have you seen output like this before?"*

- [ ] **Open `week-07/Lab.Checks/DeskChecks.cs`. Search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  public class DeskChecks
  ```

- [ ] 🎯 **Highlight `public class DeskChecks`, then `[Fact]`, then the first `Assert.True`:** *"This is the file that checks your lab. It's a class. It has methods with Fact on them. And in the methods, there's one Assert after another."*
- [ ] 📖 **Say it straight out:** *"The checks are unit tests. They have been since week 1. We called them checks, and everybody else calls them unit tests. You can read any of these files now."*
- [ ] 📖 **Say why the code has been in classes all this time:** *"A test calls a method by its name, from another project. It can call a method in a class. It can't call anything in Program.cs. That's why the work goes in classes, and Program.cs asks the questions and prints."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 7: a test project for the desk"
  ```

---

## Lab B · Task 1, Part 2 — 8 minutes

- [ ] **Lids up. The lab README, at *Part 2: read two tests*.**
- [ ] 📖 *"Task 1, Part 2: your test project came with one test in it. Read it and run it. Then open the checks file and read check 3 from top to bottom. No code yet. Stop at the stop note before Task 2."*
- [ ] 🎯 **Circulating:** ask *"what would make check 3 fail?"* The answer is an ad that doesn't count down, or one that goes below zero
- [ ] ⚠️ **Red squiggles under `[Fact]`, but `dotnet test` works?** They skipped the reload in Part 1. `Developer: Reload Window` fixes it

---

## 3 · Red, then green *(slides 3–4)*

- [ ] 📖 **Before you trust the first test:** *"Our test passed the first time we ran it. How do I know it can fail? Maybe it doesn't check anything. So I'm going to make it wrong on purpose, one time."*

- [ ] **Open `week-07/Lab.Tests/OvernightTests.cs`. In the first `Assert`, change `22` to `21`.** Don't run it yet
- [ ] 🎯 **Ask, and wait:** *"21 is nine at night. The show isn't on yet. The other two lines didn't change. Does the test pass?"*

- [ ] **Run it**

  ```bash
  dotnet test week-07/Lab.Tests
  ```

  ```
    Failed Lab.Tests.OvernightTests.TheOwlIsOnFromTenToSix [1 ms]
    Error Message:
     Assert.True() Failure
  Expected: True
  Actual:   False
    Stack Trace:
       at Lab.Tests.OvernightTests.TheOwlIsOnFromTenToSix() in week-07/Lab.Tests/OvernightTests.cs:line 10
  ```

- [ ] 📖 **Point at the test's name:** *"The name tells you what broke. That's why the name says a rule."*
- [ ] 📖 **Point at `Expected` and `Actual`:** *"Expected is what the test asked for. Actual is what the code said. We asked for true, and at nine at night the code says false."*
- [ ] 📖 **Point at the end of the last line:** *"This is where. The file is OvernightTests, and it's line 10."* 💡 The path on your screen is longer, because it starts at the top of your disk
- [ ] 📖 **Then the other two lines:** *"The other two lines are still right, and it doesn't matter. If one assert fails, the test fails. It stops there and never gets to the rest."*

- [ ] 🎞️ **GO TO SLIDE 3** — *Make it fail once* · *"When a test passes the first time, make it wrong one time and run it. If it fails, you know it checks something. Then put it back."*

- [ ] **Put the `22` back and run it again.** One passed

  ```bash
  dotnet test week-07/Lab.Tests
  ```

- [ ] 📖 **Now the drawing:** *"Now Dorothy's two entries. This one is a real bug, so I don't have to make anything wrong. I write the test first. The bug is still there, so the test should fail."*

- [ ] **Make a new file in `week-07/Lab.Tests`,** named `DrawingTests.cs`. Paste this into it

  ```csharp
  namespace Lab.Tests;

  public class DrawingTests
  {
      [Fact]
      public void ACallerIsInTheDrawingOnce()
      {
          Drawing drawing = new Drawing();
          Caller dorothy = new Caller("Dorothy");

          drawing.Enter(dorothy);
          drawing.Enter(dorothy);

          Assert.Equal(1, drawing.Count);
      }
  }
  ```

- [ ] 📖 **Highlight the first two lines inside the test:** *"A test has three parts. First, set up what you need. I need a drawing and one caller."*
- [ ] 📖 **Highlight the two `Enter` lines:** *"Second, do the thing you're testing. I put Dorothy in twice, the same as I did at the desk."*
- [ ] 📖 **Highlight the `Assert` line:** *"Third, check the answer. There should be one entry. In Assert Equal, the answer you expect goes first, and what the code says goes second."*
- [ ] 🎯 **Ask, and wait:** *"Pass or fail? What number will it say for Actual?"*

- [ ] **Run it**

  ```bash
  dotnet test week-07/Lab.Tests
  ```

  ```
    Failed Lab.Tests.DrawingTests.ACallerIsInTheDrawingOnce [3 ms]
    Error Message:
     Assert.Equal() Failure: Values differ
  Expected: 1
  Actual:   2
  ```

- [ ] 🎯 **Let them read it, then:** *"It failed, and that's what I wanted. It expected one entry and there are two. That's the same bug we saw at the desk. So now I know this test can see it."*

- [ ] **Open `week-07/Lab/Drawing.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  _entries.Add(caller);
  ```

  Highlight the method it is in, `Enter`, and leave it highlighted
- [ ] 📖 **Before you change it:** *"Enter puts a caller in the drawing. Right now it adds whoever you give it, every time. I want it to look first. If the caller is already in, it says no and adds nothing."*
- [ ] **Replace the `_entries.Add(caller);` line with this.** The `return true;` under it stays

  ```csharp
          // Each caller goes in once.
          foreach (Caller entry in _entries)
          {
              if (entry.Name == caller.Name)
              {
                  return false;
              }
          }

          _entries.Add(caller);
  ```

- [ ] 📖 **Highlight the `foreach`, down to its closing brace:** *"It goes through everybody in the drawing. If one of them has the same name, it returns false, and the method ends right there."* **Then the `Add` line:** *"It only gets to this line if nobody had that name."*

- [ ] **Run the tests**

  ```bash
  dotnet test week-07/Lab.Tests
  ```

  ```
  Total tests: 2
       Passed: 2
  ```

- [ ] 📖 *"I didn't touch the test. I changed the code, and the same test passes now. It stays in the project, so if somebody breaks this next month, it fails again."*

- [ ] 🎞️ **GO TO SLIDE 4** — *Red, then green* · *"This is the order for every bug. Write the test. Run it and watch it fail. Fix the code. Run it again and watch it pass. A failed test shows up in red and a passed one shows up in green, so people call this red, then green."*
- [ ] 📖 **Why red comes first:** *"If I fix the bug first, the test passes the first time. Then I don't know if it would have caught the bug."*

- [ ] **Now the desk: a DJ name, then `d`, then `Dorothy`. Then `q`**

  ```bash
  dotnet run --project week-07/Lab
  ```

  ```
      1. Dorothy
      2. Bex
      3. Teodoro
    3 people in the drawing.
  ```

- [ ] 📖 *"The desk says Dorothy is already in the drawing, and the list still has three people. The desk can say that because Enter answered false."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 7: a caller is in the drawing once"
  ```

- [ ] **Push it to the starters repo — one block copies the two files there, commits there, and pushes.** Silent; they watch. `main -> main` at the end means it reached GitHub

  ```bash
  mkdir -p ../dotnet-db-starters/demo/week-07 && cp week-07/Lab/Drawing.cs week-07/Lab.Tests/DrawingTests.cs ../dotnet-db-starters/demo/week-07/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 7 demo: a caller is in the drawing once" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **An error stops the block where it happened.** If the commit went through and only the push failed, don't run the block again: it stops at *nothing to commit*. Run only the last part, from `git -C ../dotnet-db-starters pull --rebase` on
- [ ] 📖 *"My two files are in the starters repo now. One is the drawing, and the other is the test I just wrote. You can keep that test open while you write yours."*

---

## Lab C · Task 2 — 25 minutes

- [ ] **Lids up. The lab README, at *Task 2 in full*.** Part 1 copies your files in, and Part 2 is theirs to write
- [ ] 📖 *"Task 2 is what I just did. First copy my files in. Then there's a bug in the clock. Write a test for it and watch it fail. After it fails, fix the line. Stop at the stop note after the commit."*
- [ ] 🎯 **Circulate the whole time.** The question to ask: *"has your test failed yet?"* Watch for anybody fixing the line before they've seen it fail
- [ ] 💡 **A test that passes with the bug still in** is usually checking a time like `893`, which the bug gets right. Point them at `605` in the task
- [ ] 💡 **Task 2 has a short debugger part, between the failure and the fix.** If the debugger never stops, they missed the margin and there's no red dot
- [ ] ⚠️ **If your push is still going when the block starts,** they start with Part 2. Their task doesn't need your files

---

## ☕ Break — 10 minutes

---

## 4 · The second bug

- [ ] **Run the desk: a DJ name. Then `d` and `Dorothy`, so the list is on the screen. Then `w` and `1`. Then `q`**

  ```bash
  dotnet run --project week-07/Lab
  ```

  ```
      1. Dorothy
      2. Bex
      3. Teodoro
  ```

  Then, after `w` and `1`:

  ```
    Number 1 wins: Bex
  ```

- [ ] 🎯 **Ask, and wait:** *"The DJ picked number 1. Who should have won?"*
- [ ] 📖 **Then say it plainly:** *"Dorothy is number 1 on the list, and the desk says Bex won. The station just gave the tickets to the wrong person."*
- [ ] 🎯 **Ask, and wait:** *"What do I do first?"* 💡 The answer you want is *write a test*. If somebody says *fix it*, ask what we'd know about the test if it passed the first time

- [ ] **Make a new file in `week-07/Lab.Tests`,** named `WinnerTests.cs`. Paste this into it

  ```csharp
  namespace Lab.Tests;

  public class WinnerTests
  {
      [Fact]
      public void TheNumberPicksTheRightCaller()
      {
          Drawing drawing = new Drawing();
          Caller dorothy = new Caller("Dorothy");
          Caller bex = new Caller("Bex");
          drawing.Enter(dorothy);
          drawing.Enter(bex);

          Caller? winner = drawing.Winner(1);

          Assert.Same(dorothy, winner);
      }
  }
  ```

- [ ] 📖 **Highlight the first five lines inside the test:** *"Set it up. A drawing, two callers, and both of them go in. Dorothy is first."*
- [ ] 📖 **Highlight the `Winner` line:** *"Do the thing. The DJ picks number 1, and I keep the answer in a variable, so I can check it."*
- [ ] 📖 **Highlight `Assert.Same`:** *"This one is new. Assert Same asks if these are the same object. I don't want another caller who happens to be named Dorothy. I want the Dorothy I put in."*

- [ ] **Run it**

  ```bash
  dotnet test week-07/Lab.Tests
  ```

  ```
    Failed Lab.Tests.WinnerTests.TheNumberPicksTheRightCaller [3 ms]
    Error Message:
     Assert.Same() Failure: Values are not the same instance
  Expected: Caller { CallsTonight = 0, Favorite = null, Name = "Dorothy" }
  Actual:   Caller { CallsTonight = 0, Favorite = null, Name = "Bex" }
  ```

- [ ] 📖 **Point at `Expected`, then `Actual`:** *"It failed. We expected Dorothy, and the code gave us Bex. The word instance means object. These are two different callers."*

- [ ] **Open `week-07/Lab/Drawing.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  return _entries[number];
  ```

- [ ] 📖 **Before you change it:** *"Winner takes the DJ's number and hands back the caller with that number. Right now number 1 gives you the second person. I want number 1 to give you the first."*
- [ ] 🎯 **Highlight `_entries[number]`. Ask, and wait:** *"The number is 1. Which caller is that in a list?"*
- [ ] 📖 **Then the answer:** *"The second one. A list starts counting at zero, and the DJ starts at one."*
- [ ] **Replace that line with this**

  ```csharp
          // The DJ counts from 1. A list counts from 0.
          return _entries[number - 1];
  ```

- [ ] 📖 **Highlight `number - 1`:** *"Take one away from the DJ's number, and it matches the list."*

- [ ] **Run the tests**

  ```bash
  dotnet test week-07/Lab.Tests
  ```

  ```
  Total tests: 3
       Passed: 3
  ```

- [ ] 📖 *"Three tests, and all three passed. I changed Drawing just now, and I didn't have to check Dorothy's two entries again. The first test did that for me."*

- [ ] **And the desk: a DJ name, then `w`, then `1`. Then `q`**

  ```bash
  dotnet run --project week-07/Lab
  ```

  ```
    Number 1 wins: Dorothy
  ```

- [ ] 📖 **Say what the tests don't tell you:** *"Three tests passed. That means the three things I wrote down are right. It doesn't mean the whole program is right. A test only checks what you thought to check."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 7: the number picks the right caller"
  ```

- [ ] **Push it to the starters repo — one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-07/Lab/Drawing.cs week-07/Lab.Tests/WinnerTests.cs ../dotnet-db-starters/demo/week-07/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 7 demo: the number picks the right caller" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] 🎯 **Define done on their machine:** *"You're done when `dotnet test week-07/Lab.Checks` says five out of five. And you have a test of your own for each of the four bugs."*

---

## Lab D · Tasks 3 and 4 — 45 minutes

- [ ] **Lids up. The lab README, at *Task 3 in full*.** Part 1 copies your files in, and Part 2 is theirs to write
- [ ] 📖 *"Two more bugs. Task 3 is the ad that goes below zero. Task 4 is the switchboard, and it needs Assert Same, like the test I just wrote. Both times, look at the bug on the desk. Then write the test, watch it fail, and fix the line. Stop at the stop note after Task 4's commit."*
- [ ] 🎯 **Circulating at Task 3:** ask *"which lines set it up, which lines do the thing, and which line checks it?"*
- [ ] 🎯 **Circulating at Task 4:** this is where people get stuck. Ask them to read `Expected` and `Actual` out loud. Both say Dorothy, and the number of calls is different, so there are two Dorothys
- [ ] ⚠️ **A test that's still red after the fix in Task 4?** `Take` still makes a `new Caller` when it already found one

---

## ☕ Break — 10 minutes

---

## Lab E · Task 5, then try to break it — 34 minutes

- [ ] **Lids up. The lab README, at *Task 5 in full*.** There's nothing to copy in for this one
- [ ] 📖 *"Task 5 is in Hour.cs. The desk says the ad has three plays left, and it just played one. This test needs an hour with an ad in it. The setup is on the page, and the check is yours. Then spend a few minutes trying to break your own desk."*
- [ ] 📖 **For anyone who's finished:** *"If your lab is done, open this week's homework and start it now, while I'm here. Do Part 1 and Task 2 before you leave. Task 2 makes your test project, and that's where the questions usually come up."*
- [ ] ⚠️ **Stop when the timing table says to, wherever the room is.** Whatever is left finishes at home

---

## 5 · Wrap *(slide 5)*

- [ ] 🎞️ **GO TO SLIDE 5** — *Tonight, in one picture* · *"A test is a method with Fact on it. Set it up, do the thing, check the answer. For a bug, write the test first and watch it fail. Then fix the code and watch it pass. And keep the test."*
- [ ] 🎯 **The forward line:** *"One thing is still true about this desk. When you press q, everything that happened tonight is gone. Next week we save it to a file."*
- [ ] 📖 **Say what goes away:** *"The drawing was for tonight only. The tickets are given away, so next week's desk doesn't have it. The fixes you made tonight are still there."*
- [ ] **Homework: one URL in Canvas, your project repo**
- [ ] 📖 **Say what the homework is** — *"You make a test project for your own registry, and you write four tests. Three of them pass right away. The fourth one finds a bug that your registry probably has. You can add the same name twice, the same as Dorothy in the drawing."*
- [ ] ⚠️ **Say the branch line out loud** — *"Your homework goes on a branch, and nothing goes straight to main."*
- [ ] ⚠️ **Say the checks line out loud** — *"Part 1 copies this week's checks into your project. This week there are only two of them. If you see five, you're running last week's. The rest of the points are for the tests you write yourself."*
