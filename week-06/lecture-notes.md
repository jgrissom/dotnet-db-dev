# Week 6 — Lecture Notes

These notes explain the *why* behind the lab and the homework. The examples come from three places: the desk's **log** (your instructor's demo), the **hour** (your lab), and a **claw machine registry** (a project like yours).

## One list holds one type, and that is the problem

A list has one type in its angle brackets, and that's the only type it holds. A `List<Song>` holds songs.

This week you need a list that holds several kinds of things:

- **The desk's log.** People call, and the DJ reads the power meter. Those are two classes, `PhoneCall` and `MeterReading`.
- **An hour of radio.** It has songs in it, and also a station ident, an ad and a weather report.
- **Your project's listing.** Every line on it is one of your records. A heading isn't a record, so there's no way to put one on the list.

The first idea most people have is a second list, with a second loop to print it. It builds and it runs. Here is the log printed that way:

```
  00:40  CALL   Dorothy called the desk
  01:25  CALL   Teodoro called the desk
  02:05  CALL   Dorothy called the desk
  02:50  CALL   Bex called the desk
  03:30  CALL   Dorothy called the desk
  01:00  METER  transmitter at 4950 watts
  03:00  METER  transmitter at 4900 watts
```

The times go from 3:30 back to 1:00. The second loop can't start until the first one has finished. **Sorting doesn't fix it**, because the calls are in one list and the readings are in another.

It also gets worse as the program grows. A third kind of thing would need a third list and a third loop.

---

## `object` holds anything and promises nothing

Every type in C# is an `object`. So a `List<object>` holds everything:

```csharp
// inside the DeskLog class
private readonly List<object> _log = new List<object>();
```

You can add a `PhoneCall` and then a `MeterReading`, and they stay in the order you added them. Then you try to print them:

```csharp
// inside DeskLog's Lines() method
foreach (object entry in _log)
{
    lines.Add($"{entry}");
}
```

```
  PhoneCall
  MeterReading
  PhoneCall
```

There are no errors and no warnings. The order is right, and nothing else is.

You told the list that these things are objects, so being an object is all the loop knows about them. It can't ask for `entry.Time`, because not every object has a `Time`. The call is still a call, with a time and a name in it. The loop has no way to ask.

> [!NOTE]
> **Why does it print the class name?** When you print an object, C# calls its `ToString()` method. Every object has one. Unless the class writes its own, it hands back the name of the class.

---

## An interface is a promise

The list needs a type that says **what a thing has to be able to answer**. That's an interface:

```csharp
// ILogEntry.cs — the whole file
public interface ILogEntry
{
    string Time { get; }
    string Kind { get; }
    string Line();
}
```

Read it like this: *anything that can tell me its time, its kind and its line can go in the log.*

Four things about how it's written:

- **The word is `interface`, not `class`.**
- **There's no code in it.** `string Line();` ends in a semicolon where a class would have braces. `string Time { get; }` means the class needs a `Time` that can be read.
- **You never make one.** `new ILogEntry()` doesn't build. You make a `PhoneCall`, and a `PhoneCall` can go anywhere an `ILogEntry` is wanted.
- **The `I` at the front is a habit C# programmers have.** The compiler doesn't need it. It tells you what the thing is from its name.

---

## Keeping a promise

A class makes the promise with a colon after its name:

```csharp
// PhoneCall.cs — the first line of the class
public class PhoneCall : ILogEntry
```

**Build it now, before you write anything else:**

```
error CS0535: 'PhoneCall' does not implement interface member 'ILogEntry.Kind'
error CS0535: 'PhoneCall' does not implement interface member 'ILogEntry.Line()'
```

The interface asks for three things, and the compiler lists two. **`Time` isn't there because `PhoneCall` already had one.** The errors are a to-do list of what's left.

Then write what's missing, inside the class:

```csharp
// inside the PhoneCall class
public string Kind => "CALL";

public string Line()
{
    return $"{Who} called the desk";
}
```

**The arrow, `=>`, means *hand back what's on the right*.** It's a short way to write a property that only has a `get`. These two do the same thing:

```csharp
// the short way
public string Kind => "CALL";

// the long way
public string Kind
{
    get { return "CALL"; }
}
```

Nothing else in `PhoneCall` changes. You only add to it.

### A promise you already keep

Sometimes the class already has the answer under a different name. Then the new member points at it:

```csharp
// inside the StationId class
public string Cue => Words;
```

`Words` is what the station ident says. `Cue` is what the DJ reads off the screen. It's the same text, so one line is enough.

And sometimes the class has the answer under the right name already. `IScheduleItem` in the lab asks for four things. `Song` has had two of them for weeks: `Seconds`, and a `Play()` that takes nothing and returns nothing. You only write the other two.

---

## One list, one loop

Put the interface in the angle brackets, and one loop prints everything:

```csharp
// inside the DeskLog class
private readonly List<ILogEntry> _log = new List<ILogEntry>();
```

```csharp
// inside DeskLog's Lines() method
foreach (ILogEntry entry in _log)
{
    lines.Add($"{entry.Time}  {entry.Kind,-5}  {entry.Line()}");
}
```

```
  00:40  CALL   Dorothy called the desk
  01:00  METER  transmitter at 4950 watts
  01:25  CALL   Teodoro called the desk
```

The loop never says `PhoneCall` or `MeterReading`. It asks every entry for the same three things, and each class gives its own answer. The word for that is **polymorphism**: one line of code, `entry.Line()`, does the right thing for several classes.

*(`{entry.Kind,-5}` pads the word to five characters, so the next column lines up.)*

### A class that holds a list of a promise

`Hour` in the lab is the same shape as your `Registry`: a private list, `Add`, `Count`, and an `All()` that hands back a copy. The type in the angle brackets is an interface:

```csharp
// inside the Hour class
private readonly List<IScheduleItem> _items = new List<IScheduleItem>();

public void Add(IScheduleItem item)
{
    _items.Add(item);
}
```

`Add` takes a song, an ident, an ad or a weather report, because each of those classes made the promise.

**Adding something up works the way it always has.** Here is a loop that counts how many letters the DJ has to read, across everything in the hour:

```csharp
// inside the Hour class
public int LettersToRead
{
    get
    {
        int total = 0;

        foreach (IScheduleItem item in _items)
        {
            total += item.Cue.Length;
        }

        return total;
    }
}
```

`=> 0` has room for one answer and no room for a loop. When a property needs a loop, it's written with `get { ... }`, like this one.

### Making a list to hand back

When a loop builds a list, make the list **before** the loop:

```csharp
// inside the Hour class
public List<string> Cues()
{
    List<string> cues = new List<string>();

    foreach (IScheduleItem item in _items)
    {
        cues.Add(item.Cue);
    }

    return cues;
}
```

There are three steps, always in this order. Make the list, fill it in the loop, and hand it back after the loop.

---

## A promise is not a parent

`PhoneCall : ILogEntry` doesn't say *a phone call is a kind of log entry*. It says *a phone call can tell you its time, its kind and its line*. That's all it says.

Your project shows why the difference matters. This week your `Registry` and your record both make the same promise:

```csharp
// Registry.cs — the first line of the class
public class Registry : IListed
```

A registry is not a kind of claw machine. The registry **holds** the machines. They go on the same listing anyway, because the listing only asks two questions, and both classes can answer them.

> [!IMPORTANT]
> **When you wonder whether two classes belong in the same list, don't ask what they are. Ask what the program needs them to do.** If the answer is the same for both, that's your interface.

### One parent, as many promises as you like

There is a way to say *is a kind of* in C#. You put the name of a **class** after the colon, and that class becomes the parent. Your class gets all of the parent's code. That's called **inheritance**.

- A class can have **one** parent at most.
- A class can make **as many promises** as you like. Put a comma between them.

This course doesn't use inheritance, because interfaces have been enough. Start with an interface. Use a parent when several classes really do share the same code.

**Four words people use about code like this**, and you've done three of them:

| Word | What it means | Where you've done it |
|---|---|---|
| **Encapsulation** | A class protects its own data | `private set` on a caller's count |
| **Abstraction** | Code knows only what it needs to know | The log's loop knows three things about an entry |
| **Polymorphism** | One line of code does the right thing for several classes | `entry.Line()` |
| **Inheritance** | A class has a parent, and gets its code | Nowhere in this course |

---

## A new kind costs one class

The station's tower has lights on it, and somebody checks them once a night. To put that in the log, you write one class:

```csharp
// TowerCheck.cs — the whole file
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

Add one to the list, and the log prints it. **The loop doesn't change.** With two lists, a third kind of thing meant a third list and a third loop. With an interface, it means one new class.

### The same method, four different jobs

Four classes in the lab have a method called `Play()`. Each one does something different:

| Class | What its `Play()` does |
|---|---|
| `Song` | adds one to `PlaysTonight` |
| `StationId` | adds one to a count of its own |
| `Ad` | takes one **off** `Remaining`, and stops at zero |
| `WeatherBed` | sets `Aired` to `true` |

The loop calls `item.Play()` and doesn't know which of the four it's calling. The interface says the method has to be there. It doesn't say what the method has to do.

---

## When one kind is different

Sometimes you need something that only one kind has. The desk shows the transmitter's last reading, and only a `MeterReading` has `Watts`. Asking every entry for it doesn't build:

```
error CS1061: 'ILogEntry' does not contain a definition for 'Watts'
```

So ask first, with the word `is`:

```csharp
// inside the DeskLog class
public int LastWatts()
{
    int watts = 0;

    foreach (ILogEntry entry in _log)
    {
        if (entry is MeterReading reading)
        {
            watts = reading.Watts;
        }
    }

    return watts;
}
```

`entry is MeterReading reading` does two things. It asks whether this entry is a meter reading. If it is, you get the same object under a new name, `reading`, and C# knows that `reading` is a `MeterReading`. If it isn't, the `if` is false and the loop goes on.

> [!TIP]
> **One `is` is fine. If you write one for every class you have, stop.** It means the interface is missing something. Add it to the interface, and let each class give its own answer.

---

## Everything the registry has to show

Your project's listing gets a heading this week. The registry knows what goes in it, so the registry writes it:

```csharp
// inside the Registry class
public string Kind => "REGISTRY";

public string Line()
{
    return $"{Topic} - {Count} on file";
}
```

And one method hands back everything on the listing:

```csharp
// inside the Registry class
public List<IListed> Everything()
{
    List<IListed> listing = new List<IListed>();

    listing.Add(this);

    foreach (ClawMachine item in _items)
    {
        listing.Add(item);
    }

    return listing;
}
```

`ClawMachine` is the example. Yours is your record's name.

**`this` is the object the method is running on.** Here that's the registry itself. You saw the word in the debugger's **Variables** pane, where it was the object being built.

Then one loop prints the listing. It never names either class:

```csharp
// Program.cs
foreach (IListed row in registry.Everything())
{
    Console.WriteLine($"{row.Kind,-14}{row.Line()}");
}
```

```
REGISTRY      Every claw machine I have lost money to - 3 on file
CLAW MACHINE  Bowling alley - 0 visits
CLAW MACHINE  Rest stop - 1 visits
CLAW MACHINE  Pizza place - 0 visits
```

---

## 🔧 Troubleshooting

| What you see | What it means |
|---|---|
| `CS0535: '...' does not implement interface member '...'` | You made the promise with a colon, and this member isn't written yet. There's one error for each one that's missing. [Use it as a to-do list](#keeping-a-promise). |
| `CS0246: The type or namespace name 'IListed' could not be found` | The file isn't there, or the name is spelled differently from the one you used. |
| `CS0525: Interfaces cannot contain instance fields` | You wrote `string Kind;` in the interface. It's `string Kind { get; }`. |
| `CS0501: '...' must declare a body because it is not marked abstract, extern, or partial` | A method **in your class** ends in a semicolon. That's how it looks in the interface. In the class it needs braces and code. |
| `CS0144: Cannot create an instance of the abstract type or interface` | You wrote `new IListed()`. Make one of your classes instead. |
| `CS1503: ... cannot convert from 'Ad' to 'IScheduleItem'` | That class hasn't made the promise. Put `: IScheduleItem` after its name, and build again. |
| `CS1061: 'ILogEntry' does not contain a definition for 'Watts'` | The interface doesn't have that member. [Ask with `is` first](#when-one-kind-is-different). |
| `CS0161: ... not all code paths return a value` | There's a way through the method that never reaches a `return`. The `return` is usually inside the loop, and it goes after it. |
| The loop prints class names | The list is a `List<object>`. Put the interface in the angle brackets. |
| Every line on the listing says the same thing | `Line()` hands back fixed text. It should read the properties of the object it's in. |
| A value isn't what you think it is | Set a breakpoint and look. [Week 5's notes have the steps](../week-05/lecture-notes.md#the-debugger-and-what-it-is-actually-for). |
