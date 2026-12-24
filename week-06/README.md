# Week 6 — One Loop, Four Kinds of Things

Every list students have written since week 3 has held one type. This week they need a list that holds several kinds of things, and the answer is an **interface**: a type with no code in it, that says what a thing has to be able to answer. **The demo works on KDXR, the same station as the lab.** The instructor builds the desk's log live, in short segments, and pushes the files after three of them; students copy them in and do the same things to an hour of radio.

## Use in this order

| When | Document | What it is |
|------|----------|------------|
| Prep | 🗓️&nbsp;[lesson-⁠plan.md](lesson-plan.md) | Timed 3h45 agenda + instructor notes |
| Prep&nbsp;/⁠&nbsp;in-⁠class&nbsp;script | 📖&nbsp;[lecture-⁠notes.md](lecture-notes.md) | Full lecture content, the interface syntax, **troubleshooting appendix** |
| Projected&nbsp;in&nbsp;class | 🎞️&nbsp;[slides.md](slides.md) | The deck (GFM, one slide per `##`) — [**present it live**](https://jgrissom.github.io/dotnet-db-dev/week-06/) (arrow keys, `F` for fullscreen) |
| In&nbsp;class,&nbsp;live-⁠coding | 🎨&nbsp;[demo/⁠](demo/) | *One loop, four kinds of things* — the desk's log, built live in seven short segments, each followed by the lab task it practices; [clickable cue sheet](https://jgrissom.github.io/dotnet-db-dev/week-06/demo/script.html) |
| In&nbsp;class,&nbsp;between&nbsp;demo&nbsp;segments | 🧪&nbsp;[lab/⁠](lab/) | *The hour* — 5 checks, 1/5 green out of the box, and four classes that go on the air from one loop (answer key in the private repo) |
| With&nbsp;the&nbsp;homework | ✅&nbsp;[starters&nbsp;repo⁠](https://github.com/jgrissom/dotnet-db-starters) | The lab folder, and **`project/week-06/Project.Checks`** — the checks the grader runs against your own project, byte-for-byte |
| Assigned&nbsp;at&nbsp;wrap-⁠up | 📤&nbsp;[homework.md](homework.md) | An interface, two classes that keep it, and one list that holds both (20 pts) |

## What students walk out with

**A type that isn't a class.** They can write an interface and say what every part of it means. They can make an existing class keep one by adding to it, and use `CS0535` as a to-do list of what's left.

They can write one loop over a list of an interface, and add a new class to that list without changing the loop. They can say why `PhoneCall : ILogEntry` doesn't mean a phone call is a *kind of* log entry, and why a class can have one parent and as many interfaces as it likes.

And they can use `is` to reach the one kind that has something the others don't, and say when too many of them is a warning sign.

> [!IMPORTANT]
> **The homework depends on one idea from §5: a promise is not a parent.** The student's `Registry` and their own record keep the same interface, and a registry is not a kind of record.

> [!NOTE]
> **The log is for this week only.** The desk's log, the meter and the tower check aren't in week 7's starter. The hour and everything in it carries on.

## 📋 Before class, don't forget

- ⚠️ **Your `dotnet-db-coursework` where week 5 left it**, clean and pushed. The cue sheet's §0 checks it, and says how to put it back if you've rehearsed
- ⚠️ **A starters clone you can push to, next to it**, with nothing in `demo/week-06/`. You push to it three times tonight
- **Rehearse §3's first build.** It only works if you build before you write the members
- **A browser tab on the lab README**

**Prev:** [Week 5 — How Many Are There?](../week-05/) · **Next:** [Week 7 — Unit Testing, and the Checks Stop Being Magic](../week-07/)
