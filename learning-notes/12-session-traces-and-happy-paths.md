# Session traces and happy paths in game design

**Bottom line:** A UX happy path lists the steps of one task when nothing goes wrong. A session trace follows a whole play session, either as a designed walkthrough or as a log of what a real player did. To plan a game loop that is not built yet, write its happy path first to agree on the steps, then a session walkthrough that adds time, feelings and pacing. The [companion Hades example](12-hades-starter-happy-path-zh-hant.md), in Traditional Chinese, shows the happy path for a new player's first session.

The explanations here come from general design knowledge and were not checked against sources during the session. Treat the definitions and naming as common usage, not as fixed standards.

**What a UX happy path looks like**

- A happy path is the shortest successful route through one task, for a user who has what they need, makes no mistakes and meets no problems.
- It is usually written as a short numbered list or drawn as a straight-line flow, with one step per screen or action.
- For example, buying a product while signed in with a saved card goes: search, open the product, add it to the cart, check out, confirm the saved address and card, and see the confirmation page.
- What it leaves out matters as much as what it includes. An item out of stock, a declined card or an abandoned cart are edge cases, or unhappy paths, and teams design them after the happy path is agreed.
- Teams use the happy path to agree on the core flow, as a baseline for counting steps or time, and often as the first usability test script and the first automated end-to-end test.

**What a session trace is**

- "Session trace" is not a standardized game design term. It is used in two ways.
- A **designed session trace** is a moment-by-moment walkthrough of one imagined session, from launching the game to quitting. It covers what the player sees, decides and feels, and why they stop.
- A **recorded session trace** is the log of what one real player did in one session, taken from telemetry or a playtest: events, timings, deaths, menu visits and the point where they quit.
- The two work as a pair: the designed trace states the intended experience, and recorded traces show how far real play matches it.

**How a session trace differs from a happy path**

- A designed session trace resembles a happy path because both describe the intended experience and both are used to check a flow before it is built.
- A happy path covers one task and ends when the task succeeds. A session trace covers a whole sitting and ends when the player stops, so a good stopping point is part of the design.
- A happy path lists steps. A session trace adds time, feelings and pacing, such as when tension builds and when the player rests.
- In UX, an error is off the happy path. In games, failure is often part of the intended loop: in a game built around dying and retrying, the first death can be a planned step.

**What game designers call a happy path**

- No single term is official, and three names overlap.
- **Critical path** names the route a player must take to finish a level, quest or game. Optional content is off it, and the name is common in level design, quest design and walkthroughs.
- **Golden path** names the intended, ideal route through an experience. It appears in level design and in QA, where "golden path testing" means playing straight through the intended route first.
- **Happy path** is used directly by many game QA teams.
- In software platform engineering, "golden path" means something unrelated: a recommended, ready-made way to build and ship a service. A teammate from that background may read it that way.
- **Decision (tentative):** I lean towards "happy path" for my team, because the term is widely known from UX and testing. When failure is part of the loop, one sentence makes the difference clear: dying at a planned point is a step, not an error.

**How to write down a game loop that is not built yet**

- No single name has won for a session-trace-level document written before the game exists. Candidates include "sample play session", a common heading in game design documents, "example of play", from tabletop roleplaying rulebooks, and "experience script".
- **Target session walkthrough** is a useful name because "target" marks it as an intent to compare later with recorded traces.
- The closest established format is the level-design **beat chart**: a table of beats in order, often with an intensity value per beat. Related formats include player journey maps from UX, scenarios from scenario-based design, storyboards and pacing graphs.
- A workable shape has three parts: a setup block saying who the player is, what they know and what the session is for; a table with columns for time, beat, player action, game response, intended feeling, intensity and the design reason; and a few variants, such as a struggling player and a skilled one.
- The happy path and the walkthrough serve different steps. The happy path lets a team agree on the steps and their unhappy branches. The walkthrough then checks whether the session feels right minute by minute.

**Open**

- The Hades details in the companion come from memory. They were not checked against the game, so the example shows a format, not facts about Hades.
- Which term my team will adopt is still open.
