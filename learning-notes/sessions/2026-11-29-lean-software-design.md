# Session record: using Lean in software design, 2026-11-29

## Starting point

- **Already knew:** The user had not said they had used Lean 4. They had heard that several organizations use it to prove that complicated data-handling designs are correct, and understood that those teams then build the production code from the proof. Their example was OpenAI's post on scaling Git.
- **Wanted to understand:** What the detailed workflow looks like when Lean is used this way, and how hard it would be to apply in personal projects.

## Questions and conclusions

### What does the OpenAI Git post say Lean was used for?

- **Understood:** The post describes Pando, a new Git backend written in Rust. One paragraph says agents wrote Lean and TLA+ to formalize a "theory of Pando", which the team used to find and fix bugs in the implementation and to prove properties of the system. It names no specific property and does not say the Rust code was generated from, or written after, the proofs. The post also credits a Git conformance test suite and deterministic simulation testing, which found race conditions.
- **Understood:** A proof can relate to shipped code in three ways: prove a model of the design and test the separate production code; write an executable reference version in Lean, prove properties of it, and test production code against it; or prove the shipped code itself.
- **Check:** Covered but not checked. The user's starting picture, proving first and then building the code from the proof, corresponds most closely to the third way, while the post describes the first.
- **Sources:** [Scaling Git at OpenAI](https://openai.com/index/scaling-git-at-openai/), dated November 2, 2026. The claim that AWS's Cedar policy language follows the second way was made from memory and left unchecked.

### What does the workflow look like, and how hard is it for personal projects?

- **Understood:** The reference-version workflow suits personal projects: pick one small, pure piece of logic; write a simple, obviously correct version in Lean; state the properties that matter as theorems; prove them, with an agent writing most of the proof and Lean checking it; keep the production code in the project's own language; test the two against each other on random inputs in continuous integration; and change the spec first when the design changes. A list-deduplication function served as the example, with two theorems: the output has no repeats, and it contains exactly the input's items.
- **Understood:** Lean checks that a proof is valid, not that the theorem states the right thing, so the human's main job is to read the theorem statements carefully.
- **Check:** Covered but not checked.
- **Sources:** The difficulty estimate (quick setup; pure data logic is approachable; concurrency, I/O, and floating point are much harder; learning to write specs is the real cost) came from general experience and was not checked.

### Is there a compiler from Lean to Rust, C, or Python?

- **Understood:** No standard Lean-to-Rust, Python, or TypeScript translator was found in the sources checked, which is not proof that none exists. Lean compiles to native code, so a Lean function can itself be the production code, either as a Lean program or exported with `@[export]` and called from any language that can call C. Going the other way, Aeneas translates a subset of safe Rust into Lean so that properties can be proved about the Rust that ships.
- **Check:** Covered but not checked.
- **Sources:** [lean-lang.org](https://lean-lang.org/) says Lean compiles to native code. The [Lean reference manual's FFI section](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface/) documents `@[export]` and describes the interface as unstable. The [Aeneas repository](https://github.com/AeneasVerif/aeneas) describes a subset of safe Rust, without unsafe code or concurrency. The [Lean use-case page on Aeneas](https://lean-lang.org/use-cases/aeneas) says Microsoft uses it in porting SymCrypt from C to Rust; Microsoft's own post was not read. Whether Lean's backend goes through generated C was not confirmed by the pages read.

### Does translating Rust into Lean make correctness proofs automatic?

- **Understood:** The user first took Rust-to-Lean translation as an automatic way to prove code correct. This was corrected: only the translation is automatic. Someone still writes the theorem statements, which define what "correct" means, and the proofs, which an agent can now largely write and Lean checks. A proof means the code matches the statements written, and it relies on the translation being faithful. Compared with testing, a proof covers every input and, with Aeneas, applies to the shipped Rust rather than a separate reference version.
- **Check:** The user was asked what bug could ship if only the no-repeats theorem were proved, and acknowledged the explanation without answering. The answer, a function that drops items or even returns an empty list, was then given. Covered but not checked.

### When is it a good time to try this approach?

- **Understood:** A checklist was given from the agent's judgment, not from sources. Good signs: pure data-in, data-out logic; bugs that would be costly or silent; rules that are easy to state but hard to get right; tests that keep missing edge cases; properties that fit in one sentence each; stable, long-lived code; and a small piece that can be isolated. Poor fits: mostly UI, I/O, timing, or network behavior; requirements that change weekly; heavy floating point; concurrency or unsafe Rust; and "correct" being a matter of taste. The reference version with testing is the default first step; Aeneas suits safe Rust when a proof about the shipped code is wanted; Lean as production code suits a small module called through C.
- **Check:** Not checked.

## The user's views and conclusions

- The user considers translating Rust into Lean good enough for their purposes, and finds the prospect of mostly automatic correctness proofs very appealing, while accepting the correction that the specification and its review stay with them.

## Set aside

- Applying the checklist to one of the user's own projects was offered and not taken up in this session.

## Checked during the write-up

- AWS Cedar does follow the reference-version approach: its [cedar-spec repository](https://github.com/cedar-policy/cedar-spec) holds a Lean formalization of Cedar with proofs about it, plus differential randomized testing, and the [Cedar paper](https://arxiv.org/abs/2403.04651) says the team proved properties of Cedar's design in Lean and used differential random testing to check that the implementation matches the model.
- Lean's compiler does generate C: the [Lake README](https://github.com/leanprover/lean4/blob/master/src/lake/README.md) describes compiling "the C source files generated by `lean`".

## Open questions

- Is there any maintained tool that translates Lean into Rust, Python, or TypeScript?
- Which of the user's projects has a piece of logic that passes the checklist?
