# Lean 4 proofs for software

**Bottom line:** Teams that use Lean 4 on real software usually prove properties of a model or a Lean copy of the logic, then use testing to show that the production code behaves the same way. Lean checks every proof, but you still decide what "correct" means by writing the theorem statements. *(As of 2026-11-29.)*

[Lean 4](https://lean-lang.org/) is both a programming language and a theorem prover. You can write ordinary functions in it, state claims about those functions as **theorems**, and write **proofs** that Lean checks step by step. A proof that Lean accepts holds for every possible input, not just the inputs a test tried.

**How can a proof connect to the code that ships?**

- A proof is only useful for software if something links it to the code that actually runs. There are three common ways to make that link. The short names below are mine, not standard terms.

| Approach | Lean proves things about… | You trust the shipped code because… | Example |
| --- | --- | --- | --- |
| Prove a model | a simplified model of the design | tests and review check that the code follows the model | Pando |
| Prove a Lean copy | a small, runnable Lean version of the logic | random inputs give the same answers in both versions | Cedar |
| Prove the shipped code | the code that actually runs | it is the same code | Aeneas, or Lean as production code |

- [OpenAI's post on scaling Git](https://openai.com/index/scaling-git-at-openai/) (November 2, 2026) describes Pando, a Git backend written in Rust. It says agents wrote Lean and TLA+ to formalize a "theory of Pando", which the team used to find and fix bugs in the implementation and to prove properties of the system. The post does not say which properties were proved, or that the Rust code was generated from the proofs. It also credits a Git conformance test suite and simulation testing, which found race conditions.
- AWS's Cedar policy language keeps a [Lean model with proofs about it](https://github.com/cedar-policy/cedar-spec), and the team runs "differential randomized testing" between that model and the Rust implementation. The [Cedar paper](https://arxiv.org/abs/2403.04651) describes proving important properties of Cedar's design in Lean.
- Moving down the table, the proof gets closer to the real code, so the guarantee gets stronger, and so does the cost.

**What does the "prove a Lean copy" workflow look like on a small project?**

1. Pick one small, pure piece of logic: data goes in and data comes out, with no network, files, clock, or UI.
2. Write the simple, obviously correct version in Lean, even if it is slow. This version is the **spec**, the definition of what the code should do.
3. State the properties you care about as theorems.
4. Prove them. An agent can write much of the proof, and Lean either accepts it or rejects it, so you do not have to trust the agent.
5. Write the production code as usual, in whatever language the project uses, as fast or clever as needed.
6. Run **differential testing**: generate many random inputs, run both versions, and fail the build if they ever disagree. This links the proof to the real code, though only for the inputs it tries.
7. When the design changes, update the spec and its theorems first, then the code.

For example, a function that removes duplicates from a list of IDs could have this spec and two theorems (the proofs, which go after `by`, are left out):

```lean
def dedup : List Nat → List Nat
  | [] => []
  | x :: xs => if x ∈ xs then dedup xs else x :: dedup xs

theorem dedup_no_repeats (l : List Nat) : (dedup l).Nodup := by ...
theorem dedup_keeps_all (l : List Nat) (x : Nat) : x ∈ dedup l ↔ x ∈ l := by ...
```

The first theorem says the output has no repeats. The second says an item is in the output exactly when it was in the input.

- The effort estimate here comes from general experience and was not checked against sources. Setup takes minutes. Proofs about lists, maps, sorting, and state machines are approachable, especially with an agent's help. Concurrency, I/O, and floating point are much harder. The main thing to learn is how to write good specs.

> **Notice: only part of this is automatic.** Agents can increasingly write the proofs, and tools such as Aeneas (below) can translate code into Lean, but no tool writes the theorem statements. They are where you say what "correct" means, and Lean only checks that a proof matches them. If `dedup_keeps_all` were missing, a function that always returns an empty list would still pass `dedup_no_repeats`. So "proven correct" means "proven to match the statements you wrote", and the part of the work that stays yours is writing those statements and reading them carefully.

**How does proven logic reach a project written in another language?**

- No standard tool translates Lean into Rust, Python, or TypeScript, at least none that the official Lean sources mention. Proven logic reaches production in one of three other ways.
- **Ship the Lean code itself.** Lean [compiles to native code](https://lean-lang.org/) by generating C, which [Lake](https://github.com/leanprover/lean4/blob/master/src/lake/README.md), Lean's build tool, then compiles. A Lean program can therefore ship as it is.
- **Call Lean from your project.** A Lean function marked with `@[export]` can be called from any language that can call C functions, which includes Rust, Swift, and Python. The [Lean reference manual](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface/) describes this interface as unstable, so expect some work at the boundary.
- **Translate your Rust into Lean.** [Aeneas](https://github.com/AeneasVerif/aeneas) turns Rust code into Lean definitions, so the proofs are about the Rust that actually ships rather than a separate copy. It supports only part of safe Rust, with no `unsafe` code or concurrency yet and a few loop patterns excluded. The [Lean project says](https://lean-lang.org/use-cases/aeneas) Microsoft uses it in porting its SymCrypt cryptography library from C to Rust.
- **My view:** translating Rust into Lean is good enough for what I want, as long as I remember that writing and reviewing the theorem statements stays my job.

**When is it worth trying?**

- [The companion checklist](11-lean4-proofs-for-software-checklist.md) lists the signs that a piece of code is a good candidate, the signs it is not, and which approach to start with, with the reasoning behind each item.

**Open**

- Is there a maintained tool that translates Lean into Rust, Python, or TypeScript? A broader search than the official Lean sources is needed.
- Which of my projects has a piece of logic that passes the checklist and would make a good first try?

The [session record](sessions/2026-11-29-lean-software-design.md) keeps the questions, corrections, and limits of what was checked.
