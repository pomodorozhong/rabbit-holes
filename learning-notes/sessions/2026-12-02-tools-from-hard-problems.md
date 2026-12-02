# Session record: the tools invented while solving hard problems, 2026-12-02

## Starting point

- **Trigger:** The user had been reading about [riemann-masullo](https://github.com/mccorvie/riemann-masullo), a Lean 4 formalization of Alessandro Maria Masullo's unrefereed, unfinished 940-page draft *The Music of the Primes*, which claims the generalized Riemann hypothesis for the Hecke L-functions of every number field.
- **Already knew:** The user remembered a 3Blue1Brown video saying that a proof is not always the most valuable part of solving a problem, and that the tools invented along the way are. They also half-remembered that Newton invented calculus under unusual circumstances.
- **Wanted to understand:** The user wanted more examples like calculus: tools invented to attack one specific problem that became more valuable than the answer.

## Questions and conclusions

### What is the riemann-masullo project?

- **Understood:** About 90 people and their coding agents are stating the draft in Lean section by section, without assuming the main claim is right or wrong. By late November 2026 about 13,200 theorems were stated. The main claim rests on one unproved step, which is proved in Lean to be equivalent to the main claim itself. 293 printed statements are proved false and kept beside proved corrections. The project describes its own result as a machine-checked account of which parts of the paper hold, whatever happens to the main theorem. Six classical results it needed are now proved in Lean, including Selberg's theorem on zeros of the zeta function on the critical line. This was offered as a current example of the user's idea: the effort leaves reusable tools even if the proof fails.
- **Check:** Covered but not checked by restating.
- **Sources:** The project's README, read on 2026-12-02.

### Did Newton invent calculus during some odd activity?

- **Understood:** Newton developed his "method of fluxions" mostly in 1665 to 1666, while Cambridge was closed because of the plague and he worked alone at his family home in Woolsthorpe. The odd part was the forced isolation. Leibniz developed calculus independently about ten years later and published first, which led to a long dispute over priority. Newton was trying to describe motion and orbits; calculus was the tool he needed to build for that.
- **Check:** Covered but not checked by restating.
- **Sources:** None; general knowledge, unchecked.

### Where does 3Blue1Brown say the proof is not the most valuable part?

- **Understood:** In "There's never been a better time to go into math" (October 2026), Grant Sanderson treats theory building as its own activity, separate from proving theorems. His examples: Galois's group theory mattered far more than the unsolvability of the quintic that prompted it; complex numbers grew out of solving cubic equations; the pursuit of Fermat's Last Theorem built up the theory of elliptic curves, later useful in cryptography. Grothendieck's "rising sea" stands for theory that lifts you between problems instead of solving them one by one. Because machines can now produce proofs, Sanderson suggests treating a proof like a numerical calculation: raw data for building theory, not the goal itself.
- **Check:** Covered but not checked. The user was asked to restate the claim and moved on.
- **Sources:** [The video](https://www.youtube.com/watch?v=LKrwhjOI8Nc), checked against its transcript (around 3:48 to 6:15, 15:08 to 15:46, and 23:11 to 24:00).

### What do mathematicians say about an AI proof of the Riemann hypothesis?

- **Understood:** In "We've been asking: 'What if AI solved the Riemann Hypothesis?'" (November 2026), several unnamed mathematicians answer. Most are already nearly certain the hypothesis is true, so a proof they cannot read would add little, while a hard-to-read but understandable one would make many of them drop everything to explain it. The four color theorem was settled by checking cases by computer and gave no conceptual insight; the speakers doubt the Riemann hypothesis is that kind of problem, because it seems to need new mathematics or a new link between fields. Proof is a check on understanding, not understanding itself.
- **Check:** Covered but not checked.
- **Sources:** [The video](https://www.youtube.com/watch?v=zqzk43bSdDI), checked against its transcript. Its description links an [announcement by Levent Alpöge](https://alpo.ge/remark.pdf), not read.

### What are other examples like calculus?

- **Understood:** Examples offered: Riemann hypothesis work producing the prime number theorem and, through the Weil conjectures, Grothendieck's new geometry; Kummer's ideal numbers from attempts at Fermat's Last Theorem; logarithms (Napier, to ease astronomers' multiplication); probability (Pascal and Fermat, splitting the stakes of an unfinished game); graph theory (Euler, the Königsberg bridges); Fourier series (Fourier, heat flow in metal); Student's t-test (Gosset, judging barley at the Guinness brewery from small samples); Turing machines (Turing, answering Hilbert's decision problem). The shared pattern: the existing mathematics could not even state the problem well, so someone invented a new kind of object, and the object outlived the problem.
- **Check:** Not checked; the session paused here.
- **Sources:** None; general knowledge, unchecked. Verify dates and stories before a write-up.

## The user's views and conclusions

- The user connected the riemann-masullo project, the 3Blue1Brown remark and Newton's calculus as instances of one idea: the tools invented while solving a problem can matter more than the proof.
- The user wants to collect more examples like calculus.

## Set aside

- None.

## Open questions

- Which calculus-like example to explore in depth, or a field in which to look for one.
- Whether the user reads Sanderson's point as new because of AI, or as always true of mathematics.
- What the November 2026 formalization of the Riemann hypothesis is, which the riemann-masullo README tells contributors not to use. It is probably Alpöge's announcement.
- Whether to write up a learning note from this session.
