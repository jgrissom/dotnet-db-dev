# Week 4 Demo — Who Is Allowed to Change This? 📻

**KDXR 88.1 · the overnight desk · the same station they work on**

Tonight is about who can change what. You put a switchboard on the desk: a class for one caller, and a class that holds all of them. Three times, a line of ordinary code changes something it shouldn't, and each time the class gets a way to stop it. The students do the same work on the songs in the rotation. After the second break you start a project of your own, in a new repository, and take one change through a branch, a pull request and a merge.

> **The shape of the night:** a list that gets reordered by accident → a request that goes blank → the wrong person renamed → pick a topic → a repository, a branch, a pull request. **Five lab blocks sit between them, and the last one starts the homework.**

**Total: ~107 minutes at the front of the room, in seven segments, and five lab blocks between them.** The lesson plan's timing table has the minutes.

> [!IMPORTANT]
> **The list that flips in §2, the blank request in §3 and the wrong name in §4 are mistakes you make on purpose. Don't announce them.** Each one works because the room sees it go wrong before you say anything.

---

## 0 · Before class

**The starting state, and check it before anything else:**

```text
dotnet-db-coursework/      ← open in VS Code. Where week 3 left it: week-01, week-02, week-03, .gitignore, README.md
dotnet-db-starters/        ← a clone you can push to, next to it
```

- [ ] **Check the published sheet is current.** Open [the hosted cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-04/demo/script.html) and confirm the title says *Who Is Allowed to Change This?* If it doesn't, the Pages deploy is behind — **the markdown is the truth**; you lose checkboxes and Copy buttons, nothing else
- [ ] ⚠️ **Your own repository, clean, and on GitHub.** From the VS Code terminal of your `dotnet-db-coursework`:

  ```bash
  git status
  ```

  You want `Your branch is up to date with 'origin/main'` and `nothing to commit, working tree clean`
- [ ] ⚠️ **Rehearsed already? Put the repository back.** In the Explorer, delete `week-04`. Then:

  ```bash
  git add . && git commit -m "back to the end of week 3" && git push
  ```

- [ ] ⚠️ **Rehearsed already? Then `demo/week-04/` in the starters repo has your rehearsal files in it.** Clear it after your last rehearsal

  ```bash
  git -C ../dotnet-db-starters rm -r --quiet demo/week-04 && git -C ../dotnet-db-starters commit -m "demo: clear week 4" && git -C ../dotnet-db-starters push
  ```

  `did not match any files` means it is already empty
- [ ] ⚠️ **Rehearsed §6? Then `lighthouse-log` already exists in two places.** Delete the folder on your computer. On GitHub, open the repository, go to **Settings**, and use **Delete this repository** at the bottom of the page. Or pick a new name tonight, and use it wherever this sheet says `lighthouse-log`
- [ ] ⚠️ **Update the starters clone, and prove you can push from it.** Tonight you push to it three times

  ```bash
  git -C ../dotnet-db-starters pull
  ```

  ```bash
  git -C ../dotnet-db-starters push
  ```

  `Everything up-to-date` is the answer you want
- [ ] **Two browser tabs:** the lab README (`week-04/lab/README.md` on GitHub), and GitHub itself, **signed in as you**. §6 makes a repository and opens a pull request in front of the room
- [ ] Terminal and editor fonts sized for the back row. **Make the terminal panel tall.** The desk prints two tables tonight
- [ ] 💡 **What *Highlight* means in this sheet:** select the code you are talking about, so the back row can see which part you mean. A word: double-click it. A phrase: drag across it. A whole line: click its line number in the left margin

---

## 1 · Welcome *(slide 1)*

- [ ] **Slide 1 is already up as the room settles.** It names tonight's theme. Read it to them in one go
- [ ] 📖 **Read the slide:** *"Tonight is about who is allowed to change what. We make a list that only its own class can change. We write a property that can turn down a bad value. We make a number that everybody can read and only one class can move. In your lab, you do that for the songs. Then you pick a topic, and start a project that you build for the rest of the semester."*
- [ ] 📖 **The deal for the night:** *"I work for a few minutes, then you work on your own copy. After three of the segments I send you my files, and the lab gives you the commands that copy them in. Lids down while I work, lids up for each lab block."*

---

## Lab A · Task 1 — 15 minutes

- [ ] **Lids up. Put the lab README up in the browser, at *Task 1 in full*.** Do its steps on your own machine at the same time as the room. You need week 4 in your folder for §2
- [ ] 📖 *"Task 1: copy week 4 in and commit it. Then run the desk and try to play a song. There is nothing to write yet. Stop at the stop note after Task 1."*
- [ ] 🎯 **Circulating:** an empty table is the right result. Ask *"Program.cs loads three songs. Where did they go?"*
- [ ] ⚠️ **Yours committed too?** Your own `week-04` has to be in and committed before §2
- [ ] 💡 **Say this once, so nobody thinks your screen is broken:** *"My rotation stays empty all night. Filling it is your job. I'm working on the callers."*

---

## 2 · A list only its own class can change

### The people on the line

- [ ] **Lids down.** 📖 *"The desk plays songs. It also has a phone, and I want the desk to show who is on the line. I start with a class for one caller."*
- [ ] **Make a new file in `week-04/Lab`.** Right-click the `Lab` folder in the Explorer → *New File…* → name it `Caller.cs`. Paste this into it

  ```csharp
  public class Caller
  {
      public string Name;
      public string Request;

      public Caller(string name, string request)
      {
          Name = name;
          Request = request;
      }
  }
  ```

- [ ] 📖 *"A name, what they want to hear, and a constructor that fills in both."*
- [ ] 📖 **Before the next file:** *"Now something to hold all of the callers. I'm calling it Switchboard. It has a list, and a method that puts a caller in the list."*
- [ ] **Another new file, `Switchboard.cs`.** Paste this into it

  ```csharp
  public class Switchboard
  {
      public List<Caller> Callers = new List<Caller>();

      public void Add(Caller caller)
      {
          Callers.Add(caller);
      }
  }
  ```

- [ ] 📖 *"Now the desk needs to make a switchboard, and put two people on it."* **Open `week-04/Lab/Program.cs`. Search for this with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  rotation.Add(new Song("Long Way Round"
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp

  // Two people are already on the line.
  var switchboard = new Switchboard();
  switchboard.Add(new Caller("Dorothy", "something with strings"));
  switchboard.Add(new Caller("Bex", "that one again"));
  ```

- [ ] 📖 **Highlight `new Switchboard()`:** *"This makes one switchboard. It is an object, and it has its own list inside it. Then I add Dorothy, and then Bex."*
- [ ] 📖 *"And the desk should draw the callers every time it draws the songs."* Search for this — one hit:

  ```text
  [{Dim}]{rotation.Count} in rotation
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
      DrawCallers();
  ```

- [ ] 📖 **Before the last paste:** *"DrawCallers doesn't exist yet. It makes a table with one row for each caller. The DJ wants the newest call at the top, so I turn the list around first."* **Press <kbd>⌘↓</kbd> / <kbd>Ctrl+End</kbd> to get to the end of the file, and paste**

  ```csharp

  // The people on the line, with the newest call at the top.
  void DrawCallers()
  {
      List<Caller> callers = switchboard.Callers;
      callers.Reverse();

      var table = new Table()
          .Border(TableBorder.Rounded)
          .BorderColor(Color.FromHex(Dim))
          .AddColumn($"[{Dim}]CALLER[/]")
          .AddColumn($"[{Dim}]WANTS[/]");
      foreach (Caller caller in callers)
      {
          table.AddRow(Markup.Escape(caller.Name), Markup.Escape(caller.Request));
      }
      AnsiConsole.Write(table);
  }
  ```

- [ ] 📖 **Highlight `callers.Reverse();`:** *"Reverse turns a list around. The last one becomes the first one."*
- [ ] **Run it.** DJ name, then stop and look at the callers

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Bex     │ that one again         │
  │ Dorothy │ something with strings │
  ```

- [ ] 📖 *"Dorothy called first and Bex called second. Bex is the newest, so Bex is at the top. That is right."*
- [ ] ⚠️ **Do not announce this. Press `p`.** The rotation is empty, so nothing plays, and the desk draws itself again

  ```
  │ Dorothy │ something with strings │
  │ Bex     │ that one again         │
  ```

- [ ] ⚠️ **Wait. Then press `p` once more.** Bex is back on top. 📖 *"Nobody called. I pressed one key, and the callers changed places. Why?"* Take answers, then `q`
- [ ] 📖 **Highlight `switchboard.Callers` in `DrawCallers`, then `callers.Reverse();`:** *"This line asks the switchboard for its list, and it gets the real one. The next line turns the real one around. So every time the desk draws the callers, it also changes them."*
- [ ] 📖 *"Drawing something should not change it. But the list is public, so any line in the program can change it. C# has no way to know that I didn't mean to."*

### Private

- [ ] 📖 **Before you change it:** *"I want the switchboard to be the only class that can touch this list. So I make it private."* **In `Switchboard.cs`, search for this — one hit:**

  ```text
  public List<Caller> Callers
  ```

- [ ] **Select from that line down to and including `Callers.Add(caller);`, and paste over them**

  ```csharp
      private readonly List<Caller> _callers = new List<Caller>();

      public void Add(Caller caller)
      {
          _callers.Add(caller);
  ```

- [ ] 📖 **Highlight `private`:** *"Private means that only the code inside this class can use it. Add is inside the class, so Add still works."*
- [ ] 📖 **Highlight `_callers`:** *"The underscore is a habit C# programmers have. It tells whoever is reading that this one is private."*
- [ ] 💡 **If somebody asks about `readonly`:** *"It means this variable always holds this same list. You can still add to the list."*
- [ ] **Build it**

  ```bash
  dotnet build week-04/Lab
  ```

  ```
  error CS1061: 'Switchboard' does not contain a definition for 'Callers'
  ```

- [ ] 📖 *"The compiler found the line that was reaching in. That line still has a real job, though. It needs the callers so it can draw them."*
- [ ] 📖 **Say what comes next:** *"So the switchboard gets two more members. Count says how many callers there are. All hands the callers to whoever asks."* **In `Switchboard.cs`, select the very last line of the file, the final `}`, and paste over it**

  ```csharp

      public int Count => _callers.Count;

      public List<Caller> All()
      {
          return _callers;
      }
  }
  ```

- [ ] 📖 **Highlight the `Count` line:** *"This is a property, and nothing is stored in it. Every time somebody asks for Count, it asks the list."*
- [ ] 📖 **Highlight the arrow, `=>`:** *"The arrow means: hand back what's on the right. Here, that's how many callers are in the list."*
- [ ] **In `Program.cs`, search for this — one hit:**

  ```text
  List<Caller> callers = switchboard.Callers;
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
      List<Caller> callers = switchboard.All();
  ```

- [ ] 📖 *"And I'll print the count under the table."* Search for this — one hit:

  ```text
  AnsiConsole.Write(table);
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
      AnsiConsole.MarkupLine($"[{Dim}]{switchboard.Count} on the line.[/]");
  ```

- [ ] ⚠️ **Do not announce this either. Run it.** DJ name, then `p`, then `p` again, then `q`

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Dorothy │ something with strings │
  │ Bex     │ that one again         │
  ```

- [ ] ⚠️ **Wait until somebody says it.** The callers still change places. 📖 *"The list is private now, and the desk still turned it around. How did it get the list?"*
- [ ] 📖 **Highlight `return _callers;` in `Switchboard.cs`:** *"I gave it away. The list is private, and this line hands it to anybody who asks. So the private did nothing."*
- [ ] 📖 **Before you fix it:** *"I want to hand out a different list with the same callers in it. Then they can turn theirs around, and mine stays the way it was."* Search for this — one hit:

  ```text
  return _callers;
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
          return new List<Caller>(_callers);
  ```

- [ ] 📖 **Highlight `new List<Caller>(_callers)`:** *"This makes a new list, and copies the callers into it."*
- [ ] **Run it.** DJ name, then `p`, then `p` again, then `q`

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Bex     │ that one again         │
  │ Dorothy │ something with strings │
  ╰─────────┴────────────────────────╯
  2 on the line.
  ```

- [ ] 📖 *"Bex stays at the top, however many times I press the key. The desk turned its own copy around."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 4: a switchboard that owns its list"
  ```

- [ ] **Push it to the starters repo — one block copies the files there, commits there, and pushes.** `main -> main` at the end means it reached GitHub

  ```bash
  mkdir -p ../dotnet-db-starters/demo/week-04 && cp week-04/Lab/Program.cs week-04/Lab/Caller.cs week-04/Lab/Switchboard.cs ../dotnet-db-starters/demo/week-04/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 4 demo: the switchboard" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **An error stops the block where it happened.** If the commit went through and only the push failed, don't run the block again: it stops at *nothing to commit*. Run only the last part, from `git -C ../dotnet-db-starters pull --rebase` on

---

## Lab B · Task 2 — 16 minutes

- [ ] **Lids up. The lab README, at *Task 2 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 2: first copy my three files in. Then write Add, Count and All for the rotation. They are the same three members my switchboard has. Then press g, and read what the desk tells you. Stop at the stop note after Task 2."*
- [ ] 🎯 **Everybody presses `g`.** Two of its three attacks get in, and that is what §3 is about. Ask *"Which one did your copy stop?"*
- [ ] 🎯 **Over a shoulder:** if *the whole rotation* says *got in*, `All` is handing out `_songs`. Ask *"Whose list is that?"*

---

## 3 · A property that can say no

### A blank request

- [ ] **Lids down.** 📖 *"Pressing g wrote a blank title onto one of your songs. The same thing can happen to my callers, and it doesn't take a glitch. It takes somebody pressing Enter too early."*
- [ ] 📖 **Say what you are adding:** *"I'm giving the desk two more keys. c takes a new call. r is for somebody who rings back because they changed their mind."* **In `Program.cs`, search for this — one hit:**

  ```text
  [p]lay  [a]dd  [g]  [q]uit
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
      Console.Write("[p]lay  [a]dd  [c]all  [r]ings back  [g]  [q]uit: ");
  ```

- [ ] **Search for this — one hit:**

  ```text
  case "g":
  ```

- [ ] **Click at the very start of that line and paste.** The new lines go in above it

  ```csharp
          case "c":
              TakeCall();
              break;

          case "r":
              RingBack();
              break;

  ```

- [ ] **Press <kbd>⌘↓</kbd> / <kbd>Ctrl+End</kbd> to get to the end of the file, and paste**

  ```csharp

  void TakeCall()
  {
      Console.Write("  Who is it: ");
      string name = Console.ReadLine() ?? "";
      Console.Write("  What do they want: ");
      string request = Console.ReadLine() ?? "";

      switchboard.Add(new Caller(name, request));
  }

  // Somebody rings back, because they changed their mind.
  void RingBack()
  {
      Console.Write("  Who is it: ");
      string name = Console.ReadLine() ?? "";
      Console.Write("  What do they want now: ");
      string request = Console.ReadLine() ?? "";

      foreach (Caller caller in switchboard.All())
      {
          if (caller.Name == name)
          {
              caller.Request = request;
          }
      }
  }
  ```

- [ ] 📖 **Highlight the `foreach` in `RingBack`, then the line `caller.Request = request;`:** *"RingBack asks who it is, and what they want now. It looks for a caller with that name. When it finds one, it writes the new request over the old one."*
- [ ] **Run it.** DJ name, then `r`, `Dorothy`, `the slow one`

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Dorothy │ the slow one   │
  ```

- [ ] 📖 *"Dorothy rang back and changed her mind, and the desk has her new request."*
- [ ] ⚠️ **Do not announce this. Stay in the program. Press `r`, type `Dorothy`, and at the last question press <kbd>Enter</kbd> without typing anything.** Then `q`

  ```
  │ Bex     │ that one again │
  │ Dorothy │                │
  ```

- [ ] ⚠️ **Wait.** Then: 📖 *"I pressed Enter too early, and Dorothy's request is gone. The desk did not crash, and it did not warn me. Now nobody knows what to play for her."*
- [ ] 📖 **Open `Caller.cs` and highlight `public string Request;`:** *"Request is a public field. Any line in the program can write anything into it, and a blank is as good as a song title. A field has nowhere to put a rule."*

### The property

- [ ] 📖 **Before you change it:** *"I want a caller to turn down a blank request, and keep the one it had. For that I need some code to run whenever somebody sets the request. A property does that."* **In `Caller.cs`, search for this — one hit:**

  ```text
  public string Request;
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
      private string _request = "anything";

      public string Request
      {
          get { return _request; }
          set
          {
              if (!string.IsNullOrWhiteSpace(value))
              {
                  _request = value.Trim();
              }
          }
      }
  ```

- [ ] 📖 **Highlight `private string _request`:** *"The request is stored here now, and this one is private."*
- [ ] 📖 **Highlight the `get` line:** *"When somebody reads Request, the get runs, and it hands back what is stored."*
- [ ] 📖 **Highlight the word `set`, then `value` inside the `if`:** *"When somebody writes to Request, the set runs. value is whatever they tried to write. I don't declare it, because C# makes it for me."*
- [ ] 📖 **Highlight the whole `if`:** *"If the value is not blank, store it. If it is blank, do nothing, and the old request stays."*
- [ ] 📖 **Go back to `Program.cs` and highlight `caller.Request = request;`:** *"I didn't change this line. It looks the same as when Request was a field. Now it runs my code."*
- [ ] **Run it.** DJ name, then `r`, `Dorothy`, `the slow one`. Then `r`, `Dorothy`, and <kbd>Enter</kbd>

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Dorothy │ the slow one   │
  ```

- [ ] 📖 *"I sent it a blank, and Dorothy still wants the slow one."*
- [ ] **Stay in the program. Press `c`, type `Ray`, and press <kbd>Enter</kbd> at the last question.** Then `q`

  ```
  │ Ray     │ anything       │
  ```

- [ ] 📖 *"Ray is new, and Ray didn't say what to play. The constructor sets Request, so the blank was turned down there too. The word anything is what I put in the private field to start with."*
- [ ] 💡 **If somebody asks whether it should crash instead:** *"Sometimes it should. Choosing between those two is week 13."*

### A property that isn't stored

- [ ] 📖 **Before you paste:** *"When the DJ plays a request, they read out who it's for. I want the caller to make that sentence."* **In `Caller.cs`, search for this — one hit:**

  ```text
  public Caller(string name, string request)
  ```

- [ ] **Click at the very start of that line and paste.** The new lines go in above it

  ```csharp
      public string Dedication => $"{Request}, for {Name}";

  ```

- [ ] 📖 **Highlight the whole line:** *"This property has no private field. It builds the sentence every time somebody asks. There is no set, because there is nothing to store."*
- [ ] 📖 **Highlight the arrow, `=>`:** *"This is the same arrow as in Count. It's a short way to write a get with a return in it."*
- [ ] **In `Program.cs`, search for this — one hit:**

  ```text
  caller.Request = request;
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
              AnsiConsole.MarkupLine($"  [{Coral}]To read out:[/] [{Fg}]{Markup.Escape(caller.Dedication)}[/]");
  ```

- [ ] **Run it.** DJ name, then `r`, `Dorothy`, `the slow one`. Then `r`, `Dorothy`, `something loud`. Then `q`

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  To read out: the slow one, for Dorothy
  ```

  ```
  To read out: something loud, for Dorothy
  ```

- [ ] 📖 *"The request changed, and the sentence changed with it. If I had stored the sentence, I would have to remember to update it every time."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 4: a request that refuses a blank"
  ```

- [ ] **Push it to the starters repo — one block, as in §2.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-04/Lab/Program.cs week-04/Lab/Caller.cs week-04/Lab/Switchboard.cs ../dotnet-db-starters/demo/week-04/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 4 demo: a property that refuses" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

---

## ☕ Break — 10 minutes

---

## Lab C · Tasks 3 and 4 — 25 minutes

- [ ] **Lids up. The lab README, at *Task 3 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 3: make Title and Artist refuse a blank, the way my Request does. Task 4: make Seconds refuse a number that can't be right, and work out the length from it. After each one, press g and see what gets stopped. Stop at the stop note after Task 4."*
- [ ] 🎯 **Circulating:** `CS0102` means the old field is still there next to the new property. Ask *"How many things in this class are called Title?"*
- [ ] 🎯 **A desk that stops with a stack overflow** has a `set` that writes to the property and not to the private field. Ask *"What runs when you write to Title?"*

---

## 4 · Facts nobody else can change *(slide 2)*

### The wrong person

- [ ] **Lids down.** 📖 *"Bex told me that her full name is Beatrix. I'll fix it."* **In `Program.cs`, search for this — one hit:**

  ```text
  switchboard.Add(new Caller("Bex"
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
  switchboard.All()[0].Name = "Beatrix";
  ```

- [ ] ⚠️ **Do not announce this. Run it.** DJ name, then `q`

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Bex     │ that one again         │
  │ Beatrix │ something with strings │
  ```

- [ ] ⚠️ **Wait. Somebody will ask where Dorothy went.** 📖 *"Dorothy is gone. Position zero is the first person who called, and that was Dorothy. I renamed the wrong person, and nothing stopped me."*
- [ ] 📖 **Before you change it:** *"The desk writes down who called when they call. After that, nothing in this program should change it. So Name doesn't need a rule for what it accepts. It needs to accept nothing."* **In `Caller.cs`, search for this — one hit:**

  ```text
  public string Name;
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
      public string Name { get; }
  ```

- [ ] 📖 *"This property has a get and no set. The constructor can fill it in once. After that, nobody can write to it."*
- [ ] **Build it**

  ```bash
  dotnet build week-04/Lab
  ```

  ```
  error CS0200: Property or indexer 'Caller.Name' cannot be assigned to -- it is read only
  ```

- [ ] 📖 *"Now my mistake doesn't build. It can't get as far as the desk."*
- [ ] **In `Program.cs`, search for this — one hit — and delete that whole line:**

  ```text
  .Name = "Beatrix";
  ```

- [ ] **Run it.** DJ name, then `q`. Dorothy is back

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Bex     │ that one again         │
  │ Dorothy │ something with strings │
  ```

### A count that only a call can move

- [ ] 📖 **Before you paste:** *"I want the desk to show how many times each person has rung tonight. That number has to change, so it can't be like Name. But it should only go up when somebody really calls."* **In `Caller.cs`, search for this — one hit:**

  ```text
  public string Name { get; }
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
      public int CallsTonight { get; private set; }
  ```

- [ ] 📖 **Highlight `get`, then `private set`:** *"Everybody can read this number. Only the code inside this class can write it."*
- [ ] 📖 *"Somebody is only in the list because they called. So the constructor starts them at one."* Search for this — one hit:

  ```text
  Request = request;
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
          CallsTonight = 1;
  ```

- [ ] 📖 *"The table needs a column for it."* **In `Program.cs`, search for this — one hit:**

  ```text
  .AddColumn($"[{Dim}]WANTS[/]");
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
          .AddColumn($"[{Dim}]WANTS[/]")
          .AddColumn($"[{Dim}]CALLS[/]");
  ```

- [ ] **Search for this — one hit:**

  ```text
  table.AddRow(
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
          table.AddRow(Markup.Escape(caller.Name), Markup.Escape(caller.Request), $"{caller.CallsTonight}");
  ```

- [ ] 📖 *"When somebody rings back, their number should go up by one. So in RingBack, I'll add one to it."* Search for this — one hit:

  ```text
  caller.Request = request;
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
              caller.CallsTonight++;
  ```

- [ ] **Build it**

  ```bash
  dotnet build week-04/Lab
  ```

  ```
  error CS0272: The property or indexer 'Caller.CallsTonight' cannot be used in this context because the set accessor is inaccessible
  ```

- [ ] ⚠️ **Ask, and wait:** *"Why won't it let me?"* Then: 📖 *"RingBack is in Program.cs. That is outside the class, so it can read the number and it can't write it. If I want the number to go up, I have to ask the caller to do it."*
- [ ] 📖 *"So I give the caller a method."* **In `Caller.cs`, select the very last line of the file, the final `}`, and paste over it**

  ```csharp

      public void Calls()
      {
          CallsTonight++;
      }
  }
  ```

- [ ] **In `Program.cs`, search for this — one hit:**

  ```text
  caller.CallsTonight++;
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
              caller.Calls();
  ```

- [ ] **Run it.** DJ name, then `r`, `Dorothy`, `the slow one`, then `q`

  ```bash
  dotnet run --project week-04/Lab
  ```

  ```
  │ Bex     │ that one again │ 1     │
  │ Dorothy │ the slow one   │ 2     │
  ```

- [ ] 📖 *"Dorothy has rung twice. Calls is the only method that adds to that number, so no other line can say she rang forty times."*
- [ ] 🎞️ **GO TO SLIDE 2** — *Which one do I write?* · *"There are four to choose from. Start with one question. Who is allowed to change this? If it's anybody, and any value is fine, write the first one. That one is new, and C# makes the private field for you. If some values are wrong, write the set with a rule. If it never changes, leave out the set. If only this class can change it, write private set, and a method that does it."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 4: only a call can move the count"
  ```

- [ ] **Push it to the starters repo — one block, as in §2.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-04/Lab/Program.cs week-04/Lab/Caller.cs week-04/Lab/Switchboard.cs ../dotnet-db-starters/demo/week-04/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 4 demo: a count only a call can move" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] **Send your own repository to GitHub. Silent**

  ```bash
  git push
  ```

---

## Lab D · Task 5 — 12 minutes

- [ ] **Lids up. The lab README, at *Task 5 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 5: make the play count a number that only playing the song can move. It is the same pair my caller has, a private set and one method. Then try to break your desk."*
- [ ] 📖 **For anyone who's finished:** *"Tell me your topic idea. I'd rather hear it now, while it's easy to change."*

---

## ☕ Break — 10 minutes

---

## 5 · Your own topic *(slides 3–4)*

- [ ] **Lids down.** 📖 *"From tonight, your homework is your own program. You pick what it keeps a list of. I asked you to bring two or three ideas, so let's hear some."*
- [ ] 🎞️ **GO TO SLIDE 3** — *Finish this sentence* · *"Your topic has to be able to fill in both blanks. Each one of my lighthouses has many visits. Each one of my albums has many tracks. In week 12 the second blank becomes a second table, so it has to be there."*
- [ ] ⚠️ **Go around the room and have people finish the sentence out loud.** Take as many as you have time for. An idea that can't fill in the second blank changes tonight, not in week 12
- [ ] 📖 **Sell the odd ones:** *"Pick something you would like to look at a list of. I have read enough lists of products. The strange topics are the ones I want to see most."*
- [ ] 🎞️ **GO TO SLIDE 4** — *One program, all semester* · *"This is the same program every week. Next week it can find things. Then it gets tests, a file, and a database. At the end of the semester you present it."*
- [ ] 📖 **The one class you dictate:** *"One class in your project has to be called Registry, and it has five members with names I chose. My checks have never seen your topic. Registry is how they find your code. Everything else in the project is up to you."*

---

## 6 · A repository, a branch, a pull request *(slide 5)*

> **This is the homework's Parts 2, 3 and 5, done once in front of them.** They do the first two themselves in the next lab block. Your topic is lighthouses, the same example the notes use.

### A new repository

- [ ] **In the browser, on GitHub: New repository.** Name it `lighthouse-log`, choose **Public**, and leave everything else off. Then **Create repository**
- [ ] 📖 *"Your coursework repository is private. This one is public, because it is work you can show to people. I leave the README and the gitignore off, because I want it empty."*
- [ ] **In VS Code: File → New Window. Then File → Open Folder, make a new folder called `lighthouse-log` next to `dotnet-db-coursework`, and open it**
- [ ] 📖 *"This is a second window, with a second repository. My coursework window stays open. Each window has its own terminal, and that terminal is already in the right place."*
- [ ] 📖 **Open the terminal in the new window. Before you run it:** *"In the labs, the project comes in ready made. This time I make it. dotnet new console makes a program, and the name after the o is the folder it goes in. It has to be called Project, with a capital P. My checks look for that name. The f picks the version of .NET, and we all use 10."*

  ```bash
  dotnet new console -o Project -f net10.0
  ```

- [ ] **Run it**

  ```bash
  dotnet run --project Project
  ```

  ```
  Hello, World!
  ```

- [ ] 📖 *"That is a whole program, and it is what everybody starts with."*
- [ ] **Make a new file at the top of the folder, not inside `Project`. Name it `.gitignore`, and paste these four lines**

  ```text
  bin/
  obj/
  *.user
  .DS_Store
  ```

- [ ] 📖 *"The same four lines as in your coursework repository. They go in before the first commit."*
- [ ] **Copy the checks in**

  ```bash
  cp -r ../dotnet-db-starters/project/week-04/Project.Checks .
  ```

- [ ] **Run them**

  ```bash
  dotnet test Project.Checks
  ```

- [ ] 📖 *"Zero out of five. Nothing is wrong. There is no Registry yet, so there is nothing for them to check."*
- [ ] 📖 **Now the first commit:** *"I put this on GitHub before I write any code. If my login has a problem, I want to find out now."*

  ```bash
  git init
  ```

  ```bash
  git add .
  ```

  ```bash
  git commit -m "The project, empty"
  ```

- [ ] **Back in the browser, on the empty repository's page, copy the line that starts with `git remote add origin`. Paste it into the terminal and run it.** It prints nothing
- [ ] **Push it**

  ```bash
  git push -u origin main
  ```

- [ ] **Refresh the page on GitHub.** 📖 *"There it is. There's no bin folder and no obj folder, because the gitignore was there first."*

### A branch

- [ ] 📖 **Before you run it:** *"main is the version that works. From tonight, we don't work on main. We work on a branch, which is a separate line of commits. When the work is finished, it goes into main."*

  ```bash
  git checkout -b the-registry
  ```

- [ ] 📖 **Point at the branch name in the bottom left corner of VS Code:** *"It said main, and now it says the-registry. Every commit I make goes on this branch."*
- [ ] **Make a new file inside `Project`, named `Registry.cs`.** Paste this into it

  ```csharp
  public class Registry
  {
      public static string Topic => "Lighthouses of the Outer Banks";
  }
  ```

- [ ] 📖 *"This is the class my checks look for. Tonight I write one member of it. Your homework has the other four."*
- [ ] **Open `Project/Program.cs`. Select everything in it with <kbd>⌘A</kbd> / <kbd>Ctrl+A</kbd>, and paste over it**

  ```csharp
  Console.WriteLine(Registry.Topic);
  ```

- [ ] **Run it**

  ```bash
  dotnet run --project Project
  ```

  ```
  Lighthouses of the Outer Banks
  ```

- [ ] **Then the checks**

  ```bash
  dotnet test Project.Checks
  ```

- [ ] 📖 *"One out of five. That is a good place to commit."*

  ```bash
  git add .
  ```

  ```bash
  git commit -m "The registry, and a topic"
  ```

- [ ] **Push the branch**

  ```bash
  git push -u origin the-registry
  ```

### A pull request

- [ ] 🎞️ **GO TO SLIDE 5** — *How work gets into main* · *"I commit on a branch, and I push the branch. Then I open a pull request, which asks for the branch to go into main. I read what changed, and I merge it. The last step is git pull, on my own computer."*
- [ ] **In the browser, refresh the repository page and click `Compare & pull request`.** The title is already filled in from the commit
- [ ] 📖 **Scroll down to the changed files:** *"This is called the diff. Green lines are being added, and red lines are being taken away. I read all of it before I go on. Nobody else is checking this one, so this is my chance to catch a mistake."*
- [ ] **Scroll back up and click `Create pull request`**
- [ ] ⚠️ **Point at the green button before you press it:** *"It says Merge pull request. There's an arrow next to it with two other choices, called squash and rebase. Leave those alone in this course. They don't leave a merge commit, and the merge commit is what I look for when I grade."*
- [ ] **Click `Merge pull request`, then `Confirm merge`**
- [ ] 📖 **Back in VS Code:** *"It's merged. So I go back to main."* **Keep the Explorer in view, with `Project` open**

  ```bash
  git checkout main
  ```

- [ ] ⚠️ **Do not announce this. Look at the Explorer and wait.** `Registry.cs` is gone. 📖 *"I just merged that file. Where is it?"*
- [ ] 📖 *"The merge happened on GitHub. My computer doesn't know about it yet, so my main is still the old one. I have to go and get it."*

  ```bash
  git pull
  ```

- [ ] 📖 **Point at `Registry.cs` in the Explorer:** *"Now it's back. If you forget the pull, next week you start from an old main."*
- [ ] **✓ CHECKPOINT:** somebody can say why the file disappeared, and what brought it back

---

## Lab E · Start your project — 30 minutes

- [ ] **Lids up. Put `week-04/homework.md` up in the browser, at *Part 1*.** This block is the homework's Parts 1, 2 and 3
- [ ] 📖 *"This is the homework, and you start it here so I can help with the setup. Part 1 is your topic. Part 2 is the repository. Part 3 is the branch. Nobody leaves without a repository on GitHub."*
- [ ] 🎯 **Go to every student and hear the sentence.** *"Each one of my what has many what?"*
- [ ] 🎯 **Look at three things on each screen:** the project is called `Project`, the new folder is **not** inside `dotnet-db-coursework`, and the repository on GitHub says *Public*
- [ ] 📖 **For anyone who has pushed and made the branch:** *"Go on to Part 4. It's the same four ideas as the lab, on your own record."*

---

## 7 · Wrap *(slide 6)*

- [ ] 🎞️ **GO TO SLIDE 6** — *Tonight, three things* · *"Three things. A field lets anybody write anything. A property lets the class decide. And new work goes on a branch, and gets into main through a pull request."*
- [ ] 📖 **Say what the homework is:** *"Finish your record and your registry, five checks. Then open a pull request, read it, and merge it the way I did."*
- [ ] ⚠️ **Repeat the two that cost points:** *"The project is called Project. And use the plain Merge pull request button."*
- [ ] **Homework: one URL in Canvas, and it's the new one** — the public project repo. The coursework repo isn't submitted any more
- [ ] 🎯 **The forward line, and make it specific:** *"Next week is the word static. We find out what it does, and what goes wrong when it's on the wrong thing."*
