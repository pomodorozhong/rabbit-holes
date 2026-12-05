# Moving past bite-sized agent PRs

**Bottom line:** Giving an agent bigger tasks without losing quality means moving most review into checks the agent must pass before it hands work back, and keeping your own review for decisions, architecture, and the running result. For my own projects, the tasks depend on each other and nearly every review in the middle of a task is about taste, so parallel work doesn't fit and checks remove few of the stops. The untried lever is to stop reviewing middle steps: give one broad brief and judge the whole result. *(As of 2026-12-05.)*

This note comes from a session on two late-2026 pieces about working with coding agents. One is Addy Osmani's article ["Your Ambition is your Agent's Bottleneck"](https://x.com/addyosmani/status/2128026328871952420) (2026-12-02). The other is Ben Davis's video ["Your Agents Should be Doing So Much More"](https://www.youtube.com/watch?v=eIF1WPpm1bw) (2026-12-03). Both are opinion and anecdote, not measurement. Osmani notes that he writes from an AI lab where tokens are less of a constraint, and the video is sponsored.

**What both sources argue**

- Osmani says the limit is rarely what the agent can do. It is how small people and models estimate the job to be, and whether the work can be validated, which he splits into verifying it, deciding whether to ship it, and killing it when it isn't worth it. His target is "10x validated production", not just 10x output.
- Davis describes a range of ways to prompt. Very specific, file-level instructions work, and so do huge, vague goals. The "awkward middle" works badly: bite-sized changes with every step reviewed. His habit is to ask for a much bigger change than he needs, get a working result, then cut it back with feedback. [Prompt templates: ask big, then trim](13-ask-big-then-trim-prompts.md) writes that loop out as four prompts.
- Both say the person's remaining job is judgment. Davis's version is that models can produce the right option but can't tell which one it is.

**Where does quality come from if I stop reviewing every small PR?**

- Small PRs protect quality by keeping each change small enough to read. The bigger-task flow moves that protection into checks the agent must pass before it hands work back: tests, running the result itself, and review loops by other agents. Osmani, who describes raising ambition as climbing a ladder, puts it as "you can skip rungs, but you can't skip the checks".
- Big goals and small PRs can coexist. An agent can work toward a big goal and still deliver it as a stack of small, reviewable PRs.
- My reviews mostly catch three things: project structure (files in the wrong place), developer ergonomics (a missing or badly shaped CLI), and the feel of the UI flow. Structure is a rule that can be written down and checked. The CLI shape belongs in the definition of done, with the agent running the command itself. Feel is taste and stays with me.
- A useful rule follows: anything caught twice in review is a missing written rule or check.
- **Decision:** I filed issues to add a CLI template and a step where the agent runs the CLI before handing back, for my [Python](https://github.com/pomodorozhong/skills/issues/67) and [web](https://github.com/pomodorozhong/skills/issues/68) defaults skills.

**Why doesn't Osmani's 5x fit my projects?**

- Osmani describes a ladder of 2x, 5x, 10x and 100x, where each rung moves the bottleneck somewhere new. At 2x the agent does the work you would have done, and the bottleneck moves from typing to reviewing. At 5x several streams run in parallel with no waiting on handoffs, and the bottleneck moves to coordinating them. A handoff is any point where work stops and waits for someone; with bite-sized PRs, the reviewer is the handoff.
- I found his table too vague to place myself. A simpler test: at 2x, one task waits for your review before the next starts; at 5x, several tasks keep running while you review. Running sessions on different projects at once doesn't count fully, because each project still waits on review at every step.
- I already judge the running result rather than the diff, pick among variants, state my taste up front, review taste in batches, stack PRs, and let the agent go ahead on its best guess. I stop the agent between tasks because the next task usually depends on my verdict.
- The usual routes to 5x don't apply. There is rarely a queue of tasks that don't depend on the pending verdict. I already stack PRs. My tasks depend on each other too much for several sessions on one project.
- About half of the stops in the middle of a task are choosing a direction and half are catching mistakes, but the mistakes are also about taste and feel. So for these projects the bottleneck is already the top rung's: judgment and taste. Osmani's matching measure is the time from evidence to decision.
- Two levers remain, both my inference rather than either source's advice. With speculative branches, the agent builds the next step down each likely choice in parallel, so the chosen path is ready when I decide. The other lever is to check whether tangled dependencies come from a design that clearer interfaces would untangle.

**Open**

- Would Davis's other extreme, one broad brief run to a whole working result and judged as a whole, suit taste-heavy projects better than reviewing middle steps?
- Would speculative branches at choice points save enough waiting to be worth the tokens?
- The session didn't cover Osmani's suggestions for deciding and killing work (a keep-metric and kill date written before building), or his IMPOSSIBLE.md of failed tasks to rerun on newer models.
