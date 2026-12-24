# Week 5 — Lesson Plan

**Topic:** `static` vs. instance — what that word was actually doing — a class that holds another class, reference vs. value, `null` and nullable reference types, and the debugger's earned slot.
**Session length:** 3h 45m

> The night is one question with three answers. Every variable is a **name**. On the other end of it is an object of its own, the *same* object something else is holding too, or **nothing at all**. Students have written all three since their first C# course and have never been made to look at the difference. Tonight each one puts a wrong number on the desk or stops the program.

## 🎯 The payoff moment — the demo's

**A clean build with every row wrong.** In §2 the instructor asks `Song` for the night's total and gets `CS0120`. The room supplies the usual fix, `static`. That produces `CS0176`, which is obeyed too. The third build says `0 Warning(s)`, `0 Error(s)` — and after two plays the desk shows:

```
│ Nightjar       │ 3:47   │ 2     │
│ Slack Water    │ 4:12   │ 2     │
│ Long Way Round │ 5:31   │ 2     │
```

Long Way Round has not been on the air. **Two compiler messages, both obeyed, and the result is wrong with nothing to say so.** It is left broken through Lab B, where students find the same thing on their own switchboard.

## 🎯 The payoff moment — the lab's

**Three callers finally have three numbers.** The switchboard ships saying Dorothy, Bex and Teodoro have each called **5** times — five calls between three people, all showing on every row. Task 2 deletes one word, and:

```
│ Dorothy │ 3     │ -         │
│ Bex     │ 1     │ -         │
│ Teodoro │ 1     │ -         │
```

The same five calls, with one `static` removed. After the break, in Lab D, they stop the debugger on `CallsTonight++` and watch `this` be Dorothy three times, then Bex, then Teodoro.

⚠️ **Circulate at Task 1 and make sure they run the desk and read the CALLS column before they open `Caller.cs`.** A student who goes straight to Task 2 fixes a bug they never saw.

## Learning objectives

By the end of this session, students can:

1. Say what `static` means — one copy belonging to the class, not one per object — and name the cost of putting it on a fact about one object.
2. Read `CS0120` as *"which one did you mean?"* rather than as a request for `static`.
3. Name a case where `static` is correct, and give the test that decides it.
4. Build a class that holds another class, and reach through it.
5. Say why two variables can be two names for one object, and what that means when a copy of a list is handed around.
6. Write a method that returns `T?`, and say what the question mark tells the compiler.
7. Check a possibly-null value before using it, and say what `??` and `?.` each decide.
8. Set a breakpoint, step, and read an object's fields in the Variables pane — including which object `this` is.

> [!NOTE]
> **Objectives 1 and 5 are the week.** 6 and 7 are the promise from weeks 1 and 2 coming due.

## Materials

- `slides.md` / `slides.html` — the deck, six slides
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-db-dev/week-05/demo/script.html))
- ⚠️ **Your `dotnet-db-coursework` where week 4 left it** — `week-01` to `week-04`, everything pushed. §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to it**, with nothing in `demo/week-05/`. §0 tests a push
- ⚠️ **A debugger you have watched stop, before the room arrives**, and no `.vscode` folder at the top of your repo afterwards. §0 has the drill
- **A browser tab on the lab README** (`week-05/lab/README.md` on GitHub) — it is the projector screen for Lab A–F

## The chunked night, on one station

Each demo segment is followed by the lab task that practices it. **The demo works on the rotation while the lab works on the switchboard** — the same ideas, on sibling objects.

- **After §3, §5 and §6 you push your finished `Rotation.cs` to `demo/week-05/` in the starters repo.** Part 1 of Tasks 2, 3 and 5 is the student pulling and copying it in. Students never write in `Rotation.cs`, so a copy can never overwrite their work.
- ⚠️ **Nothing in the lab waits on a push.** Their tasks are in `Caller.cs` and `Switchboard.cs`. If a push stalls, they start the task and copy your file when it lands. With every push copied in, their check count does not move.
- **Push only what you just ran.** Each push comes right after the segment's last run, so nothing broken reaches the room.
- **Your own switchboard shows 5, 5 and 5 all night.** The starter ships it that way and fixing it is the students' work. Say so once, in Lab A.
- **Every lab block ends at an "In class, stop here" note** in the README. Lab F has no stop; it absorbs what is left, and anyone finished starts the homework. *Now try to break it* and *⭐ Done early?* stay optional.

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 8 min | **One question about a variable** *(slide 1, demo §1)*. The theme slide, read aloud. You work on the rotation; they work on the switchboard. |
| 0:08 | 10 min | **Lab A: Task 1, Part 1**, together. Copy week 5 in, commit it, reload the window, run the checks. **1 / 5.** |
| 0:18 | 15 min | 💥 **A count that belongs to nobody** *(demo §2)*. `0 plays tonight` → ask `Song` → **CS0120** → 🎯 ask for hands → `static` → **CS0176** → do what it says → a clean build, and every row says 2. **Leave it broken.** |
| 0:33 | 7 min | **Lab B: Task 1, Part 2.** Run the desk: every caller says 5. Find the word in `Caller.cs`. No code. |
| 0:40 | 15 min | **What `static` says** *(slides 2–3, demo §3)*. One copy for the class. Take it off, and the rotation adds up its own carts in a loop. When `static` is right, and the test. **Push #1.** |
| 0:55 | 18 min | **Lab C: Task 2** — copy your file in, then every caller gets a count of their own. |
| 1:13 | 10 min | **☕ Break** |
| 1:23 | 18 min | 🎯 **Watch an object get made** *(demo §4)*. Breakpoint in `Song`'s constructor, <kbd>F5</kbd>, the project list, the `.vscode` folder. Three stops, three different objects. |
| 1:41 | 10 min | **Lab D: the debugger, on their own caller.** Breakpoint on `CallsTonight++`, five stops, and `this` changes. |
| 1:51 | 20 min | 💥 **A search that can come back with nothing** *(slide 4, demo §5)*. `Find` returns `Song?`. `PlayByTitle` builds with **CS8602**, works for `Nightjar`, and crashes on `Nightjr` at the line the warning named. The `if`, and 0 warnings. **Push #2.** |
| 2:11 | 30 min | 🎯 **Lab E: Tasks 3 and 4** — copy your file in, then `Find` and `Take` on the switchboard. **Circulate hard at Task 4.** |
| 2:41 | 10 min | **☕ Break** |
| 2:51 | 17 min | 💥 **Two names, one object** *(slide 5, demo §6)*. `Unplayed` crosses carts off a copy, correctly. Then the debugger: two Watch expressions, three `Play()` calls on the copy from the Debug Console, and the sign-off says `3 plays tonight`. **Push #3.** Done, defined. |
| 3:08 | 27 min | **Lab F: Task 5, then try to break it.** Finished students start the homework's Part 1. |
| 3:35 | 10 min | **Wrap-up** *(slide 6, demo §7)*. Four ideas in one picture. Project repo URL, the branch line, the checks-copy line. |

> [!NOTE]
> **The table sums to exactly 225 minutes: 103 of demo in seven segments, 102 of lab in six blocks, and two breaks.** If the night runs long, take it from Lab F. **Do not take it from §2** (the break) **or Lab E**. If the demo runs fast, the time goes to Lab E.

## Instructor notes

- 🎯 **§2's "ask for hands" is the beat, not the error.** *"Who has seen this error before?"* then *"what did you do to make it go away?"* — and **wait**. The word has to come from the room. If nobody speaks, say you have always fixed it by adding `static`.
- ⚠️ **Do not fix §2's break before Lab B.** The 2/2/2 table stays up, and students then find 5/5/5 on their own desk. §3 fixes yours after they have seen theirs.
- 🎯 **§3's quiet point is the number that did not change.** The total says 2 with `static` on and 2 with it off. The total was never the wrong number; the rows were.
- ⚠️ **§4 and §6 need the editor, so prove the debugger stops before class.** §0 has the drill. If breakpoints never stop, **`Developer: Reload Window`** is the fix. `.NET: Restart Language Server` is the plausible-looking command that does nothing.
- ⚠️ **The debugger's rough edges are taught, not hidden.** The project list is long because this folder holds a semester; a student's own project repo shows two entries, and `Project` is the one to pick. The `.vscode` folder names one project, and deleting it is the way to repoint it. Without those two sentences the room learns a workflow they cannot reuse.
- ⚠️ **Whether <kbd>F5</kbd> lets you type at the desk depends on the machine's debugger settings.** On some the program does not wait for input, so the DJ prompt is skipped and the desk closes as soon as it reaches the menu. §4 and §6 are written to work either way, and each has a line for the case where the desk waits. **Find out which yours does in §0's drill.**
- 🎯 **Slow down at the second stop in §4.** *"This is not Nightjar with its values wiped. This is a second object."* That sentence is the objective.
- **§5 reads the warning from `dotnet build`, not from the editor.** Squiggles are unreliable right after a folder is copied in. The terminal is the witness.
- **"Shouldn't it throw?" will be asked in §5.** One sentence: sometimes, and choosing is a design decision that week 13 covers. Then move.
- ⚠️ **Do not teach `?.` as the fix in §5.** It is a decision — *nothing here is fine, carry on* — and the notes cover it. The `if` is the answer on screen.
- ⚠️ **§6's code is correct before the debugger beat and stays correct.** The copy really does protect the list, and the room should see that first. What the debugger then shows is the other half: the carts inside the copy are the real carts.
- 🎯 **§6 ends by pointing at their own code twice** — their project's `All()`, and tonight's Task 5, where a caller keeps the song it was handed.
- **You commit four times, silently:** the starter in Lab A, then once before each push. Each push is one block with one Copy button.
- **Lab E is the long block and Task 4 is the hard task.** It is the only one with a real branch in it. The question to ask over a shoulder: *"what does `Find` hand you when Ray calls for the first time?"*

## What could go wrong

| If | Then |
|---|---|
| A push is rejected or asks you to sign in | §0's push test was skipped. Sign in, push, and tell the room to start the task; their work does not need your file. |
| `cp: … demo/week-05/Rotation.cs: No such file` on a student's machine | Their pull ran before your push landed. They run the pull line again. |
| A student's desk still shows the old total after copying your file in | The copy kept an old file time and nothing rebuilt. The README's `dotnet build week-05/Lab --no-incremental` line fixes it; they skipped it. |
| Breakpoints are hollow or gray and never stop | Command Palette → **`Developer: Reload Window`**, then <kbd>F5</kbd>. ⚠️ `.NET: Restart Language Server` does **not** fix this. |
| ⚠️ **`week-05` is not in <kbd>F5</kbd>'s project list** | The editor learned which projects exist when the window opened, and `week-05` was copied in later. Lab A's reload is the fix; if it was skipped, reload now. Students hit the same thing. |
| <kbd>F5</kbd> never asks for a project | A `.vscode` folder is left from rehearsing and it remembers one. Stop, delete the folder, press <kbd>F5</kbd> again. |
| ⚠️ Your <kbd>F5</kbd> flow doesn't look like the students' | You may have C# Dev Kit installed, and the course excludes it. Describe the choice rather than the exact wording on your screen. |
| The debugger will not cooperate in the room | §4 survives on the notes: put `Song.cs` on screen and talk through the three stops. §6's two Watch answers and the result are on slide 5. Say you'll show it next week rather than spending ten minutes on it. |
| Somebody asks "so is `static` bad?" | §3's second slide is the answer. If it comes early, say it is two minutes away. |
| Somebody says "just don't use the copy then" | The copy is what stops anybody emptying the list, and it still does. The rule is *don't change what you were handed*, not *don't take copies*. |
| Somebody asks whether `??` would fix §5 | It compiles and it is the wrong tool: `Find(title) ?? someOtherSong` plays a cart nobody asked for. `null` handling is a decision. |
| A student's `Find` gives up after the first caller | `return null;` is inside the loop instead of after it. It's in the lab's 🆘 table and in the notes. |
| A student's checks pass but their board still shows one number | They left the `static` field and put an instance property in front of it. The fix is deleting the field. |
| The lab finishes early | *⭐ Done early?* is real, and item 4 (a `TotalCalls` on the switchboard) is the loop that becomes one line in week 9. |
