# Week 3 Demo — The Station Keeps a List 📻

**KDXR 88.1 · the overnight desk · the same station they work on**

Tonight the desk learns to remember. You build the music log: a list of every record that goes out on the air, and a way to find a record by its title. The students build the request log, which is the same two ideas on the callers. Then you run the program again and the record you typed in is gone. Nothing in this week fixes that, and you say so.

> **The shape of the night:** where three calls went → a list that grows → columns that break, and a package that measures them → finding something by name → running it again. **Four lab blocks sit between them.**

**Total: ~113 minutes at the front of the room, in seven segments, and four lab blocks between them.** The lesson plan's timing table has the minutes.

> [!IMPORTANT]
> **The fourth record in §3, the long title in §4 and the missing title in §5 are mistakes you make on purpose. Don't announce them.** Each one works because the room sees it go wrong before you say anything.

---

## 0 · Before class

**The starting state, and check it before anything else:**

```text
dotnet-db-coursework/      ← open in VS Code. Where week 2 left it: week-01, week-02, .gitignore, README.md
dotnet-db-starters/        ← a clone you can push to, next to it
```

- [ ] **Check the published sheet is current.** Open [the hosted cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-03/demo/script.html) and confirm the title says *The Station Keeps a List*. If it doesn't, the Pages deploy is behind — **the markdown is the truth**; you lose checkboxes and Copy buttons, nothing else
- [ ] ⚠️ **Your own repository, clean, and on GitHub.** From the VS Code terminal of your `dotnet-db-coursework`:

  ```bash
  git status
  ```

  You want `Your branch is up to date with 'origin/main'` and `nothing to commit, working tree clean`
- [ ] ⚠️ **Rehearsed already? Put the repository back.** In the Explorer, delete `week-03`. Then:

  ```bash
  git add . && git commit -m "back to the end of week 2" && git push
  ```

- [ ] ⚠️ **Rehearsed already? Then `demo/week-03/` in the starters repo has your rehearsal files in it.** Clear it after your last rehearsal

  ```bash
  git -C ../dotnet-db-starters rm -r --quiet demo/week-03 && git -C ../dotnet-db-starters commit -m "demo: clear week 3" && git -C ../dotnet-db-starters push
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
- [ ] ⚠️ **Download tonight's package before class.** The first build that uses Spectre.Console fetches it from the internet, and that can take half a minute. Build it once now, so §4 doesn't wait

  ```bash
  dotnet build ../dotnet-db-starters/week-03/Lab
  ```

- [ ] **A browser tab on the lab README** (`week-03/lab/README.md` on GitHub). It is the projector screen for every lab block tonight
- [ ] Terminal and editor fonts sized for the back row. **Make the terminal panel tall**, because the desk prints more at the end of a shift tonight
- [ ] 💡 **What *Highlight* means in this sheet:** select the code you are talking about, so the back row can see which part you mean. A word: double-click it. A phrase: drag across it. A whole line: click its line number in the left margin

---

## 1 · Welcome *(slide 1)*

- [ ] **Slide 1 is already up as the room settles.** It names tonight's theme. Read it to them in one go
- [ ] 📖 **Read the slide:** *"Tonight is about collections. A list holds as many things as you put in it. A dictionary finds one thing by its name. We also add our first package, which draws tables. At the end we find out where all of it goes when the program stops. In your lab, the desk starts remembering who called."*
- [ ] 📖 **The deal for the night:** *"I work for a few minutes, then you work on your own copy. After two of the segments I send you my files, and the lab gives you the commands that copy them in. Lids down while I work, lids up for each lab block."*

---

## 2 · Three calls, three runs *(slide 2)*

> **No code in this segment.** The room says what the problem is before you show them a tool for it.

- [ ] 📖 **Ask it, from the homework reading:** *"The reading asked you to run your request line three times and take one call each time. Then it asked a question. Where are the first two calls while the third one is happening?"*
- [ ] ⚠️ **Wait. Ask who wrote an answer down, and have them read it out.** Wrong answers are useful here: *in the terminal*, *in the variable*, *scrolled up*
- [ ] 💡 **If somebody says they are in the terminal:** *"The words are still on the screen. Can the third run of your program read them? Can it tell you who called first?"*
- [ ] 🎞️ **GO TO SLIDE 2** — *Where are the first two calls?* · *"They are nowhere. Each run held one call, printed it, and ended. When a program ends, everything it was holding goes with it. The three calls never existed at the same time."*
- [ ] 📖 *"Tonight we write programs that hold many things at once. Then we look again at what happens when they end."*
- [ ] **✓ CHECKPOINT:** somebody can say why the third run knows nothing about the first two

---

## Lab A · Task 1 — 17 minutes

- [ ] **Lids up. Put the lab README up in the browser, at *Task 1 in full*.** Do its steps on your own machine at the same time as the room. You need week 3 in your folder for §3
- [ ] 📖 *"Task 1: copy week 3 in and commit it. Then run the desk, take three calls, and look at what it shows you at the end. There is nothing to write yet. Stop at the stop note after Task 1."*
- [ ] 💡 **Say why the first run is slow:** *"The first time you run it, it waits a moment. It is downloading a package that draws tables. That happens once."*
- [ ] 🎯 **Circulating:** two empty tables at the end is the right result. Ask *"You took three calls. What does the desk know about them?"*
- [ ] ⚠️ **Yours committed too?** Your own `week-03` has to be in and committed before §3

---

## 3 · As many as you need

### Room for three

- [ ] **Lids down. Open `week-03/Lab/Program.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  Console.Write("DJ on duty: ");
  ```

- [ ] 📖 **Before you paste:** *"A radio station writes down every record it plays. The people who wrote the songs get paid from that list. I want the desk to keep the list. Three records have gone out tonight, so I make room for three."*
- [ ] **Click at the very start of that line and paste.** The new lines go in above it

  ```csharp
  // What has gone out on the air tonight.
  string[] played = new string[3];
  played[0] = "Nightjar";
  played[1] = "Slack Water";
  played[2] = "Long Way Round";
  Console.WriteLine($"{played.Length} records played tonight.");

  ```

- [ ] 📖 **Highlight `new string[3]`:** *"This is an array. It has three places in it, and each place holds one title."*
- [ ] **Run it.** DJ name, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  3 records played tonight.
  ```

- [ ] ⚠️ **Do not announce this. The DJ plays a fourth record.** Search for this — one hit:

  ```text
  played[2] = "Long Way Round";
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste.** 📖 *"The DJ puts on one more, Paper Boats."*

  ```csharp
  played[3] = "Paper Boats";
  ```

- [ ] **Run it.** It stops before it asks for the DJ's name

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  Unhandled exception. System.IndexOutOfRangeException: Index was outside the bounds of the array.
  ```

- [ ] 📖 *"The array has three places, and I asked it to use a fourth. Who decided there would be three?"* **Wait for the answer:** you did, before you knew how many records there would be
- [ ] **Ask how to fix it.** Somebody will say *make it bigger*. Do that. Search for this — one hit:

  ```text
  string[] played = new string[3];
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
  string[] played = new string[100];
  ```

- [ ] **Run it.** DJ name, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  100 records played tonight.
  ```

- [ ] ⚠️ **Wait until they see it.** 📖 *"No crash. But the DJ played four records, and the desk says a hundred. An array knows how many places I gave it. It does not know how many I used."*
- [ ] 📖 *"Nobody knows at the start of a shift how many records will go out. So any number I pick here is a guess."*

### A list

- [ ] 📖 **Before you change it:** *"I want something that starts empty, grows when I put a record in, and can tell me how many it is holding. C# has that. It is called a list."*
- [ ] **Search for this — one hit:**

  ```text
  string[] played = new string[100];
  ```

- [ ] **Select from that line down to and including the line that prints `records played tonight.`, and paste over them**

  ```csharp
  List<string> played = new List<string>();
  played.Add("Nightjar");
  played.Add("Slack Water");
  played.Add("Long Way Round");
  played.Add("Paper Boats");
  Console.WriteLine($"{played.Count} records played tonight.");
  ```

- [ ] 📖 **Highlight `List<string>`:** *"This is a list of strings. The type in the angle brackets says what the list is allowed to hold."*
- [ ] 📖 **Highlight one `Add`:** *"Add puts one more on the end. There is no size to pick."*
- [ ] 📖 **Highlight `played.Count`:** *"Count is how many are in the list right now. I don't keep that number myself. The list knows it."*
- [ ] **Run it.** DJ name, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  4 records played tonight.
  ```

- [ ] 📖 *"Four records went out, and the desk says four."*

### A list of something you wrote

- [ ] 📖 *"The people who get paid need the artist as well as the title. Those two facts belong together, so I am going to write a small class that holds both. On the radio, playing a record once is called a spin."*
- [ ] **Make a new file beside `Program.cs`.** Right-click the `Lab` folder in the Explorer → *New File…* → name it `Spin.cs`. Paste this into it

  ```csharp
  public class Spin
  {
      public string Title;
      public string Artist;

      public Spin(string title, string artist)
      {
          Title = title;
          Artist = artist;
      }
  }
  ```

- [ ] 📖 *"A title, an artist, and a constructor that fills them both in."* 💡 If somebody asks why the fields are `public`: *"Next week starts with that question."*
- [ ] 📖 **Before the next file:** *"Now the log itself. It needs a list of spins, and a method the desk calls when the DJ plays a record. I put them in a class, so a test could call the method."*
- [ ] **Another new file, `MusicLog.cs`.** Paste this into it

  ```csharp
  public static class MusicLog
  {
      public static List<Spin> Played = new List<Spin>();

      public static string Play(string? title, string? artist)
      {
          Spin spin = new Spin((title ?? "").Trim(), (artist ?? "").Trim());
          Played.Add(spin);
          return $"{spin.Title} by {spin.Artist}";
      }
  }
  ```

- [ ] 📖 **Highlight `List<Spin>`:** *"The angle brackets can hold a type I wrote. This is a list of spins."*
- [ ] 📖 **Highlight the first line inside `Play`, then `Played.Add(spin);`, then the `return`:** *"Play does three things. It makes the spin. It puts the spin on the end of the list. Then it hands back a line for the DJ to read."*
- [ ] 💡 **If somebody asks about `static`:** *"It means there is one copy, and it lasts as long as the program runs. The reasons are week 5."*
- [ ] 📖 **Now make the desk use it:** *"The desk still has the old list of titles in Program.cs. I am taking that out and calling Play instead."* In `Program.cs`, search for this — one hit:

  ```text
  // What has gone out on the air tonight.
  ```

- [ ] **Select from that line down to and including the line that prints `records played tonight.`, and paste over them**

  ```csharp
  // Three records went out before this shift started.
  MusicLog.Play("Nightjar", "The Lamplighters");
  MusicLog.Play("Slack Water", "Marguerite Vance");
  MusicLog.Play("Long Way Round", "The Ferrymen");
  ```

- [ ] 📖 *"Three records went out before my shift. The fourth one the DJ will type in."*
- [ ] 📖 **Three more pastes, and say what they are for:** *"The DJ needs a way to say a record is on. So at the phone question, typing p will play a record. First I change the question, so it mentions p."* Search for this — one hit:

  ```text
  Who's calling? (Enter if they won't say
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
      Console.Write("Who's calling? (p plays a record - Enter if they won't say - q ends the shift): ");
  ```

- [ ] **Search for this — one hit:**

  ```text
  What do they want to hear?
  ```

- [ ] **Click at the very start of that line and paste.** The new lines go in above it

  ```csharp
      // p is the DJ putting a record on.
      if (caller.Trim() == "p")
      {
          Console.Write("  Title: ");
          string? title = Console.ReadLine();
          Console.Write("  Artist: ");
          string? artist = Console.ReadLine();
          AnsiConsole.MarkupLine($"  [{Coral}]On air:[/] [{Fg}]{Markup.Escape(MusicLog.Play(title, artist))}[/]");
          AnsiConsole.WriteLine();
          continue;
      }

  ```

- [ ] 📖 *"It asks for a title and an artist, and gives them both to Play. Then continue goes back to the top of the loop, so the phone can ring again."*
- [ ] 📖 *"And at the end of the shift, I want the desk to print the whole log."* Search for this — one hit:

  ```text
  end of shift: the board
  ```

- [ ] **Click at the very start of that line and paste**

  ```csharp
  // The music log: everything that went out on the air.
  Console.WriteLine();
  foreach (Spin spin in MusicLog.Played)
  {
      Console.WriteLine($"{spin.Title} by {spin.Artist}");
  }
  Console.WriteLine($"{MusicLog.Played.Count} records played tonight.");

  ```

- [ ] 📖 **Highlight the `foreach` line:** *"This goes through the list from the first spin to the last. Each time around, spin is the next one."*
- [ ] **Run it.** DJ name, then `p`, `Paper Boats`, `The Ferrymen`, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  Nightjar by The Lamplighters
  Slack Water by Marguerite Vance
  Long Way Round by The Ferrymen
  Paper Boats by The Ferrymen
  4 records played tonight.
  ```

- [ ] 📖 *"I typed Paper Boats while the program was running, and it is on the end of the list. The two empty tables under the log are yours. They fill up when you write your part."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 3: the station keeps a music log"
  ```

- [ ] **Push it to the starters repo — one block copies the files there, commits there, and pushes.** `main -> main` at the end means it reached GitHub

  ```bash
  mkdir -p ../dotnet-db-starters/demo/week-03 && cp week-03/Lab/Program.cs week-03/Lab/Spin.cs week-03/Lab/MusicLog.cs ../dotnet-db-starters/demo/week-03/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 3 demo: the music log" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **An error stops the block where it happened.** If the commit went through and only the push failed, don't run the block again: it stops at *nothing to commit*. Run only the last part, from `git -C ../dotnet-db-starters pull --rebase` on

---

## Lab B · Task 2 — 17 minutes

- [ ] **Lids up. The lab README, at *Task 2 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 2: first copy my three files in. Then write Log. It takes a call, keeps it in a list, and hands back the line for the DJ. My Play method has the same three steps. Stop at the stop note after Task 2."*
- [ ] 🎯 **Over a shoulder:** a student whose table stays empty has built the line and not put it in the list. Ask *"Which line puts the call in the list?"*
- [ ] ⚠️ **If your push is still going when the block starts,** they start `Log` without your files. Their task doesn't need them

---

## 4 · Columns that line up *(slide 3)*

### By hand

- [ ] **Lids down. In `Program.cs`, search for this — one hit:**

  ```text
  foreach (Spin spin in MusicLog.Played)
  ```

- [ ] 📖 **Before you change it:** *"The log is hard to read, because the titles are different lengths. I want the titles in one column and the artists in another."*
- [ ] **Select from that line down to and including the line that prints the title and the artist.** The `}` under it stays where it is. **Paste over them**

  ```csharp
  Console.WriteLine("TITLE           ARTIST");
  Console.WriteLine("--------------------------------");
  foreach (Spin spin in MusicLog.Played)
  {
      Console.WriteLine($"{spin.Title,-16}{spin.Artist}");
  ```

- [ ] 📖 **Highlight `,-16`:** *"This makes the title take up sixteen characters. If the title is shorter, C# fills the rest with spaces. The minus sign puts the spaces on the right."*
- [ ] **Run it.** DJ name, then `p`, `Paper Boats`, `The Ferrymen`, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  TITLE           ARTIST
  --------------------------------
  Nightjar        The Lamplighters
  Slack Water     Marguerite Vance
  Long Way Round  The Ferrymen
  Paper Boats     The Ferrymen
  ```

- [ ] 📖 *"Two columns, and everything lines up."* ⚠️ **Mean it.** It does look good
- [ ] ⚠️ **Do not announce this. Run it again.** DJ name, then `p`. For the title, copy this in. The artist is `The Ferrymen`, then `q`

  ```text
  Long Way Round (live at the ferry terminal)
  ```

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  Long Way Round  The Ferrymen
  Long Way Round (live at the ferry terminal)The Ferrymen
  ```

- [ ] ⚠️ **Wait.** Then: 📖 *"The title is longer than sixteen characters, so the artist has no column any more. I could change the sixteen to fifty. What happens when somebody types a longer title than that?"*
- [ ] 📖 *"I picked sixteen before anybody typed a title. What I want is code that looks at every title first, and then decides how wide the column is."*

### A package

- [ ] **Point at the two empty tables under the log.** 📖 *"Your two tables are drawn by code like that. The desk did not write it. It comes from a package called Spectre.Console."*
- [ ] **Open `week-03/Lab/Lab.csproj` and highlight the `PackageReference` line.** 📖 *"A package is code that somebody else wrote and shared. This line says the lab project uses one. It came with the starter."*
- [ ] 📖 **Before you run it:** *"Your homework project does not have that line yet. You add it yourself this week, so I will show you the command on mine."*

  ```bash
  dotnet add week-03/Homework package Spectre.Console --version 0.57.2
  ```

- [ ] 📖 **Point at the order of the words in the command:** *"The project goes before the word package. Read it as: add, to this project, a package."*
- [ ] **Ask git what that command changed**

  ```bash
  git diff week-03/Homework
  ```

  ```
  +  <ItemGroup>
  +    <PackageReference Include="Spectre.Console" Version="0.57.2" />
  +  </ItemGroup>
  ```

- [ ] 📖 *"One file changed. The command wrote those three lines into the homework's project file."*
- [ ] 🎞️ **GO TO SLIDE 3** — *A package belongs to the project* · *"The package is not installed on the computer the way an app is. The project file asks for it by name and version. When anybody builds the project, on any computer, dotnet downloads it if it is missing. So a school computer that gets wiped does not matter."*

### A table

- [ ] **Back in `Program.cs`.** 📖 *"Now I use it. A table needs its columns, then one row for each spin, and then I ask for it to be drawn."* Search for this — one hit:

  ```text
  Console.WriteLine("TITLE           ARTIST");
  ```

- [ ] **Select from that line down to and including the line that prints `records played tonight.`, and paste over them**

  ```csharp
  var log = new Table();
  log.AddColumn("TITLE");
  log.AddColumn("ARTIST");
  foreach (Spin spin in MusicLog.Played)
  {
      log.AddRow(Markup.Escape(spin.Title), Markup.Escape(spin.Artist));
  }
  AnsiConsole.Write(log);
  Console.WriteLine($"{MusicLog.Played.Count} records played tonight.");
  ```

- [ ] 📖 **Highlight the `foreach` line:** *"This is the same loop. Inside it, each spin becomes a row, and there is no sixteen."*
- [ ] 📖 **Highlight `Markup.Escape`:** *"Spectre reads square brackets as instructions, like a color. Somebody might type a square bracket in a title. Escape tells Spectre to print it as ordinary text."*
- [ ] **Run it, with the title that broke the columns.** DJ name, then `p`, paste the long title, `The Ferrymen`, then `q`

  ```text
  Long Way Round (live at the ferry terminal)
  ```

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  │ Long Way Round                              │ The Ferrymen     │
  │ Long Way Round (live at the ferry terminal) │ The Ferrymen     │
  ```

- [ ] 📖 *"The long title fits. The table measured every title before it drew anything."*
- [ ] 📖 **One more change, for looks:** *"The log has square corners, and your tables have round ones. I want them to match."* Search for this — one hit:

  ```text
  var log = new Table();
  ```

- [ ] **Select that line and the two `AddColumn` lines under it, and paste over them**

  ```csharp
  var log = new Table()
      .Border(TableBorder.Rounded)
      .BorderColor(Color.FromHex(Dim))
      .AddColumn($"[{Dim}]TITLE[/]")
      .AddColumn($"[{Dim}]ARTIST[/]");
  ```

- [ ] 📖 **Highlight `[{Dim}]TITLE[/]`:** *"This is how you color a word. The color goes in square brackets in front, and a slash in square brackets ends it."*
- [ ] **Run it.** DJ name, then `q`. The corners are round and the headings are gray

  ```bash
  dotnet run --project week-03/Lab
  ```

- [ ] ⚠️ **Say this once, because it costs points in the homework:** *"Spectre draws. Console.ReadLine still does the asking. Spectre has its own way to ask a question, and it crashes when nobody is at the keyboard. That is how I run your homework."*
- [ ] 📖 *"None of my checks look at colors or borders, so change those as much as you like."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 3: a table that measures"
  ```

- [ ] 💡 **No push to the starters repo here.** The next one, at the end of §5, carries this too

---

## ☕ Break — 10 minutes

---

## 5 · Finding it by name *(slide 4)*

### A dictionary

- [ ] **Lids down.** 📖 *"The records are kept on numbered shelves. The DJ has a title, and needs to know which shelf to walk to. A list finds things by position, first, second, third. I want to find a record by its name."*
- [ ] 📖 *"C# has a collection for that. It is called a dictionary. You give it a name, and it gives you what is stored under that name."*
- [ ] **Make a new file in `week-03/Lab`, named `RecordShelf.cs`.** Paste this into it

  ```csharp
  public static class RecordShelf
  {
      public static Dictionary<string, string> Shelves = new Dictionary<string, string>();

      public static string Find(string? title)
      {
          string wanted = (title ?? "").Trim();
          return Shelves[wanted];
      }
  }
  ```

- [ ] 📖 **Highlight `Dictionary<string, string>`:** *"Two types this time. The first is what I look things up by, which is called the key. Here the key is the title. The second is what I get back, which is the shelf."*
- [ ] 📖 **Highlight `Shelves[wanted]`:** *"With a list, the number in square brackets is a position. With a dictionary, I put the key in the square brackets."*
- [ ] 📖 *"The dictionary starts empty, so I need to fill it in."* In `Program.cs`, search for this — one hit:

  ```text
  MusicLog.Play("Long Way Round", "The Ferrymen");
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp

  // Where each record lives.
  RecordShelf.Shelves["Nightjar"] = "shelf 4";
  RecordShelf.Shelves["Slack Water"] = "shelf 2";
  RecordShelf.Shelves["Long Way Round"] = "shelf 4";
  ```

- [ ] 📖 **Highlight the `Nightjar` line:** *"Nightjar was not in the dictionary. This line stores shelf 4 under that name, and that is what puts Nightjar in."*
- [ ] 📖 *"The DJ needs a way to ask. Typing f will find a record. The question has to mention f first."* Search for this — one hit:

  ```text
  Who's calling? (p plays a record
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
      Console.Write("Who's calling? (p plays a record - f finds one - Enter if they won't say - q ends the shift): ");
  ```

- [ ] **Search for this — one hit:**

  ```text
  // p is the DJ putting a record on.
  ```

- [ ] **Click at the very start of that line and paste**

  ```csharp
      // f is the DJ looking for a record.
      if (caller.Trim() == "f")
      {
          Console.Write("  Title: ");
          AnsiConsole.MarkupLine($"  [{Fg}]{Markup.Escape(RecordShelf.Find(Console.ReadLine()))}[/]");
          AnsiConsole.WriteLine();
          continue;
      }

  ```

- [ ] 📖 *"It asks for a title, gives the title to Find, and prints the shelf that comes back."*
- [ ] **Run it.** DJ name, then `f`, `Nightjar`, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  shelf 4
  ```

- [ ] 📖 *"I typed the title, and the desk told me the shelf."*

### A name that isn't there

- [ ] ⚠️ **Do not announce this. Run it again.** DJ name, then `f`, and this time type `Bird in the Rafters`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  Unhandled exception. System.Collections.Generic.KeyNotFoundException: The given key 'Bird in the Rafters' was not present in the dictionary.
  ```

- [ ] ⚠️ **Wait. Let them read it.** Then: 📖 *"The station does not own that record. The dictionary did not hand back null, and it did not hand back an empty string. It crashed the whole desk."*
- [ ] 📖 **Highlight `RecordShelf.Shelves["Nightjar"] = "shelf 4";` in `Program.cs`, then `return Shelves[wanted];` in `RecordShelf.cs`:** *"These two look alike. The first one stores something under a name, and a new name is fine. The second one reads what is stored under a name. If the name is not there, it crashes."*
- [ ] 📖 **Before you change it:** *"A DJ is going to ask for records we don't have. The desk should say it is not in the library, and keep going."* In `RecordShelf.cs`, search for this — one hit:

  ```text
  return Shelves[wanted];
  ```

- [ ] **Select that whole line and paste over it**

  ```csharp
          if (Shelves.TryGetValue(wanted, out string? shelf))
          {
              return shelf;
          }
          return "not in the library";
  ```

- [ ] 📖 **Highlight `Shelves.TryGetValue`:** *"TryGetValue asks whether the name is in the dictionary. It hands back true or false, and it never crashes."*
- [ ] 📖 **Highlight `out string? shelf`:** *"If the answer is true, the shelf is put in here. int.TryParse does the same thing with a number."*
- [ ] **Run it.** DJ name, then `f`, `Bird in the Rafters`, then `f`, `Nightjar`, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  not in the library
  ```

  ```
  shelf 4
  ```

- [ ] 📖 *"The missing record gets an answer, the desk stays up, and Nightjar is still on shelf 4."*

### Looking at every entry

- [ ] 📖 **Before you paste:** *"Shelf 4 is above the heater, and records bend when they get warm. I want to know how many records are on it. The dictionary can't answer that by name, so I have to look at every entry."*
- [ ] **In `RecordShelf.cs`, select the very last line of the file, the final `}`, and paste over it**

  ```csharp

      public static int CountOn(string shelf)
      {
          int count = 0;
          foreach (KeyValuePair<string, string> entry in Shelves)
          {
              if (entry.Value == shelf)
              {
                  count = count + 1;
              }
          }
          return count;
      }
  }
  ```

- [ ] 📖 **Highlight `KeyValuePair<string, string> entry`:** *"A foreach works on a dictionary too. Each entry is a pair. entry.Key is the title, and entry.Value is the shelf."*
- [ ] 📖 **Highlight `int count = 0;`, then the `if`, then the `return`:** *"The count is made before the loop starts. Inside the loop, it goes up when the shelf matches. After the loop has seen every entry, I hand it back."*
- [ ] **In `Program.cs`, search for this — one hit:**

  ```text
  records played tonight.
  ```

- [ ] **Click at the end of that line, press <kbd>Enter</kbd>, and paste**

  ```csharp
  Console.WriteLine($"{RecordShelf.CountOn("shelf 4")} records on shelf 4.");
  ```

- [ ] **Run it.** DJ name, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  3 records played tonight.
  2 records on shelf 4.
  ```

- [ ] 📖 *"Two records on shelf 4. Those are Nightjar and Long Way Round."*
- [ ] 🎞️ **GO TO SLIDE 4** — *List or dictionary?* · *"A list keeps everything you add, in order, and the same thing can be in it twice. A dictionary keeps one entry for each name. If you store something under a name that is already there, it replaces the old value. Your lab uses both."*
- [ ] **Commit it. Silent**

  ```bash
  git add . && git commit -m "Week 3: find a record by name"
  ```

- [ ] **Push it to the starters repo — one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-03/Lab/Program.cs week-03/Lab/Spin.cs week-03/Lab/MusicLog.cs week-03/Lab/RecordShelf.cs ../dotnet-db-starters/demo/week-03/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 3 demo: the record shelf" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

---

## Lab C · Tasks 3 and 4 — 28 minutes

- [ ] **Lids up. The lab README, at *Task 3 in full*.** It starts by pulling your files and copying them in
- [ ] 📖 *"Task 3: count how many times each person has called, in a dictionary, and answer for somebody who has never called. Task 4: go through the dictionary and find who called the most. Stop at the stop note after Task 4."*
- [ ] 🎯 **Circulating:** a `KeyNotFoundException` in Task 3 is the crash you just showed. Ask *"Are you storing under that name, or reading it?"*
- [ ] 🎯 **At Task 4, they need two variables before the loop, and yours needed one.** Ask *"What do you have to remember while you go through the names?"*
- [ ] 🎯 **After Task 3, ask a student why one table has three rows and the other has two.** Three calls, two callers

---

## ☕ Break — 10 minutes

---

## 6 · Run it again *(slide 5)*

> **You change no code in this segment.** Take it slowly.

- [ ] **Lids down. Run the desk and play one record.** DJ name, then `p`, `Paper Boats`, `The Ferrymen`, then `q`

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  │ Long Way Round │ The Ferrymen     │
  │ Paper Boats    │ The Ferrymen     │
  ```

  ```
  4 records played tonight.
  ```

- [ ] 📖 *"Four records. Paper Boats is on the end, because I just typed it in."*
- [ ] 📖 *"Now I run the same program again. I am not changing any code."* **DJ name, then `q` at the first question**

  ```bash
  dotnet run --project week-03/Lab
  ```

  ```
  3 records played tonight.
  ```

- [ ] ⚠️ **Stop talking and let them look at it.** Then: 📖 *"Three records. Paper Boats is gone. I did not delete it."*
- [ ] **Ask:** *"Nightjar, Slack Water and Long Way Round came back. Why those three?"* Wait. Somebody will find it: they are written in `Program.cs`
- [ ] **Scroll up in `Program.cs` and highlight the three `MusicLog.Play` lines.** 📖 *"These are lines of code. They run every time the program starts, so those records are put in again every time. No line of code says Paper Boats."*
- [ ] 🎞️ **GO TO SLIDE 5** — *Memory lasts as long as the program* · *"A list lives in the program's memory. When the program ends, the computer takes that memory back. Your program has no bug. Every program you have written does this."*
- [ ] ⚠️ **Somebody will ask how to fix it. Don't teach a fix:** *"With what you know tonight, you can't. In week 8 the list gets a file, and it is still there the next day. In week 10 it goes into a database, and other computers can see it."*
- [ ] **Send your own repository to GitHub. Silent**

  ```bash
  git push
  ```

- [ ] **✓ CHECKPOINT:** somebody can say why three records came back and one did not

---

## Lab D · Task 5, then lose the night — 30 minutes

- [ ] **Lids up. The lab README, at *Task 5 in full*.** Nothing to copy in this time
- [ ] 📖 *"Task 5: write the line the desk signs off with. It uses both of your collections. Then work a real shift, take four or five calls, and quit. The last step tells you to run it one more time."*
- [ ] 🎯 **Circulate for that last run, and don't fix anything.** A student who says *"I broke it"* didn't. Ask *"Where were those calls kept?"*
- [ ] 📖 **For anyone who's finished:** *"Five out of five, and you have lost the night? Start the homework. Part 2 is these same tools on your own station."*

---

## 7 · Wrap *(slide 6)*

- [ ] 🎞️ **GO TO SLIDE 6** — *Tonight, three things* · *"Three things. A list keeps everything, in order. A dictionary keeps one entry for each name, and reading a name that is not there crashes. And both of them are gone when the program ends."*
- [ ] 📖 **Say what the homework is:** *"Your own station keeps its calls, and counts who keeps calling. You add the package yourself this time, with the command I showed you."*
- [ ] ⚠️ **Repeat the two the checks can't tell them about:** *"Ask your questions with Console.ReadLine, and use Spectre only to draw. And commit at least three times in your homework folder."*
- [ ] **Homework: the same coursework repo URL in Canvas**
- [ ] 🎯 **The forward line, and make it specific:** *"This is the last week for the station you invented. Next week you pick your own topic, and you build one program on it for the rest of the semester. Bring two or three ideas."*
- [ ] 📖 **The one rule for a topic:** *"It has to be able to grow a second list later. Albums and their reviews. Trails and the days you walked them. If your idea is only ever one list, bring a different one."*
