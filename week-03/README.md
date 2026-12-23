# Week 3 — Collections, and Losing Everything at Midnight

The desk learns to remember. Students use `List<T>` to hold as many things as they need, `Dictionary<K,V>` to find one by its name, and **Spectre.Console**, their first package, to draw tables. At the end they run the program again, and **everything they typed in is gone.**

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, the list/dictionary split, **troubleshooting appendix** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-db-dev/week-03/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *The station keeps a list* — a log of every record played, and a way to find one by title, in short segments, each followed by the lab task it practices; [clickable cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-03/demo/script.html) |
| In&nbsp;class,&nbsp;between&nbsp;demo&nbsp;segments | 🧪&nbsp;[lab/⁠](lab/) | *The night's log* — 5 checks, 1/5 green out of the box, and a shift they lose on purpose (answer key in the private repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[starters&nbsp;repo⁠](https://github.com/jgrissom/dotnet-db-starters) | The **one folder students copy in** — lab, homework skeleton, and both checks projects, **byte-for-byte the ones the grader runs** |
| Assigned&nbsp;at&nbsp;wrap-⁠up | 📤&nbsp;[homework.md](homework.md) | Their station keeps the night — and it's the station's last week (20 pts) |

## What students walk out with

**Two collections, a package, and a problem nothing this week solves.** They can say why an array's size is a guess and use `List<T>` instead; hold a list of a class they wrote; use a `Dictionary<K,V>` to look something up and to count; say that *reading* a missing key crashes and *storing* under a new one doesn't, and use `TryGetValue`; add a NuGet package and point at the line it wrote; and say where the data in a collection is kept, and what happens to it when the program ends.

> [!IMPORTANT]
> **The loss at the end is not a bug, and there is no fix for it this week.** **Week 8** answers it with a file and **week 10** with a database. Don't teach a workaround, and don't let a student leave thinking they did something wrong.

> [!NOTE]
> **The first package means the first download.** The lab and homework projects fetch `Spectre.Console` the first time they build. It happens once on each computer, and it needs the network.

## 📋 Before class, don't forget

- ⚠️ **Your `dotnet-db-coursework` where week 2 left it** — `week-01` and `week-02`, everything pushed. The cue sheet's §0 checks it, and says how to put it back after a rehearsal
- ⚠️ **A starters clone you can push to, next to that folder**, with no rehearsal files in `demo/week-03`. §0 has the commands and a push test
- ⚠️ **Download the package before class.** §0 has the one command, so §4 doesn't wait for it
- **Rehearse the whole demo once.** Practice staying quiet after the second run in §6
- Editor font **and** terminal sized for the back row, with the terminal panel tall

**Prev:** [Week 2 — The Mistakes the Compiler Can't Catch](../week-02/) · **Next:** [Week 4 — OOP With a Reason, and the Semester Project](../week-04/)
