# Week 2 — Lesson Plan

**Topic:** The mistakes the compiler *can't* catch — `null`, and text that isn't what the program expected. Git: getting a file out that should not have gone in, and the Source Control view
**Session length:** 3h 45m

> Two parts. Git comes first: a password is committed on purpose, then taken out, and the room learns what a `.gitignore` cannot do. Then the desk starts asking questions. The compiler warns that an answer might be missing. It says nothing about an answer that is the wrong kind of thing, because it finished its work before anybody typed. **The program has to check what people type, while it is running.**

## 🎯 The payoff moment — the demo's

**A program with no errors and no warnings crashes on `41 F`.** In §6 the desk asks for the temperature. `41` works. Then the instructor runs it again and types `41 F`, the way a person would write it:

```
Unhandled exception. System.FormatException: The input string '41 F' was not in a correct format.
```

**It only works if the instructor does not announce it.** Then ask why the compiler warned about `null` and said nothing about this. Slide 5 comes after the room has answered, so the deck cannot give it away.

## 🎯 The payoff moment — the lab's

**A student types the exact sentence that crashed their desk an hour ago, and the desk answers it.** Task 1 has them crash `WhereIsRay` by typing `somewhere past the truck stop`. Task 4 has them fix it and type the same sentence again.

⚠️ **Circulate for this one.** When a student reaches Task 4's run, ask them to type the sentence that crashed it.

## Learning objectives

By the end of this session, students can:

1. Say what a `.gitignore` does and does not do, and explain why it leaves an already-committed file in the repository.
2. Given a bad commit, ask **"have I pushed it?"** and choose the right fix: `git reset HEAD~1`, or `git rm -r --cached .` and a new commit. Say why a pushed password has to be changed either way.
3. Name the git command behind each button in the Source Control view, and commit from it.
4. Say what a warning is, how it differs from an error, and read one.
5. Handle a missing or blank answer with `IsNullOrWhiteSpace`, `Trim` and `??`, in a method that never crashes.
6. Say why `Parse` crashes on bad text and `TryParse` doesn't, and write `TryParse(...) && range`.
7. Explain why a program that keeps asking until the answer is right cannot be graded or tested.

> [!NOTE]
> **Objectives 1, 5 and 6 are the week.** If the night runs short, protect §2, §5 and §6.

## Materials

- `slides.md` / `slides.html` — the deck, six slides
- **Demo cue sheet:** [`demo/demo-script.md`](demo/demo-script.md) ([clickable version](https://jgrissom.github.io/dotnet-db-dev/week-02/demo/script.html))
- ⚠️ **Your `dotnet-db-coursework` where week 1 left it** — `week-01`, a `.gitignore` with four lines, everything pushed. §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to it.** §0 tests a push
- **Browser tabs on your repository on GitHub, the lab README and the homework**
- A short list of who struggled in week 1. §3 is for them

## The chunked night, on one station

Each demo segment is followed by the lab task that practices it. **The demo works on the desk's `Program.cs` and a new `Weather.cs` while the lab works on `CallerLine.cs`** — the same techniques, on different questions.

| You write, in `Weather.cs` | They write, in `CallerLine.cs` | The technique |
|---|---|---|
| `Sky` | `CallerName` | null, empty and blank in one question, then `Trim` |
| `Temperature` | `IsOnTheStretch`, then `WhereIsRay` | `TryParse`, then a range |
| `Report` | `TakeRequest` | a method that calls the ones that already know the rule |

- **After §5, §6 and §7 you push both files to `demo/week-02/` in the starters repo.** Tasks 2, 3 and 5 each open with the student pulling and copying them in. Students never edit `Program.cs` or `Weather.cs` in this lab, so a copy cannot overwrite their work.
- ⚠️ **Nothing in the lab waits on a push.** Their tasks are all in `CallerLine.cs`. If a push stalls, they start the task and copy your files when they land. With every push copied in, their check count does not move.
- **Push only what you just ran.** Each push comes right after the segment's last run.
- **Every lab block ends at an "In class, stop here" note** in the README.
- **This week's starter is unchanged by the demo**, and `Weather.cs` is for this week only. Week 3's starter does not have it.

## Timed agenda

| Time | Duration | Segment |
|------|----------|---------|
| 0:00 | 5 min | **Welcome** *(slide 1, demo §1)*. The theme slide, read aloud, and how the night works. |
| 0:05 | 22 min | 💥 **A file that should not be in there** *(slides 2–3, demo §2)*. A password committed on purpose, twice. Not pushed: `git reset HEAD~1`. Pushed: the `.gitignore` does nothing, `git rm -r --cached .` takes it out, and the password is still in the history on GitHub. The only real fix is to change it. |
| 0:27 | 12 min | **Your own repository** *(demo §3)*. Students run the homework's two repository checks on their own folder. You find the failed pushes and missing collaborators from week 1. |
| 0:39 | 14 min | **The Source Control view** *(slide 4, demo §4)*. Every button named as a command they know, then a `README.md` committed with the buttons. |
| 0:53 | 18 min | **Lab A: Task 1, and a first commit with the buttons** — copy the week in, commit it, take calls, and 💥 crash the desk by typing. **1 / 5.** |
| 1:11 | 10 min | **☕ Break** |
| 1:21 | 20 min | **An answer that is nothing at all** *(demo §5)*. The desk asks about the sky. Two warnings, read properly. The input ends, and the desk crashes on the line the warning named. `Weather.Sky`. **Push #1.** |
| 1:41 | 17 min | **Lab B: Task 2** — copy your files in, then `CallerName`. |
| 1:58 | 25 min | 💥 **An answer that is not a number** *(slide 5, demo §6)*. `Parse` works on `41` and crashes on `41 F`. Why no warning? `TryParse`. Then `400` gets through, and needs a range. **Push #2.** |
| 2:23 | 25 min | 🎯 **Lab C: Tasks 3 and 4** — `IsOnTheStretch`, then fix `WhereIsRay` and type the sentence that crashed it. |
| 2:48 | 10 min | **☕ Break** |
| 2:58 | 10 min | **One method that uses the others** *(demo §7)*. `Report` calls `Sky` and `Temperature`, and gets both rules without repeating them. **Push #3.** |
| 3:08 | 27 min | **Lab D: Task 5, then try to break it** — `TakeRequest`, four calls, then anything they like. **5 / 5.** The rest of the block starts the homework, with you in the room. |
| 3:35 | 10 min | **Wrap-up** *(slide 6, demo §8)*. Three things. The homework, and the two parts the checks can't tell them about. Week 3's list, and losing it. |

> [!NOTE]
> **The table sums to exactly 225 minutes: 118 at the front of the room in eight segments (12 of it students checking their own repository), 87 of lab in four blocks, and two breaks.** If the night runs long, take it from §4 and from the end of Lab D. **Do not take it from §6 or Lab C.** If §3 finds nothing broken, start §4 early and give the minutes to Lab D.

## Instructor notes

- ⚠️ **In §2, let the `.gitignore` fail before you fix it.** Ask the room for the fix, add the line they suggest, and show that git still has the file. If you go straight to `git rm`, nobody learns why it was needed.
- ⚠️ **§2 is one question with two answers.** *"Have you pushed it?"* is the thing to repeat.
- ⚠️ **Do not end §2 on the file list that looks fixed.** The last step is the commit history on GitHub with the password in it. It is the step a late night will tempt you to cut, and it is the most useful one.
- 💡 **A fifth line in the `.gitignore` can look like a broken promise,** because week 1 said the file is written once. The first four lines are about files the compiler and the editor write. A password file is a different reason to open it.
- 🎯 **§3 is not spare time.** A push that never landed costs five minutes to fix tonight and a grade if it is found on grading night. Tell the room everybody is checking, so nobody feels picked out.
- ⚠️ **Do not oversell the view.** It is the same commands with buttons. The commands are what the notes and the homework use.
- ⚠️ **In §5, read the warnings from the terminal and not from the editor.** The editor often shows a squiggle too, and sometimes it does not. The terminal always prints the warning on a build.
- 🎯 **In §5, the second warning names the line that crashes.** Point at the number in the warning, then at the same number in the crash.
- 🎯 **In §6, give the question time.** *"Why did it not warn me about this?"* is the week. The answer is that nobody had typed it yet.
- 🎯 **Take *"why not keep asking until they get it right?"* seriously.** It is a good question. The grader's input runs out, and a program that keeps asking never finishes. Asking again is week 13.
- **Three pieces of text in the lab are checked exactly**, and the README says so. Point a student who is stuck on capitals at the Rules.
- **No color and no tables tonight.** Week 3 brings in the library for that.
- **No debugger tonight.** It gets its own segment in week 5.

## What could go wrong

| If | Then |
|---|---|
| §2's commit says *nothing to commit* | `secrets.txt` is still in your `.gitignore` from a rehearsal. Take the line out, save, and run the two commands again. |
| A student finds a `bin/` or `obj/` in their own repository in §3 | They do what you did in §2: the `rm`, the `add`, a commit and a push. Offer to do it on the projector if they are happy to. |
| `git rm -r --cached .` fills the screen | That is one line per file. Scroll to the end and carry on. |
| *"Couldn't you delete the repository on GitHub and push it again?"* *(Don't raise it yourself.)* | It does not fix it. Their own copy still has the old commit, so pushing it uploads the password again. And anybody who already saw it still has it. Change the password. |
| Someone's Source Control view is empty when it shouldn't be | They have a week folder open. *File → Open Folder →* `dotnet-db-coursework`. |
| *Sync Changes* asks you to sign in, on the projector | §0's checks are there to prevent this. Sign in, and carry on. |
| <kbd>Ctrl+D</kbd> does nothing in §5 | On Windows it is <kbd>Ctrl+Z</kbd> and then <kbd>Enter</kbd>. The line has to be empty when you press it. |
| `41 F` doesn't crash | You typed `41`. Run it again with the `F`. |
| Someone asks about `try` and `catch` | *"That's week 13. Tonight's tool is better here, because TryParse never crashes, so there is nothing to catch."* |
| A student's copy command says it cannot find the files | Your push has not landed, or they have not pulled. They start the task; the copy can wait. |
| The lab is finished early | The homework, or the first item under *Done early?*, which brings the null warning back on the day shift's line. |
