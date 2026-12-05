# Prompt templates: ask big, then trim

**Bottom line:** These four prompts turn Ben Davis's "ask big, then trim" loop into text you can paste. You ask for far more than you need, react to a complete result, branch out wherever taste decides, cut back, and close out with checks. You stop at complete results, not at each middle step. *(As of 2026-12-05.)*

This is a companion to [Moving past bite-sized agent PRs](13-moving-past-bite-sized-agent-prs.md), which explains why the loop helps. The workflow comes from Davis's video ["Your Agents Should be Doing So Much More"](https://www.youtube.com/watch?v=eIF1WPpm1bw) (2026-12-03), mostly his design-pass and logo threads. The prompt wording is not his; it was written during a learning session and hasn't been tested as written.

**1. Ask big**

Describe the end state, not the steps:

```text
Goal: <the finished thing, described as what I can do with it>.
Go wide: build every part of it you can think of, not a minimal version. I'd rather cut things than add them later.

Guardrails: <project rules: structure, CLI shape, stack>.
Done means: it runs, you've used it yourself, and you send me <a link / screenshots of every screen / CLI output>.

Don't ask me about details along the way; make your best guess and note it.
I'm away for a while, so keep going until it's done.
At the end, list the guesses you made and ask me 3–5 numbered questions about what to look at next.
```

- Expect the first result to be rough. In the video, Davis's first design pass came back poor. Its job is to give you something concrete to react to.
- The numbered questions at the end come from a rule in Davis's global AGENTS.md. Answering them by number keeps each round short.
- "Keep going until it's done" matters because agents tend to stop early. Davis also tells the agent when he'll be away.

**2. Fan out at a taste decision**

Use this when something is wrong but you can't say what it should be:

```text
<X> feels wrong but I can't say how. Make 12 clearly different versions of it.
Vary them along <axes, e.g. density, colour weight, motion, layout>.
Put them all on one page, numbered, with screenshots. Don't pick one or recommend one.
```

- Davis's reason: models can produce the right option but can't tell which one it is. Ask for many, and do the picking yourself.
- Naming the axes keeps the versions clearly different instead of twelve small variations on one idea.

**3. Trim**

```text
Keep 4. Also take the <detail> from 11. Drop the rest.
Why: <one line on what 4 gets right>. Add that line to <taste notes file>.
Apply 4 across the whole app, then delete the other variants and any code only they used.
```

- The reason line builds up a taste-notes file over time. Some of it becomes rules a check can enforce; the rest stays judgment.
- Deleting the losing versions keeps the fan-out from leaving dead code behind.

**4. Close it out**

```text
Make this PR ready to merge: run the checks, run it yourself, have a reviewer subagent review it and fix what it finds until it finds nothing, and put before/after screenshots in the PR body.
```

- Davis uses a "make a PR full stop" skill for this step, which keeps the agent going until review bots and reviewer subagents are satisfied. He then checks the running result, the decisions, and the architecture rather than reading every line.

**Worked example: a settings screen**

This example is hypothetical.

1. **Ask big:** "A settings screen where I can manage everything the CLI can do, with import and export, keyboard shortcuts and search. Go wide." It comes back with fifteen panels. Most are too much and a few are wrong.
2. **React:** "Cut it to the four panels I'd use weekly: A, B, C, D. The layout feels cramped." The other panels go into a follow-up issue or are dropped.
3. **Fan out:** ten layouts on one numbered page.
4. **Trim:** "Keep 7, drop the rest," with the reason added to the taste notes.
5. **Close it out.**

You stop at steps 2 and 4, each time to react to something complete.

**Open**

- None of these templates has been tried as written. Whether "go wide" produces a useful first result for a given project, and how many fan-out versions are worth the tokens, are still to find out.
