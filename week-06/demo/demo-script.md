# Week 6 Demo — One Loop, Four Kinds of Things 📻

**KDXR 88.1 · the overnight desk · the same station they work on**

Tonight is about one list that holds several kinds of things. You work on the **log**, which is the list of what happened on the desk tonight. The students work on the **hour**, which is the list of what goes on the air. After three of your segments you push the files you just finished, and they copy them in to read and run while they work.

> **The shape of the night:** a log that is really two lists → one list that can't say anything → an interface, and the log works → a new kind of entry, with the loop untouched → what an interface is not → the one entry that has something the others don't. **Each demo segment is followed by the lab task that practices it.**

**Total: ~92 minutes of demo, in seven short segments, and five lab blocks between them.** The lesson plan's timing table has the minutes.

---

## 0 · Before class

**The starting state, and check it before anything else:**

```text
dotnet-db-coursework/      ← open in VS Code. Where week 5 left it: week-01 to week-05, .gitignore, README.md
dotnet-db-starters/        ← a clone you can push to, next to it
```

- [ ] **Check the published sheet is current.** Open [the hosted cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-06/demo/script.html) and confirm the first line under the title says *KDXR 88.1*. If it doesn't, the Pages deploy is behind — **the markdown is the truth**; you lose checkboxes and Copy buttons, nothing else
- [ ] ⚠️ **Your own repository, clean, and on GitHub.** From the VS Code terminal of your `dotnet-db-coursework`:

  ```bash
  git status
  ```

  You want `Your branch is up to date with 'origin/main'` and `nothing to commit, working tree clean`
- [ ] ⚠️ **Rehearsed already? Put the repository back.** In the Explorer, delete `week-06`. Then:

  ```bash
  git add . && git commit -m "back to the end of week 5" && git push
  ```

- [ ] ⚠️ **Rehearsed already? Then `demo/week-06/` in the starters repo has your rehearsal files in it.** Clear it after your last rehearsal

  ```bash
  git -C ../dotnet-db-starters rm -r --quiet demo/week-06 && git -C ../dotnet-db-starters commit -m "demo: clear week 6" && git -C ../dotnet-db-starters push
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
- [ ] 💡 **What *Highlight* means in this sheet:** select the code you are talking about, so the back row can see which part you mean. A word: double-click it. A phrase: drag across it. A whole line: click its line number in the left margin
- [ ] **A browser tab on the lab README** (`week-06/lab/README.md` on GitHub). It is the projector screen for every lab block tonight
- [ ] Terminal and editor fonts sized for the back row. **Make the terminal panel tall.** The log is up to ten lines long

---

## 1 · One list, several kinds of things

- [ ] **Slide 1 is already up as the room settles.** It names tonight's theme. Read it to them in one go, then the line below
- [ ] 📖 **Read the slide:** *"Tonight is about interfaces. Every list we have made so far held one kind of thing. Tonight we need a list that holds several kinds. We'll see why the obvious ways don't work. We'll write an interface, and that fixes it. Then we'll add a new kind of thing without touching the loop that prints the list. And in your lab, one loop puts a whole hour of radio on the air."*
- [ ] 📖 **Then the deal for the night:** *"I work on the log. That's the list of what happened on the desk tonight. You work on the hour, which is the list of what goes on the air. After three of the segments I send you my files, and the lab gives you the commands that copy them in. Lids down while I work, lids up for each lab block."*

---

## Lab A · Task 1, Part 1 — 10 minutes

- [ ] **Lids up. Put the lab README up in the browser, at *Task 1 in full*.** Do Part 1's six steps on your own machine at the same time as the room. You need week 6 in your folder for §2
- [ ] 📖 *"Task 1, Part 1: copy week 6 in and commit it. Then reload the window and run the checks. Stop at the stop note after Part 1."*
- [ ] **Say the number when the checks finish:** *"One out of five. Check 1 is everything the desk already does."*
- [ ] ⚠️ **Yours committed too?** Your own `week-06` has to be in and committed before §2
- [ ] 💡 **Say this once, so nobody thinks your screen is broken:** *"The table on my screen is going to say question mark for every song, all night. Fixing the songs is your job, not mine."*

---

## 2 · A log that is really two lists

- [ ] **Run the desk: a DJ name, then `l` for the log. Leave it running**

  ```bash
  dotnet run --project week-06/Lab
  ```

  ```
    00:40  CALL   Dorothy called the desk
    01:25  CALL   Teodoro called the desk
    02:05  CALL   Dorothy called the desk
    02:50  CALL   Bex called the desk
    03:30  CALL   Dorothy called the desk
    01:00  METER  transmitter at 4950 watts
    03:00  METER  transmitter at 4900 watts
  Transmitter: 0 watts at the last reading.
  ```

- [ ] 📖 **Say what it is:** *"This is the log. It says what happened on the desk tonight. People called. And twice, the DJ read the power meter on the transmitter. The transmitter is the machine that puts the station on the air."*
- [ ] 🎯 **Ask, and wait:** *"Read down the times. What's wrong with this log?"*
- [ ] 📖 **Then say it plainly:** *"It goes from 3:30 back to 1 o'clock. A log should be in the order things happened."*

- [ ] **Still at the desk: `r`, then `Ray`, then `1`. Then `l` again, then `q`**

  ```
    03:30  CALL   Dorothy called the desk
    04:01  CALL   Ray called the desk
    01:00  METER  transmitter at 4950 watts
    03:00  METER  transmitter at 4900 watts
  ```

- [ ] 📖 *"Ray just called. His call is the newest thing in the log, and it's in the middle."*

- [ ] **Open `week-06/Lab/DeskLog.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  foreach (PhoneCall call in _calls)
  ```

- [ ] 📖 **Highlight that loop, then the one under it:** *"Here's why. This loop prints every call. Then this loop prints every meter reading. The first reading can't print until the last call has."*
- [ ] 📖 **Rule out the first idea:** *"Sorting won't fix it. The calls are in one list and the readings are in another. To put them in order, they have to be in the same list."*
- [ ] 📖 **Before you change it:** *"DeskLog keeps everything that happens on the desk, so the DJ can read it back in order. I want one list, with each thing added when it happens. The question is what kind of list. A list of PhoneCall can't hold a meter reading."*
- [ ] 📖 **Say what you are going to try:** *"In C#, everything is an object. A call is an object and so is a meter reading. So I'll make a list of object, and it will hold both."*

- [ ] **Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  List<PhoneCall> _calls
  ```

  **Select from that line down to and including `_readings.Add(new MeterReading("04:01", watts));`, and paste this over it**

  ```csharp
      // Everything that has happened tonight, in the order it happened.
      private readonly List<object> _log = new List<object>();

      // The night so far, before your shift.
      public DeskLog()
      {
          _log.Add(new PhoneCall("00:40", "Dorothy"));
          _log.Add(new MeterReading("01:00", 4950));
          _log.Add(new PhoneCall("01:25", "Teodoro"));
          _log.Add(new PhoneCall("02:05", "Dorothy"));
          _log.Add(new PhoneCall("02:50", "Bex"));
          _log.Add(new MeterReading("03:00", 4900));
          _log.Add(new PhoneCall("03:30", "Dorothy"));
      }

      // Somebody called during your shift.
      public void TookCall(string who)
      {
          _log.Add(new PhoneCall("04:01", who));
      }

      // The DJ read the meter during your shift.
      public void TookReading(int watts)
      {
          _log.Add(new MeterReading("04:01", watts));
  ```

- [ ] 📖 **Highlight the first line you pasted:** *"One list, and it's a list of object."* **Then the seven lines in the constructor:** *"These are the same calls and readings as before. Now they're in the order they happened."*

- [ ] **Search for this line — one hit:**

  ```text
  foreach (PhoneCall call in _calls)
  ```

  **Select from that line down to and including the line that starts `lines.Add($"{reading.Time}`, and paste this over it.** The `}` under it stays

  ```csharp
          foreach (object entry in _log)
          {
              lines.Add($"{entry}");
  ```

- [ ] 📖 **Highlight `{entry}`:** *"One list, so one loop. I can't ask an entry for its time, because not every object has a time. So I print the entry itself."*

- [ ] **Run the desk: a DJ name, then `l`, then `q`**

  ```bash
  dotnet run --project week-06/Lab
  ```

  ```
    PhoneCall
    MeterReading
    PhoneCall
    PhoneCall
    PhoneCall
    MeterReading
    PhoneCall
  ```

- [ ] 💥 **Do not explain it. Ask, and wait:** *"No errors and no warnings. Is this a log?"*
- [ ] 📖 **Then say what happened:** *"The order is right now. But it doesn't say who called, or when, or what the meter said. All it prints is the name of each class. That's what C# prints for an object, unless the class says something different."*
- [ ] 🎯 **The line to leave them with:** *"I told the list that these things are objects. So being an object is all the loop knows about them. The list will hold anything, and I can't ask it for anything useful."*
- [ ] ⚠️ **Leave it broken.** The fix is §3, after they have read an interface that already works

---

## Lab B · Task 1, Part 2 — 8 minutes

- [ ] **Lids up. The lab README, at *Part 2: look at the hour*.**
- [ ] 📖 *"Your desk has a list with several kinds of things in it too. Task 1, Part 2: run your desk and read the table. One row says what it is, and three rows don't. Then read two short files. No code yet. Stop at the stop note before Task 2."*
- [ ] 🎯 **Circulating:** ask *"what does WeatherBed have that lets it be in that list?"* The answer is the word after the colon

---

## 3 · An interface *(slide 2)*

- [ ] 📖 **Start from what the loop needs:** *"To print a line in the log, I need three things from every entry. When did it happen? What kind of thing is it? And what does the rest of the line say?"*

- [ ] **Make a new file in `week-06/Lab`.** Right-click the `Lab` folder in the Explorer → *New File…* → name it `ILogEntry.cs`. Paste this into it

  ```csharp
  // What a thing has to be able to answer before it can go in the log.
  //
  // This is not a class. It holds no code, and nothing is ever made from it.
  public interface ILogEntry
  {
      // When it happened.
      string Time { get; }

      // One word for the kind of thing it is, like CALL or METER.
      string Kind { get; }

      // The rest of the line, in the entry's own words.
      string Line();
  }
  ```

- [ ] 📖 **Highlight the word `interface`:** *"This is not a class. It's an interface. It's a list of what a thing has to be able to answer."*
- [ ] 📖 **Highlight the three members, one at a time:** *"It has to have a Time. It has to have a Kind. And it has to have a method called Line that hands back a string."*

- [ ] 🎞️ **GO TO SLIDE 2** — *An interface is a promise* · *"There's no code inside it. Line ends in a semicolon, and there's nothing in braces. You never make a new ILogEntry. A class promises to have these three things, and then the class writes them."*
- [ ] 📖 **Point at the capital I:** *"The I at the front stands for interface. The compiler doesn't need it. C# programmers put it there so you can tell what it is from the name."*

- [ ] **Back to the editor. Open `week-06/Lab/PhoneCall.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  public class PhoneCall
  ```

  **Replace that line with this one.** The new part is the colon and `ILogEntry`

  ```csharp
  public class PhoneCall : ILogEntry
  ```

- [ ] 📖 *"The colon makes the promise. PhoneCall now says it has everything ILogEntry asks for. It doesn't yet. I'm going to build it now, before I write anything else."*

- [ ] **Build it**

  ```bash
  dotnet build week-06/Lab
  ```

  ```
  week-06/Lab/PhoneCall.cs(10,26): error CS0535: 'PhoneCall' does not implement interface member 'ILogEntry.Kind'
  week-06/Lab/PhoneCall.cs(10,26): error CS0535: 'PhoneCall' does not implement interface member 'ILogEntry.Line()'
  ```

- [ ] 🎯 **Ask, and wait:** *"The interface asks for three things. The compiler says two are missing. Which one isn't on the list, and why?"*
- [ ] 📖 **Then the answer:** *"Time isn't missing. PhoneCall already had a Time. So the compiler only lists what's left, and I can use these errors as a to-do list."*

- [ ] **In `PhoneCall.cs`, search for this line — one hit:**

  ```text
  public string Who
  ```

  **Replace that line with this**

  ```csharp
      public string Who { get; }

      public string Kind => "CALL";

      public string Line()
      {
          return $"{Who} called the desk";
      }
  ```

- [ ] 📖 **Highlight `=> "CALL"`:** *"The arrow means: hand back what's on the right. It's a short way to write a get with a return in it. So when anybody asks a phone call for its Kind, they get the word CALL."*
- [ ] 📖 **Highlight the `Line` method:** *"Line hands back who called. That's everything PhoneCall promised."*

- [ ] **Now the meter reading. Open `week-06/Lab/MeterReading.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  public class MeterReading
  ```

  **Replace that line with this one**

  ```csharp
  public class MeterReading : ILogEntry
  ```

- [ ] **In the same file, search for this line — one hit:**

  ```text
  public int Watts
  ```

  **Replace that line with this**

  ```csharp
      public int Watts { get; }

      public string Kind => "METER";

      public string Line()
      {
          return $"transmitter at {Watts} watts";
      }
  ```

- [ ] 📖 *"Same promise, different answers. Its Kind is METER, and its Line says how many watts."*

- [ ] **Back to `DeskLog.cs`. Search for this line — one hit:**

  ```text
  List<object> _log
  ```

  **Replace that line with this one**

  ```csharp
      private readonly List<ILogEntry> _log = new List<ILogEntry>();
  ```

- [ ] 📖 *"This was a list of object. Now it's a list of ILogEntry. Anything that made the promise can go in it."*

- [ ] **Search for this line — one hit:**

  ```text
  foreach (object entry in _log)
  ```

  **Select from that line down to and including `lines.Add($"{entry}");`, and paste this over it.** The `}` under it stays

  ```csharp
          foreach (ILogEntry entry in _log)
          {
              lines.Add($"{entry.Time}  {entry.Kind,-5}  {entry.Line()}");
  ```

- [ ] 📖 **Highlight `entry.Time`, `entry.Kind` and `entry.Line()`, one at a time:** *"Now the loop can ask. What time was it? What kind of thing is it? What does your line say? Every entry can answer, because every entry made the promise."*

- [ ] **Run the desk: a DJ name, then `r`, `Ray`, `1`. Then `m` and `4800`. Then `l`, then `q`**

  ```bash
  dotnet run --project week-06/Lab
  ```

  ```
    00:40  CALL   Dorothy called the desk
    01:00  METER  transmitter at 4950 watts
    01:25  CALL   Teodoro called the desk
    02:05  CALL   Dorothy called the desk
    02:50  CALL   Bex called the desk
    03:00  METER  transmitter at 4900 watts
    03:30  CALL   Dorothy called the desk
    04:01  CALL   Ray called the desk
    04:01  METER  transmitter at 4800 watts
  ```

- [ ] 📖 *"Now it's a log. The calls and the readings are in one list, in the order they happened. Ray's call and my new reading are at the bottom, where they belong."*
- [ ] 🎯 **Highlight the whole loop:** *"This loop never says PhoneCall, and it never says MeterReading. It asks every entry the same three questions, and each class answers in its own way."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 6: one log, in order"
  ```

- [ ] **Push it to the starters repo — one block copies the four files there, commits there, and pushes.** Silent; they watch. `main -> main` at the end means it reached GitHub

  ```bash
  mkdir -p ../dotnet-db-starters/demo/week-06 && cp week-06/Lab/ILogEntry.cs week-06/Lab/PhoneCall.cs week-06/Lab/MeterReading.cs week-06/Lab/DeskLog.cs ../dotnet-db-starters/demo/week-06/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 6 demo: one log, in order" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] ⚠️ **An error stops the block where it happened.** If the commit went through and only the push failed, don't run the block again: it stops at *nothing to commit*. Run only the last part, from `git -C ../dotnet-db-starters pull --rebase` on
- [ ] 📖 *"My four files are in the starters repo now. You copy them into your project, so your desk has a log that works."*

---

## Lab C · Task 2 — 17 minutes

- [ ] **Lids up. The lab README, at *Task 2 in full*.** Part 1 copies your files in, and Part 2 is theirs to write
- [ ] 📖 *"Task 2: first copy my files in. Then finish the promise that Song already made. It needs a Kind and a Cue. The cue is what the DJ reads off the screen when the song comes up. Stop at the stop note after the commit."*
- [ ] 🎯 **Circulating:** ask *"the interface asks for four things. Which two did Song already have?"* The answer is `Seconds` and `Play()`
- [ ] ⚠️ **If your push is still going when the block starts,** they start with Part 2. Their task doesn't need your files; the copy can wait a minute

---

## ☕ Break — 10 minutes

---

## 4 · A new kind of entry

- [ ] 📖 **Say what is missing:** *"The station's tower has lights on top of it, so planes can see it at night. Once a night, somebody looks out of the window and writes down whether the lights are on. That belongs in the log too."*

- [ ] **Open `week-06/Lab/DeskLog.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  foreach (ILogEntry entry in _log)
  ```

  Highlight the loop, and leave it highlighted
- [ ] 🎯 **Ask, and wait for an answer:** *"I'm about to add a third kind of thing to the log. What do I have to change in this loop?"*

- [ ] **Make a new file in `week-06/Lab`.** Right-click the `Lab` folder in the Explorer → *New File…* → name it `TowerCheck.cs`. Paste this into it

  ```csharp
  // The lights on top of the tower, so planes can see it. Somebody looks
  // out of the window once a night and writes down whether they are on.
  public class TowerCheck : ILogEntry
  {
      public string Time { get; }
      public bool LightsOn { get; }

      public string Kind => "TOWER";

      public TowerCheck(string time, bool lightsOn)
      {
          Time = time;
          LightsOn = lightsOn;
      }

      public string Line()
      {
          return LightsOn ? "tower lights are on" : "TOWER LIGHTS ARE OUT";
      }
  }
  ```

- [ ] 📖 **Highlight `: ILogEntry`:** *"It makes the same promise."* **Then `Time`, `Kind` and `Line`:** *"And here are the three things it promised. If the lights are out, the line is in capitals, so nobody misses it."*

- [ ] **Back to `DeskLog.cs`. Search for this line — one hit:**

  ```text
  _log.Add(new PhoneCall("00:40"
  ```

  **Replace that line with these two.** The first one is new

  ```csharp
          _log.Add(new TowerCheck("00:05", true));
          _log.Add(new PhoneCall("00:40", "Dorothy"));
  ```

- [ ] 📖 *"Somebody checked the lights at five after midnight, so it goes in first."*

- [ ] **Run the desk: a DJ name, then `l`, then `q`**

  ```bash
  dotnet run --project week-06/Lab
  ```

  ```
    00:05  TOWER  tower lights are on
    00:40  CALL   Dorothy called the desk
    01:00  METER  transmitter at 4950 watts
    01:25  CALL   Teodoro called the desk
  ```

- [ ] 🎯 **Highlight the loop again:** *"What did I change in this loop? Nothing. I wrote a new class and I added one to the list. The loop printed it, and the loop has never heard of a tower check."*
- [ ] 📖 **Say why that matters:** *"With two lists, a third kind of thing meant a third list and a third loop. With an interface, it means one new class."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 6: a third kind of entry"
  ```

- [ ] **Push it to the starters repo — one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-06/Lab/TowerCheck.cs week-06/Lab/DeskLog.cs ../dotnet-db-starters/demo/week-06/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 6 demo: a third kind of entry" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

---

## Lab D · Tasks 3 and 4 — 33 minutes

- [ ] **Lids up. The lab README, at *Task 3 in full*.** Part 1 copies your files in, and Part 2 is theirs to write
- [ ] 📖 *"Two new kinds of things for the hour. Task 3 is the station ident. That's when the station says its own name on the air. Task 4 is an ad. In both of them, you make the promise, build, and let the errors tell you what's missing. Stop at the stop note after Task 4's commit."*
- [ ] 🎯 **Circulating at Task 3:** if somebody writes all the members before the first build, ask them to build now and read the errors out loud
- [ ] 🎯 **Circulating at Task 4:** ask *"what happens when there are zero runs left and the ad plays again?"* The count has to stay at zero
- [ ] ⚠️ **The commonest build error is `CS1503`.** They turned the line on in `Program.cs` before the class made the promise

---

## ☕ Break — 10 minutes

---

## 5 · What an interface is not *(slides 3–4)*

**No code in this segment. Two slides.**

- [ ] 🎞️ **GO TO SLIDE 3** — *A promise is not a parent* · *"PhoneCall colon ILogEntry does not say what a phone call is. It says what a phone call can do. It can tell you its time, its kind and its line."*
- [ ] 📖 **Then the limit:** *"There's another thing you can write after that colon, and that's the name of a class. That class is called a parent, and your class gets all of its code. In C#, a class can have only one parent. It can have as many interfaces as you like."*
- [ ] 🎯 **How to decide, said slowly:** *"Say you have two classes, and you wonder if they belong in the same list. Don't ask what they are. Ask what the program needs them to do. If the answer is the same for both, that's your interface."*
- [ ] 📖 **Tie it to their homework:** *"In your project, the registry and your records are going in the same list. A registry is not a kind of record. But both of them can write a line, and that's all the list needs."*

- [ ] 🎯 **Ask for hands, and wait:** *"Who has written a class that inherited from another class?"*
- [ ] 🎞️ **GO TO SLIDE 4** — *Four words people use* · *"You'll hear these four words in job interviews. You have already done three of them."*
- [ ] 📖 **Encapsulation:** *"Encapsulation means a class protects its own data. A caller's count has a private set, so nothing outside the class can change it."*
- [ ] 📖 **Abstraction:** *"Abstraction means the code only knows what it needs to know. The log's loop knows three things about an entry, and nothing else."*
- [ ] 📖 **Polymorphism:** *"Polymorphism means one line of code does the right thing for several classes. The loop calls Line, and three classes each give their own answer."*
- [ ] 📖 **Inheritance:** *"Inheritance means a class has a parent and gets its code. We haven't needed that in this course. Interfaces have been enough."*
- [ ] 💡 **If somebody asks which one to use, thirty seconds and no editor:** *"Start with an interface. Use a parent when several classes really do share the same code."*

---

## 6 · When one kind is different *(slide 5)*

- [ ] **Run the desk: a DJ name, then `l`, then `q`. Read the line under the log**

  ```bash
  dotnet run --project week-06/Lab
  ```

  ```
    03:00  METER  transmitter at 4900 watts
    03:30  CALL   Dorothy called the desk
  Transmitter: 0 watts at the last reading.
  ```

- [ ] 📖 *"The last reading was at 3 o'clock, and it was 4900 watts. The line under the log says zero."*

- [ ] **Open `week-06/Lab/DeskLog.cs`. Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  return 0;
  ```

  Highlight the method it is in, `LastWatts`, and leave it highlighted
- [ ] 📖 **Before you change it:** *"LastWatts tells the DJ how much power the transmitter had, the last time somebody looked. Right now it says zero every time. I want it to go through the log and keep the number from the last meter reading."*
- [ ] **Replace the `return 0;` line with this**

  ```csharp
          int watts = 0;

          foreach (ILogEntry entry in _log)
          {
              watts = entry.Watts;
          }

          return watts;
  ```

- [ ] 📖 *"Go through every entry. Keep its watts. After the loop, the last one is the one I kept."*

- [ ] **Build it**

  ```bash
  dotnet build week-06/Lab
  ```

  ```
  week-06/Lab/DeskLog.cs(61,27): error CS1061: 'ILogEntry' does not contain a definition for 'Watts'
  ```

- [ ] 🎯 **Ask, and wait:** *"Why can't I ask an entry for its watts?"*
- [ ] 📖 **Then the answer:** *"Watts isn't in the interface. A phone call has no watts, and neither does a tower check. Only a meter reading does. So I have to ask first: is this entry a meter reading?"*

- [ ] **Search for this line with <kbd>⌘F</kbd> / <kbd>Ctrl+F</kbd> — one hit:**

  ```text
  watts = entry.Watts;
  ```

  **Replace that line with this**

  ```csharp
              if (entry is MeterReading reading)
              {
                  watts = reading.Watts;
              }
  ```

- [ ] 📖 **Highlight `entry is MeterReading reading`:** *"This asks whether the entry is a meter reading. If it is, I get it under a new name, reading. C# knows that reading is a MeterReading, so I can ask for its watts. If it isn't, the if is false and the loop goes on."*

- [ ] **Run the desk: a DJ name, then `l`. Then `m` and `4800`. Then `l` again, then `q`**

  ```bash
  dotnet run --project week-06/Lab
  ```

  The first time you press `l`:

  ```
  Transmitter: 4900 watts at the last reading.
  ```

  The second time:

  ```
    04:01  METER  transmitter at 4800 watts
  Transmitter: 4800 watts at the last reading.
  ```

- [ ] 📖 **After the first `l`:** *"4900. That's the 3 o'clock reading."* **After the second:** *"I read the meter again and it said 4800. Now that's the last reading."*

- [ ] 🎞️ **GO TO SLIDE 5** — *When one kind is different* · *"Most of the time, the loop treats every entry the same way. When you need something only one kind has, ask with the word is."*
- [ ] 📖 **And when not to:** *"If you write is for every class you have, stop. That means the interface is missing something. Add it there, and let each class answer."*

- [ ] **Commit it.** Silent

  ```bash
  git add . && git commit -m "week 6: the last reading on the meter"
  ```

- [ ] **Push it to the starters repo — one block, as in §3.** Silent. `main -> main` at the end means it reached GitHub

  ```bash
  cp week-06/Lab/DeskLog.cs ../dotnet-db-starters/demo/week-06/ && git -C ../dotnet-db-starters add demo && git -C ../dotnet-db-starters commit -m "week 6 demo: the last reading on the meter" && git -C ../dotnet-db-starters pull --rebase && git -C ../dotnet-db-starters push
  ```

- [ ] 🎯 **Define done on their machine:** *"You're done when `dotnet test week-06/Lab.Checks` says five out of five. And when you press a at your desk, six things go on the air in a row."*

---

## Lab E · Task 5, then try to break it — 45 minutes

- [ ] **Lids up. The lab README, at *Task 5 in full*.** Part 1 copies your file in, and Parts 2 and 3 are theirs to write
- [ ] 📖 *"Task 5 is in Hour.cs. The hour adds up how long it is, and then it puts everything on the air. Each one is a loop, and neither loop says the word Song. Then spend a few minutes trying to break your own desk. The list of things to try is under Task 5."*
- [ ] 📖 **For anyone who's finished:** *"If your lab is done, open this week's homework and start it now, while I'm here. Do Part 1 before you leave. Part 1 is where the questions usually come up."*
- [ ] 🎯 **Circulating:** the bug to look for is an ad that says `3 left` after it aired. They read `Cue` before they called `Play()`
- [ ] ⚠️ **Stop when the timing table says to, wherever the room is.** Whatever is left finishes at home

---

## 7 · Wrap *(slide 6)*

- [ ] 🎞️ **GO TO SLIDE 6** — *Tonight, in one picture* · *"A class says what a thing is. An interface says what a thing can answer. A list of an interface holds every class that made the promise. And when you need the one that's different, you ask with is."*
- [ ] 🎯 **The forward line:** *"Every night you run checks that somebody else wrote. Next week, you write your own."*
- [ ] 📖 **Say what goes away:** *"The log and the meter were for tonight only. Next week's desk doesn't have them. Everything you wrote tonight is still there."*
- [ ] **Homework: one URL in Canvas, your project repo**
- [ ] 📖 **Say what the homework is** — *"Your project prints a list, and every line is one of your records. This week the list gets a heading, and your registry writes it. You write the interface, and both classes make the promise."*
- [ ] ⚠️ **Say the branch line out loud** — *"Your homework goes on a branch, and nothing goes straight to main."*
- [ ] ⚠️ **Say the checks line out loud** — *"Part 1 copies this week's checks into your project. If you skip it, last week's checks say five out of five, and you haven't done anything yet."*
