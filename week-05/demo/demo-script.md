# Week 5 Demo — How Many Are There? 📻

**KDXR 88.1 · the overnight desk · the same station they work on**

Tonight is about what is on the other end of a variable: an object of its own, an object something else is holding too, or nothing. You work on the **rotation** live, and the students do the same things to the **switchboard**. After each of your segments you push your finished `Rotation.cs`, and they copy it in to read and run while they work.

> **The shape of the night:** a count that every cart shares → what `static` says, and the fix → the debugger, watching objects get made → a search that can come back with nothing → a copy of a list that is not a copy of what is in it. **Each demo segment is followed by the lab task that practices it.**

**Total: ~103 minutes of demo, in seven short segments, and six lab blocks between them.** The lesson plan's timing table has the minutes.

---

## 0 · Before class

**The starting state, and check it before anything else:**

```text
dotnet-db-coursework/      ← open in VS Code. Where week 4 left it: week-01 to week-04, .gitignore, README.md
dotnet-db-starters/        ← a clone you can push to, next to it
```

- [ ] **Check the published sheet is current.** Open [the hosted cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-05/demo/script.html) and confirm the title says *How Many Are There?* If it doesn't, the Pages deploy is behind — **the markdown is the truth**; you lose checkboxes and Copy buttons, nothing else
- [ ] ⚠️ **Your own repository, clean, and on GitHub.** From the VS Code terminal of your `dotnet-db-coursework`:

  ```bash
  git status
  ```

  You want `Your branch is up to date with 'origin/main'` and `nothing to commit, working tree clean`
- [ ] ⚠️ **Rehearsed already? Put the repository back.** In the Explorer, delete `week-05`. Then:

  ```bash
  git add . && git commit -m "back to the end of week 4" && git push
  ```

- [ ] ⚠️ **Rehearsed already? Then `demo/week-05/` in the starters repo has your rehearsal files in it.** Clear it after your last rehearsal

  ```bash
  git -C ../dotnet-db-starters rm -r --quiet demo/week-05 && git -C ../dotnet-db-starters commit -m "demo: clear week 5" && git -C ../dotnet-db-starters push
  ```

  `did not match any files` means it is already empty
- [ ] ⚠️ **Update the starters clone, and prove you can push from it.** Tonight you push to it three times

  ```bash
  git -C ../dotnet-db-starters pull
  ```

  ```bash
  git -C ../dotnet-db-starters push
  ```

  `Everything up-to-date` is the answer you want
- [ ] ⚠️ **Prove the debugger stops, before the room arrives.** §4 and §6 both need it. Put a breakpoint on any line of last week's `Program.cs`, press <kbd>F5</kbd>, answer whichever pickers appear, and confirm it stops. **Notice whether the program waited for you to type at its first prompt** — §4 and §6 each have a line for the machine where it does. Then take the breakpoint off and click `Stop`. **If it will not stop, run `Developer: Reload Window`** from the Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>) and try again
- [ ] ⚠️ **Then delete the `.vscode` folder at the top of your repo.** The debugger writes it the first time you press <kbd>F5</kbd>, and it names one project. §4 shows the room that folder appearing, so it has to be gone first
- [ ] 💡 **What *Highlight* means in this sheet:** select the code you are talking about, so the back row can see which part you mean. A word: double-click it. A phrase: drag across it. A whole line: click its line number in the left margin
- [ ] **A browser tab on the lab README** (`week-05/lab/README.md` on GitHub). It is the projector screen for every lab block tonight
- [ ] Terminal and editor fonts sized for the back row. **Make the terminal panel tall.** The desk prints two tables

---

## 1 · One question about a variable

- [ ] **Slide 1 is already up as the room settles.** It names tonight's theme. Read it to them in one go, then the line below
- [ ] 📖 **Read the slide:** *"Tonight is about one question. What does a variable actually hold? We'll see what the word static really says, and when it's the right word. We'll use the debugger to watch an object get made. We'll write a search that can come back with nothing. We'll see that a copy of a list is not a copy of the things in it. And in your lab, you'll teach the switchboard to tell three callers apart."*
- [ ] 📖 **Then the deal for the night:** *"I work on the rotation. That's the list of songs loaded for tonight, and the desk calls each one a cart. You work on the switchboard, which is the list of people who called. After three of the segments I send you my file, and the lab gives you the commands that copy it in. Lids down while I work, lids up for each lab block."*

---

## Lab A · Task 1, Part 1 — 10 minutes

- [ ] **Lids up. Put the lab README up in the browser, at *Task 1 in full*.** Do Part 1's six steps on your own machine at the same time as the room. You need week 5 in your folder for §2
- [ ] 📖 *"Task 1, Part 1: copy week 5 in and commit it. Then reload the window and run the checks. Stop at the stop note after Part 1."*
- [ ] ⚠️ **Do the window reload with them, and say why:** *"VS Code worked out what was in this folder when I opened it. Week 5 wasn't there yet. Reloading is how it finds out."*
- [ ] **Say the number when the checks finish:** *"One out of five. Check 1 is everything the desk already does."*
- [ ] ⚠️ **Yours committed too?** Your own `week-05` has to be in and committed before §2
- [ ] 💡 **Say this once, so nobody thinks your screen is broken:** *"My switchboard is going to show wrong numbers all night. Fixing the switchboard is your job, not mine."*

---

## 2 · A count that belongs to nobody

- [ ] **Run the desk: a DJ name, then `p`, then `p` again, then `q`**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
  │ CART           │ LENGTH │ PLAYS │
  ├────────────────┼────────┼───────┤
  │ Nightjar       │ 3:47   │ 1     │
  │ Slack Water    │ 4:12   │ 1     │
  │ Long Way Round │ 5:31   │ 0     │
  ╰────────────────┴────────┴───────╯
  0 plays tonight.
  ```

- [ ] 📖 **Point at the rows, then at the last line:** *"I played two carts. Nightjar shows one play. Slack Water shows one play. Long Way Round shows zero. Those three rows are right. The line under the table says zero plays tonight, and that line is wrong."*

- [ ] **Open `week-05/Lab/Rotation.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  return 0;
  ```

  Highlight the method it is in, `TotalPlays`, and leave it highlighted
- [ ] 📖 **Before you change it:** *"TotalPlays tells the desk how many carts went out tonight, all of them added together. Right now it hands back zero every time. That zero is the zero on the screen. I want it to hand back the real number."*
- [ ] 📖 **Say where you are going to get the number:** *"Song already keeps a count. It's a property called PlaysTonight. So I'll ask Song for it."*
- [ ] **Replace the `return 0;` line with this one**

  ```csharp
          return Song.PlaysTonight;
  ```

- [ ] **Build it**

  ```bash
  dotnet build week-05/Lab
  ```

  ```
  week-05/Lab/Rotation.cs(46,16): error CS0120: An object reference is required for the non-static field, method, or property 'Song.PlaysTonight'
  ```

- [ ] 🎯 **Ask for hands, and wait for them:** *"Who has seen this error before?"* Then the second question, and wait again: *"What did you do to make it go away?"*
- [ ] 💡 **The word you are waiting for is `static`.** If nobody says it, say it yourself: *"I have fixed this error many times, and I always fixed it the same way. I added the word static."*

- [ ] **Open `week-05/Lab/Song.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  public int PlaysTonight
  ```

  **Replace that line with this one.** The only change is the word `static`

  ```csharp
      public static int PlaysTonight { get; private set; }
  ```

- [ ] **Build it again**

  ```bash
  dotnet build week-05/Lab
  ```

  ```
  week-05/Lab/Program.cs(215,25): error CS0176: Member 'Song.PlaysTonight' cannot be accessed with an instance reference; qualify it with a type name instead
  ```

- [ ] 📖 *"The first error is gone. Now there's a different error, in Program.cs. It says to use the type name. The type name is Song with a capital S. So I'll do what it says."*

- [ ] **Open `week-05/Lab/Program.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  {song.PlaysTonight}
  ```

  **Replace that line with this one.** The only change is the capital `S`

  ```csharp
              $"[{Coral}]{Song.PlaysTonight}[/]");
  ```

- [ ] **Build it a third time**

  ```bash
  dotnet build week-05/Lab
  ```

  ```
  Build succeeded.
      0 Warning(s)
      0 Error(s)
  ```

- [ ] 📖 *"Zero warnings. Zero errors. The compiler gave me two messages, and I did what each one said."*

- [ ] **Run the desk again, the same keys: a DJ name, then `p`, then `p`, then `q`**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
  │ CART           │ LENGTH │ PLAYS │
  ├────────────────┼────────┼───────┤
  │ Nightjar       │ 3:47   │ 2     │
  │ Slack Water    │ 4:12   │ 2     │
  │ Long Way Round │ 5:31   │ 2     │
  ╰────────────────┴────────┴───────╯
  2 plays tonight.
  ```

- [ ] 💥 **Do not explain it. Ask, and wait:** *"I played Nightjar once and Slack Water once. What's wrong with this table?"*
- [ ] 📖 **Then say it plainly:** *"The total is right now. It says two plays tonight. But every row says two. Long Way Round has not been on the air tonight, and the desk says it played twice."*
- [ ] 🎯 **The line to leave them with:** *"It built with no errors and no warnings, and it's wrong. The compiler checked that my code follows the rules. It did not check that the numbers are true."*
- [ ] ⚠️ **Leave it broken.** The fix is §3, after they have seen the same thing on their own desk

---

## Lab B · Task 1, Part 2 — 7 minutes

- [ ] **Lids up. The lab README, at *Part 2: look at the switchboard*.**
- [ ] 📖 *"Your switchboard has the same problem I just made. Task 1, Part 2: run your desk and look at the CALLS column. Then open Caller.cs and find the word that causes it. No code yet. Stop at the stop note before Task 2."*
- [ ] 🎯 **Circulating:** ask *"how many times did Bex call tonight?"* The board says 5. `Program.cs` shows one call

---

## 3 · What `static` says *(slides 2–3)*

- [ ] 🎞️ **GO TO SLIDE 2** — *What `static` actually says* · *"Static says one thing. This member belongs to the class, not to any one object made from the class. There is one copy of it for the whole program."*
- [ ] 📖 **Point at the two lines of code on the slide:** *"Without static, three carts have three counts. With static, there is one count, and all three carts add to it. That's why every row on my screen said two."*
- [ ] 📖 **Then what the first error was asking:** *"Think about the first error. An object reference is required. It was asking me a question. Which song do you mean? I never answered it. I added static, and that made the question go away."*

- [ ] **Back to the editor. Put the count back the way it was. Open `week-05/Lab/Song.cs` and search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  public static int PlaysTonight
  ```

  **Replace that line with this one.** The word `static` is gone

  ```csharp
      public int PlaysTonight { get; private set; }
  ```

- [ ] **Open `week-05/Lab/Program.cs` and search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  {Song.PlaysTonight}
  ```

  **Replace that line with this one.** The `s` is lower case again, so each row asks its own cart

  ```csharp
              $"[{Coral}]{song.PlaysTonight}[/]");
  ```

- [ ] 📖 *"Each cart has its own count again. I still need the total. The total is not a fact about one cart. It's a fact about the whole rotation. So the rotation works it out, by asking every cart."*

- [ ] **Open `week-05/Lab/Rotation.cs` and search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  return Song.PlaysTonight;
  ```

  **Replace that line with this**

  ```csharp
          int total = 0;

          foreach (Song song in _songs)
          {
              total += song.PlaysTonight;
          }

          return total;
  ```

- [ ] 📖 **Highlight `song.PlaysTonight`:** *"This is the answer to the question the compiler asked. Which song? The one the loop is on right now. The loop asks each cart for its own count and adds them up."*

- [ ] **Run it, the same keys: a DJ name, then `p`, then `p`, then `q`**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
  │ CART           │ LENGTH │ PLAYS │
  ├────────────────┼────────┼───────┤
  │ Nightjar       │ 3:47   │ 1     │
  │ Slack Water    │ 4:12   │ 1     │
  │ Long Way Round │ 5:31   │ 0     │
  ╰────────────────┴────────┴───────╯
  2 plays tonight.
  ```

- [ ] 📖 *"One, one and zero in the rows. Two in the total. Every number on the screen is true now."*

- [ ] 🎞️ **GO TO SLIDE 3** — *When `static` is right* · *"Static is not a mistake. The desk already uses it correctly. Broadcast.CallSign is static, because the station has one call sign. Console.WriteLine is static, because there is one console."*
- [ ] 🎯 **The test, said slowly:** *"Here is how to decide. Is this a fact about one object, like one cart's play count? Then it is not static. Is there only one of it in the whole program? Then static is right."*
- [ ] 📖 **And the error, one more time:** *"When the compiler says an object reference is required, it is asking which one you mean. Most of the time the right answer is to tell it which one."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 5: the rotation adds up its own plays"
  ```

- [ ] **Push it to the starters repo — one block copies the file there, commits there, and pushes.** Silent; they watch. `main -> main` at the end means it reached GitHub

  ```bash
  mkdir -p ../dotnet-db-starters/demo/week-05 && cp week-05/Lab/Rotation.cs ../dotnet-db-starters/demo/week-05/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 5 demo: the rotation adds up its own plays" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **An error stops the block where it happened.** If the commit went through and only the push failed, don't run the block again: it stops at *nothing to commit*. Run only the last part, from `git -C ../dotnet-db-starters pull --rebase` on
- [ ] 📖 *"My rotation is in the starters repo now. You copy it into your project, so your desk shows a real total while you fix the callers."*

---

## Lab C · Task 2 — 18 minutes

- [ ] **Lids up. The lab README, at *Task 2 in full*.** Part 1 copies your file in, and Part 2 is theirs to write
- [ ] 📖 *"Task 2: first copy my rotation in. Then take the static off your caller's count, so every caller keeps a count of their own. Song.cs already has the shape you need. Stop at the stop note after the commit."*
- [ ] 🎯 **Circulating:** the question to ask over a shoulder is *"how many copies of that number are there right now?"* With `static` on the field, the answer is one
- [ ] ⚠️ **If your push is still going when the block starts,** they start Task 2 without your file. Their task doesn't need it; the copy can wait a minute

---

## ☕ Break — 10 minutes

---

## 4 · Watch an object get made

- [ ] 📖 *"Some of you have set a breakpoint before. Tonight I'm not using the debugger to find a bug. I'm using it to watch an object get made, one line at a time."*

- [ ] **Open `week-05/Lab/Song.cs` and scroll to the constructor at the bottom.** Click in the gutter — the narrow strip left of the line numbers — **beside `Title = title;`**. A red dot appears
- [ ] 📖 *"The red dot is a breakpoint. The program will stop on this line, before the line runs."*
- [ ] **Press <kbd>F5</kbd>.** If it asks which debugger, choose **`.NET 5+ and .NET Core`**
- [ ] **A project list appears. Type `week-05` to filter it.** Every entry is a project name followed by its full path, and the path runs off the end of the box
- [ ] ⚠️ **Two entries are left. Choose `Lab`, not `Lab.Checks`.** `Lab` is the desk. `Lab.Checks` is the tests
- [ ] ⚠️ **Nothing starts after you choose? Press <kbd>F5</kbd> again.** The first press can stop after you pick the project
- [ ] 📖 **Say why the list was so long:** *"That list has every project in this folder, and this folder holds the whole semester. Your own project repo has two projects in it. You'll get the same list there, with two lines in it."*
- [ ] ⚠️ **If `week-05` is not in the list at all,** the window reload in Lab A didn't happen. Command Palette → `Developer: Reload Window`, then <kbd>F5</kbd> again
- [ ] **The desk waits at `DJ on duty:` in the Debug Console. Type a name there and press <kbd>Enter</kbd>.** It then runs to the red dot. *(On some machines it doesn't wait, and goes straight to the red dot.)*

- [ ] 🎯 **Point at the Explorer: a `.vscode` folder has appeared.** *"VS Code just wrote two files in that folder. They record which project to run when I press F5. If it ever runs the wrong week, delete that folder and press F5 again."*

- [ ] **The program has stopped on the red dot.** In the **Run and Debug** view, find the **Variables** pane and expand `this`

  ```text
  Title         "(untitled)"
  Artist        "(unknown)"
  Seconds       0
  PlaysTonight  0
  ```

- [ ] 📖 *"The word new already made this object. It has a title, an artist, a length and a play count. None of them are real yet. They are the starting values. The constructor's job is to fill them in."*
- [ ] **Click `Step Over` on the debug toolbar.** `Title` becomes `"Nightjar"` in the pane
- [ ] 💡 **Use the toolbar, not the key, for every step.** The room can see you click. They can't see you press <kbd>F10</kbd>
- [ ] 📖 *"That one line ran, and the title is Nightjar now."*
- [ ] **Click `Step Over` two more times.** `Artist` fills in, then `Seconds` becomes `227`
- [ ] 📖 *"The artist filled in, and then the seconds. That's a whole cart, built one line at a time."*

- [ ] **Click `Continue`.** It stops on the same line again. Expand `this` again
- [ ] 🎯 **This is the one to slow down on:** *"Same line, same file. Look at the title. It says untitled again. This is not Nightjar with its values wiped. This is a second object, and it has its own title, its own artist and its own play count."*
- [ ] **Click `Step Over` once.** `Title` becomes `"Slack Water"`
- [ ] **Click `Continue`.** Third stop. `this` is untitled again
- [ ] 📖 *"This is a third object. There are three carts, so the constructor runs three times. Each time, it's filling in a different object."*
- [ ] 🎯 **Tie it to §3:** *"Three objects, and each one has its own PlaysTonight. That is because PlaysTonight is not static. With static on, there was one PlaysTonight for the whole program, and it wasn't inside any of these three."*

- [ ] **Click the red dot to take the breakpoint off, then click `Stop` on the debug toolbar**

---

## Lab D · The debugger, on your own caller — 10 minutes

- [ ] **Lids up. The lab README, at *The debugger, on your own caller*.** It comes straight after Task 2
- [ ] 📖 *"Now you do it, in your own Caller.cs. Put a breakpoint where a caller's count goes up, and press F5. It stops five times. Each time, look at which caller this is. Stop at the stop note."*
- [ ] 🎯 **Circulating:** ask *"whose count is about to go up?"* The answer is on their screen, under `this`, and it changes from stop to stop
- [ ] ⚠️ **The commonest problem is the project list.** Typing `week-05` and choosing `Lab` fixes it. No `week-05` in the list means the window was never reloaded

---

## 5 · A search that can come back with nothing *(slide 4)*

- [ ] **Run the desk: a DJ name, then `n`, then type `Nightjar` at the `Cart:` prompt, then `q`**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
    No cart by that name. Nothing played.
  ```

- [ ] 📖 *"The n key plays a cart by its name. I typed Nightjar. Nightjar is the first row of the table. The desk says there's no cart by that name."*

- [ ] **Open `week-05/Lab/Rotation.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  return null;
  ```

  Highlight the method it is in, `Find`, and leave it highlighted
- [ ] 📖 **Before you change it:** *"Find takes a title and hands back the cart with that title. Right now it hands back null for every title. Null means nothing. I want it to look through the carts and hand back the one that matches."*
- [ ] **Replace the `return null;` line with this**

  ```csharp
          foreach (Song song in _songs)
          {
              if (song.Title == title)
              {
                  return song;
              }
          }

          return null;
  ```

- [ ] 📖 **Highlight `return song;`:** *"When a title matches, Find hands back that cart. That is the real cart from the list, not a copy of it."*
- [ ] 📖 **Highlight `return null;`:** *"This line is after the loop. The loop has looked at every cart and none matched. So the answer is nothing, and null is how C# says nothing."*
- [ ] 📖 **Highlight `Song?` on the method's first line:** *"The question mark is part of the type. Song with a question mark means this method hands back a song, or nothing. Anyone who calls Find can see that."*

- [ ] **Now the method that uses it. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  public bool PlayByTitle(string title)
  ```

- [ ] 📖 **Before you change it:** *"PlayByTitle is what the n key calls. It should find the cart and play it. Right now it hands back false every time, and false is why the desk said no cart by that name."*
- [ ] **Under that line, search for this one — one hit:**

  ```text
  return false;
  ```

  **Replace that line with this**

  ```csharp
          Song? song = Find(title);

          song.Play();
          return true;
  ```

- [ ] 📖 *"Find the cart. Play it. Hand back true."*

- [ ] **Build it, and read the output before you run anything**

  ```bash
  dotnet build week-05/Lab
  ```

  ```
  week-05/Lab/Rotation.cs(75,9): warning CS8602: Dereference of a possibly null reference.
  ```

- [ ] 🎯 **Ask for hands:** *"It built. There's one warning. Who reads the warnings when the build succeeds?"*
- [ ] 📖 *"Line 75 is song dot Play. The warning says song might be null on that line. It's a warning, not an error, so the program runs anyway."*

- [ ] **Run the desk: a DJ name, then `n` and `Nightjar`, then `n` again and `Nightjr` — spelled wrong on purpose**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
    On air: Nightjar (asked for by name)
  ```

  ```
  Unhandled exception. System.NullReferenceException: Object reference not set to an instance of an object.
     at Rotation.PlayByTitle(String title) in week-05/Lab/Rotation.cs:line 75
  ```

- [ ] 📖 **After the first `n`:** *"I spelled it right, and Nightjar went on the air."*
- [ ] 💥 **After the crash, let it sit for a second, then:** *"I left out one letter, and the whole desk stopped. Look at the line number. Line 75. That's the line the warning named."*
- [ ] 📖 **Say what happened, step by step:** *"Find looked for a cart called Nightjr. There isn't one, so it handed back null. Then my code tried to play it. There was nothing there to play. That's a NullReferenceException."*

- [ ] 🎞️ **GO TO SLIDE 4** — *`Song` and `Song?`* · *"Song without a question mark means there is always a song here. Song with a question mark means there might be nothing here. When there might be nothing, the compiler wants me to ask before I use it."*
- [ ] 📖 **Point at the `if` on the slide:** *"Asking is one if. Is it null? If it is, I decide what happens. If it isn't, the compiler knows it's safe from that line down."*

- [ ] **Back to `Rotation.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  song.Play();
  ```

  **The line above it is empty. Highlight that empty line by clicking its line number, and paste this over it**

  ```csharp
          if (song == null)
          {
              return false;
          }
  ```

- [ ] 📖 *"If Find came back with nothing, PlayByTitle hands back false and stops there. The desk already knows what to do with false. It prints no cart by that name."*

- [ ] **Build it**

  ```bash
  dotnet build week-05/Lab
  ```

  ```
  Build succeeded.
      0 Warning(s)
      0 Error(s)
  ```

- [ ] 📖 *"The warning is gone. I didn't turn the warning off. I checked for null before I used the song, and that's what the compiler wanted."*

- [ ] **Run the desk: a DJ name, then `n` and `Nightjr`, then `q`**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
    No cart by that name. Nothing played.
  ```

- [ ] 🎯 *"Same typing mistake. This time the desk tells me, and it keeps running."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 5: find a cart by name, or say there isn't one"
  ```

- [ ] **Push it to the starters repo — one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-05/Lab/Rotation.cs ../dotnet-db-starters/demo/week-05/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 5 demo: find a cart by name, or say there isn't one" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

---

## Lab E · Tasks 3 and 4 — 30 minutes

- [ ] **Lids up. The lab README, at *Task 3 in full*.** Part 1 copies your file in, and Part 2 is theirs to write
- [ ] 📖 *"Task 3: write Find for the switchboard. It hands back a caller, or null. Task 4: write Take, which uses Find. Take has to work for a caller who is already on the board and for one who isn't. Stop at the stop note after Task 4's commit."*
- [ ] 🎯 **Circulating at Task 3:** look for `return null;` inside the loop. It finds the first caller and nobody else
- [ ] 🎯 **Circulating at Task 4:** ask *"what does Find hand you when Ray calls for the first time?"* The answer is `null`, and that is the branch that makes a new caller

---

## ☕ Break — 10 minutes

---

## 6 · Two names, one object *(slide 5)*

- [ ] **Run the desk: a DJ name, then `p`, then `q`. Read the sign-off**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
  1 plays tonight.
  Left unplayed: nothing.
  ```

- [ ] 📖 *"I played one cart out of three. The sign-off says nothing was left unplayed. Two carts never went out."*

- [ ] **Open `week-05/Lab/Rotation.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  public List<Song> Unplayed()
  ```

- [ ] 📖 **Before you change it:** *"Unplayed tells the desk which carts have not gone out tonight. Right now it hands back an empty list every time. I want it to start with every cart, and cross off the ones that have played."*
- [ ] **Under that line, search for this one — one hit:**

  ```text
  return new List<Song>();
  ```

  **Replace that line with this**

  ```csharp
          // A copy, because the loop below crosses carts off. Removing from the
          // real list would take the cart out of rotation.
          List<Song> left = new List<Song>(_songs);

          foreach (Song song in _songs)
          {
              if (song.PlaysTonight > 0)
              {
                  left.Remove(song);
              }
          }

          return left;
  ```

- [ ] 📖 **Highlight `new List<Song>(_songs)`:** *"This makes a second list with the same carts in it. I cross carts off the second list. If I crossed them off the real list, they'd be out of the rotation."*

- [ ] **Run it, the same keys: a DJ name, then `p`, then `q`**

  ```bash
  dotnet run --project week-05/Lab
  ```

  ```
  1 plays tonight.
  Left unplayed:
    Slack Water
    Long Way Round
  ```

- [ ] 📖 *"Nightjar played, so it's crossed off. The other two are listed. And the rotation still has all three carts in it. The copy protected the list."*
- [ ] ⚠️ **This code is finished and it does not change again.** Everything from here happens in the debugger

- [ ] **Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit — and click in the gutter beside it to set a breakpoint:**

  ```text
  List<Song> left
  ```

- [ ] **Press <kbd>F5</kbd>.** No list this time, because the `.vscode` folder remembers the project
- [ ] **When the desk waits at `DJ on duty:`, type a name and press <kbd>Enter</kbd>. Then type `q` and press <kbd>Enter</kbd>.** *(On some machines it doesn't wait.)* `Unplayed` runs when the shift ends, so the breakpoint is reached after the desk closes
- [ ] **It has stopped on the red dot, before that line has run. Click `Step Over` once,** so the copy exists
- [ ] 📖 *"Nothing has played in this run. The program is stopped just after it made the copy."*

- [ ] **Open the Debug Console at the bottom, and paste this into the line where you type**

  ```text
  _songs == left
  ```

- [ ] 📖 **Before you press <kbd>Enter</kbd>:** *"This asks whether the real list and the copy are the same list."* **Then read the answer:** *"False. They are two different lists."*
- [ ] **Paste this into the same place**

  ```text
  _songs[0] == left[0]
  ```

- [ ] 📖 **Before you press <kbd>Enter</kbd>:** *"This asks whether the first cart in the real list and the first cart in the copy are the same cart."* **Then read the answer:** *"True. Two lists, and the same cart is in both of them."*

- [ ] 💥 **Now change the copy.** Still in the Debug Console, type these three lines, pressing <kbd>Enter</kbd> after each

  ```text
  left[0].Play()
  ```

  ```text
  left[1].Play()
  ```

  ```text
  left[2].Play()
  ```

- [ ] 💡 **Each one answers `Expression has been evaluated and has no value`.** That is what a method that returns nothing says. It ran
- [ ] 📖 **Say what you did:** *"I just called Play on the three carts in the copy. I did not touch the real list."*
- [ ] 🎯 **Ask, then wait:** *"Nothing has gone on the air in this run. What is the sign-off about to say for plays tonight?"*

- [ ] **Click `Continue`.** The sign-off prints in the Debug Console, under the lines you typed. *(On some machines it prints in the terminal.)*

  ```
  3 plays tonight.
  Left unplayed: nothing.
  ```

- [ ] 📖 *"Three plays tonight, and nothing left unplayed. No cart went on the air. I only used the copy, and the real carts changed."*

- [ ] 🎞️ **GO TO SLIDE 5** — *A copy of the list is not a copy of the carts* · *"The copy is a second list. What's in it is the same three carts. Removing a cart from the copy changes only the copy. Changing a cart through the copy changes the real cart, because there is only one of each cart."*
- [ ] 📖 **Tie it to their code:** *"Your project's All method hands back a copy of its list. That stops other code from emptying your list. It does not stop other code from changing one of your records."*
- [ ] 📖 **And to tonight's Task 5:** *"In Task 5 a caller keeps the song they asked for. Keep the song you are handed, not a new one. Then the caller and the rotation are both holding the same cart, and its play count is the real one."*

- [ ] **Click the red dot to take the breakpoint off, then click `Stop` if the debug toolbar is still showing**

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 5: what never went out"
  ```

- [ ] **Push it to the starters repo — one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-05/Lab/Rotation.cs ../dotnet-db-starters/demo/week-05/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 5 demo: what never went out" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] 🎯 **Define done on their machine:** *"You're done when `dotnet test week-05/Lab.Checks` says five out of five. And when Dorothy calls and asks for a song, her row shows one more call and the song's name."*

---

## Lab F · Task 5, then try to break it — 27 minutes

- [ ] **Lids up. The lab README, at *Task 5 in full*.** Part 1 copies your file in, and Part 2 is theirs to write
- [ ] 📖 *"Task 5: a caller remembers the song they asked for. Until they ask, the answer is null. Then spend a few minutes trying to break your own desk. The list of things to try is under Task 5."*
- [ ] 📖 **For anyone who's finished:** *"If your lab is done, open this week's homework and start it now, while I'm here. Do Part 1 before you leave. Part 1 is where the questions usually come up."*
- [ ] 🎯 **Circulating:** the build error to expect is `CS0200`. It means `Favorite` is still the shipped `=> null`, which has nowhere to store a song
- [ ] ⚠️ **Stop when the timing table says to, wherever the room is.** Whatever is left finishes at home

---

## 7 · Wrap *(slide 6)*

- [ ] 🎞️ **GO TO SLIDE 6** — *Tonight, in one picture* · *"Static means one copy for the whole program. Without static, every object has its own. A variable can be a second name for an object something else is holding. And a variable with a question mark on its type can hold nothing, so ask before you use it."*
- [ ] 🎯 **The forward line:** *"Next week the desk gets one list that holds a song, a station ident, an ad and a weather report. One loop plays all four."*
- [ ] **Homework: one URL in Canvas, your project repo**
- [ ] 📖 **Say what the homework is** — *"The homework is on your own project. Your registry gets Find and Remove. Both have to deal with a record that isn't there."*
- [ ] ⚠️ **Say the branch line out loud** — *"Your homework goes on a branch. From this week, the commits that count are the ones on this week's branch. Nothing goes straight to main."*
- [ ] ⚠️ **Say the checks line out loud** — *"Part 1 copies this week's checks into your project. Run them before you write anything, so you know your starting number. Most of you will start at two out of five."*
