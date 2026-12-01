# Session record: session traces in game design, 2026-12-01

## Starting point

- **Already knew:** The user knew the UX idea of a happy path. Familiarity with the game design term "session trace" was not established.
- **Wanted to understand:** The user wanted to know what a session trace is and whether it matches a UX happy path. They then wanted a name and format for a trace-level walkthrough of a game loop not yet built, and a worked example to share with a teammate.

## Questions and conclusions

### What is a session trace?

- **Understood:** The term is not standardized. It is used for a designed, moment-to-moment walkthrough of one imagined session, and for a recorded log of what one real player did in one session.
- **Check:** Covered but not checked by restating.
- **Sources:** None; explained from general knowledge and unchecked.

### Is it the game design equivalent of a happy path?

- **Understood:** Only partly. The closer counterpart is the golden path, also called the critical or intended path. A designed session trace resembles a happy path because it describes the intended experience. It differs because it spans a whole sitting, includes feelings and pacing, and can place failure inside the intended loop. A recorded trace shows real behaviour and is compared against the designed one.
- **Check:** Covered but not checked. The user's next question built on the distinction.
- **Sources:** None; unchecked.

### What should a walkthrough of an unbuilt loop be called, and does a format exist?

- **Understood:** No single name has won. Candidates were "sample play session", "target session walkthrough", "example of play" and "experience script". "Target session walkthrough" was recommended, because "target" marks it as an intent to compare with real traces later. The closest established format is the level-design beat chart; player journey maps, scenarios from scenario-based design, storyboards and pacing graphs are related. The suggested shape is a setup block, a beat table and variants for other kinds of session.
- **Check:** Covered but not checked by restating.
- **Sources:** None; studio attributions for beat charts are from memory and unchecked.

### What does a worked example look like?

- **Understood:** A Markdown example used Hades, written as if it were still a design on paper. It was refocused from a mid-game run to a new player's first 45 to 60 minutes, where the first death is the key beat. Its table columns are Time, Beat, Player does, Game responds, Player feels, Intensity and Why it's here. It adds open questions, variants for weaker and stronger players, writing rules and a blank template.
- **Check:** Produced as a deliverable. Hades details such as the opening and when the Mirror of Night is given were not checked.
- **Sources:** None checked.

### What does a typical UX happy path look like?

- **Understood:** A happy path is the shortest successful route through one task, for a user who has what they need and makes no mistakes. It is usually a short numbered list or a straight-line flow. An online checkout with a saved card served as the example. Edge cases and unhappy paths, such as a declined card, are designed after it. Compared with a session trace, it covers one task, lists steps without feelings or pacing, and ends at task success.
- **Check:** The user was asked to predict which checkout steps would branch into unhappy paths and moved on without answering, so this is covered but not checked.
- **Sources:** None; general knowledge, unchecked.

### What does a happy path look like in game design?

- **Understood:** The Hades example was rewritten as a task, assumptions, ten numbered steps, a success condition and an unhappy-path table keyed to steps, and then drawn as a flow chart. The key difference from UX is that dying to the first boss sits on the path, because success for a first session is learning the loop, not escaping.
- **Check:** Produced as a deliverable, not checked by restating. Hades details remain from memory.
- **Sources:** None checked.

### What is the game design name for a happy path?

- **Understood:** No single official term exists. "Critical path" names the route required to finish a level, quest or game. "Golden path" names the intended, ideal route, and appears in level design and QA. Game QA teams also use "happy path" directly. In software platform engineering, "golden path" means an unrelated recommended way to build and ship services.
- **Check:** The user responded by choosing a term, which suggests the distinction was followed; it was not restated.
- **Sources:** None; general knowledge, unchecked, and how often each term is used was not measured.

## Checks during the write-up

- On 2026-12-01, at the user's request, the note's definitions were checked against sources: [Wikipedia on happy path](https://en.wikipedia.org/wiki/Happy_path), [The Angry GM on critical and golden paths](https://theangrygm.com/pretty-good-dungeon-critical-paths/), [How to Make an RPG glossary](https://howtomakeanrpg.com/r/glossary.html), [Game Developer on golden paths](https://www.gamedeveloper.com/design/troll-games-design-a-golden-path), [Spotify Engineering on Golden Paths](https://engineering.atspotify.com/2020/8/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem) [G-Player (DiGRA and FDG 2016) on play traces](https://dl.digra.org/index.php/dl/article/download/792/792), and for beat charts [Game Developer (Filatov, 2015)](https://gamedeveloper.com/design/beat-chart-game-designer-s-best-friend) and a [Feycrowns devlog](https://feycrowns.itch.io/designproject/devlog/305385/finding-the-groove-with-beat-maps).
- No source was found for a fixed meaning of "session trace", for game QA teams using "happy path", or for "golden path testing" as a QA practice. The last two were removed from the note, and the designed-walkthrough reading of "session trace" is marked as coming from the session. Claims that teams use a happy path as a baseline for counting steps or as a first usability script were also removed as unchecked.

## The user's views and conclusions

- The user wants trace-level granularity for a player journey that is not implemented yet.
- The user chose a famous-game example as the way to show a teammate the expected document.
- The user preferred the example as Markdown and focused on the starter experience.
- The user leans towards "happy path" as the term their teammate would recognise, as a tentative choice.
- During the write-up, the user decided to focus only on the happy path and concluded that a session trace is not the format they want. The user's main reason is that a session trace carries too many dimensions that are not useful to them. The user did not recall the beat chart from the session but asked to keep it in the note, where it is now cited as the established format for detailed pacing plans.

## Set aside

- A shared-document version of the example was started and then dropped in favour of Markdown.

## Open questions

- Should the Hades details be checked before sharing, or should the example be presented only as a format?
- Will "target session walkthrough" be the name the team adopts?
