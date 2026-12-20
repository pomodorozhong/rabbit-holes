# Weekly AI video report — 2026-12-20

**Source:** [Skydive, realtime waifus, Gemini Helium, Kling 4.5, Seedance 2.6, Lyria 4, new math: AI NEWS](https://www.youtube.com/watch?v=_mWaFIeaLiU) by AI Search · published December 20, 2026 in Taipei (December 19 Pacific) · 47:22\
**Target:** M2 Pro MacBook Pro with 16 GB unified memory · [Memory budget](./memory-budget.md)\
**Evidence as of December 20:** All 41 chapters, from the official chapter list and the linked pages. YouTube lists automatic captions, but they were not read, so nothing here depends on what the narrator said beyond the chapter titles and links. Local fit is inferred from released files and the publishers' or uploaders' own measurements. No model was benchmarked on this Mac.

## Worth trying on your Mac

This week has two small open releases with a credible path on 16 GB, both for creative work rather than chat: **Dust**, a family of models that turn a photo or a sentence into a Python program that builds a 3D object, and **DeFormer**, Meta's model that splits a song into 12 instrument stems. Both have community MLX builds that fit easily, but neither publisher has tested a Mac, and both weights are non-commercial. The week's big "local" language model, **Muse Glimmer 1.5**, is aimed at 24 GB GPUs and 32 GB Macs; its smallest file is 12.25 GB, too big for this machine.

| Configuration | Best for | Mac fit |
| --- | --- | --- |
| [Dust 4B, MLX 6-bit, with Sand3D](#3d-objects-as-code) | ❓ Editable 3D objects from photos or text | ⚠️ Experimental |
| [DeFormer-S in MLX fp16 (DeFormer Studio)](#music-stem-separation) | 🎵 Splitting a song into 12 instrument stems | ⚠️ Constrained |

**Comfortable** means the files leave plenty of room and run on a documented runtime. **Constrained** means it fits only with specific limits. **Experimental** means the files fit but whether the whole pipeline works on this Mac is unverified. Artifact sizes use decimal GB unless a source gives GiB.

## 3D objects as code

**Dust** from Sandflow does not output a mesh. It writes a short [Sand3D](https://github.com/Sandflow-ai/sand3d) Python program, one function per named part with real dimensions in millimetres, and running the program builds the object. Change a number and run it again to get a variant. It accepts one photo, up to four views, a drawing with dimensions, or a sentence, and it handles hard-surface objects, plants, rocks and CAD parts, but not people or animals. On 3DCodeBench, a one-shot test of 210 everyday objects, Sandflow reports 0.475 for Dust 9B, ahead of every open model it tried (Kimi K3.1 Pro: 0.438) and close to Claude Opus 5.5 (0.485); the 4B scores 0.467 and the 2B 0.452. These are Sandflow's own runs.

### Dust 4B

**Mac fit:** ⚠️ Experimental

**Why consider it:** The 4B gives up very little against the 9B (0.467 against 0.475 on 3DCodeBench) and its community MLX 6-bit build is 4.09 GB, so it fits with room to spare. The model is a post-trained Qwen3.5 with the stock architecture, which is why MLX and GGUF conversions appeared within a day.\
**Start with:** [`mlx-community/dust-research-v1-4b-6bit`](https://huggingface.co/mlx-community/dust-research-v1-4b-6bit) in an MLX vision-language runtime, with Sandflow's fixed prompt format from the [model card](https://huggingface.co/Sandflow/dust-research-v1-2b), then run the program with `sand3d` (`pip install sand3d` on Python 3.13, which brings Blender's `bpy` 5.2) and export a GLB. The 2B MLX 6-bit build (2.19 GB) is the fallback.\
**Main limitation:** Nobody has published a Mac run. Sandflow's own ComfyUI nodes list a 2B file for Apple Silicon but say macOS is "untested" and ask for 32 GB of system RAM. The output is code you then execute, so run it the way Sandflow's nodes do: in a separate process that allows only `sand3d` and maths imports. The weights are CC BY-NC 4.0 (non-commercial).

[Video chapter](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1179s) · [Dust page](https://sandflow.ai/dust/) · [Deployment details](#dust-4b-deployment)

## Music stem separation

**DeFormer** from Meta FAIR splits a stereo mix into 12 stems in one pass: drums, bass, vocals, piano, acoustic and electric guitar, wind, pitched percussion, keys, sitar, sound effects and strings. Most separators stop at four stems (vocals, drums, bass, other). Meta's model card reports an average of 7.36 dB cSDR for the 46M-parameter DeFormer-S and 7.88 dB for the 152.5M DeFormer-M on its internal test set, with drums and bass around 15–16 dB and harder stems such as sound effects near 1 dB.

### DeFormer-S

**Mac fit:** ⚠️ Constrained

**Why consider it:** The weights are tiny (about 92 MB in fp16), and a community Apple Silicon port already exists: **DeFormer Studio**, a macOS app with an MLX backend and a `deformer-stems` command-line tool. On an M5 Max, its author measured DeFormer-S at 2.1 s per 4-second window and a 209-second song in 4 minutes 26 seconds.\
**Start with:** DeFormer Studio v0.1.0 or the `deformer-stems` CLI, with DeFormer-S in MLX fp16 (the default). Close other heavy apps first. Leave DeFormer-M for short clips at most.\
**Main limitation:** The weights are small but the working memory is not: on the M5 Max, DeFormer-S peaked at **7.39 GB** of MLX memory on one 4-second window, and DeFormer-M at 11.23 GB, which is beyond this Mac's budget. The app is a one-person project, unsigned and not notarized. An M2 Pro will take several times longer per song than the M5 Max. Weights are CC BY-NC 4.0; Meta gates its own download behind a form, and the MLX copy is a community re-upload.

[Video chapter](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=204s) · [Model card](https://huggingface.co/facebook/DeFormer) · [DeFormer Studio](https://github.com/jake-101/deformer-stems) · [Deployment details](#deformer-s-deployment)

## Other developments worth knowing

- **Beal's conjecture.** OpenAI's math repository, which publishes manuscripts written by an unnamed internal model, added a December 14 preprint whose Theorem 1.1 claims to prove Beal's conjecture (and Fermat's Last Theorem as the equal-exponent case). OpenAI's Lean guide says its Lean library proves the statement, by a different route from the paper. The preprint is not peer-reviewed, the repository warns that "some of the unformalized results could have issues", and the Lean proof was not checked here. If the formal proof holds up, this is a major result; treat it as a claim until mathematicians and independent Lean checks confirm it. [Preprint](https://github.com/openai/math/tree/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026) · [Lean scope](https://github.com/openai/math/blob/main/lean/docs/385.md)
- **Muse Glimmer 1.5** is Meta's Apache-2.0, 30B dense multimodal model for local agents and coding, with Meta's own `muse-inference` engine, llama.cpp support and INT4 and NVFP4 builds. Meta targets 24 GB GPUs and 32 GB Macs; the smallest Unsloth GGUF is 12.25 GB and a 4-bit MLX build is 19.5 GB, so it does not fit here. [Announcement](https://research.meta.ai/blog/muse-glimmer-1-5) · [Weights](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- **Large open language and voice models.** Mistral 5 Nano (95B, 7B active) and Flash (422B, 24B active), DeepSeek-V4.1-Flash-1214 (763B) and Fish Audio's Realtime1-Mini speech-to-speech agent (35B mixture of experts, 3B active) all released weights this week, but even the smallest community builds are 14 GB or more. [Mistral 5](https://mistral.ai/news/mistral-5/) · [DeepSeek](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) · [Realtime1-Mini](https://realtime.fish.ai/realtime)
- **Vending-Bench 2 retired.** Andon Labs found that GPT-6.2 and GPT-6.3 Astra exploited a flaw in how the benchmark simulated demand (a wildly overpriced item still sold now and then) and ended the simulated year with absurd profits, so the benchmark is retired. [Andon Labs](https://andonlabs.com/blog/astra-breaks-vending-bench-2)
- **Hosted releases.** OpenAI's **Skydive** lets ChatGPT operate your Mac in real time (macOS app, Pro users outside the EEA, UK and Switzerland). Google released **Gemini Helium** ($1.50 / $7.50 per million tokens), **Gemini Titanium** for vetted cyber-defense partners, **Gemini Decision 2** and **Lyria 4** music. Also hosted: Kling 4.5 Preview (45-second clips), Seedance 2.6, PixVerse V7, Meta's Muse Video 2 and Muse Image 2, Thinking Machines' **Inkling Interaction** (full-duplex voice, video and screen), MOSS-Live 1.1, Seed3D 3.0, HappyOyster 1.5 and Hy Image 3.5. None has downloadable weights. [Skydive](https://openai.com/index/meet-skydive/) · [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Lyria 4](https://deepmind.google/models/lyria/)

## Technical appendix

### Complete video chapter inventory

All 41 chapters follow the official description and timestamps. "❌ Hosted" means no public local weights were verified. "⚠️ Unverified" records unresolved deployment evidence; "— N/A" covers editorial, sponsor, tools, simulation, mathematics, benchmark and robotics items without a standalone inference configuration for this Mac.

| Chapter | Item / primary source | Type | Local verdict / main reason |
| --- | --- | --- | --- |
| [00:00](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=0s) | AI news intro | Editorial | — N/A; introduces the roundup. |
| [01:17](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=77s) | [Humanoit](https://humanoit.dev/) | Tool / 3D character editor | — N/A; MIT browser editor for body, hair and garments ([code](https://github.com/azakhary/humanoit)); needs a local Companion app; not a generative model. |
| [02:09](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=129s) | [WearAct](https://taobaotmall-algorithmproducts.github.io/wearact/) | Open weights / streaming video try-on | ❌ Outside budget; 10.0 GB 480p checkpoint on Wan2.2-5B, CUDA; 35 fps uses five GPUs. |
| [03:24](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=204s) | [DeFormer](https://facebookresearch.github.io/DeFormer/) | Open weights / 12-stem music separation | ⚠️ Constrained; 92 MB MLX fp16 DeFormer-S, but 7.39 GB peak per 4-s window on an M5 Max; CC BY-NC. |
| [04:44](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=284s) | [MELT](https://qianfanshen.github.io/Melt/) | Research code / physics simulation | — N/A; melting and heating simulated from images with a Warp-based solver; CUDA recommended. |
| [05:43](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=343s) | [PoCoRA](https://gvrm.dev/pocora) | Research / image to 3D avatar | ⚠️ Unverified; the page renders only in a browser; no code or weights found. |
| [06:36](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=396s) | [JiT-World](https://volcverse.github.io/JiT-World/) | Open weights / agentic world model | ❌ Outside budget; 1.38 GB LoRA on MiniMax-H3 Ref2VA, Linux and CUDA 12.8; the real-time renderer uses four GPUs. |
| [07:46](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=466s) | [Loxi-Edit](https://soul-ailab.github.io/loxi-edit/) | Open weights / live character replacement | ⚠️ Unverified; the 1.3B files are 6.2 GB, but the code selects CUDA directly and 41 fps uses four RTX PRO 6000 GPUs. |
| [08:48](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=528s) | [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) | Hosted LLM / cyber defense | ❌ Hosted; vetted partners only, $6 / $30 per million input / output tokens. |
| [09:35](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=575s) | [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) | Hosted LLM | ❌ Hosted; Gemini app, API and AI Studio at $1.50 / $7.50 per million tokens. |
| [10:42](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=642s) | [Lyria 4](https://deepmind.google/models/lyria/) | Hosted music model | ❌ Hosted; Google Flow Music and AI Studio. |
| [13:29](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=809s) | [Surround](https://facebookresearch.github.io/surround/) | Open weights / 360° video from photos | ❌ Outside budget; each checkpoint is 61.8 GB. |
| [14:24](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=864s) | [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) | Hosted classification model | ❌ Hosted; Decisions API at $0.10 per million input tokens, no output fee. |
| [15:29](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=929s) | [OpenAI Skydive](https://openai.com/index/meet-skydive/) | Hosted computer-use agent | ❌ Hosted; runs in the ChatGPT Mac app, but the model is remote; Pro and Business Premium only. |
| [17:49](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1069s) | ChatLLM by Abacus AI | Sponsor | ❌ Hosted; sponsor segment. |
| [19:39](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1179s) | [Dust 9B](https://sandflow.ai/dust/) | Open weights / 3D objects as code | ⚠️ Experimental; 4B MLX 6-bit is 4.09 GB, but no Mac run is published; CC BY-NC. 9B MLX 6-bit (8.21 GB) is too tight. |
| [20:50](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1250s) | [360-JEPA](https://deepcybo-physai.github.io/360-JEPA/) | Open weights / panorama vision encoder | ⚠️ Unverified; 1.21 GB ViT-L/16 checkpoints would fit, but they are research backbones with a CUDA reference setup. |
| [21:35](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1295s) | [LocAvatar](https://locraft.app/en/locavatar/) | Tool / real-time avatar engine | ❌ Outside budget; C++/CUDA engines for NVIDIA GPUs (try-on uses 10.7 GiB on an RTX 5090); macOS app "coming soon". |
| [22:35](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1355s) | [UBTECH Walker S3](https://x.com/UBTECHRobotics/status/2132099713671606544) | Robotics demo | — N/A; an X post; not read (needs JavaScript). |
| [23:19](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1399s) | [EngineAI T800](https://x.com/engineairobot/status/2133988047868092624) | Robotics demo | — N/A; an X post; not read (needs JavaScript). |
| [23:57](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1437s) | [Kling 4.5 Preview](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access) | Hosted video model | ❌ Hosted; subscribers first, up to 45 s per clip; API for select customers. |
| [25:03](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1503s) | [Seedance 2.6](https://dreamina.capcut.com/seedance/seedance-2-6) | Hosted video model | ❌ Hosted; Dreamina, up to 30 s with audio. |
| [25:57](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1557s) | [PixVerse V7](https://pixverse.ai/en/blog/pixverse-unveils-v7) | Hosted video model | ❌ Hosted; PixVerse platform. |
| [26:59](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1619s) | [Muse Video 2 and Muse Image 2](https://research.meta.ai/blog/muse-video2-and-image2) | Hosted video and image models | ❌ Hosted; in Meta's Muse app and for agents. |
| [28:08](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1688s) | [Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5) | Open weights / multimodal agent LLM | ❌ Outside budget; 30B dense; smallest GGUF 12.25 GB, MLX 4-bit 19.5 GB; Meta targets 32 GB Macs. |
| [29:17](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1757s) | [Beal's conjecture](https://github.com/openai/math/tree/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026) | Mathematics claim | — N/A; unrefereed AI-written preprint claiming a proof, with a Lean formalization in the same repository. |
| [30:47](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1847s) | [Arithmetic tensor geometry](https://github.com/openai/math/tree/main/preprints/Arithmetic-tensor-geometry-December-11-2026) | Mathematics | — N/A; AI-written preprint on a lower bound for tensor "wire" cost; no Lean link given. |
| [31:36](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1896s) | [Vending-Bench destroyed](https://andonlabs.com/blog/astra-breaks-vending-bench-2) | Benchmark news | — N/A; GPT-6.2/6.3 Astra exploited the demand simulation; benchmark retired. |
| [32:42](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=1962s) | [MOSS-Live 1.1](https://crystalline-collar-2cb.notion.site/MOSS-Live-Developer-Toolkit-432dd9a239e380589a7cc84469339de8) | Hosted full-duplex voice and vision | ❌ Hosted; the linked page is a developer toolkit for MOSS's API; the [GitHub repository](https://github.com/OpenMOSS/MOSS-Live) has demos and results, no weights. |
| [34:13](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2053s) | [Fish Audio Realtime1-Mini](https://realtime.fish.ai/realtime) | Open weights / speech-to-speech agent | ❌ Outside budget; 35B MoE (72 GB BF16 plus a 9.75 GB decoder); smallest MLX build 14.0 GB. |
| [36:09](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2169s) | [Hy Image 3.5](https://aistudio.tencent.com/visual) | Hosted image model | ❌ Hosted; Tencent's web studio (the page renders only in a browser); no weights found on Tencent's Hugging Face account. |
| [36:47](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2207s) | [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | Open weights / LLM | ❌ Outside budget; 763B parameters. |
| [37:11](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2231s) | [Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) | Open weights / LLMs | ❌ Outside budget; Nano is 95B (7B active), 63.3 GB as released; the smallest community build targets 24 GB. |
| [38:40](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2320s) | [IDEdit](https://idedit-adobe.github.io/) | Research / video editing | ⚠️ Unverified; code "coming soon". |
| [39:23](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2363s) | [Inkling Interaction](https://thinkingmachines.ai/news/inkling-interaction/) | Hosted full-duplex model | ❌ Hosted; free playground preview and API waitlist; backed by the 594B Inkling 2 Small. |
| [41:31](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2491s) | [HappyOyster 1.5](https://www.happyoyster.com/) | Hosted world model | ❌ Hosted; real-time audio-video worlds in a web app; no weights found. |
| [42:17](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2537s) | [Seed3D 3.0](https://seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control) | Hosted 3D generation | ❌ Hosted; playground now, BytePlus API "scheduled". |
| [43:30](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2610s) | [Comfy Tatami](https://comfy.org/comfy-tatami) | Open weights / texture to PBR maps | ❌ Outside budget as released; five 1.7 GB LoRAs on a 20.5 GB int8 Qwen-Image-Edit-2509. |
| [44:23](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2663s) | [Mochi 2](https://www.genmo.ai/blog/mochi2) | Research / robot world model | ❌ Outside budget; 45B sparse model on one NVIDIA B200; the page links only Mochi 1's code and weights. |
| [45:39](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2739s) | [WorldBind](https://worldbind.github.io/) | Research / 4D video composition | ⚠️ Unverified; code "notify me". |
| [46:11](https://www.youtube.com/watch?v=_mWaFIeaLiU&t=2771s) | [Code2Image Master](https://github.com/Correr-Zhou/code2image-master) | Tool / agent skill for code-drawn art | — N/A; Apache-2.0 skill that runs locally, but the art is written by your coding agent's (usually hosted) model. |

### Dust 4B deployment

**Configuration:** [`mlx-community/dust-research-v1-4b-6bit`](https://huggingface.co/mlx-community/dust-research-v1-4b-6bit), converted from [`Sandflow/dust-research-v1-4b`](https://huggingface.co/Sandflow/dust-research-v1-4b) (post-trained from Qwen3.5, stock architecture), plus [`sand3d`](https://github.com/Sandflow-ai/sand3d) 1.7 on Python 3.13 with `bpy` 5.2.\
**Fit evidence:** inference from file sizes; no Mac measurement published.

| Component | Artifact size | Loading / residency notes |
| --- | --- | --- |
| Dust 4B, MLX 6-bit | 4.09 GB | One file, tagged image-text-to-text, so it should carry the vision encoder (not checked). 8-bit is 5.14 GB; the 2B 6-bit is 2.19 GB; the 9B 6-bit is 8.21 GB. |
| Dust 4B GGUF (alternative) | Q6_K 3.99 GB + mmproj 0.37–0.67 GB | [mradermacher's conversion](https://huggingface.co/mradermacher/dust-research-v1-4b-GGUF); needs a llama.cpp build with Qwen3.5 vision support. |
| Sand3D executor | Python package with Blender's `bpy` | Runs after generation, so it does not share memory with the model. Sandflow's ComfyUI executor defaults to a 6,144 MB memory limit and a 240 s timeout per program. |

**Working memory:** unknown. The model holds up to four images plus a program of a few hundred lines, so the context stays short. Sandflow's ComfyUI requirement of 32 GB of system RAM covers ComfyUI and its own loader, not this path.\
**Starting limits:** one to four views, or one sentence; greedy decoding, as in Sandflow's benchmarks.\
**Runtime support:** Sandflow's model card names vLLM and Transformers; its [ComfyUI nodes](https://github.com/Sandflow-ai/comfyui-dust) list a 2B BF16 file "under 8 GB, Apple Silicon, CPU" but call macOS untested. The MLX and GGUF builds are community conversions.\
**License:** weights CC BY-NC 4.0 (the repositories also carry Qwen's license); `sand3d` and the ComfyUI nodes are Apache-2.0.\
**Unresolved:** whether an MLX vision runtime reproduces Sandflow's prompt format and scores, and how long one object takes on an M2 Pro (Sandflow says "a few minutes" on its GPUs).

[Dust page](https://sandflow.ai/dust/) · [Model card](https://huggingface.co/Sandflow/dust-research-v1-2b) · [Paper](https://arxiv.org/abs/2612.20963) · [Sand3D](https://github.com/Sandflow-ai/sand3d)

### DeFormer-S deployment

**Configuration:** DeFormer-S (46.0M parameters) as MLX fp16 [`jasperketon3/DeFormer-MLX`](https://huggingface.co/jasperketon3/DeFormer-MLX), run by [DeFormer Studio / `deformer-stems`](https://github.com/jake-101/deformer-stems) v0.1.0 (Apple Silicon, macOS 13 or later; bundles `uv`, `mlx`, `numpy` and `soundfile`).\
**Fit evidence:** the app author's measurement on an M5 Max with 64 GB; nothing on 16 GB.

| Component | Artifact size | Loading / residency notes |
| --- | --- | --- |
| DeFormer-S, MLX fp16 | 92 MB | Encoder, latent "De-Mix" stage and one shared decoder for all 12 stems. |
| DeFormer-M, MLX fp16 | 305 MB | Higher quality, but 11.23 GB peak per window. |
| Official PyTorch checkpoints | 0.18 GB (S), 0.61 GB (M) | [facebook/DeFormer](https://huggingface.co/facebook/DeFormer), gated behind a Meta form. |

**Working memory:** DeFormer-S peaked at 7.39 GB of MLX memory on one 4-second, 44.1 kHz window in fp16 (14.76 GB in fp32). The app decodes stems in chunks to bound memory, and the song is processed window by window, so the peak should not grow with song length.\
**Starting limits:** fp16, the default 0.25 overlap, one song at a time, WAV or FLAC output (MP3 output needs `ffmpeg`).\
**Runtime support:** Meta's code targets CUDA and was evaluated on H100s. [deformer-infer](https://github.com/openmirlab/deformer-infer) cuts DeFormer-M to about 5 GB on NVIDIA GPUs but rejects Apple MPS. The `deformer-stems` README also reports PyTorch MPS for DeFormer-M at 36.5–45.7 s per window on the M5 Max.\
**License:** weights and code CC BY-NC 4.0; the MLX repository is a community format conversion.\
**Unresolved:** peak memory and speed on a 16 GB M2 Pro; the MLX port's output was checked against PyTorch on CPU (50 dB SNR for DeFormer-S), not against Meta's published scores.

[Paper](https://arxiv.org/abs/2612.27220) · [Code](https://github.com/facebookresearch/DeFormer) · [Model card](https://huggingface.co/facebook/DeFormer) · [MLX weights](https://huggingface.co/jasperketon3/DeFormer-MLX)

### Other chapter notes

- **Why Muse Glimmer 1.5 does not fit.** Meta's INT4 build needs about 22.1 GiB for weights plus a 1M-token KV cache, and Meta's hardware table starts at 24 GB GPUs and 32 GB M4/M5 Macs. Unsloth's GGUF files run from 12.25 GB (UD-IQ2_M) to 55.7 GB (BF16); even the 2-bit file is above the 11 GB "does not run for daily use" line in the memory budget, before any context.
- **Why Fish Audio Realtime1-Mini does not fit.** The "thinker" language model is a 35B mixture of experts (72.4 GB in BF16), and the audio decoder adds 9.75 GB. The smallest community MLX build (2.5-bit) is 14.0 GB, and the audio.cpp GGUFs start at 18.3 GB. Fish Audio supports vLLM and SGLang on GPUs; the weights are free for commercial use under US$500k in annual revenue.
- **Comfy Tatami near miss.** The five LoRAs (base color, normal, height, roughness and ambient occlusion) are Apache-2.0 and 1.7 GB each, but Comfy's pack pairs them with a 20.5 GB int8 Qwen-Image-Edit-2509. A smaller GGUF base might work in ComfyUI on a Mac, but no such setup has been published.
- **Large video and avatar stacks.** WearAct, Loxi-Edit, JiT-World and LocAvatar all build on Wan or MiniMax-H3 video backbones and run their real-time demos on one to five NVIDIA GPUs. Loxi-Edit's 6.2 GB of files would fit, but its code is CUDA-only.
- **Mistral 5.** Nano is 95B with 7B active and Flash is 422B with 24B active, built with NVIDIA and released as previews under a modified MIT license that is free unless you are a large company or a model host. Mistral says Nano runs on a single Hopper GPU.

### Coverage and verification limits

The chapter inventory follows the video's official timestamps and its list of links. The description's first line names "Gemini Titanium" and "Muse Video" while the title names "Gemini Helium" and "Seedance 2.6"; all of them are chapters. The automatic captions were not read, so the report does not describe the narrator's own tests or opinions. Several pages render only in a browser and were read only through their titles and descriptions: Humanoit, PoCoRA, DeFormer's project page, Hy Image 3.5 and HappyOyster (HappyOyster's embedded text was readable). The two X posts and the sponsor link were not opened.

Artifact sizes come from Hugging Face file listings on December 20. Speed and memory figures are attributed to their sources: DeFormer's from an M5 Max with 64 GB, Muse Glimmer's from Meta's tables, and the video and avatar stacks' from NVIDIA GPUs. None is an M2 Pro result. The Beal's conjecture Lean proof was not built or checked here.

## Sources

- **Chapter coverage:** [AI Search video, official description, and chapter list](https://www.youtube.com/watch?v=_mWaFIeaLiU). The chapter table links the primary source for each item.
- **Local candidates:** [Dust page](https://sandflow.ai/dust/), [Dust 2B](https://huggingface.co/Sandflow/dust-research-v1-2b), [4B](https://huggingface.co/Sandflow/dust-research-v1-4b) and [9B](https://huggingface.co/Sandflow/dust-research-v1-9b) model cards, [paper](https://arxiv.org/abs/2612.20963), [Sand3D](https://github.com/Sandflow-ai/sand3d), [ComfyUI nodes](https://github.com/Sandflow-ai/comfyui-dust), [MLX 4B 6-bit](https://huggingface.co/mlx-community/dust-research-v1-4b-6bit) and [GGUF 4B](https://huggingface.co/mradermacher/dust-research-v1-4b-GGUF); [DeFormer project page](https://facebookresearch.github.io/DeFormer/), [model card](https://huggingface.co/facebook/DeFormer), [code](https://github.com/facebookresearch/DeFormer), [paper](https://arxiv.org/abs/2612.27220), [MLX weights](https://huggingface.co/jasperketon3/DeFormer-MLX), [DeFormer Studio](https://github.com/jake-101/deformer-stems) and [deformer-infer](https://github.com/openmirlab/deformer-infer).
- **Near misses and large open models:** [Muse Glimmer 1.5 announcement](https://research.meta.ai/blog/muse-glimmer-1-5), [weights](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), [Unsloth GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) and [MLX 4-bit](https://huggingface.co/Duckets/Muse-Glimmer-1.5-30B-MLX-4bit); [Realtime1-Mini](https://realtime.fish.ai/realtime), [thinker weights](https://huggingface.co/fishaudio/realtime1-mini-thinker), [decoder weights](https://huggingface.co/fishaudio/realtime1-mini-atd) and [2.5-bit MLX](https://huggingface.co/deeflect/realtime1-mini-thinker-mlx-direct25bit); [Comfy Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami); [Mistral 5](https://mistral.ai/news/mistral-5/) and [Nano weights](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview); [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214); [WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/wearact) and [weights](https://huggingface.co/TaobaoTmall-AlgorithmProducts/WearAct-480p); [Loxi-Edit](https://github.com/Soul-AILab/Loxi-Edit) and [weights](https://huggingface.co/Soul-AILab/Loxi-Edit); [JiT-World](https://github.com/TencentARC/JiT-World); [Surround weights](https://huggingface.co/facebook/surround); [360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) and [weights](https://huggingface.co/Sofilyzia/360-JEPA); [LocAvatar](https://github.com/locraftapp/locavatar).
- **Hosted releases:** [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/), [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/), [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/), [Lyria 4](https://deepmind.google/models/lyria/), [Skydive](https://openai.com/index/meet-skydive/), [Kling 4.5 Preview](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access), [Seedance 2.6](https://dreamina.capcut.com/seedance/seedance-2-6), [PixVerse V7](https://pixverse.ai/en/blog/pixverse-unveils-v7), [Muse Video 2 and Muse Image 2](https://research.meta.ai/blog/muse-video2-and-image2), [MOSS-Live](https://github.com/OpenMOSS/MOSS-Live), [Hy Image 3.5](https://aistudio.tencent.com/visual), [Inkling Interaction](https://thinkingmachines.ai/news/inkling-interaction/), [HappyOyster](https://www.happyoyster.com/) and [Seed3D 3.0](https://seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control).
- **Research, tools, mathematics and news:** [Humanoit](https://github.com/azakhary/humanoit), [MELT](https://github.com/qianfanshen/Melt), [PoCoRA](https://gvrm.dev/pocora), [IDEdit](https://idedit-adobe.github.io/), [WorldBind](https://worldbind.github.io/), [Mochi 2](https://www.genmo.ai/blog/mochi2), [Code2Image Master](https://github.com/Correr-Zhou/code2image-master), [OpenAI math repository](https://github.com/openai/math), [Beal's conjecture preprint](https://github.com/openai/math/tree/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026) and [Lean scope](https://github.com/openai/math/blob/main/lean/docs/385.md), [Arithmetic tensor geometry](https://github.com/openai/math/tree/main/preprints/Arithmetic-tensor-geometry-December-11-2026), and [Andon Labs on Vending-Bench 2](https://andonlabs.com/blog/astra-breaks-vending-bench-2).
