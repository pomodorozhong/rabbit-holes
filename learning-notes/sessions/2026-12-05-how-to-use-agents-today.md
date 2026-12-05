# Session record: how to use coding agents today, 2026-12-05

## Starting point

- **Already knew:** The user works with agents by asking for small, bite-sized PRs and reviewing each one before the agent starts the next task. They already judge work by running it, pick among options, state their taste up front, batch taste reviews, stack PRs with their `proposing-stacks` skill, and let the agent go ahead on a best guess.
- **Wanted to understand:** How to adopt the newer, more ambitious way of working with agents without giving up much code quality.

The session started from two sources:

- Addy Osmani, ["Your Ambition is your Agent's Bottleneck"](https://x.com/addyosmani/status/2128026328871952420), an X article from 2026-12-02. Its tables are images and were read separately.
- Ben Davis, ["Your Agents Should be Doing So Much More"](https://www.youtube.com/watch?v=eIF1WPpm1bw), a YouTube video from 2026-12-03, read through its transcript.

## Questions and conclusions

### How do you adopt the new flow without losing quality?

- **Understood:** Bite-sized PRs protect quality by keeping each change small enough for a person to read. The newer flow moves most of that protection into checks the agent must pass before it hands work back, such as tests, running the result, and review loops by other agents. The person then reviews decisions, architecture, and the running result instead of lines. Osmani's version is that you can skip rungs on his ladder but not the checks. Big goals and small PRs can coexist, because an agent can work toward a big goal and still deliver a stack of small PRs.
- **Check:** Covered but not checked by restating.
- **Sources:** Both sources, read on 2026-12-05.

### What does the user's review actually catch, and where should each kind go?

- **Understood:** The user's reviews mostly catch three things: project structure (files in the wrong folder), developer ergonomics (a missing or badly shaped CLI), and the UI flow and feel. Structure is a rule that can be written down and checked. The CLI shape belongs in the definition of done, with the agent running the command itself. UI feel is taste, which both sources leave to the person. A general rule came out of this: anything caught twice in review is a missing written rule or check.
- **Check:** The user turned the CLI point into an action, which suggests it was followed; not restated.
- **Sources:** The user's own description of their reviews.

### Should a CLI template go into the applying-* skills?

- **Understood:** Mostly yes, as the rule half, with a check as the other half: the agent runs `--help` and one real command and shows the output before handing back. On 2026-12-05, `applying-python-defaults` covered running entry points with `uv run` but not their shape, and `applying-web-defaults` covered only installing CLI dependencies. Two issues were filed: [skills#67](https://github.com/pomodorozhong/skills/issues/67) and [skills#68](https://github.com/pomodorozhong/skills/issues/68).
- **Check:** Acted on.
- **Sources:** The two skills' `SKILL.md` files, read on 2026-12-05.

### What does Osmani add on quality?

- **Understood:** His target is "10x validated production": checking the work is right, deciding whether to ship it, and killing it when it isn't worth it. He suggests raising ambition step by step and watching the revert rate. His brief for an agent is a goal, guardrails, a definition of done, and a way to check, without scripted steps.
- **Check:** Covered but not checked.
- **Sources:** The article.

### What is the revert rate?

- **Understood:** Osmani calls it the "slop meter" but does not define it. A chart in the article shows it rising with ambition when checks are skipped and staying flat when they are built. The reading offered, which is inference, is the share of merged agent work that later had to be undone, by a revert, a rollback, or a fix that takes the change back out. While every small PR gets a careful review, the number stays near zero, so it only becomes informative once review gets lighter.
- **Check:** Covered but not checked.
- **Sources:** The article and its chart. The definition is unchecked inference.

### How do you know where you are on Osmani's ladder?

- **Understood:** His table defines four rungs. At 2x the agent does the work you would have done, and the bottleneck moves from typing to reviewing. At 5x several streams run in parallel without waiting on handoffs, and the bottleneck moves to coordinating. At 10x you build different things, such as ten features instead of three, and the bottleneck moves to checking. At 100x you ask different questions, such as running twenty experiments instead of having one argument, and the bottleneck moves to judgment and taste. A handoff is any point where work stops and waits for someone; at 2x the reviewer is the handoff. Overlap between parallel agents is the problem 5x creates, not its goal. The "question to ask" column was read, as inference, as the question that moves you onto that row. Because the table is a framing rather than a measurement, a simpler test was offered: at 2x one task waits for your review before the next starts; at 5x several tasks keep running while you review; at 10x checks decide and you rarely read diffs.
- **Check:** The user pushed back that the table was too vague and asked what handoffs and the question column mean; the explanation above resolved the terms. Their own placement stayed uncertain.
- **Sources:** The article's ladder table. The question-column reading is inference.

### Does running sessions on several projects count as 5x?

- **Understood:** Only partly. Each project still waits on the user's review at every step, so each moves at 2x. Parallel work across separate repos is the easy kind because it rarely collides. The harder 5x is several streams on one project.
- **Check:** Covered but not checked.
- **Sources:** Reasoning from the article's table; inference.

### What estimate does "divide by 30" mean?

- **Understood:** Any time estimate for a project or feature, including the agent's own. You don't commit to the shorter date; you ask what would have to be true to hit it and sort the answers into three piles: real constraints, to start at once; inherited constraints sized for human-speed work, to question; and verification constraints, to invest in, because they set the real ceiling.
- **Check:** Covered but not checked; not tried on a real project.
- **Sources:** The article's text and its constraints table.

### If taste can't be checked, what then?

- **Understood:** The goal is not zero review but spending review only on taste: judge the running thing, pick among variants instead of reviewing one, state taste up front, and batch taste reviews. The user already does all four, which is why they stop the agent between tasks.
- **Check:** The user confirmed they already agree and act on these.
- **Sources:** Both sources.

### How can the user get to 5x?

- **Understood:** Four routes were offered: a queue of tasks that don't depend on the pending verdict, stacked PRs, going ahead on a best guess with taste fixes later, and several sessions per project in separate worktrees. None fits the user's work: their queue of independent tasks is short or empty, they already stack PRs and go ahead on best guesses, and their tasks depend on each other too much for parallel sessions. Their `proposing-stacks` skill already batches review across a stack of up to five PRs, so the waiting happens at its approval points and between stacks. Two remaining levers were suggested as inference: speculative branches, where the agent builds the next step down each likely choice in parallel so the chosen one is ready, and checking whether tangled dependencies come from a design that clearer interfaces would untangle. For serial work driven by taste, Osmani's parallel 5x may simply not apply, and he says 2x is real.
- **Check:** The user rejected the first four routes with reasons. The two levers were covered but not checked.
- **Sources:** The `proposing-stacks` skill, read on 2026-12-05. Speculative branches are a suggestion, not from either source.

### What does the user decide at a middle step?

- **Understood:** About half choosing a direction and half catching mistakes, and the mistakes are also about taste and feel. So nearly every stop is a taste decision, which checks cannot remove. For these projects the bottleneck is already the last row of the table: the person's judgment. Osmani's matching measure is the time from evidence to decision.
- **Check:** Drawn from the user's own answers.
- **Sources:** The user's answers.

### What was left out of the session?

- **Understood:** Five things were named. Both sources are mostly about the size of the ask rather than review mechanics, and the divide-by-30 exercise was not tried. Davis's other extreme suits taste-heavy work: no middle-step reviews, one rich brief, a whole working result, then judgment on the whole. Agents can run long, held by review loops from other agents. Osmani suggests kill dates, keep-metrics written in advance, and an IMPOSSIBLE.md of failed tasks to rerun on newer models. Both sources are opinion and anecdote; Osmani notes he writes from an AI lab with a large token budget, and the video is sponsored.
- **Check:** Not discussed further.
- **Sources:** Both sources.

### What does "ask big, then trim" look like as prompts?

- **Understood:** Davis's loop was written as four prompt templates. The first is a broad brief that describes the end state, guardrails, and a definition of done that includes running the result; it gives permission to run long and ends with numbered follow-up questions. The second fans out at a taste decision: many clearly different variants on one numbered page, with the agent told not to pick. The third trims: name the keepers and why, record the reason in a taste notes file, apply the winner everywhere, and delete the rest. The fourth makes the PR ready to merge. A worked example applied the loop to a settings screen, with the person stopping only to react to complete results.
- **Check:** Covered but not checked.
- **Sources:** The workflow is from the video; the template wording was written in the session.

## The user's views and conclusions

- The user's work is mostly serial, with dependencies between most tasks, and their reviews are mostly about taste and feel. For them, parallel streams don't fit and checks remove few stops.
- The user found the ladder table too vague to place themselves with confidence.
- The user felt the later part of the session was not moving forward, and asked what the topic still held before ending.
- The user wants CLI templates and a run check added to their applying-* skills.

## Set aside

- Two older approval requests in the rabbit-holes handoff notes, about two unfinished branches and a placeholder doc.

## Open questions

- Would Davis's other extreme, one rich brief run to a whole artifact and judged as a whole, suit the user's taste-heavy projects better than reviewing middle steps?
- Would speculative branches at choice points save enough waiting to be worth the tokens?
- What would the divide-by-30 exercise show on one of the user's real projects?
- Which argument parser should the CLI templates use by default ([skills#67](https://github.com/pomodorozhong/skills/issues/67), [skills#68](https://github.com/pomodorozhong/skills/issues/68))?
