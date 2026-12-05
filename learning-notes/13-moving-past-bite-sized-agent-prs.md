# Moving past bite-sized agent PRs

**Bottom line:** Giving an agent bigger tasks without losing quality means moving most review into checks the agent must pass before it hands work back, and keeping your own review for decisions, architecture, and the running result. For my own projects, the tasks depend on each other and nearly every review in the middle of a task is about taste, so parallel work doesn't fit and checks remove few of the stops. The untried lever is to stop reviewing middle steps: give one broad brief and judge the whole result. *(As of 2026-12-05.)*

This note comes from a session on two late-2026 pieces about working with coding agents. One is Addy Osmani's article ["Your Ambition is your Agent's Bottleneck"](https://x.com/addyosmani/status/2128026328871952420) (2026-12-02). The other is Ben Davis's video ["Your Agents Should be Doing So Much More"](https://www.youtube.com/watch?v=eIF1WPpm1bw) (2026-12-03). Both are opinion and anecdote, not measurement. Osmani notes that he writes from an AI lab where tokens are less of a constraint, and the video is sponsored.

**What both sources argue**

- Osmani says the limit is rarely what the agent can do. It is how small people and models estimate the job to be, and whether the work can be validated, which he splits into verifying it, deciding whether to ship it, and killing it when it isn't worth it. His target is "10x validated production", not just 10x output.
- Davis describes a range of ways to prompt. Very specific, file-level instructions work, and so do huge, vague goals. The "awkward middle" works badly: bite-sized changes with every step reviewed. His habit is to ask for a much bigger change than he needs, get a working result, then cut it back with feedback.
- Both say the person's remaining job is judgment. Davis's version is that models can produce the right option but can't tell which one it is.

**Where does quality come from if I stop reviewing every small PR?**

- Small PRs protect quality by keeping each change small enough to read. The bigger-task flow moves that protection into checks the agent must pass before it hands work back: tests, running the result itself, and review loops by other agents. Osmani puts it as "you can skip rungs, but you can't skip the checks".
- Big goals and small PRs can coexist. An agent can work toward a big goal and still deliver it as a stack of small, reviewable PRs.
- My reviews mostly catch three things: project structure (files in the wrong place), developer ergonomics (a missing or badly shaped CLI), and the feel of the UI flow. Structure is a rule that can be written down and checked. The CLI shape belongs in the definition of done, with the agent running the command itself. Feel is taste and stays with me.
- A useful rule follows: anything caught twice in review is a missing written rule or check.
- **Decision:** I filed issues to add a CLI template and a step where the agent runs the CLI before handing back, for my [Python](https://github.com/pomodorozhong/skills/issues/67) and [web](https://github.com/pomodorozhong/skills/issues/68) defaults skills.

**What is Osmani's ladder, and how do you tell where you are?**

- The article's table has four rungs. At each one, the bottleneck moves somewhere new:

  | Multiplier | What you're doing | Bottleneck moves | Question to ask |
  | --- | --- | --- | --- |
  | 2x | The same work, faster. The agent does what you would have done. | Typing → reviewing | "What can I delegate?" |
  | 5x | Several streams in parallel, with no waiting on handoffs. | Reviewing → coordinating | "What am I waiting on?" |
  | 10x | Different work: the next ten features instead of three. | Coordinating → checking | "What would we build if building cost a tenth?" |
  | 100x | Different questions: twenty experiments instead of one argument. | Checking → judgment and taste | "What would we try if trying were nearly free?" |

- A handoff is any point where work stops and waits for someone. With bite-sized PRs, the reviewer is the handoff. When parallel agents overlap, that isn't the goal of 5x. It's the new problem 5x creates, which is why the bottleneck moves to coordinating.
- Osmani doesn't explain the question column. My reading is that it's the question that moves you onto that row. Asking "What am I waiting on?" is how you get from 2x to 5x, not a sign that you're already there.
- The table is a framing, not a measurement, and I found it too vague to place myself. A simpler test: at 2x, one task waits for your review before the next starts. At 5x, several tasks keep running while you review. At 10x, checks decide and you rarely read diffs.
- Running sessions on different projects at once doesn't count fully. Each project still waits on review at every step, and separate repos rarely collide, so there is nothing to coordinate. This is my reading, not Osmani's.

**What are the revert rate and the divide-by-30 exercise?**

- Osmani calls the revert rate the "slop meter": if it rises as you push for more, go back a level and build the checks you skipped. He doesn't define it. A reasonable reading, which is inference, is the share of merged agent work that later had to be undone. While every small PR gets a careful review, it stays near zero, so it only becomes informative once review gets lighter.
- The divide-by-30 exercise works on any time estimate, including the agent's own. You don't commit to the shorter date. You ask what would have to be true to hit it, and sort the answers into three piles. Real constraints, such as a long migration, are to start now. Inherited constraints, habits sized for human-speed work, are to question. Verification constraints, such as "we wouldn't know if it worked", are to invest in, because they set the real ceiling.

**Why doesn't 5x fit my projects?**

- I already judge the running result rather than the diff, pick among variants, state my taste up front, review taste in batches, stack PRs, and let the agent go ahead on its best guess. I stop the agent between tasks because the next task usually depends on my verdict.
- The usual routes to 5x don't apply. There is rarely a queue of tasks that don't depend on the pending verdict. I already stack PRs. My tasks depend on each other too much for several sessions on one project.
- About half of the stops in the middle of a task are choosing a direction and half are catching mistakes, but the mistakes are also about taste and feel. So for these projects the bottleneck is already the last row of the table: my judgment. Osmani's matching measure is the time from evidence to decision.
- Two levers remain, both my inference rather than either source's advice. With speculative branches, the agent builds the next step down each likely choice in parallel, so the chosen path is ready when I decide. The other lever is to check whether tangled dependencies come from a design that clearer interfaces would untangle.

**What does "ask big, then trim" look like as prompts?**

- Davis's loop has four steps. The prompt wording below is written from his workflow, not quoted from him. [Prompt templates: ask big, then trim](13-ask-big-then-trim-prompts.md) has the full templates and a worked example.
- **Ask big:** describe the end state, the guardrails, and a definition of done that includes running the result and showing screenshots or output. Allow it to run long, and ask it to finish with the guesses it made and a few numbered follow-up questions. Expect the first result to be rough; its job is to give you something to react to.
- **Fan out at a taste decision:** "Make 12 clearly different versions of X, varying along these axes. Put them on one numbered page with screenshots. Don't pick one."
- **Trim:** name the keepers and why, record the reason in a taste-notes file, apply the winner everywhere, and delete the other versions and any code only they used.
- **Close:** make the PR ready to merge with checks, a run by the agent itself, review loops until reviewers find nothing, and before-and-after screenshots.
- The difference from my current flow is where I stop: at a complete result, not at each middle step.

**Open**

- Would Davis's other extreme, one broad brief run to a whole working result and judged as a whole, suit taste-heavy projects better than reviewing middle steps?
- Would speculative branches at choice points save enough waiting to be worth the tokens?
- What would the divide-by-30 exercise show on one of my real projects?
- Which argument parser should the CLI templates use by default?
- The session didn't cover Osmani's suggestions for deciding and killing work (a keep-metric and kill date written before building), or his IMPOSSIBLE.md of failed tasks to rerun on newer models.
