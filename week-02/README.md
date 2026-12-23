# Week 2 — The Mistakes the Compiler Can't Catch

People type things a program did not expect. Students learn to handle an answer that is missing and an answer that is the wrong kind of thing, and why the compiler can warn about the first and not the second. Before that, git: what a `.gitignore` can't do, how to get a file back out of a repository, and the Source Control view.

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, the eviction drill, **troubleshooting appendix** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-db-dev/week-02/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *What people type* — a password committed and taken out again, then the instructor adds weather questions to the lab's own desk in short segments, each followed by the lab task it practices; [clickable cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-02/demo/script.html) |
| In&nbsp;class,&nbsp;between&nbsp;demo&nbsp;segments | 🧪&nbsp;[lab/⁠](lab/) | *The caller line* — 5 checks, 1/5 green out of the box, and one method that ships **already wrong** (answer key in the private repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[starters&nbsp;repo⁠](https://github.com/jgrissom/dotnet-db-starters) | The **one folder students copy in** — lab, homework skeleton, and both checks projects, **byte-for-byte the ones the grader runs** |
| Assigned&nbsp;at&nbsp;wrap-⁠up | 📤&nbsp;[homework.md](homework.md) | Their station grows a request line + repo hygiene, both graded (20 pts) |

## What students walk out with

**A program that survives what people type, and a way to get a file out of a repository.** They can say why a `.gitignore` leaves an already-committed file alone, and take it out (`git rm -r --cached .`); say why a pushed password has to be changed; use the Source Control view and name the command behind each button; read a compiler warning; handle `null` and blank answers with `IsNullOrWhiteSpace`, `Trim` and `??`; and use `TryParse` and a range check where `Parse` would crash.

> [!IMPORTANT]
> **Weekly git hygiene scoring starts this week** — the `.gitignore` sweep, the scoped commit count, and the root README are all graded from here on. It's also the first week a check *feeds student methods hostile input*: null, blanks, and text that only claims to be a number. The failure messages say which crash happened; teach the room to read them.

## 📋 Before class, don't forget

- ⚠️ **Your `dotnet-db-coursework` where week 1 left it** — `week-01`, a `.gitignore` with four lines, everything pushed. The cue sheet's §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to that folder**, with no rehearsal files in `demo/week-02`. §0 has the commands and a push test
- **Rehearse the whole demo once.** §2 is worth practicing twice, because its order is the lesson
- **Learn the key that ends the input** — <kbd>Ctrl+D</kbd> on a Mac, <kbd>Ctrl+Z</kbd> then <kbd>Enter</kbd> on Windows. §5 needs it
- Editor font **and** terminal sized for the back row, as ever

**Prev:** [Week 1 — Setup and First Contact](../week-01/) · **Next:** [Week 3 — Collections, and Losing Everything at Midnight](../week-03/)
