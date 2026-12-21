# Learning notes

Compact notes from learning sessions and earlier research. Each note answers a few questions and keeps its sources and open questions nearby. Companion experiments can stay with a note while they are being explored or reviewed. Notes distilled from existing material do not require a session record; summaries of actual learning sessions are in [`sessions/`](sessions/).

[`topics/`](../topics/) is reserved for polished, fully reviewed documents and compact, interesting experiments. A note can be developed and reviewed for promotion there later.

The two-digit filename prefix follows the order in which each note subject was merged. Companion files for the same subject share one prefix, so they stay together when the directory is sorted by name.

## Notes

- [MLX vs oMLX](01-mlx-vs-omlx.md)
  - Is oMLX a faster version of MLX?
  - Where does oMLX's speed come from, and when does it help?
  - Does oMLX cover Whisper, TTS, image, video, or music generation?
- [Milestones in Running Lean](02-running-lean-milestones.md)
  - What counts as a milestone in *Running Lean* (3rd edition), and how is it set?
  - Are milestones only customer counts, or also stages such as Problem/Solution Fit?
  - What would the milestones look like for an indie iOS app or an indie game?
  - Do game sales really spike at launch?
- [Performant 2.5D VTubing on macOS](03-vtubing-pipeline-tech-stack.md)
  - Why might 2.5D preserve a convincing 3D effect at lower runtime cost?
  - What belongs in the complete webcam-to-OBS pipeline?
  - How can painterly toon, 1-bit, and comic-print rendering share one puppet?
- [Why Guoyu TTS can still sound like Putonghua](04-guoyu-voice-cloning.md)
  - Why can a model claim Guoyu support yet still sound closer to Putonghua?
  - Where is the gap between correct Traditional Chinese text and a convincing Guoyu voice?
  - Is training one specific voice realistic, and which Guoyu-oriented or trainable base best fits that goal?
  - What fallback and evaluation checklist can guide the search for a convincing local Guoyu voice?
- [How image watermarks work](05-ai-image-watermarks.md)
  - How can image changes carry bits without a visible label?
  - What do repetition, strength, compression, and cropping change?
- [How text watermarks work](05-ai-text-watermarks.md)
  - How can ordinary token choices carry a hidden statistical signal?
  - Why do passage length and rewriting affect detection?
- [Watermarks and provenance](05-ai-watermarks-and-provenance.md)
  - What do an embedded watermark and a signed provenance record each tell us?
  - What can we conclude when a signal or credential is missing?
- [Using subagents to reduce token cost](06-subagents-for-token-savings.md)
  - How can a Claude Code or Codex skill launch a subagent with a narrower context or cheaper model?
  - Is `fork_turns: "none"` portable between the two products?
  - Which of my existing skills, including commit and issue/PR filing, could benefit, and why?
- [ASICs and Local LLMs](07-llm-asics-and-local-inference.md)
  - What does an ASIC gain for LLM inference, and can it reduce local memory use?
  - What do current ASIC comparisons with GPUs measure, and how large are the gains?
  - How do their architectures differ, how long does a new ASIC take to make, and when were its speed results reported relative to the model release?
  - Could a frontier model such as Opus 5.5 run on an iPhone?
- [How mumble speech can drive a 3D puppet](08-mumble-voice-generator.md)
  - How can invented sounds, timing, and pitch make fictional speech feel like a language?
  - Why can generated speech share movement cues with a puppet, and how does live audio differ?
  - What does klattsch's moving face demonstrate, and where does the implementation difficulty lie?
  - Why use a browser experiment, and how do portability and streaming change the problem?
- [Project-start handoff: mumble voice and 3D puppet system](08-mumble-voice-generator-handoff.md)
  - What should a new implementation session build first?
  - Which choices can the implementing agent make, what must it verify, and where should it stop?
- [Clearing YouTube playlists with a Chrome Snippet](09-youtube-playlist-cleanup.md)
  - Were the earlier cleanup failures caused by the bookmarklet format or its script?
  - How do Console and saved Snippets help with debugging and reuse?
  - How does the companion script target Watch Later or another playlist, and what still needs checking?
- [Understanding p-values through a gacha drop rate](10-p-values.md)
  - What probability does a p-value measure, and why include outcomes beyond the observed one?
  - When would 300 pulls give statistically significant evidence against an advertised 2% rate?
  - How should a scientific paper interpret statistical significance alongside effect size and uncertainty?
- [Lean 4 proofs for software](11-lean4-proofs-for-software.md)
  - How can a Lean proof connect to the code that ships, and what did OpenAI's Pando and AWS's Cedar do?
  - What does proving a Lean copy of the logic look like on a small project, and which part stays manual?
  - How does proven logic reach a project written in Rust, Swift, or Python?
- [Checklist: is this code a good first Lean project?](11-lean4-proofs-for-software-checklist.md)
  - Which signs show that a piece of code is a good or poor fit for checking with Lean?
  - Which approach should a first project start with, and why does each check matter?
- [Session traces and happy paths in game design](12-session-traces-and-happy-paths.md)
  - What does a UX happy path look like?
  - Why is a session trace not the right format for planning a game loop, and what do game designers call a happy path?
  - How can a happy path describe a game loop that is not built yet, including planned failure?
- [Example: a Hades starter happy path (Traditional Chinese)](12-hades-starter-happy-path-zh-hant.md)
  - What do a happy path and its unhappy paths look like for a new player's first session in a game?
- [Moving past bite-sized agent PRs](13-moving-past-bite-sized-agent-prs.md)
  - How can I give agents bigger tasks without losing code quality, and which reviews can checks take over?
  - Why doesn't parallel work (Osmani's 5x) fit serial, taste-heavy projects, and what levers remain?
- [Prompt templates: ask big, then trim](13-ask-big-then-trim-prompts.md)
  - What do the four prompts for asking big, fanning out, trimming, and closing out look like?
  - Where does each step stop for a person's judgment?
- [Why an include guard can't fix a C++ header cycle](14-cpp-header-dependencies.md)
  - What does an include guard fix, and why does a header cycle still fail with one?
  - How do forward declarations break the cycle?
  - Should a project use `#ifndef` or `#pragma once`?
  - How can I diagnose the next header failure?
