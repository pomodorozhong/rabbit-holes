# Using Lean to check software designs

**Bottom line:** Teams that use Lean 4 on real software usually prove properties of a model or a reference version that sits beside the production code, then use testing to connect the two. Lean checks that each proof is valid, but you still decide what "correct" means by writing the theorem statements. *(As of 2026-11-29.)*

[Lean 4](https://lean-lang.org/) is both a programming language and a theorem prover. You can write ordinary functions in it, state claims about those functions as **theorems**, and write **proofs** that Lean checks step by step. A proof Lean accepts holds for every possible input, not just the inputs a test tried.

**What did OpenAI's Pando post claim about Lean?**

- [Scaling Git at OpenAI](https://openai.com/index/scaling-git-at-openai/) (November 2, 2026) describes Pando, a new Git backend written in Rust. One paragraph says agents wrote Lean and TLA+ to formalize a "theory of Pando", which the team used to find and fix bugs in the implementation and to prove properties of the system.
- The post does not name the properties it proved, and it does not say the Rust code was generated from the proofs or written after them. The formal model sat beside the implementation and was used to find what the code got wrong.
- The post credits two other checks as well: a conformance test suite against standard Git behavior, and deterministic simulation testing, which found race conditions.
- I started the session thinking these teams prove a design first and then build the code from the proof. The post supports a weaker claim, and that gap led to the rest of this note.

**How can a proof connect to the code that ships?**

| Approach | What is proved | How it reaches production code | Example |
| --- | --- | --- | --- |
| Model the design | A simplified model of the system's behavior | Production code is written separately and checked with tests | Pando, as the post describes it |
| Reference version | A small, executable Lean version of the logic | Production code is tested against the Lean version on random inputs | [Cedar](https://github.com/cedar-policy/cedar-spec) |
| Prove the shipped code | The code that actually runs | The proved code is the production code, written in Lean or translated from Rust | Aeneas, below |

- AWS's Cedar policy language is a published example of the reference-version approach. Its [paper](https://arxiv.org/abs/2403.04651) says the team proved properties of Cedar's design in Lean and used differential random testing to check that the Rust implementation matches the Lean model.
- The guarantees get stronger from top to bottom, and so does the cost. Proving the shipped code is the rarest of the three.

**What does the reference-version workflow look like on a small project?**

1. Pick one small, pure piece of logic: data goes in and data comes out, with no network, files, clock, or UI.
2. Write the simple, obviously correct version in Lean, even if it is slow. This version is the **spec**, the definition of what the code should do.
3. State the properties you care about as theorems.
4. Prove them. An agent can write much of the proof, and Lean either accepts it or rejects it, so you do not have to trust the agent.
5. Write the production code as usual, in whatever language the project uses, as fast or clever as needed.
6. Run **differential testing**: generate many random inputs, run both versions, and fail the build if they ever disagree. This step links the proof to the real code, though only for the inputs it tries.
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

- The effort estimate below comes from general experience and was not checked against sources. Setup takes minutes. Proofs about lists, maps, sorting, and state machines are approachable, especially with an agent's help. Concurrency, I/O, and floating point are much harder. The main thing to learn is how to write good specs.

**Why does the theorem statement matter more than the proof?**

- Lean guarantees that a proof is valid. It cannot tell whether the theorem asks the right question.
- If only `dedup_no_repeats` were stated, a function that drops items would still pass, including one that always returns an empty list, since an empty list has no repeats. `dedup_keeps_all` is what rules that out.
- So when an agent writes the proofs, the human's main job is to read the theorem statements carefully and check that together they say everything "correct" should mean.

**Can Lean code become production Rust, C, or Python code?**

- I found no standard tool that translates Lean into Rust, Python, or TypeScript. Only official Lean sources were checked, so this means "none found", not "none exists".
- Lean itself [compiles to native code](https://lean-lang.org/), and it does so by generating C, which [Lake](https://github.com/leanprover/lean4/blob/master/src/lake/README.md), Lean's build tool, then compiles. A Lean program can therefore ship as it is.
- A Lean function marked with `@[export]` can also be called from any language that can call C functions, which includes Rust, Swift, and Python. The [Lean reference manual](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface/) describes this interface as unstable, so expect some work at the boundary.
- [Aeneas](https://github.com/AeneasVerif/aeneas) goes the other way: it translates Rust into Lean so properties can be proved about the Rust that actually ships. It supports only part of safe Rust, with no `unsafe` code or concurrency yet and a few loop patterns excluded. The [Lean project says](https://lean-lang.org/use-cases/aeneas) Microsoft uses it in porting its SymCrypt cryptography library from C to Rust.

**Does translating Rust into Lean make correctness automatic?**

- No. Aeneas automates the translation only. Someone still has to write the theorem statements, which say what "correct" means, and the proofs, which agents can increasingly write and Lean checks.
- "Proven correct" therefore means "proven to match the statements that were written", and it also relies on Aeneas translating faithfully.
- Compared with differential testing, a proof covers every input, and with Aeneas it applies to the shipped Rust rather than a separate Lean copy.
- **My view:** Rust-to-Lean translation is good enough for what I want. A mostly automatic way to prove code correct is very appealing, as long as I remember that writing and reviewing the spec stays my job.

**When is it worth trying?**

- [The companion checklist](lean-software-design-checklist.md) lists the signs that a piece of code is a good candidate, the signs it is not, and which of the three approaches to start with, with the reasoning behind each item.

**Open**

- Is there a maintained tool that translates Lean into Rust, Python, or TypeScript? A broader search than the official Lean sources is needed.
- Which of my projects has a piece of logic that passes the checklist and would make a good first try?

The [session record](sessions/2026-11-29-lean-software-design.md) keeps the questions, corrections, and limits of what was checked.
