# Session traces and happy paths in game design

The definitions below were checked against the linked sources on 2026-12-01. Most come from glossaries, design blogs and one research paper rather than formal standards, so the terms vary between writers.

**What a UX happy path looks like**

Buying a product online while already signed in, with a card saved:

1. Search for the product.
2. Open the product page.
3. Add it to the cart.
4. Go to checkout.
5. Confirm the saved address and card.
6. See the confirmation page.

- This list is a happy path: a default scenario with no exceptional or error conditions ([Wikipedia](https://en.wikipedia.org/wiki/Happy_path)). The user has what they need, makes no mistakes and meets no problems.
- Its steps are written as a short numbered list like this one, the same way process steps are written in a use case ([Wikipedia](https://en.wikipedia.org/wiki/Happy_path)).
- What it leaves out matters as much as what it includes. An item out of stock, a declined card or an abandoned cart are edge cases, or unhappy paths, which need their own design.
- In testing, a happy path test uses known input, runs without errors and produces the expected output ([Wikipedia](https://en.wikipedia.org/wiki/Happy_path)).

**Why a session trace is not what I want**

- I started from the idea of a session trace because I wanted that level of detail for a game loop or player journey that is not built yet.
- "Session trace" has no fixed definition that I could find, so a teammate may not know what I mean by it. The nearest research term is **play trace**: a record of a player's in-game actions and states, collected through game telemetry ([Canossa, Nguyen and Seif El-Nasr, 2016](https://dl.digra.org/index.php/dl/article/download/792/792)).
- A recorded trace needs a built game and real players, so it cannot describe a loop that does not exist yet.
- The other way to read "session trace" is a designed, moment-by-moment walkthrough of one imagined session, from launching the game to quitting. This reading comes from the session's discussion, not from a source. Unlike a happy path, it covers a whole sitting rather than one task, and it adds time, feelings and pacing to the steps.
- The established game design format for planning at that level is the **beat chart**, or beat map. Nick Filatov describes it as "a one-page document that describes the structure of the game as a whole", with fields per location such as extra mechanics, story events, what the player learns, approximate playing time and content lists ([Game Developer, 2015](https://gamedeveloper.com/design/beat-chart-game-designer-s-best-friend)). Level designers also use beat maps to pace a level and mark its moments of intensity ([Feycrowns devlog](https://feycrowns.itch.io/designproject/devlog/305385/finding-the-groove-with-beat-maps)).
- **Decision:** I use a happy path instead, written for the game loop. A designed walkthrough or a beat chart tracks many dimensions at once, such as time, feelings, intensity and content, and most of them are not useful to me. A happy path keeps only the steps and their branches.

**What game designers call a happy path**

- No single term is official, and three names overlap.
- **Critical path** comes from engineering and project management. In games it is "the minimum necessary path that gets the players to the goal" ([The Angry GM](https://theangrygm.com/pretty-good-dungeon-critical-paths/)), or the minimum actions needed to complete the game ([How to Make an RPG glossary](https://howtomakeanrpg.com/r/glossary.html)).
- **Golden path** names the best route rather than the shortest one. It includes the critical path but can wander into optional content that improves the experience ([The Angry GM](https://theangrygm.com/pretty-good-dungeon-critical-paths/)). Game Developer describes it as the series of decisions players take to experience what the designer intended ([Game Developer, 2019](https://www.gamedeveloper.com/design/troll-games-design-a-golden-path)).
- **Happy path** is the UX and testing term itself, and "golden path" is listed as a slang synonym for it ([Wikipedia](https://en.wikipedia.org/wiki/Happy_path)). I found no source on how often game teams use "happy path".
- In software platform engineering, Spotify uses "Golden Path" for the "opinionated and supported" way to build something, such as a backend service ([Spotify Engineering, 2020](https://engineering.atspotify.com/2020/8/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem)). A teammate from that background may read "golden path" that way.
- **Decision (tentative):** I lean towards calling it "happy path" for my team, because the term is widely known from UX and testing.

**How to write a happy path for a game loop that is not built yet**

- A game happy path has the same parts as a UX one: the task and what counts as success, the assumptions about the player, the numbered steps, and the unhappy paths that branch off at particular steps.
- The steps can be drawn as a flow chart, with the happy path in one column and each unhappy path joined by a dashed arrow to the step it leaves from.
- The assumptions take the place of "the user has what they need": who the player is, what they already know, and how they play, such as following on-screen prompts.
- Success can be learning something rather than finishing something. In a game built around dying and retrying, a new player's first session succeeds when they understand that death keeps their progress, not when they win.
- Failure can therefore be a planned step. In UX, an error is off the happy path; in such a game, the first death sits on the path, and one sentence to a teammate makes this clear.
- The [companion Hades example](12-hades-starter-happy-path-zh-hant.md), in Traditional Chinese, writes a new player's first session of Hades this way, as if the game were still a design on paper.

**Open**

- The Hades details in the companion come from memory. They were not checked against the game, so the example shows a format, not facts about Hades.
- Which term my team will adopt is still open.
