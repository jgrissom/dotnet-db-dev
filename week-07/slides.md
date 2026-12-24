---
marp: true
theme: gaia
class: invert
paginate: true
style: |
  section pre {
    background: #151b23;
    border-radius: 8px;
  }
  section pre code {
    background: transparent;
    color: #e6edf3;
  }
  section pre .hljs-keyword { color: #ff7b72; }
  section pre .hljs-string { color: #a5d6ff; }
  section pre .hljs-title, section pre .hljs-title.function_ { color: #d2a8ff; }
  section pre .hljs-comment { color: #9198a1; font-style: italic; }
  section pre .hljs-attr, section pre .hljs-attribute { color: #79c0ff; }
  section pre .hljs-number, section pre .hljs-literal { color: #79c0ff; }
  section pre .hljs-built_in { color: #ffa657; }
  section pre .hljs-name { color: #7ee787; }
  section footer { color: #9fb2c1; font-size: 0.6em; opacity: 0.85; }
---

<!-- _paginate: false -->


# Week 7 — You Write the Checks

**Unit tests: methods that check your code for you**

- a project whose only job is to test the desk
- what the checks have been since week 1
- **red, then green:** the test first, then the fix
- **your lab:** an update broke four things on the desk

.NET Database Development · Week 7 of 16

---

<!-- _footer: '🖥️ Demo §2 · a project that checks the desk' -->

## A test is a method with [Fact] on it

```csharp
[Fact]
public void TheOwlIsOnFromTenToSix()
{
    Assert.True(Broadcast.IsOvernight(hour: 22));
    Assert.True(Broadcast.IsOvernight(hour: 5));
    Assert.False(Broadcast.IsOvernight(hour: 6));
}
```

- `dotnet test` calls every method marked `[Fact]`
- each `Assert` checks one answer
- the name says the rule it checks

---

<!-- _footer: '🖥️ Demo §3 · red, then green' -->

## Make it fail once

A test that passed the first time might not check anything.

1. make it wrong on purpose
2. run it, and watch it fail
3. put it back

```
Failed  TheOwlIsOnFromTenToSix
Expected: True
Actual:   False
```

---

<!-- _footer: '🖥️ Demo §3 · red, then green' -->

## Red, then green

For every bug, in this order:

1. **write the test** while the bug is still there
2. **run it: red.** The test can see the bug
3. **fix the code**, not the test
4. **run it: green.** The fix works
5. **keep the test.** It checks again every time

---

<!-- _footer: '🖥️ Demo §5 · wrap' -->

## Tonight, in one picture

| | |
|---|---|
| `[Fact]` | marks a method as a test |
| three parts | set it up · do the thing · check the answer |
| `Assert.Equal(1, count)` | what you expect goes first |
| `Assert.Same(dorothy, winner)` | the same object, not a copy |
| red, then green | the test fails first, then the fix |

**Next week:** the desk remembers last night.
