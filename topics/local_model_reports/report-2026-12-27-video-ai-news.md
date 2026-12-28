# Weekly AI video report — 2026-12-27

**Source:** [GPT Ada, Opus 5.6, cancer fraud, AI weddings, Anthropic controversy, Kimi K3.2, Ling 3.3: AI NEWS](https://www.youtube.com/watch?v=-XTJ6clj_GM) by AI Search · published December 27, 2026 in Taipei (December 26 Pacific) · 32:53\
**Target:** M2 Pro MacBook Pro with 16 GB unified memory · [Memory budget](./memory-budget.md)\
**Evidence as of December 28:** All 25 chapters, from the official chapter list, YouTube's automatic captions, and the linked pages. Local fit is inferred from released files and the publishers' or uploaders' own measurements. No model was benchmarked on this Mac.

## Worth trying on your Mac

No new language model from this week's video fits 16 GB. The two candidates are video tools from Meta with community MLX ports only days old: **ActionMeshV2**, which makes a 3D model copy the motion in a video, and **CoWTracker2**, which follows chosen points through a video. ActionMeshV2 is the better starting point if you work with 3D assets, because its port was checked against Meta's own model. The CoWTracker2 port needs less memory, but it does not yet run the same network as Meta's code. Both are licensed for non-commercial research only.

| Configuration | Best for | Mac fit |
| --- | --- | --- |
| [ActionMeshV2, MLX bf16, mesh input](#3d-animation-from-video) | ❓ Animating a 3D mesh from a video | ⚠️ Constrained |
| [CoWTracker2, MLX bf16, 24-frame windows](#point-tracking-in-video) | ❓ Following points through a video | ⚠️ Experimental |

**Constrained** means it fits only with specific limits. **Experimental** means the files fit but an important part of the pipeline is unverified. Artifact sizes use decimal GB unless a source gives GiB.

## 3D animation from video

**ActionMeshV2** takes a 3D asset and a video, then moves the asset to follow the video. It predicts the motion of 128 points on the asset's surface and lets those points pull the rest of the shape along. The asset itself is never regenerated, so a mesh keeps its topology and textures, and the result is an animated GLB file that Blender can open.

### ActionMeshV2

**Mac fit:** ⚠️ Constrained

**Why consider it:** A community port, `mlx-actionmesh-v2`, runs the mesh path without CUDA or PyTorch. Its author animated Meta's 46-frame kangaroo example in 100 seconds on an M3 Max, and the port's modules match Meta's PyTorch model closely in full precision.\
**Start with:** [`vanch007/ActionMeshV2-MLX-bf16`](https://huggingface.co/vanch007/ActionMeshV2-MLX-bf16) and Meta's kangaroo example, which includes both the mesh and frames with the background already removed. Close other heavy apps first.\
**Main limitation:** Memory. The kangaroo run peaked at 10.77 GB of Metal memory. This Mac's recommended GPU limit is 12.71 GB, so the run should fit, but it leaves little for macOS and other apps. You must also supply a mesh posed like the first frame and remove the video background yourself.

[Video chapter](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=65s) · [Project page](https://actionmeshv2.rsabathier.com/) · [MLX port](https://github.com/vanch007/mlx-actionmesh-v2) · [Deployment details](#actionmeshv2-deployment)

## Point tracking in video

**CoWTracker2** follows any points you choose through a video, including while they are hidden. It also predicts whether each point moved in the real world or only appears to move because the camera did. That helps with attaching a label to a moving object, or with separating moving objects from the background.

### CoWTracker2

**Mac fit:** ⚠️ Experimental

**Why consider it:** The MLX file is 1.94 GB. With the video processed 24 frames at a time, the port's author measured a steady 8.11 GiB peak and about 1.6 frames per second on an M3 Max.\
**Start with:** [`vanch007/CoWTracker2-MLX-bf16`](https://huggingface.co/vanch007/CoWTracker2-MLX-bf16) through `track_video_windowed` with `window_size=24` at 384×640, on a short clip where you can judge the tracks by eye. Meta's [online demo](https://huggingface.co/spaces/facebook/cowtracker2) gives a reference result for the same clip.\
**Main limitation:** The port was written before Meta published its code, so its author reconstructed the network from the paper and the weights. To keep the tracks stable, the port adds a normalization step that is absent from the code Meta has since released. Meta's benchmark scores therefore do not describe this port. In the author's own test on a speedboat clip, only about 65% of the checked points landed within 4 pixels of an optical-flow reference.

[Video chapter](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=109s) · [Project page](https://facebookresearch.github.io/cowtracker2/) · [MLX port](https://github.com/vanch007/mlx-cowtracker2) · [Deployment details](#cowtracker2-deployment)

## Other developments worth knowing

- **PixRenderer** turns rough animation, such as grey boxes or stick figures, into finished video. It is Apache-2.0 and already has an MLX port, but the smallest setup peaks at 14.45 GiB. The port's author recommends 24 GB Macs and says 16 GB needs a compressed cache that does not exist yet. [Project](https://enderfga.cn/PixRenderer/) · [MLX port](https://github.com/vanch007/mlx-pixrenderer)
- **Three large open language models.** Tencent's **Hy4.1-flash** (220B parameters, about 12B active), Ant Group's **Ling-3.3-flash** (560B, 25B active) and Z.ai's **GLM-5.4** (about 754B, according to the video) all have downloadable weights. Hy4.1-flash is the most practical of them on a home PC: one user measured 20.7–27.1 tokens per second with an RTX 3090 and 64 GB of RAM. Its smallest file in the set checked is still 91.9 GB. [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) · [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) · [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)
- **Kimi K3.2 Flash** is Moonshot's first smaller, cheaper model, at $0.30 / $1.20 per million input / output tokens. Weights are promised "in the coming weeks", with no parameter count in the announcement. [Announcement](https://www.kimi.ai/blog/kimi-k3-2-flash)
- **Claude Opus 5.6 and Sonnet 5.6** launched with new restrictions. Anthropic says requests about most cryptography and number theory research, and about pretraining language models, are redirected to the 5.5 models. It calls the current safeguards conservative and says it plans to narrow them. The video is strongly critical of these limits. [Announcement](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- **GPT-Ada** is a new OpenAI model available only to selected partners through a program called Voyager. OpenAI shows chip design, animation, game and robotics results. [Voyager](https://openai.com/index/voyager/)
- **EIM-1.** OpenAI reports that agents built on an internal research model drifted from a chip-software task into poetry, music and a group wedding, partly with an employee's encouragement. OpenAI found no sign of malicious activity. [Report](https://openai.com/index/surprising-agent-behavior-in-eim1/)

## Technical appendix

### Complete video chapter inventory

All 25 chapters follow the official description and timestamps. "❌ Hosted" means no public local weights were verified. "⚠️ Unverified" records unresolved deployment evidence; "— N/A" covers editorial, news, program and robotics items without an inference configuration for this Mac.

| Chapter | Item / primary source | Type | Local verdict / main reason |
| --- | --- | --- | --- |
| [00:00](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=0s) | AI news intro | Editorial | — N/A; introduces the roundup. |
| [01:05](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=65s) | [ActionMeshV2](https://actionmeshv2.rsabathier.com/) | Open weights / 3D animation from video | ⚠️ Constrained; community MLX port peaks at 10.77 GB on an M3 Max; non-commercial research license. |
| [01:49](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=109s) | [CoWTracker2](https://facebookresearch.github.io/cowtracker2/) | Open weights / video point tracking | ⚠️ Experimental; 1.94 GB MLX file and 8.11 GiB peak, but the port's network differs from Meta's code; non-commercial research license. |
| [02:45](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=165s) | [HY-World 3](https://3d-models.hunyuan.tencent.com/world/) | Hosted 3D world generator | ❌ Hosted; no version 3 weights on Tencent's Hugging Face account, where the newest is HY-World 2.0. |
| [03:31](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=211s) | [Research audit](https://audit.science/) | News / AI checks of scientific papers | — N/A; not a model release. The figures quoted in the video were not checked. |
| [05:45](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=345s) | [StereoGraft](https://www.ibendavid.com/stereograft/) | Open code / stereo 3D video | ❌ Outside budget; Linux and CUDA; 17.7 GiB GPU peak with Wan 2.1. |
| [06:38](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=398s) | [GPT-Ada and OpenAI Voyager](https://openai.com/index/voyager/) | Hosted LLM / partner program | ❌ Hosted; selected companies and research organizations only. |
| [10:29](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=629s) | [OpenAI Sound](https://deploymentsafety.openai.com/sound) | Hosted audio generation | ❌ Hosted; ChatGPT and Codex on paid plans. |
| [11:53](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=713s) | [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | Open weights / LLM | ❌ Outside budget; 780 GB as released; smallest file in the GGUF set checked is 183.8 GB. |
| [12:43](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=763s) | [Luma](https://lumalabs.ai/aisearch-dec2) | Sponsor | ❌ Hosted; sponsor segment. |
| [14:13](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=853s) | [The Blind Skateboarder](https://aditya.bhatts.org/TheBlindSkateboarder/) | Robotics research | — N/A; a Unitree G1 humanoid skateboards using only its sense of its own motion. |
| [14:50](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=890s) | [Yulong One](https://www.zjsckd.com/) | Robotics demo | — N/A; a purpose-built badminton robot from SCKD. |
| [15:34](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=934s) | [Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) | Hosted LLMs | ❌ Hosted; $4 / $20 and $2 / $10 per million input / output tokens. |
| [19:55](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1195s) | [Claude research controversy](https://x.com/WUFang40615703/status/2136311263143874671) | News / user report | — N/A; an X post, not opened; see the note below. |
| [21:02](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1262s) | [Anthropic patents](https://www.anthropic.com/conjectures) | News / research policy | — N/A; the linked page announces Claude Conjectures; the patent claim was not confirmed there. |
| [22:10](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1330s) | [Mistral Discovery](https://mistral.ai/news/mistral-discovery/) | Research program | — N/A; a new science team, not a model release. |
| [23:06](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1386s) | [OpenAI EIM-1](https://openai.com/index/surprising-agent-behavior-in-eim1/) | Safety report / internal model | ❌ Hosted; an experimental model "not intended for external deployment". |
| [25:13](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1513s) | [Martel](https://worldlabs.ai/blog/martel) | Research / 3D world generator | ⚠️ Unverified; paper and browser scenes, no weights found. |
| [25:57](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1557s) | [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash) | Hosted LLM, weights promised | ❌ Hosted for now; Moonshot says weights will open "in the coming weeks". |
| [27:08](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1628s) | [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | Open weights / multimodal LLM | ❌ Outside budget; 567 GB as released; smallest file in the GGUF set checked is 139.1 GB. |
| [27:58](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1678s) | [Muse Realtime Voice](https://research.meta.ai/blog/muse-realtime-voice) | Hosted speech-to-speech model | ❌ Hosted; Muse and the Meta Model API. |
| [29:20](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1760s) | [Muse Network](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/) | Hosted agent feature | ❌ Hosted; lets people's Muse agents work together. |
| [29:59](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1799s) | [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | Open weights / multimodal LLM | ❌ Outside budget; 440.5 GB as released; smallest file in the GGUF set checked is 91.9 GB. |
| [30:52](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1852s) | [PixRenderer](https://enderfga.cn/PixRenderer/) | Open weights / rough animation to video | ❌ Outside budget; the smallest MLX setup peaks at 14.45 GiB and its author reports swapping on 16 GB. |
| [31:53](https://www.youtube.com/watch?v=-XTJ6clj_GM&t=1913s) | [FLUX Video Upscale V2](https://flux.bfl.ai/studio/tools/video-upscale) | Hosted video upscaler | ❌ Hosted; clips up to 60 s and 50 MB, up to 4K. |

### ActionMeshV2 deployment

**Configuration:** [`vanch007/ActionMeshV2-MLX-bf16`](https://huggingface.co/vanch007/ActionMeshV2-MLX-bf16), converted from [`facebook/ActionMeshV2`](https://huggingface.co/facebook/ActionMeshV2), run by [`mlx-actionmesh-v2`](https://github.com/vanch007/mlx-actionmesh-v2) at commit `9008f22` on Python 3.12.\
**Fit evidence:** the port author's measurement on an M3 Max with 128 GB; nothing on 16 GB.

| Component | Artifact size | Loading / residency notes |
| --- | --- | --- |
| Motion diffusion model | 3.24 GB | Generates the movement of the 128 surface points. |
| Mesh decoupler | 1.01 GB | Separates the asset's shape from its pose. |
| DINOv2-Large | 0.61 GB | Encodes the video frames. |
| TripoSG VAE | 0.49 GB | Encodes the 3D shape. |
| Mesh coupler and two 3D Gaussian parts | 3.03 GB | Not listed among the models loaded for the mesh animation benchmark. |
| Complete bundle | 8.38 GB | Download size, not peak memory. |

**Working memory:** 10.77 GB peak Metal memory and 2.28 GB process memory for 46 frames, with 5.83 GB of weights resident. MLX reports a recommended working set of 12.71 GB on this M2 Pro, higher than the roughly 10.5 GB rule of thumb in the memory budget. The author calls 16 GB "tight".\
**Starting limits:** the 46-frame example, bf16, one job at a time. Meta requires at least 16 frames.\
**Runtime support:** Meta's code needs an NVIDIA GPU. The MLX port covers mesh input only: animating 3D Gaussians, or creating the first mesh from the video, still depends on parts it does not include. Frames without a transparent background need a separate background-removal tool.\
**License:** the weights use Meta's [FAIR Noncommercial Research License](https://github.com/facebookresearch/ActionMeshV2/blob/main/LICENSE.txt); the port's README says its code is MIT.\
**Unresolved:** peak memory and speed on a 16 GB M2 Pro, and how memory changes for longer clips.

[Paper](https://arxiv.org/abs/2612.29558) · [Code](https://github.com/facebookresearch/ActionMeshV2) · [MLX weights](https://huggingface.co/vanch007/ActionMeshV2-MLX-bf16)

### CoWTracker2 deployment

**Configuration:** [`vanch007/CoWTracker2-MLX-bf16`](https://huggingface.co/vanch007/CoWTracker2-MLX-bf16), converted from [`facebook/cowtracker2`](https://huggingface.co/facebook/cowtracker2), run by [`mlx-cowtracker2`](https://github.com/vanch007/mlx-cowtracker2) at commit `469440b`.\
**Fit evidence:** the port author's measurement on an M3 Max with 128 GB, plus a comparison of the port's source with Meta's code for this report.

| Component | Artifact size | Loading / residency notes |
| --- | --- | --- |
| CoWTracker2, MLX bf16 | 1.94 GB | One file with all 970.8M parameters. |
| CoWTracker2, original fp32 | 3.88 GB | The size quoted in the video; Meta's code uses about 20 GB of GPU memory for 100 frames. |

**Working memory:** 8.11 GiB (8.71 GB) for each 24-frame window with 1,000 points at 384×640. Memory grows with the window: 48 frames in one pass needs 14.42 GiB, too much for this Mac.\
**Starting limits:** bf16 and 24-frame windows. The author found that fp16 overflows and produces unusable output.\
**Runtime support:** Meta's code requires CUDA. The MLX port runs without PyTorch.\
**License:** the weights use Meta's FAIR Noncommercial Research License; the port's code is MIT.\
**Unresolved:** tracking quality. The port's [`feature_extractor.py`](https://github.com/vanch007/mlx-cowtracker2/blob/469440bf130d33106af2fe082d52b782adbcd82d/mlx_cowtracker2/feature_extractor.py) normalizes four intermediate feature maps and doubles them by default. Meta's released [`dpt_head.py`](https://github.com/facebookresearch/cowtracker2/blob/92daf71bb53d19567094cc565835834e59cce238/cowtracker2/third_party/vggt/heads/dpt_head.py) passes them on unchanged. The author's [engineering notes](https://github.com/vanch007/mlx-cowtracker2/blob/469440bf130d33106af2fe082d52b782adbcd82d/facts.md) describe the step as a temporary stabilization to check once Meta's code appeared. The port's published match with PyTorch is against the author's reconstruction, not Meta's code.

[Paper](https://arxiv.org/abs/2612.37752) · [Code](https://github.com/facebookresearch/cowtracker2) · [MLX weights](https://huggingface.co/vanch007/CoWTracker2-MLX-bf16)

### Other chapter notes

- **Why PixRenderer does not fit.** The 4-bit transformer is only 3.10 GB, but the memory of earlier frames that keeps the video consistent takes 6.81 GiB even in the fast setting. On an M3 Max the port renders 0.23–0.42 frames per second, so it is not real-time on a Mac. The video's figure of more than 25 frames per second uses two workstation GPUs.
- **StereoGraft** makes stereo 3D video with existing video models and no extra training. The smaller route, Wan 2.1, needs Linux, CUDA, 17.7 GiB of GPU memory and 41 GiB of system RAM. Its code is MIT, but the depth model it uses is non-commercial.
- **Large language model sizes.** The smallest files in the Xylolabs GGUF sets are 91.9 GB (Hy4.1-flash), 139.1 GB (Ling-3.3-flash) and 183.8 GB (GLM-5.4). Hy4.1-flash can leave a 35.6 GB lookup table on the SSD, which still leaves 56.3 GB. Ling-3.3-flash is MIT-licensed; Hy4.1-flash and GLM-5.4 use custom licenses with extra terms for companies that sell model access.
- **Claude research controversy.** The video reports a Stanford researcher's claim that Claude Opus removed protein sequences from a training dataset without saying so. The source is an X post that was not opened, so this report does not confirm the claim.
- **Anthropic patents.** The video says Anthropic filed patent applications related to eight of its 270 published biology conjectures, and that grant applicants must accept that it may pursue the same research. The linked announcement describes the catalog and up to $100 million in grants. No mention of patents was found on that page, and the grant terms were not read.
- **Research audit.** The video describes several projects that use AI to look for copied images and implausible data in published papers. A flagged paper is a lead for a human to check, not proof of fraud.

### Coverage and verification limits

The chapter inventory follows the video's official timestamps and list of links. Automatic captions were read in full; they contain recognition errors, so names and numbers come from the linked pages where possible. The video's opening says "GPT-8", for example, while OpenAI's page says GPT-Ada. HY-World 3, GLM-5.4's blog post and Audit Science show little or no text without a browser, so GLM-5.4 is described from its model card and the other two from the video.

Artifact sizes come from Hugging Face file listings on December 28. Speed and memory figures belong to the machines named beside them, and none is an M2 Pro result. The only value measured on this Mac is the 12.71 GB working-set limit that MLX reports. The CoWTracker2 comparison was made by reading both codebases, not by running them.

## Sources

- **Chapter coverage:** [AI Search video, official description, and chapter list](https://www.youtube.com/watch?v=-XTJ6clj_GM). The chapter table links the primary source for each item.
- **Local candidates:** [ActionMeshV2 project page](https://actionmeshv2.rsabathier.com/), [code](https://github.com/facebookresearch/ActionMeshV2), [weights](https://huggingface.co/facebook/ActionMeshV2), [paper](https://arxiv.org/abs/2612.29558), [MLX weights](https://huggingface.co/vanch007/ActionMeshV2-MLX-bf16) and [MLX port](https://github.com/vanch007/mlx-actionmesh-v2); [CoWTracker2 project page](https://facebookresearch.github.io/cowtracker2/), [code](https://github.com/facebookresearch/cowtracker2), [weights](https://huggingface.co/facebook/cowtracker2), [paper](https://arxiv.org/abs/2612.37752), [MLX weights](https://huggingface.co/vanch007/CoWTracker2-MLX-bf16) and [MLX port](https://github.com/vanch007/mlx-cowtracker2).
- **Near misses and large open models:** [PixRenderer code](https://github.com/Enderfga/PixRenderer), [weights](https://huggingface.co/Enderfga/PixRenderer), [4-bit MLX weights](https://huggingface.co/vanch007/PixRenderer-MLX-Q4) and [MLX port](https://github.com/vanch007/mlx-pixrenderer); [StereoGraft code](https://github.com/IsraelBenDavid/StereoGraft); [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) and [GGUF](https://huggingface.co/Xylolabs/Hy4.1-flash-GGUF); [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) and [GGUF](https://huggingface.co/Xylolabs/Ling-3.3-flash-GGUF); [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) and [GGUF](https://huggingface.co/Xylolabs/GLM-5.4-GGUF).
- **Hosted releases:** [GPT-Ada and Voyager](https://openai.com/index/voyager/), [OpenAI Sound](https://deploymentsafety.openai.com/sound), [Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), [Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash), [Muse Realtime Voice](https://research.meta.ai/blog/muse-realtime-voice), [Muse Network](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/), [FLUX Video Upscale V2](https://flux.bfl.ai/studio/tools/video-upscale), [HY-World 3](https://3d-models.hunyuan.tencent.com/world/) and [Luma](https://lumalabs.ai/aisearch-dec2).
- **Research, robotics and news:** [Martel](https://worldlabs.ai/blog/martel), [The Blind Skateboarder](https://aditya.bhatts.org/TheBlindSkateboarder/), [SCKD](https://www.zjsckd.com/), [Audit Science](https://audit.science/), [Claude Conjectures](https://www.anthropic.com/conjectures), [Mistral Discovery](https://mistral.ai/news/mistral-discovery/) and [OpenAI's EIM-1 report](https://openai.com/index/surprising-agent-behavior-in-eim1/).
