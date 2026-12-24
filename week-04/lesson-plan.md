# Week 4 — Lesson Plan

**Topic:** OOP with a reason — `private`, properties, `private set`, and a class that owns its list. Then the semester project begins: a topic they pick, a public repo, and branch → pull request → merge
**Session length:** 3h 45m

> One question all night: who is allowed to change this? Three lines of ordinary code change something they shouldn't, and each one is the reason for the next thing you write. After the second break the students start a program of their own, and they add to it every week until week 16.

## 🎯 The payoff moment — the demo's

**The callers change places, and nobody called.** In §2 the desk draws two callers, with the newest on top. The instructor presses one key, and they swap. Press it again and they swap back.

```
│ Dorothy │ something with strings │
│ Bex     │ that one again         │
```

The list gets made `private`, and **they still swap**, because `All()` returns the real list. One `new` stops it.

**It only works if the instructor stops talking after each run.** Ask *"Nobody called. Why did they move?"* and wait.

## 🎯 The payoff moment — the lab's

**A student presses `g` and watches the desk stop an attack that worked twenty minutes ago.** At the end of Task 2 the glitch wipes a title and sets a song to minus 400 seconds:

```
  tried title -> ""   got in - now 
  tried seconds -> -400   got in - now -400
```

At the end of Task 4:

```
  tried title -> ""   refused - still Nightjar
  tried seconds -> -400   refused - still 227
```

⚠️ **Make sure everybody presses `g` at the end of Task 2.** Somebody who never sees the attack work doesn't know what Tasks 3 and 4 are for.

## Learning objectives

By the end of this session, students can:

1. Say what a public field costs: any line can write any value, and there is nowhere to put a rule.
2. Write a property with a private field behind it, and say what `value` is.
3. Write a `set` that turns away a bad value and keeps the old one.
4. Use `{ get; set; }` for a fact with no rule, and say why it's still better than a field.
5. Use `{ get; }` for a fact that never changes, and `{ get; private set; }` with a method for a fact only the class may change.
6. Write a property that is worked out and not stored.
7. Write a class that owns a private list and hands out a **copy**, and say what goes wrong without the copy.
8. Take work from a branch to a pull request to a merge, and get the merge back onto their own computer.

> [!NOTE]
> **Objectives 1, 5 and 7 are the week.** If the night runs short, protect §2 and §4, and Lab E. A student who leaves without a repo on GitHub has to do that part alone.

## Materials

- `slides.md` / `slides.html` — the deck, six slides
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-db-dev/week-04/demo/script.html))
- ⚠️ **Your `dotnet-db-coursework` where week 3 left it** — `week-01` to `week-03`, everything pushed. §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to it.** §0 tests a push
- ⚠️ **A browser signed in to GitHub**, with no `lighthouse-log` left from a rehearsal
- **A browser tab on the lab README**

## The chunked night, on one station

Each demo segment is followed by the lab task that practices it. **The demo builds a switchboard of callers while the lab builds a rotation of songs** — the same techniques, on different things.

| You write | They write | The technique |
|---|---|---|
| `Switchboard`: `Add`, `Count`, `All` | `Rotation`: `Add`, `Count`, `All` | a private list, and a copy for whoever asks |
| `Caller.Request` | `Song.Title`, `Artist`, `Seconds` | a `set` with a rule in it |
| `Caller.Dedication` | `Song.Length` | worked out, not stored |
| `Caller.CallsTonight` and `Calls()` | `Song.PlaysTonight` and `Play()` | `private set`, and the one method that moves it |
| the `lighthouse-log` repo, a branch, a pull request | their own repo and branch | the homework's Parts 2, 3 and 5 |

- **After §2, §3 and §4 you push your files to `demo/week-04/` in the starters repo.** Tasks 2, 3 and 5 each open with the student pulling and copying them in. Students never edit those files in this lab, so a copy cannot overwrite their work.
- ⚠️ **Nothing in the lab waits on a push.** Their tasks are in `Rotation.cs` and `Song.cs`. If a push stalls, they start the task and copy your files when they land. With every push copied in, their check count does not move.
- **Push only what you just ran.** Each push comes right after the segment's last run.
- **Every lab block ends at an "In class, stop here" note** in the README, except the last one, which ends the lab.
- **`Caller.cs` and `Switchboard.cs` are for this week only.** Week 5's starter does not depend on them.

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **Welcome** *(slide 1, demo §1)*. The theme slide, read aloud, and how the night works. |
| 0:05 | 15 min | **Lab A: Task 1** — copy the week in, commit it, and find a rotation with no songs in it. **1 / 5.** |
| 0:20 | 22 min | 💥 **A list only its own class can change** *(demo §2)*. The callers change places. `private`, then `All()` giving the list away, then a copy. **Push #1.** |
| 0:42 | 16 min | **Lab B: Task 2** — the rotation keeps its own list. Then press `g`. |
| 0:58 | 20 min | 💥 **A property that can say no** *(demo §3)*. An early Enter wipes a request. A private field, a `get`, a `set` with a rule. Then a property that isn't stored. **Push #2.** |
| 1:18 | 10 min | **☕ Break** |
| 1:28 | 25 min | 🎯 **Lab C: Tasks 3 and 4** — `Title`, `Artist` and `Seconds` turn away bad values, and `Length` tells the truth. |
| 1:53 | 18 min | 💥 **Facts nobody else can change** *(slide 2, demo §4)*. The wrong person gets renamed. `{ get; }`, then `{ get; private set; }` and one method. **Push #3.** |
| 2:11 | 12 min | **Lab D: Task 5** — only playing a song moves the play count. **5 / 5.** |
| 2:23 | 10 min | **☕ Break** |
| 2:33 | 10 min | **Your own topic** *(slides 3–4, demo §5)*. 🎯 *"Each one of my ___ has many ___"*, out loud, with their ideas. |
| 2:43 | 24 min | 💥 **A repository, a branch, a pull request** *(slide 5, demo §6)*. All of it done live, on a real repo. After the merge, a file disappears until `git pull`. |
| 3:07 | 30 min | 🎯 **Lab E: start the homework** — Parts 1, 2 and 3. Everybody leaves with a repo on GitHub and a branch. |
| 3:37 | 8 min | **Wrap-up** *(slide 6, demo §7)*. Three things, and the two that cost points. |

> [!NOTE]
> **The table sums to exactly 225 minutes: 107 at the front of the room in seven segments, 98 of lab in five blocks, and two breaks.** If the night runs long, take it from §3's last part, *A property that isn't stored*, because Task 4 explains it again. **Do not take it from Lab E.**

## Instructor notes

- 🎯 **§2 depends on silence.** The callers change places twice, once with a public list and once with a private one. Let the room see it before you say anything.
- ⚠️ **Your rotation stays empty all night.** Filling it is Task 2, and it's theirs. Say so once, in Lab A, so nobody thinks your screen is broken.
- ⚠️ **In §3, type a real request first, then the blank.** The room has to see the change work before they see it go wrong.
- 🎯 **In §3, go back and highlight `caller.Request = request;`.** The line didn't change, and now it runs a rule.
- ⚠️ **In §4, rename Bex as if you mean it.** Say it's a correction. The room should find the mistake on the screen, not in your voice.
- **"Shouldn't it crash?" will be asked in §3.** *"Sometimes it should. Choosing between those two is week 13."* Then move on.
- **`static` may come up.** Week 5 is about it. *"Tonight each switchboard has its own list"* is enough.
- 🎯 **§5 is the one segment where the room talks more than you do.** Hear as many topics as you have time for. An idea that can't fill in the second blank costs nothing to change tonight, and a lot in week 12.
- ⚠️ **§6 is real browser work on the projector.** Rehearse it. The part to be slow on is after the merge, when `Registry.cs` is gone from the Explorer. Ask where it went, and wait.
- ⚠️ **In Lab E, look at three things on every screen:** the program is called `Project`, the folder is not inside `dotnet-db-coursework`, and the repo is *Public*.
- **No debugger tonight.** It gets its own segment in week 5.

## What could go wrong

| If | Then |
|---|---|
| Somebody says *"just don't reverse the list"* | *"You could. Then the next person who draws it has to know that too. The class can make it impossible."* |
| Somebody says *"check for a blank in `Program.cs`"* | *"You could. Then every line that sets a request has to check. In the class, you write it once."* |
| Somebody asks why not make everything `{ get; }` | Then Dorothy can't change her request. The answer is different for each fact |
| A student's desk stops with *Stack overflow* | Their `set` writes to the property and not to the private field. It's in the lab's 🆘 table |
| `CS0102` | The old field is still there next to the new property |
| A student's copy command says it cannot find the files | Your push has not landed, or they have not pulled. They start the task; the copy can wait |
| GitHub is slow or down in §6 | Do everything up to `git commit` on your own computer, and show slide 5. The homework has every step in writing |
| Your first push in §6 is refused | The repository on GitHub wasn't empty. Delete it, and make it again with everything left off |
| `src refspec main does not match any` in Lab E | Nothing is committed, or their first branch is called `master`. `git branch -M main` renames it |
| A student's program isn't called `Project` | Rename it now. Close the files, rename the folder and the `.csproj` inside it to `Project`, and run again |
| A student has no topic | Read them the table in the homework's Part 1. Or ask what they own too many of |
| The lab is finished early | The homework's Part 1, or the first item under *Done early?* |
