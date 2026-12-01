# Session traces and happy paths in game design

The explanations here come from general design knowledge and were not checked against sources during the session. Treat the definitions and naming as common usage, not as fixed standards.

**What a UX happy path looks like**

Buying a product online while already signed in, with a card saved:

1. Search for the product.
2. Open the product page.
3. Add it to the cart.
4. Go to checkout.
5. Confirm the saved address and card.
6. See the confirmation page.

- This list is a happy path: the shortest successful route through one task, for a user who has what they need, makes no mistakes and meets no problems.
- It is usually written as a short numbered list like this one, or drawn as a straight-line flow with one box per screen or action.
- What it leaves out matters as much as what it includes. An item out of stock, a declined card or an abandoned cart are edge cases, or unhappy paths, and teams design them after the happy path is agreed.
- Teams use the happy path to agree on the core flow, as a baseline for counting steps or time, and often as the first usability test script and the first automated end-to-end test.

**Why a session trace is not what I want**

- I started from the idea of a session trace because I wanted that level of detail for a game loop or player journey that is not built yet.
- "Session trace" is not a standardized game design term, so a teammate may not know what I mean by it. It is used in two ways.
- A **recorded session trace** is the log of what one real player did in one session, taken from telemetry or a playtest. It needs a built game and real players, so it cannot describe a loop that does not exist yet.
- A **designed session trace** is a moment-by-moment walkthrough of one imagined session, from launching the game to quitting. Unlike a happy path, it covers a whole sitting rather than one task, and it adds time, feelings and pacing to the steps.
- **Decision:** I use a happy path instead, written for the game loop. It is a format my teammate is likely to recognise, and it states the steps and their branches without the extra layers of a designed trace.

**What game designers call a happy path**

- No single term is official, and three names overlap.
- **Critical path** names the route a player must take to finish a level, quest or game. Optional content is off it, and the name is common in level design, quest design and walkthroughs.
- **Golden path** names the intended, ideal route through an experience. It appears in level design and in QA, where "golden path testing" means playing straight through the intended route first.
- **Happy path** is used directly by many game QA teams.
- In software platform engineering, "golden path" means something unrelated: a recommended, ready-made way to build and ship a service. A teammate from that background may read it that way.
- **Decision (tentative):** I lean towards calling it "happy path" for my team, because the term is widely known from UX and testing.

**How to write a happy path for a game loop that is not built yet**

- A game happy path has the same parts as a UX one: the task and what counts as success, the assumptions about the player, the numbered steps, and the unhappy paths that branch off at particular steps.
- The steps can be drawn as a flow chart, with the happy path in one column and each unhappy path joined by a dashed arrow to the step it leaves from.
- The assumptions take the place of "the user has what they need": who the player is, what they already know, and how they play, such as following on-screen prompts.
- Success can be learning something rather than finishing something. In a game built around dying and retrying, a new player's first session succeeds when they understand that death keeps their progress, not when they win.
- Failure can therefore be a planned step. In UX, an error is off the happy path; in such a game, the first death sits on the path, and one sentence to a teammate makes this clear.
- As in UX, the team agrees on the happy path first, then designs the unhappy paths.
- The [companion Hades example](12-hades-starter-happy-path-zh-hant.md), in Traditional Chinese, writes a new player's first session of Hades this way, as if the game were still a design on paper.

**Open**

- The Hades details in the companion come from memory. They were not checked against the game, so the example shows a format, not facts about Hades.
- Which term my team will adopt is still open.
