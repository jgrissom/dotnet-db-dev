# Week 5 — Lecture Notes

## How many are there, and what is on the other end?

Every variable you have written is a **name**. Tonight is about what is on the other end of it — and there are only three answers:

- **an object of its own**
- **an object that something else is holding too**
- **nothing at all**

Your intro course gave you the syntax for all three and never made you look at the difference. Tonight each one puts a wrong number on the desk or stops the program — and only one of the three gets so much as a warning from the compiler.

The code in these notes is the desk's **rotation**, the part your instructor finishes in class. The lab does the same things to the **switchboard**, and the homework does them to your own project.

---

## The word you have been typing to make the error go away

Here are the two members of `Song` that count plays. Both are last week's work:

```csharp
// inside the Song class, in week-05/Lab/Song.cs — unchanged from week 4
public int PlaysTonight { get; private set; }

public void Play()
{
    PlaysTonight++;
}
```

Play two carts, and the rotation table is right:

```
│ Nightjar       │ 3:47   │ 1     │
│ Slack Water    │ 4:12   │ 1     │
│ Long Way Round │ 5:31   │ 0     │
```

Now the desk wants one more number: how many carts went out tonight, all of them together? `Song` already keeps a count, so the line that reads best is this one:

```csharp
// inside Rotation, in week-05/Lab/Rotation.cs — the body of TotalPlays()
return Song.PlaysTonight;
```

And it does not compile:

```
error CS0120: An object reference is required for the non-static field, method, or property 'Song.PlaysTonight'
```

**Many of us have met this error, and fixed it the same way every time.** Put `static` on the thing it is complaining about:

```csharp
// inside Song, replacing the PlaysTonight line above
public static int PlaysTonight { get; private set; }
```

Which produces a second error, on the line in `Program.cs` that draws each row:

```
error CS0176: Member 'Song.PlaysTonight' cannot be accessed with an instance reference; qualify it with a type name instead
```

So you do what *that* one says too — the row reads `Song.PlaysTonight` instead of `song.PlaysTonight` — and it builds. **Zero errors. Zero warnings.**

```
│ Nightjar       │ 3:47   │ 2     │
│ Slack Water    │ 4:12   │ 2     │
│ Long Way Round │ 5:31   │ 2     │
╰────────────────┴────────┴───────╯
2 plays tonight.
```

Nightjar played once. Slack Water played once. Long Way Round has not been on the air.

The bottom line is right — two carts went out tonight. The three rows above it are wrong, and they came out of the same property. The compiler gave two messages and you did exactly what both of them asked.

---

## What `static` actually says

`static` is not a fix, and it is not a way to quiet the compiler down. It says one thing:

> **This member belongs to the class, not to any one object made from it.**
> One copy. Made once. Alive as long as the program runs.

```csharp
public int PlaysTonight { get; private set; }
//  one per song. Three Songs, three counts.

public static int PlaysTonight { get; private set; }
//  one per PROGRAM. Three Songs, one count between them.
```

That is the whole difference, and it is the whole bug. With the word on, `Play()` still runs on one song — but the number it moves is the one every row is reading.

> [!IMPORTANT]
> **`CS0120` is not the compiler recommending `static`. It is the compiler asking *which one did you mean*?**
>
> `Song.PlaysTonight` names the class. There are three songs, and the class does not know which of them you had in mind — so it asks. **Nearly always the answer is to name one.**

### Where the total actually goes

The desk's question was a real one. The total is not a fact about **a** song — it is a fact about the **rotation**. So the rotation works it out, by asking every song for its own count:

```csharp
// inside Rotation, in week-05/Lab/Rotation.cs
public int TotalPlays()
{
    int total = 0;

    foreach (Song song in _songs)
    {
        total += song.PlaysTonight;
    }

    return total;
}
```

`song.PlaysTonight`, with a lower-case `s`, is the answer to the compiler's question: *this* one, the one the loop is on.

The total says `2`, the same as it said with `static` on. That number was never the wrong one. What `static` broke was the three rows that were supposed to be about one cart each.

> [!NOTE]
> That is a whole loop to add up three numbers, and in **week 9** it becomes one line. Write the loop now.

---

## When `static` is right

Two things on your screen are `static`, and both are correct.

**`Broadcast`, which the desk has had since week 1:**

```csharp
// week-05/Lab/Broadcast.cs — the top of the class, unchanged
public static class Broadcast
{
    public static string CallSign()
    {
        return "KDXR";
    }

    // ...the rest of the class...
}
```

The station has one call sign. `Broadcast` holds no facts about any one thing — it is a set of rules. You have never written `new Broadcast()` and you never will.

**And `Console`:**

```csharp
Console.WriteLine("...");
int.TryParse(typed, out int n);
Math.Round(4.55, 1);
```

Hundreds of `Console.WriteLine` calls this term, and not one `new Console()`. **There is one console.** That is the entire reason it is static, and it is why you call it by the type's name.

> [!IMPORTANT]
> **The test:**
>
> **Is there exactly one of these in the whole program? → `static`.**
> **Is it a fact about one particular object? → never `static`.**

How many times *Nightjar* has played is a fact about Nightjar. The station's call sign is not about any one cart.

---

## A class that holds another class

A caller on the switchboard can ask for a song. The caller could keep the song's **title**, which is a `string` — but a string cannot tell you how long the song is or how many times it has played. So the caller keeps the **song**:

```csharp
// inside the Caller class, in week-05/Lab/Caller.cs — the lab's Task 5
public Song? Favorite { get; private set; }

public void Asks(Song song)
{
    Favorite = song;
}
```

That is **composition** — an object that holds another object — and the desk reads through it: `caller.Favorite.Title`, `caller.Favorite.Length`.

`Asks` keeps the song it was **handed**. It does not build a new `Song` with the same title. The song it was handed is the actual cart in the rotation, so the caller and the rotation are now both holding the same object. The section after next is about what that means.

The `?` on `Song?` is there because a caller who has just called has not asked for anything yet. [Nothing at all](#nothing-at-all) covers it.

> [!NOTE]
> Hold on to this shape. In **week 12** *"a request belongs to a caller"* stops being a property on an object and becomes a relationship between two tables.

### One verb is usually enough

`Song` has `Play()`. It has no `Unplay()`. `Caller` has `Calls()`, and no way to take a call back.

That is deliberate. A play count goes up when a cart goes out, and nothing that happens later changes how many times it went out. **If your record counts something, the count moves when the thing happens**, and there is rarely an opposite to write.

Where there is a real second event — a thing that gets closed, returned, or finished — that is a second fact with a verb of its own, not the first one run backwards.

---

## Two names, one object

When the shift ends, the desk lists the carts that never went out. The rotation works that out by starting with every cart and crossing off the ones that have played:

```csharp
// inside Rotation, in week-05/Lab/Rotation.cs
public List<Song> Unplayed()
{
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
}
```

Play one cart and sign off:

```
1 plays tonight.
Left unplayed:
  Slack Water
  Long Way Round
```

Nightjar was crossed off `left`, and the rotation still has all three carts. **That is a real copy**, and this code is correct.

Now stop the program in the debugger just after the copy is made, before anything has played, and call `Play()` on the three carts in the copy from the Debug Console:

```text
left[0].Play()
left[1].Play()
left[2].Play()
```

Let it run on:

```
3 plays tonight.
Left unplayed: nothing.
```

Nothing went on the air. The only list that was touched was the copy — and the real carts' counts changed.

> [!TIP]
> **Don't take this on trust — the debugger will tell you.** Put a breakpoint on the `List<Song> left` line, press <kbd>F5</kbd>, and click `Step Over` once so the copy exists. Then type each of these into the **Debug Console** and press <kbd>Enter</kbd>. The answers are on the right:
>
> ```text
> _songs == left           false
> _songs[0] == left[0]     true
> ```
>
> Two different lists. The same song in both of them. Neither `List<T>` nor `Song` changes what `==` means, so that is a plain *is this the same object* question — and it is one a `Console.WriteLine` cannot answer.

### A copy of the list is not a copy of what is in it

`new List<Song>(_songs)` **is** a real copy. It is a second list with its own length — remove from it, empty it, and the rotation is untouched.

What it copied is the **list**. What is *in* it is the same three songs.

```
_songs  ──►  [ • , • , • ]
               │   │   │
               ▼   ▼   ▼
             the three Song objects
               ▲   ▲   ▲
               │   │   │
left    ──►  [ • , • , • ]
```

`left[1]` and `_songs[1]` are two names for one song. Change it through either name and there is only one object there to change.

> [!IMPORTANT]
> **A variable of a class type does not hold the object. It holds a way to reach it.** Assigning one to another — or copying a list of them — copies the *way to reach it*, not the object at the end.
>
> This is why `All()` returning a copy protects your list and protects nothing inside it. **Both are true at once**, and neither is a bug.

The same fact is useful as often as it is dangerous. `Find`, below, hands back the song the list is holding, and that is the only reason `PlayByTitle` moves the real count.

> [!TIP]
> **The rule that comes out of this: don't change what you were handed unless changing it is your job.** If a method gives you a list of objects, reading them is always safe. Changing them changes somebody else's data.

---

## Nothing at all

The desk can play a cart by its name. The rotation has to find it first:

```csharp
// inside Rotation, in week-05/Lab/Rotation.cs
public Song? Find(string title)
{
    foreach (Song song in _songs)
    {
        if (song.Title == title)
        {
            return song;
        }
    }

    return null;        // ← AFTER the loop
}
```

Two things to notice.

**`Song?`, with a question mark.** Every method you have written so far promises that something comes back. This one walks the carts, and if none has that title, the honest answer is *nothing*. `null` is how C# says nothing, and the `?` is you telling the compiler that this method might say it.

**`return null;` goes after the loop, not inside it.** Inside, the method gives up on the first cart whose title doesn't match. That is the most common bug in this shape, and it looks reasonable on the page.

### `null` is an answer, not a failure

```csharp
// inside Rotation — PlayByTitle, as first written
public bool PlayByTitle(string title)
{
    Song? song = Find(title);

    song.Play();
    return true;
}
```

Type `Nightjar` at the desk and it works. Type `Nightjr`, one letter short, and:

```
Unhandled exception. System.NullReferenceException: Object reference not set to an instance of an object.
   at Rotation.PlayByTitle(String title) in week-05/Lab/Rotation.cs:line 75
```

`Find` did nothing wrong. It looked, no cart is called Nightjr, and it said so. **The bug is using that nothing as if it were a song.** `song.Play()` asks for a method on an object that isn't there.

### The warning that was already there

That program built. It built with **one warning**:

```
week-05/Lab/Rotation.cs(75,9): warning CS8602: Dereference of a possibly null reference.

    1 Warning(s)
    0 Error(s)
```

Line 75 is `song.Play();` — the same line the crash named. The compiler told you about the crash before it happened, at build time, as a warning.

> [!IMPORTANT]
> **This is what the `?` is for, and it is a deal.** Write `Song?` and you have told the compiler *this might be nothing*. From then on it warns you every time you use it without checking. Write `Song` with no question mark and you have promised there is always one — and it will warn you if you ever try to put `null` in it.
>
> **You have been reading `string?` since week 2** on `Console.ReadLine()`, for exactly this reason: reading a line that isn't there gives you nothing.

### Asking before you use it

```csharp
// inside Rotation — PlayByTitle, finished
public bool PlayByTitle(string title)
{
    Song? song = Find(title);

    if (song == null)
    {
        return false;
    }

    song.Play();
    return true;
}
```

```
    0 Warning(s)
    0 Error(s)
```

Below that `if`, the compiler *knows* `song` cannot be null — because you asked, and returned when it was. Say it might be nothing, check, and the warning goes away.

The method hands back `bool` so whoever called it can tell *played* from *no cart by that name*. The desk prints one line for each.

Two shorthands you have already met:

```csharp
string name = Console.ReadLine() ?? "";       // week 1: "or use this instead"
string title = caller.Favorite?.Title ?? "-"; // week-05/Lab/Program.cs, the ASKED FOR column
```

- **`??`** — *if the left side is null, use the right side instead.*
- **`?.`** — *if the left side is null, stop here and the whole thing is null.* `caller.Favorite?.Title` asks for the title only if there is a song to ask.

> [!WARNING]
> **`?.` is not a fix; it is a decision.** It says *"nothing here is fine, carry on"*. Where nothing is **not** fine — a record that has to exist — an `if` that deals with it is the better answer, and a `?.` there just moves the problem somewhere harder to find.
>
> Whether some of these should **throw** instead is a real design decision, and it is **week 13's** subject.

---

## Finding one, or not finding one

The same shape, in the registry your own project has:

```csharp
// Project/Registry.cs
public ClawMachine? Find(string spot)
{
    foreach (ClawMachine machine in _items)
    {
        if (machine.Spot == spot)
        {
            return machine;
        }
    }

    return null;
}
```

`ClawMachine` is my example — yours is whatever your topic is made of. **What matters is that it hands back the record itself, not a new one built from the same name.** A copy is a dead end: everything you do through it lands on an object nothing else is looking at, and the one in the registry never moves.

> [!NOTE]
> **`Find` compares against the same fact `NewItem` is handed.** `NewItem(string name)` takes a name and puts it somewhere on your record; `Find` has to look at that same property, whatever you called it.

## Taking one off the books

And once you can find one, you can take it off — which is where the `null` has to be dealt with rather than dodged:

```csharp
// inside the same Registry class, under Find
public bool Remove(string spot)
{
    ClawMachine? found = Find(spot);

    if (found == null)
    {
        return false;
    }

    _items.Remove(found);
    return true;
}
```

Three things worth saying about eight lines:

- **It is built on `Find`.** One search, written once. Two copies of the same loop is two places for it to be wrong.
- **It returns `bool` rather than nothing**, so the caller can tell the difference between *"done"* and *"there was nothing by that name"*. Saying so is the whole reason it isn't `void`.
- **`_items.Remove(found)` takes off that one object** — which only works because `Find` handed back the record the list is actually holding. This is *two names, one object* being useful instead of dangerous.

---

## The debugger, and what it is actually for

Some of you have set a breakpoint before. Tonight it does a different job: not finding a bug — **watching an object get made.**

**The drill:**

1. Click the **gutter** — the narrow strip left of the line numbers — beside a line. A red dot appears.
2. Press <kbd>F5</kbd>. If it asks which debugger, choose **`.NET 5+ and .NET Core`**.
3. **A project list appears — type the week to filter it.** Every entry is the project name followed by its **full path**, and you have a `Lab` in every week, so they look the same until you narrow them: type `week-05` and only this week's are left. Choose `Lab`.
   - ⚠️ **Not there at all?** VS Code learned what was in this folder when you opened it, and that week arrived later. Command Palette (<kbd>⇧⌘P</kbd> / <kbd>Ctrl⇧P</kbd>) → **`Developer: Reload Window`**.
4. It stops **on** the line, and that line **has not run yet**.
5. Expand `this` in the **Variables** pane, top of the **Run and Debug** view.
6. A small **debug toolbar** appears while it is stopped: `Step Over` runs one line, `Continue` runs to the next breakpoint, `Stop` ends it. The keys do the same — <kbd>F10</kbd>, <kbd>F5</kbd>, <kbd>Shift</kbd>+<kbd>F5</kbd>.

Put the breakpoint on `Title = title;` inside `Song`'s constructor and `this` looks like this:

```text
Title         "(untitled)"
Artist        "(unknown)"
Seconds       0
PlaysTonight  0
```

**A song with nothing true in it yet.** The object exists, with its starting values. `new` made it; the constructor fills it in. Step once and `Title` becomes `"Nightjar"`.

Continue, and it stops on the same line again — with `Title` back to `"(untitled)"`. That is not the same object with its values wiped. It is a **different object**, with its own title and its own play count.

Then do it on your own code. Put a breakpoint on `CallsTonight++;` inside `Caller.Calls()` and continue through all five stops. Each time, `this` is one particular caller, and the line moves that caller's count and nobody else's.

> [!IMPORTANT]
> **That is `static` versus instance, visible.** One line of code, `CallsTonight++`, and which number it moves depends on which object `this` is. Put `static` back on and there is only ever one number to move.

> [!NOTE]
> **Two things happen the first time you do this.**
>
> **VS Code writes you a `.vscode` folder** — `launch.json` (what to debug) and `tasks.json` (build it first). You didn't write those and you should keep them; it's how the editor remembers.
>
> **And it asked you which project**, because this folder holds a whole semester — a program for every week you have done. ⭐ **Your own project repo holds two — your program and the checks**, so the list is there too but it is two lines, and `Project` is the one to pick.
>
> When the config ends up aimed at the wrong week, **delete the `.vscode` folder and press <kbd>F5</kbd> again.** `launch.json` names the week in two places and `tasks.json` in three more, and changing only some of them gives you the right program running in the wrong folder.

> [!TIP]
> **From now on, when a value is not what you think it is, this is faster than adding a `Console.WriteLine`** — and unlike a print, it shows you everything on the object rather than the one thing you thought to ask for. Later weeks assume you have it.

---

## 🔧 Troubleshooting

| What you see | What it means |
|---|---|
| `CS0120: An object reference is required for the non-static field...` | You named the class where you needed one object — `Song.PlaysTonight` instead of `song.PlaysTonight`. It is asking **which one**. Answer it by naming one; adding `static` answers a different question. |
| `CS0176: ... cannot be accessed with an instance reference` | The opposite: the member is `static`, so it belongs to the class and there is no "which one". If it is a fact about one object, the `static` is what's wrong, not the line reading it. |
| Every object reports the same number | A `static` field behind an instance property. One copy for the whole program — take the word off and give each object its own. |
| `NullReferenceException: Object reference not set to an instance of an object` | You used something that turned out to be nothing. Look for the last thing that could have handed you a `null` — usually a `Find`-shaped method — and check it before you use it. |
| `CS8602: Dereference of a possibly null reference` | The same crash, before it happens. Something is declared with a `?` and you used it without asking. This is a warning and not an error, so it will build and it will still crash. |
| `CS8604: Possible null reference argument` | The same thing, one step further out — you handed something that might be nothing to a method or a constructor. |
| `CS8600: Converting null literal or possible null value to non-nullable type` | You put a possibly-null value into a variable that promised not to be null. Either add the `?` to the variable's type, or deal with the null with `??`. |
| `CS8603: Possible null reference return` | Your method's return type has no `?` but one path returns `null`. If nothing is a legitimate answer, the type wants the question mark: `Song?`. |
| `Find` always hands back the first record, or crashes on an empty list | `return null;` is inside the loop instead of after it, or the method reaches into the list (`_items[0]`) rather than walking it. |
| A change made through a "copy" shows up on the original | It copied the list, not the objects in the list. Both names point at the same objects — read them, don't change them. |
| <kbd>F5</kbd>'s project list does not contain the week you are working in | The editor worked out which projects exist **when you opened the folder**, and that week's project did not exist yet. Command Palette → **`Developer: Reload Window`**. |
| Breakpoints are gray / hollow and never stop | Command Palette → **`Developer: Reload Window`**, then <kbd>F5</kbd> again. `.NET: Restart Language Server` does **not** fix this. |
| <kbd>F5</kbd> asks a question you did not expect | With several projects in one folder it asks which one to launch. That is normal — pick the week you are working in. |
