# Week 3 — Lecture Notes

Your at-home reference for the week. Three tools tonight: **a list**, which holds as many things as you put in it (`List<T>`), **a dictionary**, which finds one thing by its name (`Dictionary<K,V>`), and **your first package**, which draws tables (Spectre.Console).

Then the part the rest of this course builds on: **none of it is still there when the program ends.**

**Reading the code blocks:** each one is either a complete file, or it has a comment on its first line saying which file it goes in. The examples come from the demo, where the desk keeps a log of every record it plays.

---

## The question from last week's reading

You were asked to run your week 2 program three times, take three calls, and answer this: **where are the first two calls while the third one is happening?**

The answer is **nowhere**. They never existed at the same time. Each run of the program built a caller's name, printed a line, and ended — and when it ended, everything it knew went with it. The second run started from nothing, exactly like the first.

Nothing was wrong with what you wrote. Every program you've written so far works that way. Tonight's programs can hold many things at once, and the last section of these notes comes back to what happens when they end.

---

## A fixed size is a decision somebody made

This is an array:

```csharp
// Inside Program.cs:
string[] played = new string[3];
played[0] = "Nightjar";
played[1] = "Slack Water";
played[2] = "Long Way Round";
```

It has room for three titles. **Who chose the 3?** You did, before you knew how many records there would be. When the DJ plays a fourth one:

```csharp
// Inside Program.cs, under the three above:
played[3] = "Paper Boats";
```

```
Unhandled exception. System.IndexOutOfRangeException: Index was outside the bounds of the array.
```

⚠️ **Making it `new string[100]` doesn't fix it.** Now `played.Length` says **100 records** when the DJ has played four. An array knows how many places you gave it. It doesn't know how many you used. And 100 is still a guess, because nobody knows at the start of a shift how many records will go out.

---

## `List<T>` — the collection that grows

```csharp
// Inside Program.cs:
List<string> played = new List<string>();

played.Add("Nightjar");
played.Add("Slack Water");
played.Add("Long Way Round");
played.Add("Paper Boats");        // no crash. The list gets longer.

Console.WriteLine(played.Count);  // 4
```

The parts you'll use:

| | |
|---|---|
| `.Add(item)` | puts one on the **end**. It never replaces anything |
| `.Count` | how many are in the list **right now** |
| `list[0]` | the first one, by position, the same as an array |

And `foreach` goes through a list the same way it goes through an array:

```csharp
// Inside Program.cs, after the list is built:
foreach (string title in played)
{
    Console.WriteLine(title);
}
```

> **You don't keep `Count` yourself. The list does.** Anywhere you were about to write `int callsTaken = 0;` and `callsTaken++`, ask the collection for its `Count`. It can't get the number wrong.

### Build it once, keep it, hand it back

The examples above put a value straight into the list. More often you want to keep something you **just made**. Then it has two jobs: it goes in the list, and it goes back to whoever called the method.

```csharp
// Inside a class that has:  public static List<string> Log = new List<string>();
public static string Record(string? who, string? what)
{
    string name = CallerLine.CallerName(who);   // one method cleans every name
    string entry = $"{name} - {what}";          // built ONCE

    Log.Add(entry);                             // the list keeps that string
    return entry;                               // and the caller gets the same one
}
```

⚠️ **Put the finished line in the list.** `Log.Add(what)` also compiles, and it stores the wrong thing. The list would hold the request with no name on it, and nothing tells you until you print the list.

**Why the variable?** If you write the line out twice, once for the list and once for the `return`, the two can end up different. Build it once, give it a name, and use the name twice.

### What the angle brackets are for

`List<string>` is a list **of strings**. The type in the brackets is what the list is allowed to hold, and it can be a type *you* wrote.

**This is a whole file, `Spin.cs`.** On the radio, playing a record once is called a spin:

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

And this is a list of them:

```csharp
// Inside Program.cs:
List<Spin> played = new List<Spin>();
played.Add(new Spin("Nightjar", "The Lamplighters"));
```

Now each item holds two facts that belong together, and `foreach` gives you the whole object:

```csharp
// Inside Program.cs, after the list is built:
foreach (Spin spin in played)
{
    Console.WriteLine($"{spin.Title} by {spin.Artist}");
}
```

> [!NOTE]
> **Why the constructor?** Without it, the two `public string` fields give you two `CS8618` warnings. The compiler is telling you that a `Spin` could exist with no title in it. The constructor fills both in, which keeps the build at **0 Warnings**. ([Why that matters](../week-02/lecture-notes.md#warnings-are-not-decoration).)

---

## Printing a collection, the hard way first

Here's the music log in two columns, using only `Console.WriteLine`:

```csharp
// Inside Program.cs, after the list is built:
Console.WriteLine("TITLE           ARTIST");
Console.WriteLine("--------------------------------");
foreach (Spin spin in played)
{
    Console.WriteLine($"{spin.Title,-16}{spin.Artist}");
}
```

The `,-16` makes the title take up 16 characters, filling the rest with spaces. The minus sign puts the spaces on the right. It works:

```
TITLE           ARTIST
--------------------------------
Nightjar        The Lamplighters
Slack Water     Marguerite Vance
Long Way Round  The Ferrymen
```

Then somebody types a longer title:

```
Long Way Round (live at the ferry terminal)The Ferrymen
```

The title is longer than 16 characters, so there's no space left and the artist runs into it.

⚠️ **A bigger number doesn't fix it.** You pick the number while you write the code, and people type the titles later. Somebody will always type a longer one. What you want is code that **measures** every title first and then decides how wide the column is. A package does that for you.

---

## Your first NuGet package

```bash
dotnet add week-03/Homework package Spectre.Console --version 0.57.2
```

⚠️ **The project name goes *before* the word `package`** — read it as *"add, to this project, a package."* From the top of your repo a bare `dotnet add package ...` answers `Could not find any project in ...`, because there's no project up there to add it to. Same rule as every command this semester: **name the week.**

**That command changed one file**, your `.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="Spectre.Console" Version="0.57.2" />
</ItemGroup>
```

A package is code that somebody else wrote and shared. Those three lines say your project uses one:

- **The package belongs to the project.** The line is in a file in your repo.
- **`dotnet build` downloads it if it's missing.** That's called a *restore*. Anyone who clones your repo gets the same version without being told to install anything, and that includes me when I grade it.
- **A school computer that gets wiped doesn't matter.** The project file still asks for the package, so the next build downloads it again.

---

## A table that measures

```csharp
// Inside Program.cs — needs `using Spectre.Console;` at the top of the file.
var log = new Table();
log.AddColumn("TITLE");
log.AddColumn("ARTIST");

foreach (Spin spin in played)
{
    log.AddRow(Markup.Escape(spin.Title), Markup.Escape(spin.Artist));
}

AnsiConsole.Write(log);
```

**It's the same `foreach`.** The number 16, the line of dashes and the spaces in the heading are gone. The table measures the text and sizes each column to fit:

```
┌─────────────────────────────────────────────┬──────────────────┐
│ TITLE                                       │ ARTIST           │
├─────────────────────────────────────────────┼──────────────────┤
│ Nightjar                                    │ The Lamplighters │
│ Slack Water                                 │ Marguerite Vance │
│ Long Way Round                              │ The Ferrymen     │
│ Long Way Round (live at the ferry terminal) │ The Ferrymen     │
└─────────────────────────────────────────────┴──────────────────┘
```

Color and borders come from the same object — `.Border(TableBorder.Rounded)`, `.BorderColor(...)`, and colored text like `[#c792ea]Nightjar[/]` inside a cell. **All of that is yours to play with and none of it is graded.** No check in this course looks at what your program prints.

> [!WARNING]
> **Spectre is for OUTPUT. `Console.ReadLine()` is still how you read input.**
>
> `AnsiConsole.Ask<string>(...)` and `AnsiConsole.Prompt(...)` exist and they look tempting. They read the keyboard directly, so the moment your program's input comes from anywhere else — a pipe, a test, **my grader** — they throw:
>
> ```
> System.InvalidOperationException: Failed to read input in non-interactive mode.
> ```
>
> This never happens when you test by hand and always happens when I run it. **Ask with `Console.ReadLine`, draw with `AnsiConsole`**, and the 2 points for "runs without crashing" stay yours.

> [!NOTE]
> **Square brackets are formatting instructions to Spectre**, so text a *user* typed goes through `Markup.Escape(...)` before it reaches a table cell — otherwise somebody asking for `[hold music]` crashes the desk. The lab's `Program.cs` already does this.

---

## `Dictionary<K,V>` — finding things by name

A list finds things by **position**. Often you want to find them by **name**. The station keeps its records on numbered shelves, and the DJ has a title and needs the shelf:

```csharp
// Inside Program.cs:
Dictionary<string, string> shelves = new Dictionary<string, string>();

shelves["Nightjar"] = "shelf 4";
shelves["Slack Water"] = "shelf 2";
shelves["Long Way Round"] = "shelf 4";

Console.WriteLine(shelves["Nightjar"]);   // shelf 4
Console.WriteLine(shelves.Count);         // 3
```

There are two types in the brackets. The first is the **key**, which is what you look things up by. The second is the **value**, which is what you get back. A key is in the dictionary once. Storing something else under `shelves["Nightjar"]` replaces the old value.

### The counting dictionary

The value can also be a number you're counting up. That's a `Dictionary<string, int>`:

```csharp
// Inside a method that just worked out `name`:
if (Regulars.ContainsKey(name))
{
    Regulars[name] = Regulars[name] + 1;
}
else
{
    Regulars[name] = 1;
}
```

The first time somebody calls there's no number to add to, so there are genuinely two cases. **Assigning a key that doesn't exist is fine — that's what creates it.**

### Reading a key that isn't there is a crash

This is the one to remember, because it's the crash you're most likely to meet this week:

```csharp
// Inside Program.cs, with that same `shelves` dictionary:
Console.WriteLine(shelves["Bird in the Rafters"]);
```

```
Unhandled exception. System.Collections.Generic.KeyNotFoundException:
The given key 'Bird in the Rafters' was not present in the dictionary.
```

It does **not** return `null`, and it does **not** return `0`. It crashes. And somebody asking for a name that isn't there is going to happen all the time.

> **Storing under a new key creates it. *Reading* a key that isn't there crashes.** The two look almost the same on the page.

`TryGetValue` asks first:

```csharp
// Inside Program.cs, where `wanted` is a title somebody typed:
if (shelves.TryGetValue(wanted, out string? shelf))
{
    Console.WriteLine(shelf);
}
else
{
    Console.WriteLine("not in the library");
}
```

It returns `true` or `false`, and when it's `true` the value is in `shelf`. It never crashes. **[`int.TryParse`](../week-02/lecture-notes.md#parse-believes-tryparse-asks) does the same thing with numbers.**

The same question gives you "zero for somebody who never called":

```csharp
// Inside your class, wherever Regulars lives:
public static int TimesCalled(string? caller)
{
    string name = CallerLine.CallerName(caller);

    if (Regulars.TryGetValue(name, out int calls))
    {
        return calls;
    }
    return 0;
}
```

*(`ContainsKey` followed by `Regulars[name]` is also correct.)*

> ⚠️ **Clean the name before you look it up**, the same way you clean it before you store it. If the key is `"Dorothy"` and you look up `"  Dorothy  "`, the dictionary doesn't find her, and you get **`0` for somebody who has called all night**. In your homework the method that cleans a name is `Switchboard.CallerName`.

### Walking a dictionary

```csharp
// Inside your class, wherever Regulars lives:
foreach (KeyValuePair<string, int> entry in Regulars)
{
    Console.WriteLine($"{entry.Key} rang {entry.Value} times");
}
```

Each item is a **pair**: `.Key` and `.Value`. Use this when you need to look at every entry. For example, *who called the most*:

```csharp
// Inside your class:
public static string TheRegular()
{
    string best = "nobody yet";
    int most = 0;

    foreach (KeyValuePair<string, int> entry in Regulars)
    {
        if (entry.Value > most)
        {
            most = entry.Value;
            best = entry.Key;
        }
    }

    return best;
}
```

⚠️ **Why does `best` start at `"nobody yet"`?** If the dictionary is empty, the loop never runs, and the method returns whatever `best` was set to at the start.

*(In week 9 this whole loop becomes one line.)*

### List or dictionary?

| | `List<T>` | `Dictionary<K,V>` |
|---|---|---|
| Finds things by | position | **key** |
| Duplicates | kept — three calls from Dorothy are three items | **one entry per key** — Dorothy's third call makes her number bigger |
| Order | the order you added them | not something to rely on |
| Answers | *what happened, and in what order* | *how many / which one, for this name* |

**Most real programs use both.** Tonight's lab does. Your shift ends with three rows in one table and two in the other, because three calls came from two people.

---

## And then it's gone

Run your program. Take four calls. Watch the board fill up. Quit.

Run it again.

```
── the night so far ─────────────────────────────────────
╭───┬────────┬────────╮
│ # │ CALLER │ ON AIR │
╰───┴────────┴────────╯
╭─────┬───────╮
│ WHO │ CALLS │
╰─────┴───────╯
most calls tonight: nobody yet

KDXR - Nobody called. Not one person.
Keep it quiet out there.
```

**Nothing is broken. You did nothing wrong.** Every program you have written in this course does this, and so does every program you wrote last year.

Here is precisely what happened. Your `List` and your `Dictionary` are objects held in your program's memory. **A program's memory exists for exactly as long as the program is running** — start to exit, no longer. When the process ends the operating system takes the memory back, and nothing that was in it was ever recorded anywhere else.

Look at what *did* come back. In the demo, three records were in the music log on every run:

```csharp
// Inside Program.cs:
MusicLog.Play("Nightjar", "The Lamplighters");
```

Those are **lines of code**, and they run again every time the program starts. The record somebody typed at the prompt had no line of code behind it, so nothing put it back.

> **A list or a dictionary keeps things while the program runs. It doesn't save them.**

⚠️ **Nothing in this week fixes it.** You need a way to put your data somewhere that's still there after the program ends:

- **Week 8** gives your list a file, and it's still there the next day.
- **Week 10** puts it in a database, and other computers can see it.

Until then, it's fine to be annoyed by it.

---

## Appendix: troubleshooting

**`System.IndexOutOfRangeException: Index was outside the bounds of the array`** — an array ran out of room. [That's what `List<T>` is for.](#listt--the-collection-that-grows)

**`System.Collections.Generic.KeyNotFoundException: The given key '...' was not present`** — you *read* a dictionary key that isn't there. [`TryGetValue` asks first.](#reading-a-key-that-isnt-there-is-a-crash) Note the message names the exact key it couldn't find.

**`System.InvalidOperationException: Failed to read input in non-interactive mode`** — `AnsiConsole.Ask` or `AnsiConsole.Prompt` used for input. [Spectre draws; `Console.ReadLine` reads.](#a-table-that-measures) This one costs points silently, because it works perfectly when you test by hand.

**`error CS0246: The type or namespace name 'Spectre' could not be found`** — you wrote `using Spectre.Console;` without adding the package. `dotnet add week-03/Homework package Spectre.Console --version 0.57.2`, from your coursework folder (the project name goes before the word `package`), [and it edits your `.csproj`](#your-first-nuget-package). ⚠️ In the homework this zeroes every check at once, because nothing compiles.

**`error NU1101: Unable to find package Spectre.Console`** — no network, or a typo in the name. The package is per-project and restored on build, so this fixes itself once you're online; nothing is permanently broken.

**Your table crashes on something a user typed**, with a markup or `[` complaint — Spectre reads square brackets as instructions. Wrap typed values: `Markup.Escape(theirText)`.

**Your count is always 1** — the `else` branch is running every time, which means `ContainsKey` is never true. Usually the name being counted was spelled differently each time (`"  Dorothy  "` vs `"Dorothy"`); clean it the same way in *both* methods.

**`TheRegular()` says `nobody yet` on a full log** — `most` is being reset inside the loop, or the comparison never updates `best`. Both variables are declared **before** the `foreach`.

**Your checks pass but your program shows nothing** — you're running the checks, not the program. Both, every time: `dotnet test week-03/Lab.Checks` and then `dotnet run --project week-03/Lab`.

**`MSB1003: Specify which project or solution file to use`** — the command is missing its week prefix. From your coursework window it is always `dotnet test week-03/Homework.Checks` — week first, then the project.

**Everything you typed is gone when you run it again** — [that's the week.](#and-then-its-gone) Nothing is broken.
