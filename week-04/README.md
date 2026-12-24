# Week 4 — OOP With a Reason, and the Semester Project

One question, asked about every fact in a class: **who is allowed to change this?** Students write a class that keeps its list private, a property that turns away a bad value, and a count that only its own class can move. Then they pick a topic and start **a project of their own**: a public repo, a branch, and the first pull request they merge.

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, every property shape, **troubleshooting appendix** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-db-dev/week-04/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *Who is allowed to change this?* — a list that gets turned around by accident, a request that goes blank, the wrong person renamed, and a real pull request, in short segments, each followed by the lab task it practices; [clickable cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-04/demo/script.html) |
| In&nbsp;class,&nbsp;between&nbsp;demo&nbsp;segments | 🧪&nbsp;[lab/⁠](lab/) | *The rotation that fights back* — 5 checks, 1/5 green out of the box, and a 3 AM glitch they shut out one task at a time (answer key in the private repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[starters&nbsp;repo⁠](https://github.com/jgrissom/dotnet-db-starters) | The lab folder, and **`project/week-04/Project.Checks`** — the checks the grader runs against your own project, byte-for-byte |
| Assigned&nbsp;at&nbsp;wrap-⁠up | 📤&nbsp;[homework.md](homework.md) | Their own topic, their own public repo, branch → PR → merge. They start it in class (20 pts) |

## What students walk out with

**A question they can ask about any class: who is allowed to change this?** They can say what a public field costs, because they saw a request go blank with no warning. They can write a property with a private field behind it, say what `value` is, and write a `set` that turns away a bad value. They can choose between `{ get; set; }`, `{ get; }` and `{ get; private set; }`. They can write a class that owns a private list and hands out a copy, and say what goes wrong without the copy.

And they have **a repo of their own**: public, on a topic they picked, with one branch merged through a pull request.

> [!IMPORTANT]
> **This week decides the rest of the semester.** From here the homework is always *their* program. Weeks 5–13 add to it, and in week 16 they present it. A topic that can't fill in *"each one of my ___ has many ___"* gets stuck in week 12, so hear that sentence from every student before they leave.

> [!NOTE]
> **Two repos from this week on, and one URL in Canvas.** The coursework repo is private, and the labs live there. It isn't submitted any more. The project repo is public, and its URL goes in Canvas. **Each repo gets its own VS Code window.**

## 📋 Before class, don't forget

- ⚠️ **Your `dotnet-db-coursework` where week 3 left it** — `week-01` to `week-03`, everything pushed. The cue sheet's §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to that folder**, with no rehearsal files in `demo/week-04`. §0 has the commands and a push test
- ⚠️ **A browser signed in to GitHub.** §6 makes a new repository and merges a real pull request in front of the room
- ⚠️ **No `lighthouse-log` left from a rehearsal**, on GitHub or on your computer. §0 says how to check
- **Rehearse §6.** It's the first browser work in the course, and the only part of the night the replays can't test
- Editor font **and** terminal sized for the back row, with the terminal panel tall

**Prev:** [Week 3 — Collections, and Losing Everything at Midnight](../week-03/) · **Next:** [Week 5 — How Many Are There?](../week-05/)
