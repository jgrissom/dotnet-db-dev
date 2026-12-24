# Week 4 — Lecture Notes

## Who is allowed to change this?

You've been writing classes for a while. This week isn't about what a class is. It's about one question to ask for every fact in one: **who is allowed to change this?**

Until now the answer has been *anybody*, because your classes have had `public` fields. These notes show what that costs, and the four other ways to write it.

---

## What a public field costs

Here is a class for one person on the phone at KDXR:

```csharp
// week-04/Lab/Caller.cs — the first version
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

It compiles, and it works. Dorothy asked for *something with strings*, and the desk shows it.

Then Dorothy rings back with a new request. This is inside `RingBack()` in `Program.cs`, and `caller` is Dorothy:

```csharp
Console.Write("  What do they want now: ");
string request = Console.ReadLine() ?? "";

caller.Request = request;
```

The DJ presses <kbd>Enter</kbd> too early, so `request` is `""`:

```
│ Bex     │ that one again │
│ Dorothy │                │
```

Dorothy's request is gone. Nothing crashed, and nothing warned anybody.

**That is what a public field costs.** Any line in the program can write any value into it. You want to say *a request can't be blank*, and a field has nowhere to put that rule.

---

## A property is a field with a doorman

A property looks like a field to the rest of the program. Inside, it's two small pieces of code: a `get` that runs when somebody reads it, and a `set` that runs when somebody writes to it. The `set` is where the rule goes.

This is inside `Caller`, in place of `public string Request;`:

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

Line by line:

- **`private string _request`** is where the text is really stored. It's called the **backing field**. `private` means only the code inside this class can use it. The underscore is a habit C# programmers have, so that a reader can see it's the private one. C# doesn't require it.
- **`get`** hands back what's stored.
- **`set`** runs every time somebody writes to `Request`.
- **`value`** is whatever they tried to write. You don't declare it. Inside a `set`, C# gives it to you.
- **The `if`** is the rule. A blank doesn't get stored, so the old request stays.

**The line that writes to it didn't change.** `caller.Request = request;` looks the same as when `Request` was a field, and now it runs your code. That's also true of the constructor: `Request = request;` goes through the `set`, so your rule covers new callers too.

Now the same early <kbd>Enter</kbd> does nothing:

```
│ Dorothy │ the slow one   │
```

> [!WARNING]
> **The `set` has to write to the private field, never to the property itself.** `set { Request = value; }` calls the same `set` again, which calls it again, until the program stops with a *Stack overflow*. It's the most common mistake with properties.

> [!NOTE]
> **Turning a value away isn't the same as crashing.** This `set` quietly keeps the old value. Sometimes a crash is the better answer, and week 13 is about how to choose.

### The short form, for when there's no rule

Many facts don't need a rule. For those there's a one-line version, called an **auto-property**:

```csharp
public string Condition { get; set; } = "unknown";
```

C# makes the private field for you. The `= "unknown"` at the end is optional, and it's the starting value.

**Why not just use a field, then?** Because one day you may need a rule. With a property you add it in one place, and no other line in the program changes. That's why C# programmers use properties for anything `public`, with or without a rule.

---

## `private set` — the one to slow down on

Some facts change, and only the class itself should change them. How many times has Dorothy rung tonight? The number has to go up. It should only go up when she really calls.

Both of these go inside `Caller`:

```csharp
public int CallsTonight { get; private set; }

public void Calls()
{
    CallsTonight++;
}
```

**Everybody can read `CallsTonight`. Only code inside the class can write it.** So the rest of the program can't change the number. It can only call `Calls()`, which adds one.

Try to write it from `Program.cs`, and the program doesn't build:

```
error CS0272: The property or indexer 'Caller.CallsTonight' cannot be used in this context because the set accessor is inaccessible
```

In the lab, `PlaysTonight` and `Play()` on a song are the same pair.

**Always write both halves.** A `private set` with no method to move it stays at its starting value forever.

### And when it should never change at all

Some facts are settled when the object is made. This goes inside `Caller`, in place of `public string Name;`:

```csharp
public string Name { get; }
```

There is no `set`. The constructor can fill it in once, and after that nothing can write to it. A line that tries doesn't build:

```
error CS0200: Property or indexer 'Caller.Name' cannot be assigned to -- it is read only
```

### Which one do I write?

| Who is allowed to change it? | Write |
|---|---|
| anybody, to any value | `{ get; set; }` |
| anybody, but not to a bad value | a private field, and a `set` with an `if` |
| nobody, once it's made | `{ get; }` |
| only this class | `{ get; private set; }`, and a method that changes it |

---

## A property that isn't stored anywhere

A property doesn't need a field behind it. This one goes inside `Song`, next to `Seconds`:

```csharp
public string Length => $"{Seconds / 60}:{Seconds % 60:00}";
```

It's worked out again every time somebody asks. A song of 227 seconds has a length of `3:47`.

- `Seconds / 60` is a whole number divided by a whole number, so C# drops the remainder. That gives 3.
- `Seconds % 60` is the remainder, 47.
- `:00` makes it two digits, so 187 seconds is `3:07` and not `3:7`.
- `=>` is a shorter way to write `get { return ...; }`. There's no `set`, because there's nothing to store.

**Why not store it?** Then there would be two facts that have to match, `Seconds` and `Length`. Every line that changes one would have to remember the other.

---

## The class that holds the collection

A list has the same problem as a field. If it's `public`, any line in the program can change it.

In class, the switchboard's list started out public. To show the newest call first, the desk turned the list around before drawing it. That turned the *real* list around, so the callers changed places every time the desk drew them.

Here is the version that holds. This is the whole file:

```csharp
// week-04/Lab/Switchboard.cs
public class Switchboard
{
    private readonly List<Caller> _callers = new List<Caller>();

    public void Add(Caller caller)
    {
        _callers.Add(caller);
    }

    public int Count => _callers.Count;

    public List<Caller> All()
    {
        return new List<Caller>(_callers);
    }
}
```

- **The list is `private`.** Only `Add`, `Count` and `All` can touch it.
- **`Count` asks the list.** Don't keep a separate number next to a list. Then two things have to match, and one day they won't.
- **`All()` hands out a copy.** `new List<Caller>(_callers)` makes a new list with the same callers in it. Whoever gets it can reorder it or empty it, and the real one stays the same.

> [!WARNING]
> **`return _callers;` compiles, it runs, and it undoes the `private`.** It hands the real list to whoever asked. In this week's work it's the easiest line to get wrong.

> [!NOTE]
> **`readonly` doesn't mean the list can't change.** It means the variable always holds this same list. You can still add to it.

You make one of these with `new Switchboard()`, and it has its own list inside it.

---

## Your project starts this week

From here on the homework is **your own program, on a topic you choose**, and every week adds to that same program: finding things (5), interfaces (6), tests (7), a save file (8), questions (9), a database (10), changing and removing (11), a second related table (12), and what happens when things go wrong (13). You present it in week 16.

### Picking a topic

Pick something you'd like to look at a list of. The odd topics are more fun to build and more fun to present, and nobody else will have yours.

> [!IMPORTANT]
> **It has to pass one test, and that matters in week 12.** Finish this sentence: *"Each one of my ___ has many ___."* In week 12 the second blank becomes a second table.
>
> | Your topic | The second thing, in week 12 |
> |---|---|
> | Lighthouses | a **visit** — when you went, what the light was doing |
> | Every claw machine you have lost money to | an **attempt** — the date, what you were going for, how much you fed it |
> | Albums | a **track** |
> | Trails | a **hike** — the date, the weather, how long it took |
>
> If you can't fill in the second blank, pick a different topic now.

### The one class whose shape isn't up to you

Your project is yours: what it's about, what your records are called, what it prints. **One class is fixed**, because it's how the checks find your code:

```csharp
// Project/Registry.cs
public class Registry
{
    private readonly List<Lighthouse> _items = new List<Lighthouse>();

    public static string Topic => "Lighthouses of the Outer Banks";

    public Lighthouse NewItem(string name) => new Lighthouse(name);

    public void Add(Lighthouse item) { _items.Add(item); }

    public int Count => _items.Count;

    public List<Lighthouse> All() { return new List<Lighthouse>(_items); }
}
```

It's the switchboard again, with two more members. `Lighthouse` is an example. Yours is whatever your topic is made of. **The class `Registry` and its five members, `Topic`, `NewItem`, `Add`, `Count` and `All`, have to be spelled exactly this way.**

**Why is there a `NewItem`?** The checks have never seen your code. They know the name `Registry`, and they call `NewItem` to get one of your records. That's how they find out what your record is called and what's in it.

⚠️ **`NewItem` takes one `string` and nothing else**, however many facts your record has. A name is all the checks know. If your constructor needs more than a name, give the extra ones a default.

### And here is the record it hands back

This is a whole record, with each kind of property from this week in it:

```csharp
// Project/Lighthouse.cs
public class Lighthouse
{
    // Anybody can change it, but not to a blank.
    private string _name = "(unnamed)";
    public string Name
    {
        get { return _name; }
        set { if (!string.IsNullOrWhiteSpace(value)) { _name = value.Trim(); } }
    }

    // Anybody can change it, to anything.
    public string Condition { get; set; } = "unknown";

    // Anybody can change it, but only to a height that makes sense. 0 means nobody measured it.
    private int _heightFeet;
    public int HeightFeet
    {
        get { return _heightFeet; }
        set { if (value > 0) { _heightFeet = value; } }
    }

    // Only this class can change it, and only Visit does.
    public int Visits { get; private set; }

    public void Visit()
    {
        Visits++;
    }

    public Lighthouse(string name, string condition = "unknown", int heightFeet = 0)
    {
        Name = name;
        Condition = condition;
        HeightFeet = heightFeet;
    }
}
```

| Member | Written as | Because |
|---|---|---|
| `Name`, `HeightFeet` | a private field, and a `set` with an `if` | some values are wrong |
| `Condition` | [the short form](#the-short-form-for-when-theres-no-rule) | any text is fine |
| `Visits` | [`{ get; private set; }`](#private-set--the-one-to-slow-down-on) | it should only go up when somebody visits |

⚠️ **Be careful with `{ get; }` in your record.** [Nothing can change it after the constructor](#and-when-it-should-never-change-at-all), and `NewItem` gives the constructor only a name. Use `{ get; }` for the height, and every lighthouse `NewItem` makes is 0 feet tall for good.

---

## Branch, pull request, merge

Until now you've committed straight to `main`. From this week, `main` is the version that works, and new work happens on a **branch**: a separate line of commits. When the work is finished, a **pull request** asks for the branch to go into `main`. You read what changed, and then you **merge** it. Teams work this way everywhere.

**1. Make a branch.** The name says what the work is:

```bash
git checkout -b the-registry
```

**2. Do the work, and commit as you go.** The commits go on the branch.

**3. Push the branch:**

```bash
git push -u origin the-registry
```

**4. On GitHub, click `Compare & pull request`.** Give it a title that says what changed.

**5. Read the diff.** Scroll down to the changed files. Green lines were added, and red lines were taken away. When you work alone, this is the only time anybody checks your work before it goes in.

**6. Click `Create pull request`, then `Merge pull request`, then `Confirm merge`.**

**7. Get the merge onto your own computer:**

```bash
git checkout main
```

```bash
git pull
```

**After the `checkout` and before the `pull`, your new files are missing.** The merge happened on GitHub, and your `main` is still the old one. The `pull` brings them back.

> [!WARNING]
> **Use "Merge pull request", not "Squash and merge" or "Rebase and merge".** You may meet the other two at a job. In this course, only the plain merge leaves a **merge commit**, and that's what the grader looks for.

---

## 🔧 Troubleshooting

| What you see | What it means |
|---|---|
| `CS0272: ... cannot be used in this context because the set accessor is inaccessible` | A line outside the class is writing to a `private set` property. Call the method that changes it: `Calls()`, `Play()`, `Visit()`. |
| `CS0200: Property or indexer '...' cannot be assigned to -- it is read only` | The property has a `get` and no `set`. Either it should never change, and the line is wrong, or it needs a `set`. |
| The program stops with `Stack overflow` | A `set` is writing to its own property: `set { Request = value; }`. It has to write to the private field: `_request = value;`. |
| `CS0103: The name '_request' does not exist in the current context` | The private field is missing, or it's spelled differently. |
| `CS0102: The type '...' already contains a definition for '...'` | The old field is still there next to the new property. Delete the field. |
| `CS1061: '...' does not contain a definition for '...'` | The list is private now, and some line outside the class still uses it. Use `All()` or `Count`. |
| A value you set doesn't stay | Your `set` turned it away. Check the rule: `value >= 1` turns away 0 as well as the negative numbers. |
| `CS1717: Assignment made to same variable` | `Name = Name;` in a constructor, where you wanted `Name = name;`. Capital letters matter. |
| The order changes, or the list is empty, and nobody meant to change it | `All()` hands out the real list. Return a copy. |
| `dotnet test Project.Checks` can't find `Project` | The program has to be called `Project`, and it has to be next to `Project.Checks` at the top of your project repo. |
| `git push` says `src refspec ... does not match any` | That branch isn't there, or nothing has been committed on it. `git branch` lists the ones you have. |
| GitHub has no `Compare & pull request` button | Click *Pull requests*, then *New pull request*, and choose your branch. If it isn't in the list, it hasn't been pushed. |
