# Checklist: is this code a good first Lean project?

Use this list to decide whether a piece of code is worth checking with Lean 4, and which approach to start with. The approaches and the `dedup` example come from [the learning note on Lean 4 proofs for software](11-lean4-proofs-for-software.md). The items reflect judgment from general experience rather than measured results, so treat them as a starting point. *(As of 2026-11-29.)*

## Checklist

**Good signs** (the more you tick, the better the fit)

- [ ] **G1. Pure logic:** data goes in and data comes out, with no network, files, clock, or UI.
- [ ] **G2. Costly or silent bugs:** a mistake would lose data, corrupt state, get money wrong, or break sync without anyone noticing.
- [ ] **G3. Easy to state, hard to get right:** merging, diffing, undo/redo, state machines, parsers, or permission checks.
- [ ] **G4. Tests keep missing cases:** bugs keep turning up in the same function despite its tests.
- [ ] **G5. Properties fit in a sentence:** you can state two or three properties in one plain sentence each.
- [ ] **G6. Stable and long-lived:** the logic will not change much soon and will be used for a while.
- [ ] **G7. Small and separable:** the piece can be cut out from the rest of the program, ideally a few hundred lines or less.

**Poor fits** (any one of these is a reason to wait or pick another piece)

- [ ] **P1. Mostly effects:** the logic is mainly UI, I/O, timing, or network behavior.
- [ ] **P2. Moving requirements:** what the code should do still changes week to week.
- [ ] **P3. Floating point:** the results depend heavily on floating point math.
- [ ] **P4. Concurrency or unsafe Rust:** the code relies on threads, shared state, or `unsafe` blocks.
- [ ] **P5. Taste:** "correct" is a judgment call, as with a layout or a recommendation.

**Which approach to start with**

- [ ] **A1. Prove a Lean copy:** the default first step, for any language, with differential testing linking the copy to your code.
- [ ] **A2. Prove the shipped Rust with Aeneas:** when the logic is already in safe Rust and you want a proof about the code you ship.
- [ ] **A3. Ship the Lean code:** when the piece can be its own small module, run as a Lean program or called through C.

## Why each check matters

**G1. Pure logic.** A proof is about what a function returns for a given input. When a function also reads files, waits on the network, or checks the clock, those effects have to be modeled before anything can be proved, and building that model is often harder than the logic itself. Pure functions can be stated and proved directly, which keeps the first project cheap.

**G2. Costly or silent bugs.** Writing a spec and its theorems takes real time, so it pays off where a bug is expensive. Silent bugs matter most, because a crash gets noticed and fixed, while quietly lost or corrupted data can go unseen until it is too late to recover.

**G3. Easy to state, hard to get right.** Lean works best when the property is short and the code is tricky. "Merging two edit histories never loses an edit" is one sentence, but the code that does it has many edge cases. That gap between a simple promise and a complicated implementation is where a proof finds bugs that review and tests miss.

**G4. Tests keep missing cases.** A test checks only the inputs someone thought to try. When bugs keep appearing in the same function, the problem is usually inputs nobody imagined. A proof covers every input, so it targets exactly this weakness.

**G5. Properties fit in a sentence.** The theorem statements are the part a human must get right, because Lean checks the proof but not whether the statement says what you meant. Short, plain properties are easy to review, and a missing one is easier to notice. If you cannot say what "correct" means in a sentence, the spec will be hard to trust.

**G6. Stable and long-lived.** When the code changes, its spec and proofs have to change with it. If the logic keeps moving, you pay that cost again and again. Stable code lets one round of proving keep paying off.

**G7. Small and separable.** A small piece keeps the spec short and the proofs manageable, and it makes the first try a weekend experiment rather than a rewrite. It also needs a clear boundary: differential testing has to call both versions with the same inputs, and Aeneas or `@[export]` works best on a self-contained module.

**P1. Mostly effects.** If most of the behavior is in drawing a screen, talking to a server, or timing, there is little pure logic left to prove. Tests, simulation, and manual checks give more for the effort there. The Pando post is a reminder that even a team using Lean relied on simulation testing to find its race conditions.

**P2. Moving requirements.** A spec states what the code should do. While that is still being decided, a spec freezes guesses, and every change means rewriting theorems and proofs. Wait until the behavior settles.

**P3. Floating point.** Floating point numbers round at every step, so familiar rules such as `(a + b) + c = a + (b + c)` do not always hold. Proofs about floating point results are much harder than proofs about integers, lists, or maps, and they are not a good place to learn.

**P4. Concurrency or unsafe Rust.** Concurrent code can interleave in a huge number of ways, and proving it correct needs specialized reasoning that is much harder than proving a pure function. Aeneas also does not support `unsafe` code or concurrency yet, so this kind of Rust cannot be translated into Lean with it.

**P5. Taste.** A proof needs a precise statement to prove. When the right answer is a matter of judgment, there is nothing precise to state, and user feedback is the better check.

**A1. Prove a Lean copy.** It works with any production language, needs no translation tool, and keeps the Lean part small and simple. The trade-off is that the link between the proof and the real code is only as strong as the random inputs tried. AWS's Cedar project uses this approach, which shows it scales beyond toy examples.

**A2. Prove the shipped Rust with Aeneas.** Translating the Rust you ship into Lean means the proof is about the real code, not a copy, so there is no gap left for testing to cover. In exchange, the code must stay inside the part of safe Rust that Aeneas supports, and you rely on its translation being faithful.

**A3. Ship the Lean code.** When the proved function is the one that runs, there is no gap between them at all. The cost is at the boundary: the Lean reference manual describes the C interface as unstable, and passing data between Lean and another language takes extra work, so this suits a small, self-contained module best.
