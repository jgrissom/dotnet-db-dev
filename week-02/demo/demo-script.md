# Week 2 Demo — What People Type 📻

**KDXR 88.1 · the overnight desk · the same station they work on**

Tonight has two parts. First, git: what to do when a file you didn't want is already in your repository. Then the desk starts asking questions, and people type answers it did not expect. The compiler warns about one kind of bad answer and cannot know about the other. You fix both in a new class, `Weather.cs`, and the students fix the same two problems in `CallerLine.cs`. After each desk segment you push your files, and they copy them in to read and run while they work.

> **The shape of the night:** the slip, and how to undo it → everyone's own repository → the Source Control view → an answer that is nothing at all → an answer that is not a number → one method that uses the others. **Each part is followed by keyboard time that practices it.**

**Total: ~118 minutes at the front of the room, in eight segments, and four lab blocks between them.** The lesson plan's timing table has the minutes.

> [!IMPORTANT]
> **The commit in §2, the answer `41 F` in §6 and the answer `400` in §6 are mistakes you make on purpose. Don't announce them.** Each one works because the room sees it go wrong before you say anything.

---

## 0 · Before class

**The starting state, and check it before anything else:**

```text
dotnet-db-coursework/      ← open in VS Code. Where week 1 left it: week-01, and a .gitignore with four lines
dotnet-db-starters/        ← a clone you can push to, next to it
```

- [ ] **Check the published sheet is current.** Open [the hosted cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-02/demo/script.html) and confirm the top line says *the same station they work on*. If it doesn't, the Pages deploy is behind — **the markdown is the truth**; you lose checkboxes and Copy buttons, nothing else
- [ ] ⚠️ **Your week 1 repository, clean, and on GitHub.** From the VS Code terminal of your `dotnet-db-coursework`:

  ```bash
  git status
  ```

  You want `Your branch is up to date with 'origin/main'` and `nothing to commit, working tree clean`
- [ ] ⚠️ **No week 1 repository on this machine?** Make one now, in about five minutes: do Lab A's copy and then §6 from [week 1's cue sheet](../../week-01/demo/demo-script.md#6--onto-github-slide-6), up to the push
- [ ] ⚠️ **Rehearsed already? Put the repository back.** In the Explorer, delete `week-02`, `README.md` and `secrets.txt`, and take the `secrets.txt` line out of `.gitignore`, so it has four lines again. Then:

  ```bash
  git add . && git commit -m "back to the end of week 1" && git push
  ```

  ⚠️ **Leave that fifth line in and §2 cannot happen.** `git add .` would skip the file, and there would be nothing to commit
- [ ] ⚠️ **Rehearsed already? Then `demo/week-02/` in the starters repo has your rehearsal files in it.** Clear it after your last rehearsal

  ```bash
  git -C ../dotnet-db-starters rm -r --quiet demo/week-02 && git -C ../dotnet-db-starters commit -m "demo: clear week 2" && git -C ../dotnet-db-starters push
  ```

  `did not match any files` means it is already empty
- [ ] ⚠️ **Update the starters clone, and prove you can push from it.** Tonight you push to it three times

  ```bash
  git -C ../dotnet-db-starters pull
  ```

  ```bash
  git -C ../dotnet-db-starters push
  ```

  `Everything up-to-date` is the answer you want. A sign-in prompt now is a sign-in prompt you won't get in front of the room
- [ ] ⚠️ **Learn the key that ends the input, because §5 needs it.** Mac: <kbd>Ctrl+D</kbd>. Windows: <kbd>Ctrl+Z</kbd>, then <kbd>Enter</kbd>
- [ ] **A browser tab on your repository on GitHub**, for §2 and §4
- [ ] **A browser tab on the lab README** (`week-02/lab/README.md` on GitHub). It is the projector screen for every lab block tonight
- [ ] **A browser tab on the homework** (`week-02/homework.md` on GitHub), at *Part 3*, for §3
- [ ] Terminal and editor fonts sized for the back row
- [ ] 💡 **What *Highlight* means in this sheet:** select the code you are talking about, so the back row can see which part you mean. A word: double-click it. A phrase: drag across it. A whole line: click its line number in the left margin

---

## 1 · Welcome *(slide 1)*

- [ ] **Slide 1 is already up as the room settles.** It names tonight's theme. Read it to them in one go
- [ ] 📖 **Read the slide:** *"Tonight is about what people type. A program asks a question, and a person can answer with anything, or with nothing. Before that, git. I commit a file I should not have, and we get it back out. Then we use the git buttons in VS Code. And in your lab, the desk starts answering the phone."*
- [ ] 📖 **The deal for the night:** *"I work for a few minutes, then you work on your own copy. After each piece of the desk I send you my files, and the lab gives you the commands that copy them in. Lids down while I work, lids up for each lab block."*

---

## 2 · A file that should not be in there *(slides 2–3)*

### A commit I did not want

- [ ] **Lids down. Make a new file at the top of the folder.** In the Explorer, click the empty space below the file list, then *New File…* → name it `secrets.txt`. Paste this in and save

  ```text
  # KDXR - the login for the streaming server
  STREAM_USER=kdxr_overnight
  STREAM_PASSWORD=night-owl-1987
  ```

- [ ] 📖 **Say what it is, and move straight on:** *"KDXR also streams on the web. This file holds the login for the streaming server. Many real projects have a file like this somewhere."*
- [ ] **Commit it the ordinary way, without a comment**

  ```bash
  git add .
  ```

  ```bash
  git commit -m "Week 2: stream login"
  ```

- [ ] **Stop, and say what you did:** *"That file has the station's password in it. I just put it in my repository."*
- [ ] 📖 **Name the habit that would have caught it:** *"git status, before the commit, would have listed secrets.txt. It takes two seconds, and I skipped it."*
- [ ] 🎞️ **GO TO SLIDE 2** — *Have you pushed it?* · *"One question decides how I fix this. Have I pushed it? A commit that is only on my machine can be undone, and nobody else ever sees it. Once it is on GitHub, undoing it here does not take it back from there."*

### Not pushed yet

- [ ] 📖 *"I have not pushed. So I can undo the commit."*

  ```bash
  git reset HEAD~1
  ```

- [ ] **Look at the history.** Your older commits are there, and `Week 2: stream login` is not

  ```bash
  git log --oneline
  ```

- [ ] **Look at the folder**

  ```bash
  git status
  ```

  ```
  Untracked files:
    (use "git add <file>..." to include in what will be committed)
  	secrets.txt
  ```

- [ ] 📖 **Point at the file in the Explorer:** *"The commit is gone. The file is still here. Reset took back the commit, and it left my files alone."*
- [ ] ⚠️ **Say the warning out loud, because they will find it online:** *"There is a version of that command with dash dash hard on it. That one deletes your work. You do not need it in this course."*

### This time I push it

- [ ] 📖 *"Same mistake again. This time I am tired, and I push it before I notice."*

  ```bash
  git add .
  ```

  ```bash
  git commit -m "Week 2: stream login"
  ```

  ```bash
  git push
  ```

- [ ] **Reload your repository on GitHub, in front of the room.** `secrets.txt` is in the file list. Click it. 📖 *"That is the station's password, on a web page."*
- [ ] ⚠️ **Ask, and wait:** *"What should I do?"* Somebody will say *add it to the `.gitignore`*. Do exactly that. Open `.gitignore`, add this as the last line, and save

  ```text
  secrets.txt
  ```

- [ ] **Ask git whether it still has the file**

  ```bash
  git ls-files secrets.txt
  ```

  ```
  secrets.txt
  ```

- [ ] 📖 *"This command lists the files git is keeping track of. secrets.txt is still on the list. The .gitignore did not take it out."*
- [ ] 🎞️ **GO TO SLIDE 3** — *Ignored is not untracked* · *"The .gitignore works on files git has not started keeping yet. A file that is already in the repository stays in, whatever the .gitignore says. To get it out, you tell git to stop keeping it."*

### Take it out

- [ ] 📖 **Before you run it:** *"This tells git to stop keeping every file in the folder. The word cached means it only changes the repository. Nothing is deleted from my disk. Then I add everything back, and this time the .gitignore leaves secrets.txt out."*

  ```bash
  git rm -r --cached .
  ```

- [ ] 📖 *"Each of those lines is a file git has stopped keeping. Now I add them back."*

  ```bash
  git add .
  ```

  ```bash
  git commit -m "Week 2: take the login out"
  ```

- [ ] **Ask again.** It prints nothing

  ```bash
  git ls-files secrets.txt
  ```

- [ ] 📖 **Point at `secrets.txt` in the Explorer, which is gray now:** *"The command printed nothing, so git is not keeping secrets.txt any more. The file is still on my disk, and I still need it there."*

  ```bash
  git push
  ```

- [ ] **Reload GitHub, on the front page of the repository.** `secrets.txt` is gone from the file list. **Ask:** *"Is it fixed?"* Let them say yes
- [ ] **Click *Commits*, above the file list.** Then click the commit called *Week 2: stream login*. ⚠️ **Not the file list:** that only shows how the repository looks now. The page that opens shows the password
- [ ] 📖 **Wait until they have read it:** *"The file is gone from my repository today. The commit that added it is still in the history, and anybody who can open this repository can read it."*
- [ ] 🎯 **Say the only real fix:** *"So the password has to be changed. Once a password has been pushed, you treat it as known, and you get a new one. No git command replaces that."*
- [ ] 📖 **The forward line:** *"In week 10 you get a database with a password. The first thing we do is keep it somewhere that is not your repository."*
- [ ] **✓ CHECKPOINT:** somebody can say what decides between the two fixes, and why the `.gitignore` could not do it alone

---

## 3 · Your own repository

> **They work, you walk the room.** Every term, two or three students leave week 1 with a push that never landed. This is the cheapest time to find them.

- [ ] **Lids up. Put the homework up in the browser, at *Part 3*.** 📖 *"Part 3 of the homework starts with two commands that check your repository. Run both of them now, on your own folder. Then open your repository on GitHub and check that your week 1 homework is there."*

  ```bash
  git status
  ```

  ```bash
  git ls-files -i -c --exclude-standard
  ```

- [ ] 📖 **Say what the second one asks:** *"The second command lists files that are in your repository even though your .gitignore says to leave them out. You want it to print nothing."*
- [ ] **Ask for hands:** *"Whose second command printed something?"* Those files are in the repository. They do what you just did: the `rm`, the `add`, the commit and the push
- [ ] 🎯 **Go first to anyone whose GitHub page is empty, or who has not added you as a collaborator.** Then anyone whose install was not finished
- [ ] ⚠️ **For anyone on a school computer, or any computer that gets wiped, show the whole room these two commands.** 📖 *"Your .gitignore is in the repository, so it comes back when you clone. Your name is not. Git keeps that on the machine. If git asks who you are, run these two with your own name and email."*

  ```text
  git config --global user.name "Ada Lovelace"
  git config --global user.email "ada@example.com"
  ```

- [ ] 📖 *"Anything this course sets up on the machine itself gets a short fix like that one. It is always under a minute."*

---

## 4 · The Source Control view *(slide 4)*

- [ ] **Lids down. Click the Source Control icon in the sidebar.** The list is empty. 📖 *"This is the Source Control view. The list is empty, because nothing has changed since my last commit."*
- [ ] **Ask git the same thing, with the view still open**

  ```bash
  git status
  ```

  ```
  nothing to commit, working tree clean
  ```

- [ ] 📖 *"Same answer in both places. The view shows me what git status says."*
- [ ] 🎞️ **GO TO SLIDE 4** — *The buttons are the commands* · *"The Changes list is git status. The plus is git add. The message box and the check mark are git commit. Sync is git push, and it pulls first."*
- [ ] **Back in VS Code. Give it something to show.** In the Explorer, click the empty space below the file list, then *New File…* → `README.md`. Paste this, put your own name in, and save

  ```markdown
  # dotnet-db-coursework

  Ada Lovelace · .NET Database Development, one folder per week.

  - week-01 — KDXR signs on, and a station of my own
  - week-02 — input a program can't trust, and the request line
  ```

- [ ] 📖 *"GitHub shows this file on the front page of the repository. It says whose it is and what is in it. Yours is one point of the homework."*
- [ ] **Open the Source Control view.** `README.md` is under *Changes*. 📖 *"The view has seen the new file. That is git status."*
- [ ] **Hold the mouse over `README.md` and click the +.** It moves up to *Staged Changes*. 📖 *"That was git add."*
- [ ] **Click in the message box and paste**

  ```text
  Week 2: readme
  ```

- [ ] **Click ✓ Commit.** 📖 *"That was git commit."*
- [ ] **Click *Sync Changes*.** If it asks whether to pull and push, say yes. 📖 *"That was git push."*
- [ ] **Reload the front page on GitHub.** The README is under the file list
- [ ] 📖 *"Use the buttons or the commands, whichever you like. When the view confuses you, run git status in the terminal. It tells you what git actually sees."*

---

## Lab A · Task 1, and your first commit — 18 minutes

- [ ] **Put the lab README up in the browser, at *Task 1 in full*.** Do its steps on your own machine at the same time as the room, in the VS Code terminal. You need week 2 in your folder for §5
- [ ] 📖 *"Task 1: copy week 2 in, and save it with the buttons. Then run the desk. It answers the phone now. Take a few calls, and then crash it. The lab tells you how. Stop at the stop note after Task 1."*
- [ ] 🎯 **Circulating:** the crash is the point of the task. When a student's desk goes down, ask *"What does the message say you typed?"* The message quotes it
- [ ] 🎯 **Check the commit.** `week 2: starter` should have gone in with the buttons, and the list should show no `bin` or `obj`
- [ ] ⚠️ **Yours committed too?** Your own `week-02` has to be in and saved before §5

---

## ☕ Break — 10 minutes

---

## 5 · An answer that is nothing at all

### The desk asks about the weather

- [ ] **Lids down. Open `week-02/Lab/Program.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  int callsTaken = 0;
  ```

- [ ] 📖 **Before you paste:** *"The DJ reads the weather on the air. I want the desk to ask what the sky is doing at the start of the shift, and print the answer so the DJ can read it out."*
- [ ] **Click at the very start of that line and paste.** The new lines go in above it

  ```csharp
  // The weather, for the DJ to read on the air.
  Console.Write("What's the sky doing? ");
  string sky = Console.ReadLine();
  Console.WriteLine($"  Weather: {sky.Trim()}.");
  Console.WriteLine();

  ```

- [ ] 📖 **Highlight `ReadLine`, then `Trim`:** *"ReadLine waits for the person to type a line and hands back what they typed. Trim takes the spaces off both ends."*
- [ ] **Run it.** DJ name, then type `clear and cold` with a few spaces in front of it, then `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Weather: clear and cold.
  ```

- [ ] 📖 *"It works, and the spaces are gone."*

### What the compiler said on the way past

- [ ] **Scroll up in the terminal, to just above the banner, and point.** The compiler printed two warnings

  ```
  warning CS8600: Converting null literal or possible null value to non-nullable type.
  warning CS8602: Dereference of a possibly null reference.
  ```

- [ ] **Ask for hands:** *"Who read the warnings in their build output last semester?"*
- [ ] 📖 *"An error means the compiler cannot build your program. A warning means it did build it, and it found a place where the program can go wrong when it runs."*
- [ ] 📖 **Point at the word `null` in both lines:** *"Both warnings say null. null means there is no value at all. An empty line is still a line. null is what ReadLine hands back when the input has ended and there is no line to give you."*
- [ ] 📖 **Point at the line number in the second warning:** *"The second one is about line 24. That is the line that calls Trim. Let me show you what it is warning me about."*
- [ ] **Run it again.** DJ name, then at the sky question **end the input**: <kbd>Ctrl+D</kbd> on a Mac, <kbd>Ctrl+Z</kbd> then <kbd>Enter</kbd> on Windows

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Unhandled exception. System.NullReferenceException: Object reference not set to an instance of an object.
  ```

- [ ] 📖 **Point at the end of the line under it:** *"Line 24. The compiler warned me about line 24, and line 24 is where the desk stopped. I asked for the text to be trimmed, and there was no text."*
- [ ] 🎯 **Say why it is not a rare case for them:** *"When I grade your homework, a program runs yours and nobody is typing. It presses Enter a few times, and then the input ends. When it ends, ReadLine hands your program null."*

### One method that always has an answer

- [ ] 📖 **Before you change anything:** *"The desk needs a rule for a missing answer. If nobody says what the sky is doing, the DJ still has to have something to read. I am putting that rule in a class, so a test could call it."*
- [ ] **Make a new file beside `Program.cs`.** Right-click the `Lab` folder in the Explorer → *New File…* → name it `Weather.cs`. Paste this into it

  ```csharp
  public static class Weather
  {
      public static string Sky(string? typed)
      {
          if (string.IsNullOrWhiteSpace(typed))
          {
              return "nobody looked outside";
          }
          return typed.Trim();
      }
  }
  ```

- [ ] 📖 **Highlight `string? typed`:** *"The question mark says this text is allowed to be null. The method is telling everyone who calls it: give me whatever you have."*
- [ ] 📖 **Highlight `IsNullOrWhiteSpace`:** *"This asks one question that covers three cases. Is it null? Is it empty? Is it only spaces? All three get the same answer here, nobody looked outside."*
- [ ] 📖 **Highlight `typed.Trim()`:** *"Trim comes second. By the time we reach this line, there is definitely some text to trim."*
- [ ] **Back in `Program.cs`. Search for this — one hit:**

  ```text
  string sky = Console.ReadLine();
  ```

- [ ] **Select that line and the line under it, and paste over both**

  ```csharp
  string? sky = Console.ReadLine();
  Console.WriteLine($"  Weather: {Weather.Sky(sky)}.");
  ```

- [ ] 📖 *"The variable has a question mark now, because ReadLine can hand back null. And Program.cs does not trim anything. It gives the answer to Weather and prints what comes back."*
- [ ] **Run it.** DJ name, then <kbd>Enter</kbd> with nothing typed, then `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Weather: nobody looked outside.
  ```

- [ ] 📖 **Point above the banner:** *"No warnings this time. The compiler can see that null never reaches Trim."*
- [ ] **Run it once more, and end the input at the sky question, as you did before.** The desk prints the same line and stays up. On a Mac it goes on to the first call, so press `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

- [ ] 📖 *"That is the same key that stopped the desk a few minutes ago. Now it gets an answer."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 2: the desk asks about the sky"
  ```

- [ ] **Push it to the starters repo — one block copies the files there, commits there, and pushes.** `main -> main` at the end means it reached GitHub

  ```bash
  mkdir -p ../dotnet-db-starters/demo/week-02 && cp week-02/Lab/Program.cs week-02/Lab/Weather.cs ../dotnet-db-starters/demo/week-02/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 2 demo: an answer that is nothing at all" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **An error stops the block where it happened.** If the commit went through and only the push failed, don't run the block again: it stops at *nothing to commit*. Run only the last part, from `git -C ../dotnet-db-starters pull --rebase` on

---

## Lab B · Task 2 — 17 minutes

- [ ] **Lids up. The lab README, at *Task 2 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 2: first copy my two files in. Then write CallerName. It gives every caller a name, including the ones who won't say. It is the same shape as my Sky method. Stop at the stop note after Task 2."*
- [ ] 🎯 **Over a shoulder:** a student who writes `typed.Trim()` first gets the crash you just showed, from check 2. Ask *"What does Trim do when there is no text?"*
- [ ] ⚠️ **If your push is still going when the block starts,** they start `CallerName` without your files. Their task doesn't need them

---

## 6 · An answer that is not a number *(slide 5)*

### The temperature

- [ ] **Lids down. In `Program.cs`, search for this — one hit:**

  ```text
  Weather.Sky(sky)
  ```

- [ ] 📖 **Before you paste:** *"The DJ reads the temperature too. I want the desk to ask for it and print it in degrees. ReadLine only ever gives me text, so I have to turn the text into a number."*
- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
  Console.Write("Temperature outside: ");
  string? temperature = Console.ReadLine();
  int degrees = int.Parse(temperature ?? "");
  Console.WriteLine($"  Right now: {degrees} degrees.");
  ```

- [ ] 📖 **Highlight `int.Parse`:** *"Parse takes text and hands back the number it spells."*
- [ ] 📖 **Highlight `?? ""`:** *"The two question marks mean: if this is null, use the empty text instead. That takes care of the null warning. Why C# is this careful about null is week 5."*
- [ ] **Run it.** DJ name, `clear and cold`, `41`, then `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Right now: 41 degrees.
  ```

- [ ] 📖 *"No warnings, and the right answer. It looks finished."*
- [ ] ⚠️ **Do not announce this. Run it again.** DJ name, `clear and cold`, and this time type `41 F`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Unhandled exception. System.FormatException: The input string '41 F' was not in a correct format.
  ```

- [ ] ⚠️ **Wait.** Let them read it. Then read it with them, pointing at each piece: 📖 *"FormatException is the kind of crash, and you can search for it. Then it quotes what I typed. Then the line in Program.cs where it stopped."*
- [ ] **Ask before you explain:** *"The compiler warned me about null. Why did it not warn me about this?"* Give them time. Somebody gets there: nobody had typed it yet
- [ ] 🎞️ **GO TO SLIDE 5** — *An error, a warning, a crash* · *"The compiler reads your program before it runs. It can stop you with an error, or tell you about a risk with a warning. It cannot see what a person is going to type tonight. That answer does not exist yet. So the program has to check it."*

### Ask before you believe it

- [ ] 📖 **Before you change anything:** *"The desk should print the temperature when the answer is a number. When it is anything else, it should say there is no reading, and keep going."*
- [ ] **Open `Weather.cs`. Select the very last line of the file, the final `}`, and paste over it**

  ```csharp

      public static string Temperature(string? typed)
      {
          if (int.TryParse(typed, out int degrees))
          {
              return $"{degrees} degrees";
          }
          return "no reading";
      }
  }
  ```

- [ ] 📖 **Highlight `int.TryParse`:** *"TryParse asks a yes or no question. Is this text a whole number? It hands back true or false, and it never crashes. It accepts null too, and answers false."*
- [ ] 📖 **Highlight `out int degrees`:** *"If the answer is yes, the number itself is put in here. So inside the if, degrees is ready to use."*
- [ ] **Back in `Program.cs`. Search for this — one hit:**

  ```text
  int degrees = int.Parse(
  ```

- [ ] **Select that line and the line under it, and paste over both**

  ```csharp
  Console.WriteLine($"  Right now: {Weather.Temperature(temperature)}.");
  ```

- [ ] **Run it, and give it the same answer that crashed it:** DJ name, `clear and cold`, `41 F`, then `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Right now: no reading.
  ```

- [ ] 📖 *"I typed 41 F again, and the desk did not crash. It says no reading, and it goes on to the first call."*

### A number that cannot be right

- [ ] ⚠️ **Do not announce this one either. Run it again.** DJ name, `clear and cold`, type `400`, then `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Right now: 400 degrees.
  ```

- [ ] **Ask:** *"What went wrong?"* 📖 **Then say it:** *"400 is a whole number, so TryParse said yes. It is not a temperature. Being a number and being a sensible number are two different questions, and I only asked the first one."*
- [ ] **In `Weather.cs`, search for this — one hit:**

  ```text
  if (int.TryParse(typed, out int degrees))
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
          if (int.TryParse(typed, out int degrees) && degrees >= -60 && degrees <= 130)
  ```

- [ ] 📖 **Highlight from `&&` to the end:** *"Is it a number, and is it at least minus 60, and is it at most 130? If the first answer is no, C# does not look at the rest. So degrees is only checked when there is one."*
- [ ] **Run it with `400` again, then `q`**

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Right now: no reading.
  ```

- [ ] **And once more with `41`, then `q`, to be sure the good answer still works**

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Right now: 41 degrees.
  ```

- [ ] 💡 **If somebody asks why you don't keep asking until they type a number:** *"Because sometimes nobody is typing. When I grade your homework, the input runs out, and a program that keeps asking never finishes. Ask once, and have an answer ready. Asking again is week 13."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 2: a temperature nobody can crash"
  ```

- [ ] **Push it to the starters repo — one block, as in §5.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-02/Lab/Program.cs week-02/Lab/Weather.cs ../dotnet-db-starters/demo/week-02/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 2 demo: an answer that is not a number" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

---

## Lab C · Tasks 3 and 4 — 25 minutes

- [ ] **Lids up. The lab README, at *Task 3 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 3: write a method that says whether what Ray told us is a real mile marker. It has to be a number, and it has to be on his stretch of road. Task 4: fix the method that crashed your desk in Task 1. Stop at the stop note after Task 4."*
- [ ] 🎯 **Circulating:** after Task 3 the desk looks exactly the same, and the README says so. Nothing calls the new method yet
- [ ] 🎯 **At Task 4, ask each student to type the answer that crashed their desk in Task 1.** That is the moment this lab is for
- [ ] 💡 **A student who calls `IsOnTheStretch` and then `int.Parse` is also right.** The method has already said it is a number

---

## ☕ Break — 10 minutes

---

## 7 · One method that uses the others

- [ ] **Lids down. `Weather.cs` is open.** 📖 **Before you paste:** *"The desk prints two lines about the weather. The DJ wants one sentence to read. I am going to write a method that builds that sentence from the sky and the temperature."*
- [ ] **Select the very last line of the file, the final `}`, and paste over it**

  ```csharp

      public static string Report(string? sky, string? temperature)
      {
          return $"{Sky(sky)}, {Temperature(temperature)}";
      }
  }
  ```

- [ ] 📖 **Highlight `Sky(sky)`, then `Temperature(temperature)`:** *"Report calls the two methods above it. It does not trim anything, and it does not check for null. Sky and Temperature already do that."*
- [ ] **In `Program.cs`, search for this — one hit:**

  ```text
  What's the sky doing?
  ```

- [ ] **Select from that line down to and including the line that prints `Right now:`, and paste over them**

  ```csharp
  Console.Write("What's the sky doing? ");
  string? sky = Console.ReadLine();
  Console.Write("Temperature outside: ");
  string? temperature = Console.ReadLine();
  Console.WriteLine($"  Weather: {Weather.Report(sky, temperature)}.");
  ```

- [ ] 📖 *"Two questions first, and then one line that prints the report."*
- [ ] **Run it.** DJ name, `clear and cold`, `41`, then `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Weather: clear and cold, 41 degrees.
  ```

- [ ] **Ask the room to predict:** *"I am going to press Enter at both questions. What does it print?"* Then run it, do that, and press `q`

  ```bash
  dotnet run --project week-02/Lab
  ```

  ```
  Weather: nobody looked outside, no reading.
  ```

- [ ] 📖 *"I never wrote a rule about empty answers in Report. It got both rules by calling the methods that have them. If the station changes the wording, I change it in one place."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 2: one weather report"
  ```

- [ ] **Push it to the starters repo — one block, as in §5.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-02/Lab/Program.cs week-02/Lab/Weather.cs ../dotnet-db-starters/demo/week-02/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 2 demo: one weather report" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] **Send your own repository to GitHub too. Silent**

  ```bash
  git push
  ```

---

## Lab D · Task 5, then try to break it — 27 minutes

- [ ] **Lids up. The lab README, at *Task 5 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 5: build the line the DJ reads when a caller wants a song. The name goes through your CallerName, the same way my Report uses Sky. Then try to break your own desk. Leave answers blank, type nonsense, let Ray say anything. It should answer every time."*
- [ ] 🎯 **Over a shoulder:** *"Where does the spare space get trimmed?"* The answer you want is *in `CallerName`*, and not in `TakeRequest`
- [ ] 📖 **For anyone who's finished:** *"Five out of five, and you can't crash it? Start the homework. Part 2 is these same tools on your own station."*

---

## 8 · Wrap *(slide 6)*

- [ ] 🎞️ **GO TO SLIDE 6** — *Tonight, three things* · *"Three things. The .gitignore keeps new files out, and it does not take old ones out. A warning is worth reading. And nobody can check what a person types except your program, while it is running."*
- [ ] 📖 **Say what the homework is:** *"Your own station gets a request line. A greeting, a name for callers who won't give one, and a contest that no answer can crash. Then a README and your commits."*
- [ ] ⚠️ **Repeat the two the checks can't tell them about:** *"Run your program and press Enter at every question. That is how I run it. And commit at least three times in your homework folder."*
- [ ] **Homework: the same coursework repo URL in Canvas**
- [ ] 🎯 **The forward line, and make it specific:** *"Next week the station starts keeping a list. You will type records in, quit, start it again, and they will be gone. I want that to annoy you."*
