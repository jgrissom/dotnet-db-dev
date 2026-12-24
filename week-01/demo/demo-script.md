# Week 1 Demo — KDXR Signs On 📻

**KDXR 88.1 · the overnight desk · the same station they work on**

Tonight has two ideas that are new to this room. A program can build with no errors and no warnings and still print a wrong answer. And code that sits in `Program.cs` cannot be called by anything, so it cannot be tested or graded. You show both on the desk's own `Program.cs`, and the students practice them in `Broadcast.cs`. After each of your segments you push your files, and they copy them in to read and run while they work.

> **The shape of the night:** welcome and paperwork → the toolchain check → the project, and four types → a wrong answer the compiler says nothing about → moving the rule into a class → git and GitHub. **Each demo segment is followed by the lab task that practices it.**

**Total: ~130 minutes at the front of the room, in seven segments, and five lab blocks between them.** The lesson plan's timing table has the minutes.

> [!IMPORTANT]
> **This room has already taken a C# course.** Types, `$"..."`, methods and classes are recap, and they move fast. If you find yourself explaining what a `string` is, you are spending minutes that git needs. Git is new to most of them, and it gets the longest segment.

---

## 0 · Before class

**The starting state, and check it before anything else:**

```text
dotnet-db-coursework/      ← open in VS Code, and completely EMPTY (no .git folder either)
dotnet-db-starters/        ← a clone you can push to, next to it
```

- [ ] ⚠️ **Once per term: empty `demo/` in the starters repo.** You push your demo files there during class, and they should arrive fresh each term. From the VS Code terminal of your `dotnet-db-coursework`:

  ```bash
  git -C ../dotnet-db-starters rm -r --quiet demo/week-*
  ```

  `did not match any files` means it is already empty — skip the next line. `demo/README.md` explains the folder and stays.

  ```bash
  git -C ../dotnet-db-starters commit -m "demo: reset for the new term" && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **Rehearsed already? Then `demo/week-01/` has your rehearsal files in it.** The two commands above clear it. Run them again after your last rehearsal
- [ ] **Check the published sheet is current.** Open [the hosted cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-01/demo/script.html) and confirm the top line says *the same station they work on*. If it doesn't, the Pages deploy is behind — **the markdown is the truth**; you lose checkboxes and Copy buttons, nothing else
- [ ] ⚠️ **An empty `dotnet-db-coursework` folder, open in VS Code.** Empty means no `week-01`, no `.gitignore` and no hidden `.git` folder. If you rehearsed in it, delete everything inside it, hidden files included. Tonight you copy week 1 in along with the room, and §6 runs `git init` in it for the first time
- [ ] ⚠️ **No `dotnet-db-coursework` repository on your GitHub account yet.** §6 makes it in front of the room, and GitHub refuses a name you already use. **One from an earlier term? Rename it, don't delete it:** the repository's *Settings* → *Repository name* → add the term to the end, like `dotnet-db-coursework-last-term` → *Rename*. **One from rehearsing?** Delete it: *Settings*, at the bottom
- [ ] ⚠️ **A starters clone you can PUSH to, next to that folder.** Tonight you push to it three times. From the VS Code terminal, once per machine:

  ```bash
  git clone https://github.com/jgrissom/dotnet-db-starters.git ../dotnet-db-starters
  ```

  `already exists` means this machine already has one there. Then prove you can push from it before anybody is watching:

  ```bash
  git -C ../dotnet-db-starters pull
  ```

  ```bash
  git -C ../dotnet-db-starters push
  ```

  `Everything up-to-date` is the answer you want. A sign-in prompt now is a sign-in prompt you won't get in front of the room
- [ ] ⚠️ **Check your own `git config --global user.name`.** It goes on the projector in §6
- [ ] **Rehearse the whole thing once.** It also downloads what the first `dotnet test` needs, so that run takes seconds in class and not half a minute
- [ ] **The [setup guide](../setup-guide.md) in a browser tab.** Students work through it themselves in §2 while you walk the room
- [ ] **A browser tab on the lab README** (`week-01/lab/README.md` on GitHub). It is the projector screen for every lab block tonight
- [ ] **A browser tab on the homework** (`week-01/homework.md` on GitHub), for the last lab block
- [ ] Terminal and editor fonts sized for the back row
- [ ] 💡 **What *Highlight* means in this sheet:** select the code you are talking about, so the back row can see which part you mean. A word: double-click it. A phrase: drag across it. A whole line: click its line number in the left margin

---

## 1 · Welcome *(slides 1–2)*

- [ ] **Slide 1 is already up as the room settles.** It names tonight's theme. Read it to them in one go
- [ ] 📖 **Read the slide:** *"Tonight is setup night, and two ideas. First we check that your machine has what this course needs. Then I show you a program that builds with no errors and no warnings and prints the wrong answer. Then I show you where your code has to live so that a test can reach it. Then git and GitHub, because your work is handed in as a repository. And in your lab, you put a radio station on the air."*
- [ ] 🎞️ **GO TO SLIDE 2** — *Sixteen weeks, one idea* · *"This whole course follows one idea. Data in memory is gone when the program stops. Data in a file survives, but asking it questions is hard. A database fixes both, and it is most of the second half of the course."*
- [ ] 🎯 **Make the week 3 promise, and make it specific:** *"In week 3 you will type records into a program, quit, start it again, and they will be gone. I want that to annoy you. Fixing it is the rest of the course."*
- [ ] 📖 **Say who this course is for:** *"You have all written C#. I am not going to teach you what a loop is, or a method, or a class. This course is what your first course did not have room for: code a machine can test, git, collections, and a real database."*

### The paperwork

- [ ] **Swipe to the browser for the syllabus and Canvas.** Fifteen minutes, once. The syllabus top to bottom at pace, then the Canvas tour: where assignments appear, where the repo URL is submitted, where announcements land
- [ ] 🎯 **Say how grading works, because it is unusual.** Every week is 20 points. Most of them are scored by a program, and it runs the same checks students run themselves before they submit, so a score should never be a surprise. The rest is the repository: commits with messages that mean something, and work that is pushed. No exams. A project from week 4, on a topic each student picks
- [ ] ⚠️ **Say the due rhythm once.** Homework is due before the next class, handed in as a repo URL in Canvas
- [ ] 💡 Questions about grading policy get answered now or go to office hours. The toolchain check needs its full time

### How tonight works

- [ ] 📖 **The deal for the night:** *"Tonight comes in pieces. All of it is one program. It belongs to a radio station called KDXR, and the overnight DJ runs it in the terminal during a shift. We call that program the desk. I work on the desk for a few minutes. Then you work on your own copy of it. After each piece I send you my files, and the lab gives you the commands that copy them in."*
- [ ] 📖 *"Lids down while I work, lids up for each lab block."*

---

## 2 · Toolchain check *(slide 3)*

- [ ] 🎞️ **GO TO SLIDE 3** — *Toolchain check* · *"Open the setup guide. Run the checks at the top. Read a section only if its check failed."* Leave the slide up for the whole segment
- [ ] **Lids up. Point the room at [`setup-guide.md`](../setup-guide.md).** Walk the room for this segment and do not present. Everyone is at a different step
- [ ] ⚠️ **Name the two mix-ups before they cost anyone ten minutes.** VS **Code** is not Visual **Studio**. The **C#** extension is not **C# Dev Kit**
- [ ] 🎯 **The two failures worth saying once to the whole room:** *"If the terminal says command not found, the terminal was open while you installed. Close it completely and open a new one. If the list has no line that starts with 10, install .NET 10. Do that even if you have a newer one. They live side by side."*
- [ ] ⚠️ **`git config --global user.name` is the check most of them fail.** A first C# course rarely sets it up. It is two commands, and the guide has them
- [ ] ⚠️ **Section 5 of the guide is the one that gets skipped.** It is not an install, so fast finishers stop reading. The lab needs all three things it makes: an empty `dotnet-db-coursework` folder of their own, a clone of `dotnet-db-starters` next to it, and a private `dotnet-db-coursework` repository on GitHub with you added as a collaborator
- [ ] 📖 **Say why there are two folders:** *"dotnet-db-coursework is yours, and it starts empty. dotnet-db-starters is mine. You copy things out of mine. You never work inside it."*
- [ ] **✓ CHECKPOINT:** every machine shows a line that starts with `10.` from `dotnet --list-sdks`, prints a name from `git config --global user.name`, and has both folders side by side

---

## Lab A · Task 1, together — 10 minutes

- [ ] **Put the lab README up in the browser, at *Task 1 in full*.** Do its steps on your own machine at the same time as the room, in the VS Code terminal of your empty `dotnet-db-coursework`. You copy week 1 in exactly as they do
- [ ] 📖 **When the folder appears in the Explorer:** *"This is the only folder any of us opens, all semester. At the end of the course it is this same window, with one folder for each week's lab."*
- [ ] 📖 *"Now we run the desk. That is the program the DJ uses."*
- [ ] **Run the desk with them.** Type a DJ name when it asks

  ```bash
  dotnet run --project week-01/Lab
  ```

  ```
  Local time is 2:15 AM.
  Overnight block: False
  0 minutes until sunrise.
  0 hours on air so far tonight.
  ```

- [ ] 📖 **Point at the blank space, then at each line:** *"I typed my name and the desk did not greet me. There is a blank space where the greeting goes. The time is right. It is 2:15 in the morning. The next three lines are wrong. It is the overnight block, sunrise is hours away, and the station has been on air for a while. That is four things to fix. Each task from Task 2 on fixes one of them."*
- [ ] 📖 **Point at the command:** *"Look at the path in that command. Week first, then the project. I never leave this folder, and every command says which week it means."*
- [ ] **Run the checks, and say the number:** *"One out of five. Check 1 is the station you were handed. The other four are tonight."*

  ```bash
  dotnet test week-01/Lab.Checks
  ```

- [ ] ⚠️ **While they read `Broadcast.cs`, check your editor is reporting problems. Silent.** Open `week-01/Lab/Program.cs` and paste this on a new line at the very top:

  ```text
  string check = Console.ReadLine();
  ```

  A yellow squiggle under `Console.ReadLine()` means the editor is reporting. **Delete the line.** No squiggle? Run `Developer: Reload Window` from the Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>) and try again. §4 has you say *no squiggle* about a line that is wrong, and that only means something if the editor would have shown one
- [ ] ⚠️ **Stop at the README's stop note at the end of Task 1.** Task 2 comes after §3

---

## ☕ Break — 10 minutes

Anyone still installing keeps going, and you help them.

---

## 3 · The project, and four types

### What you were handed

- [ ] **Lids down. In the Explorer, open `week-01/Lab/Lab.csproj`.** Most of them have never looked inside one
- [ ] 📖 *"C# does not run a file. It runs a project, and a project is a folder with one of these in it. This file says which version of .NET to build with. Later this term, commands add lines to it for you. You almost never edit it by hand."*
- [ ] **Point at `bin` and `obj` in the Explorer, inside `Lab`.** 📖 *"These two folders were not in the folder you copied. Running the desk made them. The compiler writes its working files and the finished program in here. You never edit anything in them. Remember the two names. They come back when we get to git."*
- [ ] **Open `week-01/Lab/Program.cs`.** 📖 *"This is the whole program. Statements, top to bottom, with no class around them. The program starts at the first line of this file."*
- [ ] 💡 **Ask, don't assume:** *"Has anyone written static void Main before?"* Hands up: *"static void Main is the older way to write the same thing, and both still work."* No hands: move on

### Four types

- [ ] **Search `Program.cs` for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit, the last line of the file:**

  ```text
  Keep it quiet
  ```

- [ ] 📖 **Before you paste:** *"The desk says nothing yet about tonight's music. I am going to add four facts about it, each with a different type."*
- [ ] **Click at the very start of that line and paste.** The new lines go in above it

  ```csharp
  // Tonight's music.
  string showName = "The Owl";
  double frequency = 88.1;
  int songsQueued = 8;
  bool requestLineOpen = true;

  ```

- [ ] 📖 **Highlight each type word as you say it:** *"A string for text. A double for a number with a decimal point. An int for a whole number. A bool for true or false. You have typed all four before."*
- [ ] 🎯 **The one sentence worth slowing down for:** *"The word at the front is a promise. songsQueued will hold a whole number for as long as it exists, and the compiler will hold me to that. Tonight is about how far that promise goes."*
- [ ] 💡 If anyone asks about `var`: it means *work the type out from the value*. The variable still has one type for its whole life
- [ ] **Search for the same line again, click at the very start of it, and paste the four lines that print them**

  ```csharp
  Console.WriteLine($"Show:          {showName}");
  Console.WriteLine($"Frequency:     {frequency} FM");
  Console.WriteLine($"Songs queued:  {songsQueued}");
  Console.WriteLine($"Request line:  {requestLineOpen}");
  Console.WriteLine();

  ```

- [ ] 📖 **Highlight the `$` on the first of those lines:** *"The dollar sign in front of the quote is what makes the braces work. Whatever is inside the braces is worked out, and the result is put into the text. It can be a variable, and it can be a call to a method. You will use that in Task 2."*
- [ ] **Run it.** Type a DJ name when it asks

  ```bash
  dotnet run --project week-01/Lab
  ```

  ```
  Show:          The Owl
  Frequency:     88.1 FM
  Songs queued:  8
  Request line:  True
  ```

- [ ] **Push it to the starters repo — one block copies the file there, commits there, and pushes.** They watch. `main -> main` at the end means it reached GitHub

  ```bash
  mkdir -p ../dotnet-db-starters/demo/week-01 && cp week-01/Lab/Program.cs ../dotnet-db-starters/demo/week-01/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 1 demo: four types" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **An error stops the block where it happened.** If the commit went through and only the push failed, don't run the block again: it stops at *nothing to commit*. Run only the last part, from `git -C ../dotnet-db-starters pull --rebase` on
- [ ] 📖 *"That sent my Program.cs to the starters repo. Most of it was git, and git is the last thing we do tonight. For now, your lab gives you the commands that bring my file to you."*

---

## Lab B · Tasks 2 and 3 — 18 minutes

- [ ] **Lids up. The lab README, at *Task 2 in full*.** Its first step is pulling your file and copying it in
- [ ] 📖 *"Task 2: first copy my file in. Then write SignOn, so the desk greets the DJ by name. It uses a dollar-sign string, like the four lines I just wrote. Task 3: work out the minutes until sunrise. Stop at the stop note after Task 3."*
- [ ] 🎯 **Circulating:** look first at the pull and the copy at the start of Task 2. Somebody will have run them from the wrong folder. The terminal has to be standing in `dotnet-db-coursework`
- [ ] 🎯 **Over a shoulder at Task 2:** *"Where does the station's name come from in your line?"* The answer you want is a call to `CallSign()`, not the letters typed again
- [ ] ⚠️ **If your push is still going when the block starts,** they start Task 2 without your file. Their task doesn't need it, and the copy can wait a minute

---

## 4 · What the compiler cannot catch *(slide 4)*

### A break everybody has seen

> ⚠️ **Three or four minutes.** They have all seen a build fail. The job here is to read the message properly, and to set up the contrast with what comes next.

- [ ] **Lids down. Search `Program.cs` for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  int songsQueued = 8;
  ```

- [ ] **Change that line so it reads:**

  ```csharp
  int songsQueued = "eight";
  ```

- [ ] **Run it, and let it fail**

  ```bash
  dotnet run --project week-01/Lab
  ```

  ```
  week-01/Lab/Program.cs(37,19): error CS0029: Cannot implicitly convert type 'string' to 'int' [week-01/Lab/Lab.csproj]
  ```

- [ ] 📖 **Point at the terminal:** *"It did not print the banner. It did not ask for a DJ. The program did not run at all. I promised an int and handed it text, and the compiler stopped me before anything ran."*
- [ ] 📖 **Take the message apart, pointing at each piece:** *"The file. The line and the character, in the brackets. Then a code, CS0029. Every C# error has a code like that, and you can search for it. Then what is wrong, in a sentence."*
- [ ] **Put it back. Search for this line — one hit:**

  ```text
  int songsQueued = "eight";
  ```

- [ ] **Change it back so it reads:**

  ```csharp
  int songsQueued = 8;
  ```

### A wrong answer with no message

- [ ] **Search for the last line of the file again — one hit:**

  ```text
  Keep it quiet
  ```

- [ ] 📖 **Before you paste:** *"The eight songs in the queue come to 43 minutes of music. I want the desk to say how long a song is, on average. That is 43 divided by 8."*
- [ ] **Click at the very start of that line and paste**

  ```csharp
  int minutesOfMusic = 43;

  double minutesPerSong = minutesOfMusic / songsQueued;
  Console.WriteLine($"That's {minutesPerSong} minutes a song.");
  Console.WriteLine();

  ```

- [ ] 📖 **Talk it through as written:** *"43 minutes of music. Divide it by the number of songs. Keep the answer in a double, because it will have a decimal point. Then print it."*
- [ ] **Ask the room to predict, hands up:** *"43 divided by 8. What prints?"* Most of the room says five point something
- [ ] ⚠️ **Do not announce what is about to happen. Run it.** Type a DJ name when it asks

  ```bash
  dotnet run --project week-01/Lab
  ```

  ```
  That's 5 minutes a song.
  ```

- [ ] ⚠️ **Wait.** If nobody speaks within twenty seconds, ask *"Is 5 right?"* Do not tell them it is wrong
- [ ] 📖 **When somebody says it:** *"Five. Eight songs at five minutes each is 40 minutes. I have 43 minutes of music. Three minutes are missing. Now look at the terminal. No error. No warning. Look at the editor. No squiggle. The compiler said nothing about this."*
- [ ] **Ask before you explain:** *"Why is it 5?"* Someone in the room usually knows, and it is better coming from them
- [ ] 📖 **Then say it plainly:** *"minutesOfMusic is an int and songsQueued is an int. When both sides are whole numbers, C# does whole-number division and drops the remainder. The answer was 5 before it was ever stored. Then 5 went into the double."*
- [ ] 💡 **A follow-up that checks they understood:** *"Would converting the answer to a double afterwards fix it?"* No. The remainder is already gone. The fix has to happen before the division
- [ ] **Fix it by hand, one word. Search for this line — one hit:**

  ```text
  int minutesOfMusic = 43;
  ```

- [ ] **Type over the word `int` so the line reads:**

  ```csharp
  double minutesOfMusic = 43;
  ```

- [ ] 📖 *"One side of the division is a double now. That is enough. C# keeps the decimals when either side has them."*
- [ ] **Run it again.** Type a DJ name when it asks

  ```bash
  dotnet run --project week-01/Lab
  ```

  ```
  That's 5.375 minutes a song.
  ```

- [ ] 🎞️ **GO TO SLIDE 4** — *What the compiler cannot catch* · *"The compiler checks that your types line up. It does not check that your answer is right. The first mistake tonight broke a type promise, and the compiler stopped me. The second one broke no promise, so it said nothing. Something other than the compiler has to check the answer."*
- [ ] **Push it to the starters repo — one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-01/Lab/Program.cs ../dotnet-db-starters/demo/week-01/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 1 demo: minutes a song" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

---

## Lab C · Task 4 — 8 minutes

- [ ] **Lids up. The lab README, at *Task 4 in full*.** It starts by pulling your file and copying it in
- [ ] 📖 *"Task 4: turn minutes on air into hours, and keep the half hours. The lab has you make the same mistake I just made, on purpose. The compiler will not catch it. Check 4 will. Read what check 4 says, then fix it. Stop at the stop note after Task 4."*
- [ ] 🎯 **Circulating:** every desk prints `5 hours on air` partway through, because step 6 has them write the mistake. Ask *"Why is it 5?"* and let them say what happened
- [ ] 💡 **Their fix is not the same as yours, and that is fine.** You changed a variable's type. They have the number `60` written in the method, and `60.0` does the same job

---

## ☕ Break — 10 minutes

---

## 5 · The part that has to be right *(slide 5)*

- [ ] **Lids down. `Program.cs` is open. Highlight the line that divides:**

  ```text
  minutesOfMusic / songsQueued
  ```

- [ ] 📖 **Before you change anything:** *"This line works out how long a song is. It sits in Program.cs, in the middle of the lines that print. Nothing outside this file can run it. A test cannot call it, so nothing can check that it is right, apart from me reading the screen. I am going to move it to a place where other code can call it."*
- [ ] **Ask the room:** *"Last semester, when you wrote a program, where was the work done?"* Most will say in `Program.cs`, top to bottom
- [ ] **Make a new file beside `Program.cs`.** Right-click the `Lab` folder in the Explorer → *New File…* → name it `Playlist.cs`. Paste this into it

  ```csharp
  public static class Playlist
  {
      public static double MinutesPerSong(double minutes, int songs)
      {
          return minutes / songs;
      }

      public static bool FillsTheHour(double minutes)
      {
          return minutes >= 60;
      }
  }
  ```

- [ ] 📖 **Highlight `MinutesPerSong` and read its first line as a sentence:** *"This method takes the minutes, as a double, and the number of songs, as an int. It hands back a double. minutes is a double, so the division keeps its decimals."*
- [ ] 📖 **Highlight `FillsTheHour`:** *"This one takes the minutes and answers a yes or no question. Is there enough music to fill an hour? The answer to a yes or no question has a type, and the type is bool."*
- [ ] 📖 **Highlight the three words `public static double`:** *"Three words in front of the name. public means code outside this class can call it. static means I call it on the class itself, without making an object first. double is the type of what comes back."*
- [ ] 💡 **Two of those words get a week each later, and you can say so:** why a class hides anything is week 4, and what `static` really means is week 5
- [ ] **Back in `Program.cs`. Search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  minutesOfMusic / songsQueued
  ```

- [ ] **Replace that whole line with this one**

  ```csharp
  double minutesPerSong = Playlist.MinutesPerSong(minutesOfMusic, songsQueued);
  ```

- [ ] 📖 *"Program.cs does not divide any more. It asks Playlist for the answer and prints what comes back. The class name, a dot, the method name."*
- [ ] **Run it.** Type a DJ name when it asks

  ```bash
  dotnet run --project week-01/Lab
  ```

  ```
  That's 5.375 minutes a song.
  ```

- [ ] 📖 *"The same line as before. Nothing changed on the screen. What changed is where the dividing is done."*
- [ ] **Use the second method. Search for this — one hit:**

  ```text
  minutes a song.
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
  Console.WriteLine($"Fills the hour: {Playlist.FillsTheHour(minutesOfMusic)}");
  ```

- [ ] **Run it.** Type a DJ name when it asks

  ```bash
  dotnet run --project week-01/Lab
  ```

  ```
  That's 5.375 minutes a song.
  Fills the hour: False
  ```

- [ ] 🎞️ **GO TO SLIDE 5** — *Two files, two jobs* · *"Program.cs is what a person sees. It asks questions and prints answers. Playlist.cs holds the rules, and the rules are the part that has to be right. A test can call a public method on a class. A test cannot call a method written in Program.cs. So the rules go in a class."*
- [ ] 📖 **Tie it to their lab:** *"Your Broadcast.cs is the same idea. Every check tonight calls one of your methods in Broadcast.cs and looks at what comes back. No check reads what your program prints."*
- [ ] 📖 **The forward line:** *"There is a folder in tonight's lab called Lab.Checks, and it is what counts your five checks. In week 7 you write one of your own."*
- [ ] **Push it to the starters repo — both files this time, one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-01/Lab/Program.cs week-01/Lab/Playlist.cs ../dotnet-db-starters/demo/week-01/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 1 demo: the rule moves into a class" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

---

## Lab D · Task 5, then the whole desk — 15 minutes

- [ ] **Lids up. The lab README, at *Task 5 in full*.** Its first step is pulling your files and copying them in
- [ ] 📖 *"Task 5: answer a yes or no question. Is this hour in the overnight block? It hands back a bool, like my FillsTheHour. Then run the whole desk and read every line. You are done when the checks say five out of five and every line on the desk is true."*
- [ ] 🎯 **Circulating:** the usual mistake is `&&` where `||` is needed. Ask *"Can an hour be 22 or later and also before 6?"*
- [ ] 📖 **For anyone who's finished:** *"If you have five out of five, do the first item under Done early. You move one of your methods into Program.cs. The desk still works, and the checks can no longer find the method."*
- [ ] ⚠️ **Stop when the timing table says to, wherever the room is.** The rest of the lab is the homework's Part 1

---

## 6 · Onto GitHub *(slide 6)*

> **Assume nobody in the room has used git.** It is part of the grade every week from here. This is the segment to take slowly.

### A repository, and what is in it

- [ ] 🎞️ **GO TO SLIDE 6** — *Four commands* · *"Git keeps the history of a folder. Four commands do most of the work. init starts the history. add chooses what goes into the next save. commit makes the save. push sends your saves to GitHub."*
- [ ] 📖 **Back in VS Code:** *"Git runs at the top of the folder, and that is where this terminal has been all night. I do not have to move."*
- [ ] **Lids down. The first command, then stop and look**

  ```bash
  git init
  ```

- [ ] **Ask the room:** *"Did anything change in VS Code?"* The Source Control icon in the sidebar now has a number on it. 📖 *"That number is how many files git has found in this folder."*
- [ ] **Ask git the same thing**

  ```bash
  git status
  ```

  ```
  Untracked files:
    (use "git add <file>..." to include in what will be committed)
  	week-01/
  ```

- [ ] 💡 **On a Mac you may also see `.DS_Store`.** Finder adds that file when you open the folder. It goes away with the `.gitignore`
- [ ] ⚠️ **Ask, and wait for an answer:** *"The terminal lists the week-01 folder on one line. The number on the icon is much bigger. Why are they different?"*
- [ ] 📖 **Then explain:** *"git status lists a new folder as one line. It does not list what is inside it. This next command lists every file."*

  ```bash
  git status -u
  ```

- [ ] 🎯 **Scroll through the list, then ask:** *"How much of this did a person write?"* Let them find it: the `.cs` files and the `.csproj` files, and then screen after screen under `bin` and `obj`
- [ ] 📖 *"A few of these files are source code. Everything under bin and obj was written by the compiler, and the compiler writes it again on every build. A repository holds what people wrote. It should not hold this."*
- [ ] **Make the `.gitignore`.** In the Explorer, click the empty space below the file list, so the new file lands at the top of the folder. *New File…* → name it `.gitignore`. ⚠️ **Type these four lines by hand, with the Source Control number in view.** The number falls as the lines go in, and that only shows if you type them

  ```text
  bin/
  obj/
  *.user
  .DS_Store
  ```

- [ ] 📖 **As you type, and save after each line:** *"bin. Watch the number. obj. The number is small now. The last two lines are files your editor and macOS leave behind. They cost nothing to list."*
- [ ] **Ask git again**

  ```bash
  git status -u
  ```

- [ ] 📖 **Point at the short list:** *"The .cs files, the project files, and the .gitignore itself. That file is at the top of the folder, so it covers week 1 and every week folder that comes after it. You write it once."*

### Add, commit, push

- [ ] **Stage everything**

  ```bash
  git add .
  ```

- [ ] **Look at what that did**

  ```bash
  git status
  ```

- [ ] 📖 *"Every file is green now, and the heading says changes to be committed. add did not save anything. It chose what goes into the next save."*
- [ ] **Make the save**

  ```bash
  git commit -m "Week 1: KDXR signs on"
  ```

- [ ] **Look again**

  ```bash
  git status
  ```

  ```
  nothing to commit, working tree clean
  ```

- [ ] 📖 *"That is one commit. The words in the quotes are its message. I read your messages, and they are part of the grade. Write what you did: week 1 lab, station class, countdown working. Three commits or more for each homework."*
- [ ] ⚠️ **Name the Source Control view before anybody clicks it:** *"The icon in the sidebar is VS Code's Source Control view. It does all of this with buttons. Leave it alone tonight. Tonight you learn what the commands do, and next week we use the buttons."*
- [ ] **Make the repository on GitHub, on screen → [github.com/new](https://github.com/new).** Name it `dotnet-db-coursework`. Choose **Private**. Do **not** tick *Add a README*. Click *Create repository* and leave the page up
- [ ] 📖 *"One repository for the whole course. Its address is what you hand in every week, and it never changes. It is private, because weeks 1 to 3 are the same exercises for all of you."*
- [ ] **Show where collaborators are added: the repository's *Settings* → *Collaborators* → *Add people*.** You cannot finish this step on your own repository, because you are the person they add. 📖 **Say your GitHub username, and why:** *"Add me as a collaborator. It is three points, and it is the only way I can read your work."*
- [ ] **Ask for hands:** *"Who has not added me yet?"* The setup guide asked for it. Sort those out during the next lab block. `Pending Invite` on their page is fine
- [ ] **Connect and push. Copy the lines from GitHub's own page**, under *…or push an existing repository from the command line*. Paste and run them one at a time, top to bottom. They start with `git remote add origin` and end with `git push -u origin main`
- [ ] 📖 *"GitHub gives you these lines with your own username already in them. The first one tells git where the repository is. The last one sends my commit there."*
- [ ] **Reload the GitHub page.** The `week-01` folder and the `.gitignore` are there, and no `bin` or `obj`
- [ ] **✓ CHECKPOINT:** ask whether anyone has pushed to GitHub before. Tell the rest that a password prompt or a rejected push is normal the first time, and the homework's 🆘 section has both

---

## Lab E · Your own repository — 24 minutes

- [ ] **Lids up. Put the homework up in the browser, at *Part 2*.** It is the same steps you just did, on their own folder. ⚠️ **These steps are not on the lab page.** The lab ends at Task 5, and its last note links here
- [ ] 📖 *"This part is in the homework, not in the lab. The link is in the last note under Task 5. Open the homework and do Part 2 now, while I am here. init, the four lines, your first commit, and your first push. It is graded, and it is the part most likely to ask you for a sign-in. Find that out now, with me in the room."*
- [ ] 📖 *"Your first commit holds tonight's lab, however far you got. That is fine. Finishing the lab is Part 1 of the homework."*
- [ ] 🎯 **Circulating:** go first to anyone whose `git push` asks for a password. GitHub does not accept passwords on the command line. The homework's 🆘 section has the fix
- [ ] 🎯 **Check each screen for the number on the Source Control icon after the four lines are typed.** If it is still over a hundred, the `.gitignore` isn't saved, has the wrong name, or is inside `Lab`. If the number looks right, check where the file is anyway. A `.gitignore` inside `week-01` works tonight and does nothing for week 2
- [ ] ⚠️ **Stop when the timing table says to.** Anyone who has not pushed finishes Part 2 at home, before they write anything else

---

## 7 · Wrap *(slide 7)*

- [ ] 🎞️ **GO TO SLIDE 7** — *Tonight, three things* · *"Three things. The compiler checks your types, and it does not check your answers. Your rules go in a class, where a test can call them. And your work is on GitHub, with nothing in it that the compiler wrote."*
- [ ] 📖 **Say what the homework is:** *"The homework is a radio station of your own. You pick the call sign and the city. You write a Station class, the same shape as tonight's Broadcast. Part 1 is finishing tonight's lab, and Part 2 is the git you just did."*
- [ ] ⚠️ **Repeat the two the checks can't tell them about:** *"Add me as a collaborator. And commit as you go. I look for at least three commits on your homework."*
- [ ] **Homework: the coursework repo URL in Canvas**
- [ ] 🎯 **The forward line:** *"Next week a person types something your program did not expect, and the program has to deal with it."*
