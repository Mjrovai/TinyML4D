---
layout: article
title: "Edge GenAI in Practice: A Complete Local Pipeline for Text, Images, and Video on a Mac"
subtitle: "Installing open language, image, and video models on Apple Silicon, wrapping them in desktop apps, letting an AI agent switch between them, and what went wrong along the way."
kicker: "Edge AI experiments"
date: 2026-11-30
description: "Open language, image, and video models running offline on one 48 GB Mac: Qwen3.8 27B and then Qwen4-35B-A3B on Splash as the agent's brain, MiniMax H3 and Qwen-Image 2.1 for images, LTX-2.5 and Wan 2.2 for video with sound, and a skill that lets Hermes or the DeepSeek Harness switch between them. Install steps, timings, memory, prompting rules, and a Nautilus case study."
image: /articles/local-genai-pipeline/images/robot-cactus.jpg
image_alt: "A small red robot watering a cactus, generated locally with MiniMax H3"
license: "Text and figures © 2026 Marcelo Rovai, released under CC BY 4.0."
---

## Introduction

Most people meet generative AI through a web page: type a prompt, wait, download the result. The model, the prompt, and the picture all live on someone else's computer. For an Edge AI educator, that is only half of the story. The interesting question is how much of this can run on the machine in front of you, with no network, no account, and no per-image fee.

Over a few days I set out to answer that question for images and video on a single laptop-class machine: an Apple Silicon Mac with an M5 Max chip and 48 GB of unified memory. The goal was not a benchmark. I wanted a working studio I could use for my courses and books: text-to-image, image editing, text-to-video, image-to-video, and video with sound, all offline.

This article collects what I learned:

- Which open models run well on a 48 GB Mac, and how to install each one.
- How long each one takes, and how much memory it needs.
- How I turned them into two desktop apps, Local Image Studio and Local Video Studio.
- How open AI agents (Hermes and the DeepSeek Harness) can drive those apps through a skill.
- Prompting rules that made the difference between a usable clip and a wasted run.
- How a faster inference engine, Splash, made a local model practical as the agents' brain, and how it compared with a cloud model on the same task.
- A longer case study, an animation of Jules Verne's Nautilus, where the models' limits showed up clearly.

> **Update, December 4, 2026:** A few days after publication, Qwen4-35B-A3B was released, and Splash added support for it. It runs the agent loop about five times faster than Qwen3.8 27B, and it now powers both agents. The new section, [Update: Qwen4-35B-A3B,](#update-qwen4-35b-a3b) at the end of Part 7 includes the measurements, two real tasks, and the settings that changed.

All times in this article were measured on that M5 Max with 48 GB. Your numbers will differ with other chips and memory sizes, but the proportions should hold.

The result is a complete local pipeline. An AI agent receives an idea, thinks with a local language model, and drives the image and video models through a skill that acts as a switch. Only one large model fits in memory at a time, so the skill loads one, quits the others, and brings the agent's model back at the end:

![A complete local pipeline: an agent switches between a local language model, an image model, and a video model on one 48 GB Mac](images/local-pipeline.png)

## The memory budget

On Apple Silicon the CPU and GPU share one pool of memory. That is what makes large models possible on a laptop, and it is also the constraint that shapes every decision below.

| What | Memory while running |
|---|---|
| Qwen-Image 2.1 (bf16, PyTorch MPS) | ~36 GB |
| MiniMax H3 Image (GGUF, stable-diffusion.cpp) | ~32 GB |
| Wan 2.2 TI2V-5B (8-bit MLX), 720p | ~41 GB peak |
| LTX-2.3 / LTX-2.5 distilled (8-bit MLX), 720p, 5 s | ~26 GB peak |
| LTX, 480p, 5 s | ~19 GB peak |
| Qwen3.8 27B (prompt rewriting, GGUF) | ~18 GB |
| Qwen3.8 27B on Splash + DFlash2 (agent LLM, 256K context) | ~20–24 GB |
| Qwen4-35B-A3B on Splash + DFlash2 (agent LLM, 256K context) | ~25 GB, 27.6 GB peak |

The first rule follows directly: **one model family at a time.** An image model and a video model do not fit together in 48 GB. When both were loaded, the system started swapping and generation slowed to a crawl. Both apps, and the agent skill described later, close one before opening the other.

## Part 1: Images

I installed two image models. They complement each other, so the app lets you switch between them.

### Qwen-Image 2.1

[Qwen-Image 2.1](https://huggingface.co/Qwen/Qwen-Image-2.1) is Alibaba's open image model (Apache 2.0). It runs through Hugging Face diffusers on PyTorch's Metal backend (MPS) in bfloat16. At the time, its pipeline class was only in the development version of diffusers.

```bash
mkdir ~/qwen-image && cd ~/qwen-image
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python torch "git+https://github.com/huggingface/diffusers" transformers accelerate
```

A minimal generation script:

```python
import torch
from diffusers import QwenImage21Pipeline

pipe = QwenImage21Pipeline.from_pretrained(
    "Qwen/Qwen-Image-2.1", dtype=torch.bfloat16
).to("mps")

image = pipe(
    prompt="A small red robot watering a cactus on a sunny windowsill, children's book illustration",
    width=1024, height=1024, num_inference_steps=40,
    generator=torch.Generator("mps").manual_seed(42),
).images[0]
image.save("robot.png")
```

The first run downloads the weights to the Hugging Face cache.

Measured at 40 steps:

| Size | Time |
|---|---|
| 512 × 512 | ~20–30 s |
| 1024 × 1024 | ~70 s |
| 1248 × 832 | ~110 s |
| 2528 × 1696 | ~9 min |

Two things to know:

- **Resolution, not step count, sets the level of detail.** Forty steps at 1K cannot draw skin pores on a face that fills 15% of the frame. Below 40 steps the image looks unconverged at 1K. At 2K, 20 steps already look close to 40. Changing the step count changes the whole picture, even with the same seed.
- **Above ~1.5 MP, decode the VAE in tiles.** Without tiling, decoding a 2528 × 1696 image asked for about 59 GB of memory and failed.

### MiniMax H3 Image

[MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) is a newer model, distilled to run in only 6 steps. It does not run in diffusers on a Mac yet, but Unsloth publishes [GGUF quantizations](https://huggingface.co/unsloth/MiniMax-H3-Image-GGUF), and [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) runs them on Metal.

It needs three files:

```text
~/h3-image/models/minimax_h3_image_pruned-UD-Q4_K_XL.gguf     13.6 GB  (diffusion model)
~/h3-image/models/vae/diffusion_pytorch_model.safetensors     2.3 GB   (VAE, from MiniMaxAI)
qwen3vl_32b_minimax_h3-Q4_K_M.gguf                            18 GB    (text encoder, from unsloth/MiniMax-H3-GGUF)
```

```bash
mkdir -p ~/h3-image/models && cd ~/h3-image/models
hf download unsloth/MiniMax-H3-Image-GGUF minimax_h3_image_pruned-UD-Q4_K_XL.gguf --local-dir .
hf download MiniMaxAI/MiniMax-H3-Image vae/diffusion_pytorch_model.safetensors vae/config.json --local-dir .
```

One trap cost me an hour: **the stable-diffusion.cpp build that Unsloth installs for the MiniMax-H3 video model cannot run the image model.** It lacks the `minimax-h3-image` sampling preset. The official macOS release from the stable-diffusion.cpp repository (build master-1148 or newer) has it:

```bash
mkdir -p ~/h3-image/sd-1148 && cd ~/h3-image/sd-1148
gh release download master-1148-58d1126 -R leejet/stable-diffusion.cpp \
   -p 'sd-master-58d1126-bin-Darwin-macOS-26.7.2-arm64.zip'
unzip -q *.zip && xattr -dr com.apple.quarantine .
```

For an app, run it as a server so the model stays loaded between images:

```bash
./sd-server --listen-ip 127.0.0.1 --listen-port 8769 \
  --diffusion-model ../models/minimax_h3_image_pruned-UD-Q4_K_XL.gguf \
  --vae ../models/vae/diffusion_pytorch_model.safetensors \
  --llm /path/to/qwen3vl_32b_minimax_h3-Q4_K_M.gguf
```

Measured at 6 steps, with the model loaded:

| Size | Time |
|---|---|
| 1024 × 1024 | ~11 s |
| 2048 × 2048 | ~1–1.5 min |
| 4096 × 4096 | ~10 min |
| Edit with one reference image | ~3.5 min |

As a single command-line run, a 1K image takes about 45 s, of which about 30 s is loading the model. More steps did not help: 12 steps looked no better than 6. Edits are slow because each reference image goes through the VAE in 50 to 80 tiles of about 3 s each.

### Qwen-Image or H3?

I gave both models the same four prompts at 1024 × 1024. H3 is on the left, Qwen-Image on the right.

![A fisherman mending a net: H3 left, Qwen-Image right](images/h3-vs-qwen-photo.jpg)

![A shop sign with text: H3 left, Qwen-Image right](images/h3-vs-qwen-text.jpg)

![A labeled technical illustration: H3 left, Qwen-Image right](images/h3-vs-qwen-tech.jpg)

![A classroom scene: H3 left, Qwen-Image right](images/h3-vs-qwen-scene.jpg)

The quality is comparable:

- **Text:** both rendered the sign perfectly.
- **Small details:** Qwen-Image followed them more closely, such as the rust on the sign.
- **Composition:** H3 handled counts and layout better in the classroom scene.
- **Callouts:** both pointed some labels at the wrong part. Neither should be trusted for technical diagrams without checking.
- **Speed:** H3 is about six times faster, and it goes up to 4K (16 MP).

Editing works in both. You pass a reference image and name it "Picture 1" in the prompt:

![H3 edit: "Replace the gray cap with a red knitted beanie"](images/h3-edit-before-after.jpg)

In practice I use H3 for most work and Qwen-Image when a detail matters or I need a transparent background, which only Qwen-Image supports. One caution from later work: **re-editing an image that Qwen-Image had already edited, or giving it two references at once, sometimes "fried" the result** into colored noise. H3 handled those edits without trouble.

## Part 2: Video

Video is where a 48 GB Mac starts to feel small. I tried three models and kept two.

### Wan 2.2 TI2V-5B: the steady, silent option

[Wan 2.2 TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) (Apache 2.0) is a 5-billion-parameter model for text-to-video and image-to-video. [mlx-video](https://github.com/Blaizzy/mlx-video) runs it natively on Apple's MLX framework, after converting the weights to 8-bit:

```bash
mkdir -p ~/video-gen/models && cd ~/video-gen
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python git+https://github.com/Blaizzy/mlx-video.git torch "huggingface_hub[cli]"

# original weights (32 GB), then an 8-bit MLX copy (18 GB)
.venv/bin/hf download Wan-AI/Wan2.2-TI2V-5B --local-dir models/Wan2.2-TI2V-5B
.venv/bin/python -m mlx_video.models.wan_2.convert \
   --checkpoint-dir models/Wan2.2-TI2V-5B \
   --output-dir models/Wan2.2-TI2V-5B-MLX-Q8 --quantize --bits 8 --group-size 64

# generate 41 frames at 720p
.venv/bin/python -m mlx_video.models.wan_2.generate \
   --model-dir models/Wan2.2-TI2V-5B-MLX-Q8 \
   --prompt "A cat wearing sunglasses on a surfboard" \
   --width 1280 --height 704 --num-frames 41 --output-path cat.mp4
```

Keep the virtual environment and the weights outside synced folders such as Dropbox: tens of gigabytes should not sync.

Wan is reliable, but it is slow and silent:

| Settings | Time |
|---|---|
| 1280 × 704, 41 frames (1.7 s), 40 steps | ~6.5 min |
| 1280 × 704, 81 frames (3.4 s), 40 steps | ~26 min |
| 832 × 480, 41 frames, 40 steps | ~2.4 min |

A 720p run peaks at about 41 GB. Denoising time grows faster than the frame count: doubling the frames quadrupled the time. Use 4n+1 frames and sizes in multiples of 32.

### LTX-2.3 and LTX-2.5: fast, and with sound

Lightricks' LTX models generate the soundtrack together with the picture: ambience, effects, and even speech. The distilled versions need only 8 denoising steps at half size, then upscale and refine in 3 more steps. [ltx-2-mlx](https://github.com/dgrauet/ltx-2-mlx) runs them on MLX, with 8-bit weights already converted.

```bash
cd ~ && git clone --depth 1 https://github.com/dgrauet/ltx-2-mlx.git ltx-mlx
cd ltx-mlx && uv sync

# LTX-2.3 (28 GB) and the Gemma 3 text encoder it uses (7.5 GB)
.venv/bin/hf download dgrauet/ltx-2.3-mlx-q8 --local-dir models/ltx-2.3-mlx-q8
.venv/bin/hf download mlx-community/gemma-3-12b-it-4bit --local-dir models/gemma-3-12b-it-4bit

.venv/bin/ltx-2-mlx generate --distilled \
   --model models/ltx-2.3-mlx-q8 --gemma models/gemma-3-12b-it-4bit \
   --prompt "..." --width 1280 --height 704 --frames 121 --frame-rate 24 \
   --output clip.mp4
```

LTX needs 8n+1 frames and sizes in multiples of 64. It also needs `ffmpeg` on the PATH. An app launched from the Dock does not inherit Homebrew's path, so the server adds `/opt/homebrew/bin` itself.

LTX-2.3 timings:

| Settings | Time |
|---|---|
| 1280 × 704, 41 frames, with sound | ~1 min |
| 1280 × 704, 121 frames (5 s), with sound | ~2.3 min |
| 832 × 448 (480p), 41 frames | ~24 s |
| 704 × 1280, 169 frames (7 s), image to video | ~5.5–6 min |
| 704 × 1280, 481 frames (20 s), image to video | ~25 min |

The last line is the memory wall. A 20 s clip peaked at 57 GB with 36 GB in swap: the half-size pass ran at about 40 s per step, but each full-size refine step took 6 to 7 minutes. **Past about 10–12 s, generate a chain of shorter clips instead** (more on that below).

Side by side, the difference from Wan is clear. Same prompt, "he raises his arms," Wan on the left and LTX on the right:

![Wan 2.2 (left) waves; LTX (right) raises its arms as asked](images/wan-vs-ltx-arms.jpg)

<video src="videos/wan-vs-ltx-arms.mp4" controls width="100%"></video>

LTX was 6 to 7 times faster at 720p, followed the motion in the prompt more closely, and kept the framing steadier across chained clips. It became the default engine. In the next comparison, the same start image was chained into longer clips; Wan (top) drifted and LTX (bottom) held the framing:

![Chained clips: Wan 2.2 (top) drifts, LTX (bottom) holds the framing](images/wan-vs-ltx-cat-chain.jpg)

#### LTX-2.5

LTX-2.5 came out while I was working on this. The 8-bit MLX pack ([dgrauet/ltx-2.5-mlx-q8](https://huggingface.co/dgrauet/ltx-2.5-mlx-q8)) is gated: accept the license on Hugging Face first, then log in with `hf auth login`. It bundles its own text encoder (Gemma 4), so it needs no `--gemma`. I skipped the files the distilled pipeline does not use:

```bash
.venv/bin/hf download dgrauet/ltx-2.5-mlx-q8 --local-dir models/ltx-2.5-mlx-q8 \
   --exclude "transformer-dev.safetensors" \
   --exclude "ltx-2.5-22b-distilled-lora-450-bf16.safetensors"
```

That came to 42 GB. A practical warning: **the Hugging Face download stalled silently overnight** at 12 GB, with no error. If a download seems stuck, look at the timestamps of the `*.incomplete` files in `.cache/huggingface/download/`. Restarting the same command resumes it.

In side-by-side tests (same image, prompt, and seed, 480p), 2.5 took the same time and memory as 2.3: 72 s for a 5 s clip, with a 19 GB peak. It kept the subject's shape and the camera steadier. Below, 2.3 is on top and 2.5 at the bottom:

![LTX-2.3 (top): the camera swings around and the hull deforms. LTX-2.5 (bottom): steady](images/ltx23-vs-ltx25.jpg)

<video src="videos/ltx23-vs-ltx25.mp4" controls width="100%"></video>

Speech in Brazilian Portuguese came out word for word in both versions. Here is 2.5, with the line "Bom dia! Hoje vamos aprender a fazer pão de queijo." written in quotes in the prompt:

<video src="videos/ltx25-portuguese-speech.mp4" controls width="100%"></video>

It is not all gains. In a three-segment chain, 2.5 followed the story (the cat wakes up, jumps down, and walks to the window) where 2.3 left the cat on the sofa. But 2.5 also drew the cat twice:

![LTX-2.5 drew the subject twice](images/ltx25-two-cats.jpg)

I made 2.5 the default and kept 2.3 one click away.

#### A model that did not make it: MiniMax H3 video

MiniMax also has an H3 video model, and Unsloth's stable-diffusion.cpp build runs it (`sd-cli --mode vid_gen`). It works, but a 640 × 384 clip of 124 frames at 20 steps took 25 minutes at 36 GB. That is too slow for everyday use. One flag to avoid if you try it: `--mmap` on Metal left the weights with nil buffers, the audio decode took 274 s, and the video VAE crashed.

## Part 3: Sound, and how to keep the music out

LTX's sound is its best feature and its most annoying one. Without any instruction about sound, it often fills the silence with a film score, especially in grand or cinematic scenes.

The distilled pipeline has no classifier-free guidance, so a normal negative prompt does nothing. ltx-2-mlx offers an experimental alternative, NAG (normalized attention guidance), which applies the negative prompt inside the attention layers:

```bash
--nag --negative-prompt "music, background music, soundtrack, melody, song, singing, instruments, subtitles, captions, on-screen text"
```

In a test with three seeds and a prompt without speech, all three clips had background music without NAG, and none had it with NAG. Speech and the sounds described in the prompt stayed, the picture was about the same, and runs took about 15% longer. The subtitle terms are there because LTX sometimes burns a garbled caption of the spoken line into the picture.

The second half of the fix is in the prompt: **end every video prompt with one sentence about what is heard.** For example: "Sound: the deep hum of the engine, bubbles rising, and the soft clicks of the hull." With that sentence, LTX has something to put in the soundtrack other than music.

## Part 4: From scripts to apps

Command lines are fine for testing, but I wanted something my students could use. With Claude Code, I built two small macOS apps with the same design: a Python FastAPI server that runs the model, a single HTML page as the interface, and a native window (a Swift WKWebView) that starts the server when it opens and stops it when it quits, which frees the memory.

**Local Image Studio** (port 8765):

![](./images/image-app.png)

- Switches between Qwen-Image 2.1 and MiniMax H3. Only one is loaded at a time, and switching takes 20 to 35 s.
- Text to image in the models' native aspect ratios, from 512 px to 4K with H3.
- Editing with up to 10 reference images, which you name in the prompt as Picture 1, Picture 2, and so on.
- Local edits: mark an area with a brush, circle, or box, and say what to do with it.
- Transparent backgrounds with Qwen-Image.
- Every image is saved with its settings embedded in the PNG, so "Reuse these settings" can bring them back.

**Local Video Studio** (port 8777):

![](./images/video-app.png)

- LTX (2.5 or 2.3) or Wan 2.2.
- Text to video, image to video, and **Chain**.
- Landscape or portrait at 720p or 480p, with lengths up to 20 s per clip.
- Style presets: realistic, cinematic, 3D, cartoon, anime, claymation, and watercolor.
- A "No music" switch, on by default, that adds the NAG negative prompt.
- **Improve prompt**, which rewrites a quick idea in any language into a full English prompt using a local vision model: Qwen3.8 27B or Gemma 4 12B, through llama.cpp's `llama-server` with reasoning turned off.
- A suggested length, estimated from the prompt.
- A gallery that saves each video's settings for reuse.

Three details mattered more than I expected:

- **The model runs in a child process, one job at a time.** When the job ends, the memory comes back. A queue handles the rest.
- **Reasoning off for the prompt rewriter.** With thinking turned on, the rewrite took three times as long and added nothing.
- **No caching for the interface page.** The app's WebKit view kept showing an old copy of the interface after updates, until the server started sending it with `Cache-Control: no-cache`.

### Chain: longer videos from short clips

Since one long clip runs out of memory, the video app joins short ones. Each segment starts from the last frame of the previous one. A **Look** field (the subject, setting, lighting, and framing) is added unchanged to every segment's prompt, which limits drift. In Chain mode, Improve prompt becomes **Split into segments**: you write the whole story, and the local model plans 2 to 8 segments.

Here is the LTX-2.5 chain from the comparison above, three segments of about 7 s each, planned by Qwen3.8 27B from one sentence in Portuguese:

<video src="videos/ltx25-cat-chain.mp4" controls width="100%"></video>

Two lessons about chains:

- **The voice can change from one segment to the next**, since each segment makes its own sound.
- **A segment that ends with "then holds still" freezes for seconds.** The next segment sees only the last frame, not the motion, so each segment should end in a natural pose that is part of the action.

## Part 5: Prompting rules that worked

Most failed runs were prompt problems, not model problems. These rules came from watching what LTX did with dozens of prompts:

1. **Describe what is seen, in order.** "He walks to the bathtub, then steps in and sits down." Not thoughts ("he thinks he is Captain Nemo"); the model cannot draw a thought.
2. **About one action per second**, plus about 2.5 words per second of speech. Too many actions for the length makes everything rushed and smeared.
3. **Concrete props, with size and material.** "Canudo" (a paper tube, in Portuguese) became a thin drinking straw until the prompt said "a thick cardboard tube from a paper towel roll."
4. **Gestures by what touches what.** "Presses one end of the tube against his right eye."
5. **End in a natural pose, never "holds still."**
6. **Describe camera motion explicitly when you want it.** "Static camera" plus identical start and end images gives a static clip. For motion, write it out: "glides steadily forward from left to right, the camera tracks alongside, the reef slides past below."
7. **End with one sentence of sound.**
8. **Put the setting in the start image.** If the picture shows a character on a plain white background and the story happens in a bathroom, LTX cuts abruptly to a new scene:

![The start image had no setting, so LTX cut to a bathroom it invented](images/missing-setting-cut.jpg)

<video src="videos/missing-setting-cut.mp4" controls width="100%"></video>

The fix is to edit the picture first (in Local Image Studio) so it shows the place, and only then animate it. The same goes for an object the action needs: if it is not in the first frame, it tends to pop in or appear twice.

Image to video works well when the picture already has everything. This robot, generated with H3, was animated at draft size in 38 seconds:

<video src="videos/robot-cactus-i2v.mp4" controls width="100%"></video>

### Preview, then final

Since the seed fixes the result, I work in two steps:

1. Make a **480p preview**. It takes a fraction of the time.
2. Once the motion is right, re-render at **720p** with exactly the same prompt, seed, and length.

The final video keeps the scene and the motion. Small details such as hands, faces, and text come out differently, usually better. Do not rewrite the prompt for the final, or you get a different video.

## Part 6: Letting AI agents drive the studio

The apps expose small HTTP APIs, so an AI agent can use them too. I packaged that as a skill, `local-media-studio`: a short instruction file (SKILL.md) plus one Python script, using the standard library only.

```bash
python3 localmedia.py image "a cat astronaut" --aspect 16:9 --res 1024 --engine h3
python3 localmedia.py video "um gato astronauta flutuando na estação espacial" --seconds 7
python3 localmedia.py final ~/video-gen/output/preview.mp4     # 720p, after approval
```

The script:

- Opens the right app if it is not running, and quits the other one first, because they do not fit in memory together.
- Rewrites short prompts with the local model.
- Waits for the job and prints JSON with the file paths.
- Keeps every request on the machine. Nothing is sent to a cloud service.

The same skill folder is installed for three agents: Claude Code (`~/.claude/skills`), the DeepSeek Harness (`~/.agents/skills`), and Hermes (`~/.hermes/skills`). So I can ask any of them, in Portuguese, for "a video of the Nautilus sailing past the coral," and the agent writes the prompt, makes the image, animates it, and sends me a 480p preview for approval.

Two problems showed up only when agents used the skill:

- **The agent left the image app open** when it switched to video, and memory got tight. The script asked macOS to quit the app through AppleScript, which failed silently because the agent's terminal had no permission to control other apps. The script now falls back to stopping the app's process, and tells the agent to warn the user if even that fails.
- **Music in the agent's videos.** The agent had written prompts without a sound sentence. The rule now lives in the skill's instructions.

## Part 7: A faster local brain for the agents

The agents in Part 6 can run on a cloud model or locally. Running locally keeps everything on the machine, including the prompts and the files the agent reads. With Qwen3.8 27B on llama.cpp, the answers were good but too slow to work with. An agent does not send one short prompt. Every step re-sends the whole conversation, tool definitions included, and after a few steps that is 50,000 tokens or more. At that size llama.cpp generated 7 to 8 tokens per second, and a long session dragged.

I kept the same model file and changed only the inference engine.

### Splash and DFlash2

[Splash](https://github.com/incoai/splash) is an open-source inference engine for Apple Silicon from Inco AI (Apache 2.0). It pairs each supported model with a **DFlash2 draft**, a small block-diffusion model that proposes several tokens at once. The large model then checks the whole block in one pass and keeps the tokens it agrees with. DFlash2 is lossless by design: the output is what the large model would have written alone, only faster. Splash also keeps its **prefix cache** on while it speculates. That matters for agents, because almost every new request repeats the previous one.

Splash serves the same OpenAI-compatible API as llama.cpp, so Hermes and the DeepSeek Harness only needed a new address and model name.

### Measurements

Same Mac, same GGUF file (Unsloth's Qwen3.8 27B, UD-Q4_K_XL):

| Test | llama.cpp (with MTP) | Splash + DFlash2 |
|---|---:|---:|
| Agent simulation, 12 steps, context growing from 30K to 117K tokens | 1110 s | 336 s |
| Real Hermes sessions at ~55K context | 7–8 tok/s | 45–60 tok/s |
| 8 small coding tasks with tests | 353 s | 138 s |

In real Hermes sessions, 98–99% of each prompt came from the cache, so the first token arrived in 0.1 to 3 s even with a long context. The draft was accepted at 3.7 to 6.3 tokens per cycle, more on code than on prose. Prose is where speculative decoding helps least: a short prose answer ran at about 31 tok/s.

### A real task: a landing page in one hour

Benchmarks are one thing; a long, open-ended job is another. I gave Hermes, running on Splash, this request:

> Create a landing Page for explaining how a submarine works (all physics) under the sea. Use animation.

Hermes worked on its own for an hour and delivered a single 52 KB HTML file, now [in my simulators gallery](https://mjrovai.github.io/simuladores-interativos/apps/submarine-physics/), with five animated scenes: buoyancy, pressure, propulsion and drag, sonar, and trim with the diving planes. Each scene has controls (ballast fill, depth, speed, plane angle) and live readouts of the forces.

| | |
|---|---|
| Total time | 62 min |
| Requests to the model | 107 |
| Tokens generated | ~170,000 |
| Prompt tokens | 5.5 million, 93% from the cache |
| Median generation speed | 58 tok/s, 4.4 draft tokens accepted per cycle |
| Largest context | 98K tokens, with 3 context compressions |
| Tool calls | 131: 52 patches, 30 terminal commands, 23 visual checks, 12 file writes, and a few reads |
| API failures | none |

The cache is what made the hour possible. Without it, reading 5.5 million prompt tokens at about 600 tok/s would have taken more than two and a half hours on its own.

The agent worked in a loop: write a module, test it, look at a screenshot, fix. It wrote a small test harness for the physics and caught its own mistake: at 50% ballast the net force came out at 0.07 MN instead of zero, because it had typed a constant by hand instead of deriving it. It replaced the number with the formula, so that neutral buoyancy falls exactly at half fill.

The hiccups were the context compressions. When the conversation reached about 98K tokens, Hermes asked the same local model to summarize it. The first summary took 86 s, and the next request started from a prompt that was no longer in the cache, so its first token took about a minute.

One bug got through all 23 visual checks. On my Retina screen the submarine was out of frame in every scene. The canvases were drawn at twice their size for sharpness, as they should be, but the stylesheet did not tell them to fit their box, so only the top-left quarter of each scene showed. The agent's screenshots used a pixel density of 1, where everything looked right. I described the cause, and Hermes fixed it with one line of CSS.

![The buoyancy scene: ballast at 50%, neutral, with buoyancy and weight arrows](images/submarine-buoyancy.png)

### The same task in the cloud

For reference, I gave the same prompt to the DeepSeek Harness running DeepSeek 4.1 Flash in the cloud, at about 190 tok/s. It took 30 minutes and delivered a page of the same level: eight sections built with SVG, in three files (HTML, CSS, and JavaScript, about 206 KB in all). The physics behind the readouts was correct: pressure, buoyancy, drag, propulsion power, and sonar range all checked out.

| | Hermes + Qwen3.8 27B (local, Splash) | DeepSeek Harness + DeepSeek 4.1 Flash (cloud) |
|---|---|---|
| Total time | 62 min | 30 min |
| Requests to the model | 107 | 117 |
| Tokens processed | ~5.7 million | ~20 million |
| Direct cost | none, only the Mac's electricity | US$ 0.17 |
| Where the data goes | stays on the Mac | prompts and files go to the API |
| Bug that got through | canvases out of frame on Retina screens | the Dive button made the boat rise |

The cloud agent processed more than three times as many tokens and still cost only 17 cents, because almost all of them were cache hits, billed at a fraction of the normal price. The prefix cache did the same job in both runs: on the Mac it saved time, in the cloud it saved money.

Each version also had one bug its agent did not catch. In the cloud version, the steering panel had the sign of the vertical rate reversed: pressing Dive took the depth from 120 m to 116 m.

At this price, running locally is not about saving money. It is about privacy, working offline, and not depending on a service. The cost is paid in time, twice as long for this task, and in memory on the Mac.

### Installing it

The simplest route is the Mac app:

```bash
brew install --cask incoai/tap/splash-app
```

The app offers to download its models. To reuse a GGUF already on disk, choose **Add Model from This Mac…**, then attach the vision projector and the DFlash2 draft from the model's menu. Nothing is downloaded again. The draft is a separate download from Hugging Face:

```bash
hf download incoai/Qwen3.8-27B-DFlash2 --local-dir ~/models/incoai/Qwen3.8-27B-DFlash2
```

There is also a command-line version (`brew install incoai/tap/splash`), useful in scripts:

```bash
splash serve --model local/qwen38 \
  --model-dir ~/models/Qwen3.8-27B-GGUF/Qwen3.8-27B-UD-Q4_K_XL.gguf \
  --mmproj ~/models/Qwen3.8-27B-GGUF/mmproj-F16.gguf \
  --draft-model ~/models/incoai/Qwen3.8-27B-DFlash2 \
  --port 8084 --served-model-name Qwen3.8-27B-splash \
  --default-reasoning-effort medium --thinking-token-budget 8192 \
  --idle-release off
```

Splash needs an M3 or newer. Its Metal kernels target the GPU families of the M3, M4, and M5, so an M1 or M2 Mac cannot run it.

### What went wrong along the way

- **The agent looked frozen.** One Hermes turn thought for 23,272 tokens, about 7 minutes, before calling a tool, and Hermes hides the reasoning by default. Two changes fixed it: a cap of 8,192 thinking tokens on the server (Thinking tokens in the app, `--thinking-token-budget` on the command line), and showing the reasoning in Hermes.
- **"High" means the maximum.** Qwen3.8 has three reasoning levels: low, medium, and xhigh. Splash maps "high" to xhigh. The server's default effort applies only when a request sets none, and Hermes always sends its own, so the setting that counts is in the agent. I moved Hermes to medium for daily work.
- **The model name must match exactly.** Unlike llama.cpp, Splash rejects any model name other than the one it serves.
- **Keep the model loaded.** The app frees memory after 10 idle minutes by default, which also throws away the cache that makes long agent sessions fast. For agent work, set "Free memory when idle" to Never.
- **Tool definitions count as context.** The DeepSeek Harness took several minutes to answer "hi." It had an MCP server for reverse engineering loaded, with 207 tools whose descriptions it sent with every request: 260,908 tokens, almost the whole 256K window, for a two-letter message. A cloud model with a 1M context hides this; a local model makes it obvious. Disabling that server brought requests back to a few thousand tokens.
- **The built-in chat page froze on a long answer.** It re-renders the whole answer on every streamed piece, so a 14,800-token answer froze the browser tab for minutes, although the server had finished in 3. For long jobs, use an agent or an API client.

### Memory

Splash with Qwen3.8 27B and a 256K context used 20 to 24 GB, more than llama.cpp's 18 GB, and peaked at 26 GB during the landing-page hour. At that point the Mac reported 43 of 48 GB in use and swap filling up, and I had to close other apps. On a 48 GB Mac that does not leave room for an image model, and LTX at 480p (about 19 GB) would be tight. The rule from the start of this article still holds: one large model at a time. A local agent brain and a local renderer compete for the same memory. 

> The landing-page task generated no images or videos, so the conflict did not come up there. 

The studio apps avoid this problem in their own prompt rewriting: they start llama-server for each rewrite, stop it before rendering, and refuse a rewrite while a video is being generated. Splash is different, because it is the agent's brain and stays loaded for the whole session. So the skill now handles it: if a Splash server is running, the script saves its exact launch command and stops it before the render. When the job ends, it quits the studio app and starts Splash again with the same command. 

An agent on a cloud API has no Splash server running, so nothing changes for it. While the render runs, the agent does not need its model; it is only waiting for the command to finish. In my test, a 1K image with H3 took 61 s from request to result, and Splash was answering in 9 s again after the restart. There are two costs: the agent loses Splash's prompt cache, and the studio model reloads for every render. The first attempt also taught me the order matters. Splash refused to start while the image app still held H3 in memory, so the app has to close first. The agent-driven videos in this article were made by the DeepSeek Harness, whose model runs in the cloud and takes no memory on the Mac.

![Splash's Activity panel during a Hermes session](images/splash-activity.png)

### Update: Qwen4-35B-A3B

A few days after this article went up, Alibaba released Qwen4-35B-A3B, and Splash 1.7.6 added it. It is a mixture-of-experts model: 35 billion parameters in total, but only about 3 billion are active per token. It accepts images, and its native context is 1M tokens. I used Unsloth's [UD-Q4_K_M GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) (35 GB on disk, in two files) and RadixArk's [DFlash2 draft](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2), which is only 0.8 GB.

#### Measurements

I ran the same tests as before, on the same day, one server at a time:

| Test | Qwen3.8 27B | Qwen4-35B-A3B |
|---|---:|---:|
| Agent simulation, 12 steps, 30K → 117K tokens | 239 s | **47 s** |
| One step at 100K–117K tokens | 20.5–22.9 s | 2.4–2.9 s |
| 8 coding tasks with tests, 3 runs | **24/24** | 21/24 |
| Memory, peak | 27.0 GB | 27.6 GB |

(Qwen3.8 took 336 s on the agent simulation the first time. The newer Splash version brought it down to 239 s.)

The speed gap grows with the context: at 100K tokens, one agent step takes Qwen4 about a tenth of the time. The code results tell the other half of the story. **Qwen4's failures were careless, not conceptual:** a topological sort that returned the order reversed, a missing `]`, a duration parser that rejected the valid `'P1D'`.

#### Two real tasks

**A simulator, with Hermes.** I asked Hermes, now running on Qwen4, for an interactive simulator of trigonometric equations for Brazilian high school students. The first version came in 8 minutes: 29 requests, 55,000 tokens generated at 145 to 390 tok/s, a cache hit on every request, and the first token usually in under a second. The file was well organized, with step-by-step solutions, a graph, the unit circle, eight worked examples, and a degrees/radians switch.

It also had the kind of mistakes the coding test predicted:

- **The charts vanished on Retina screens.** Each redraw multiplied the canvas height by the pixel density and saved it back, so the height doubled with every click (720, 1440, 2880…) until the canvas went blank. This is the same family of bugs that got through in the submarine page.
- **sin x = −1 gave π/2 instead of 3π/2, and cos x = −1 gave 0 instead of π.** A special case for peak values ignored the sign.
- **The text was in European Portuguese** ("ficheiro," "grelha"), although the prompt asked for a simulator for Brazilian students.

I checked each version in the browser, sent the problems back to Hermes as a prompt, and it fixed them. It took several rounds. The final version gets all 17 equations in my test set right, in both Chrome and Safari's engine, in light and dark themes. One small keyboard issue remains in Safari: with the cursor placed inside a field, the √ button inserts at the end.

Hermes then made a narrated video of the simulator with another skill, `simulator-video`, in my cloned voice. Two problems came up that had nothing to do with the model:

- **macOS blocked Hermes from reading my voice samples.** They were in `~/Documents`, and the Hermes gateway runs as a background service, which macOS does not allow into that folder. Copying the samples to a folder outside Documents fixed it.
- **The voice clone misread a word that opened a sentence.** "Clico em resolver" ("I click on solve") came out as "Pico" or "Quico." The fix was to put another word in front: "Agora, eu clico em resolver" ("Now, I click on solve").

The final video is 96 s long, and the speech, the clicks, and the screen stay in sync.

[Here](https://mjrovai.github.io/simuladores-interativos/ia-para-professores/equacoes-trigonometricas.html) is the simulator on my page (also fully uploaded by the new Qwen4). To see the video, click the red button.

![The trigonometric equations simulator made by the Hermes agent with Qwen4](./images/simu-trigo-qwen4.png)

**A coding task, with the DeepSeek Harness.** I asked the harness, now also on Qwen4, for a Roman numeral converter with pytest tests, in a new folder. It took 78 seconds and 12 tool calls, at 154 tok/s, with the first token in 1.2 s and 91% of the prompt from the cache. It created its own virtual environment inside the folder instead of installing anything outside it, and all 4,091 tests passed on the first run. I also tried 16 invalid numerals that were not in its tests, and it rejected every one.

**One look for both agents.** I wanted every page or simulator the agents make for me to look like my own work, so I wrote a third skill, `rovai-look-and-feel`, installed for Claude Code, Hermes, and the DeepSeek Harness. It includes two templates, both with light and dark themes and a theme button: one that looks like mjrovai.com for pages, and one that looks like my published simulators for classroom demos. 

To test it, I asked Hermes for a projectile motion simulator for high school students and DeepSeek Harness for a workshop page, without mentioning style. Both agents loaded the skill on their own and picked the right template: the simulator came out in the simulator style, and the page in the site style. Hermes then made the narrated video with the same `simulator-video` flow and published both. [Here](https://mjrovai.github.io/simuladores-interativos/ia-para-professores/lancamento-obliquo.html) is the projectile motion simulator; the red button plays the video.

![The projectile motion simulator made by the Hermes agent with Qwen4, using the look-and-feel skill](./images/simu-lancamento-qwen4-dark.png)

#### Reasoning effort, again

Qwen4 has different reasoning levels from Qwen3.8: **low, high, and xhigh**, plus `none`, which turns thinking off. The agents' menus do not know that. When a request names another level, Splash uses the nearest one:

| The agent sends | Qwen4 uses |
|---|---|
| minimal | low |
| low | low |
| medium | high |
| high | high |
| xhigh | xhigh |
| max | xhigh |
| ultra | error: the request is rejected |

Hermes lists all seven levels for every model, so in Hermes, Minimal is the same as Low, Medium is the same as High, and Ultra breaks every request. Its **Thinking** switch is what sends `none`. In the DeepSeek Harness, a model's levels are declared in the profile file, so I listed exactly Qwen4's four: Off, Low, High, and Xhigh.

Is xhigh worth it? I ran the coding test twice at each level:

| Effort | Passed | Time | Tokens generated |
|---|---:|---:|---:|
| high | 15/16 | 70 s | 18,328 |
| xhigh | 13/16 | 99 s | 23,491 |

xhigh used about 28% more tokens and 41% more time and did not solve more tasks. With 16 tasks the difference in score is within noise, but the difference in cost is not. I set **High** as the default in both agents, Off for quick questions, and xhigh only for a specific hard problem. Qwen4 also does not have Qwen3.8's habit of thinking for minutes: the longest reasoning in these tests was about 4,000 tokens, well under the 8,192 cap.

#### Can a system prompt fix the careless mistakes?

Qwen4's mistakes looked like a lack of attention, so I tried asking for attention. I added one sentence as a system prompt: check the code before answering, trace it by hand on a normal case and an edge case, confirm the output order and types, and look for syntax errors and variables used before assignment. Then I ran the coding test three times with it and three times without it, at effort high, alternating, with nothing else on the server:

| System prompt | Passed | Time | Tokens generated |
|---|---:|---:|---:|
| none | 23/24 | 118 s | 30,014 |
| "check your work" | 22/24 | 190 s | 47,587 |

The sentence made the answers about 60% longer and did not make them more correct. The same mistake, a variable used before it was assigned, appeared with and without it.

That test asks for one answer, with no chance to run anything. An agent works differently, so I repeated it inside Hermes: it had to write the same eight functions into one file, without seeing my tests, and I graded the file afterward. Hermes got **16 of 16 right in both versions**, two runs each. It checked its own code every time, sentence or not; in one run without it, Hermes reported finding and fixing two bugs in the topological sort before answering. The careless mistakes are real, but the agent loop of writing, running, and fixing already catches them. I left the system prompt out.

#### What else changed

- **The agent still thought it was the old model.** After the switch, Hermes introduced itself as DeepSeek V4 Flash, the cloud model it had used earlier. Its persistent memory, which goes into every prompt, still said so, and Qwen4 believed what it read there. When you change an agent's model, update its memory too.
- **The Splash app needs version 1.7.6.** Version 1.7.5 did not know Qwen4's chat template. For a GGUF split into two files, add the first one (`…-00001-of-00002.gguf`).
- **The app's launch options apply to every model.** Port, served name, and context are not saved per model. Switching between Qwen3.8 and Qwen4 in the app means changing the port and the model name as well, or the agents call the wrong address.
- **Memory.** About 25 GB in daily use and 27.6 GB at 117K tokens, with macOS reporting memory pressure as "warning" at the peak. That is a little more than Qwen3.8, so the one-model-at-a-time rule from the start of this article still holds.

Qwen4 made the local agent feel like a cloud one: answers in seconds instead of minutes, even deep into a long session. It also makes more small mistakes, so the habit that mattered most was the same as before: test what the agent delivers, in the real browser and on a real screen, before calling it done.

## Part 8: Case study: the Nautilus attack

To test the whole pipeline on something harder than a single clip, I chose a scene from my Jules Verne project. I have built an [interactive 3D simulator of the Nautilus](https://mjrovai.github.io/Vinte-Mil-Leguas/simulador/?lang=pt), based on the text and the original illustrations. The story:

1. The Nautilus cruises underwater over a coral reef.
2. It rises to the surface, with its railing up and no flag.
3. It sails toward a frigate on the horizon.
4. It switches to attack mode: the railing folds down and the flag goes up.
5. It charges the frigate.
6. It dives and breaks the frigate's rudder with its ram, and keeps going.

The difficulty is **continuity**: the same submarine, with the same shape, in every shot.

### Attempt 1: the agent's version

The DeepSeek Harness produced this version on its own with the local-media-studio skill, as a Chain of three segments rendered with LTX-2.3. Each segment starts from the last frame of the previous one, for 28 s in total:

<video src="videos/nautilus-dsh-agent.mp4" controls width="100%"></video>

The look is consistent and the story reads well, which is a good result for an agent working alone.

### Attempt 2: keyframes for every scene

I then took over, with more control. For each scene I made a start image, and for some scenes an end image too, with Qwen-Image and H3, partly based on frames from the simulator. LTX's command line accepts several images pinned to given frames (`--image PATH FRAME STRENGTH`), so a scene could start on one picture and end on another.

<video src="videos/nautilus-keyframes-v2.mp4" controls width="100%"></video>

Each scene looked good on its own, but the series failed:

- **The submarine changed shape from scene to scene**, because each scene began from a different generated image.
- **A second submarine appeared on the surface:**

![A second hull appears in the foreground](images/nautilus-two-hulls.jpg)

Two things caused it. The prompt asked for a camera "tracking alongside," so LTX filled the foreground with another hull. And when the end image placed the submarine somewhere the motion could not reach, the model invented a second one there instead.

One physics note from my feedback: in an early version the ram bounced off the rudder. A submarine with the mass of the Nautilus would not bounce; it would break the rudder and keep going. The prompt had to say so: "never slows down… smashes straight through… without the slightest recoil… keeps ploughing on past the stern."

### Attempt 3: let the simulator drive the motion

If every scene has to show the same object, the most reliable source is the 3D model itself. LTX has **IC-LoRAs** (in-context LoRAs) that condition the video on a guide video. Lightricks' [Union Control LoRA for LTX-2.3](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control) (0.65 GB) accepts edges, depth, or pose.

The pipeline:

1. In a local copy of the simulator, I added a fixed-time-step recording mode, a simple frigate, and coral. I scripted each scene's camera and motion and saved every frame, in color and as a **depth map**.
2. **H3 turned the first color frame of each scene into a photorealistic still**, keeping the composition.
3. LTX's `ic-lora` command rendered each scene with the depth video as the guide and the photorealistic still as the first frame:

```bash
ltx-2-mlx ic-lora --model models/ltx-2.3-mlx-q8 --gemma models/gemma-3-12b-it-4bit \
  --lora models/ic-lora/ltx-2.3-22b-ic-lora-union-control-ref0.5.safetensors 1.0 \
  --video-conditioning scene6_depth.mp4 1.0 \
  --image scene6_start.png 0 1.0 \
  --width 832 --height 448 --frames 145 --frame-rate 24 --prompt "..." -o scene6.mp4
```

![Simulator frame, depth guide, and LTX result](images/nautilus-sim-depth-result.jpg)

<video src="videos/nautilus-sim-vs-ltx.mp4" controls width="100%"></video>

Each 6 s scene took under 2 minutes at 480p. The submarine now kept its shape through each scene. Getting there taught me what the guide video must and must not contain:

- **Edges alone (Canny) were too sparse at sea.** LTX read the wake lines as the edge of the deck.
- **Depth alone kept the motion, but LTX reinvented the shapes.** The first frame is what fixes the look.
- **The first frame must match the guide.** When H3 made the hull thinner, or tilted it while the guide was level, LTX drew the guide's hull as a second submarine.
- **Everything in the depth guide becomes an object.** The searchlight beam rendered as a solid cone and became a "second hull." A sunbeam became a wooden pier. The bow wave became a metal frame on the seabed. Transparent effects, particles, and fish have to be hidden from the depth pass.
- **The depth scale must fit the camera distance.** In a close shot the near water and the hull both came out pure white, and LTX, with no shape to follow, invented extra cabins on the deck.

![The simulator frame and H3's photorealistic version of it](images/nautilus-sim-to-photo.jpg)

<video src="videos/nautilus-simulator-guided-v4.mp4" controls width="100%"></video>

The result is better than the keyframe version in continuity, but I am not satisfied with it yet. In my review, the attack-mode scene still grows extra cabins, and the ram scene shows details that are not on the model. The agent's first attempt, made with much less effort, is still the most pleasing to watch. I will come back to this scene. The Union Control LoRA exists only for LTX-2.3. For LTX-2.5, Lightricks has a gated "Layout to Render" IC-LoRA, made for turning a 3D layout into a realistic render, which I have not tried yet.

## Lessons

- **On a 48 GB Mac, run one model family at a time.** Close the image model before the video model, and the other way around.
- **For video, LTX is the practical choice**: about 1 minute for 1.7 s of 720p video with sound, against 6.5 minutes for silent Wan.
- **Past about 10 s, chain short clips** instead of making one long clip.
- **Always end a video prompt with a sound sentence, and use NAG** to keep the music out.
- **Work at 480p until the motion is right**, then render the final at 720p with the same seed.
- **Put everything the action needs in the first frame**: the setting, the props, the subject.
- **Watch the whole video before calling it fixed.** I checked contact sheets of a few frames per scene and declared a problem solved when it was still there in the frames I had skipped.
- **Downloads of tens of gigabytes stall silently.** Check the files, not the progress bar.
- **For strict continuity, a 3D guide helps, but every object in the guide is taken literally.**
- **For a local agent, the prefix cache matters as much as raw speed.** Each step re-sends the whole conversation; without the cache, reading it again would take longer than generating the answer.
- **A mixture-of-experts model changes what a local agent feels like.** Qwen4-35B-A3B ran the agent loop five times faster than Qwen3.8 27B in the same memory, at the price of more careless mistakes. Let the agent loop catch them: running and testing the code fixed them, while a "be careful" system prompt only made the answers 60% longer.
- **Match the reasoning effort to the model's real levels.** Agent menus list levels a model may not have. Find out which ones it accepts, and measure before choosing the highest: for Qwen4, xhigh cost more and solved no more.

## Credits

- **Image models:** [Qwen-Image 2.1](https://huggingface.co/Qwen/Qwen-Image-2.1) by Alibaba's Qwen team (Apache 2.0), and [MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) by MiniMax (MiniMax-H3-Image Community License), in Unsloth's GGUF quantization.
- **Video models:** [Wan 2.2 TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) by Alibaba's Wan team (Apache 2.0), and LTX-2.3 and LTX-2.5 by Lightricks (LTX-2 Community License), with the LTX-2.3 Union Control IC-LoRA.
- **Prompt rewriting:** Qwen3.8 27B and Gemma 4 12B, through llama.cpp.
- **Agent LLM engine:** [Splash](https://github.com/incoai/splash) by Inco AI (Apache 2.0), with the [DFlash2 draft for Qwen3.8 27B](https://huggingface.co/incoai/Qwen3.8-27B-DFlash2).
- **Agent LLM, from December 4:** Qwen4-35B-A3B by Alibaba's Qwen team, in [Unsloth's GGUF quantization](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF), with RadixArk's [DFlash2 draft](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2).
- **Runtimes:** [mlx-video](https://github.com/Blaizzy/mlx-video) by Blaizzy, [ltx-2-mlx](https://github.com/dgrauet/ltx-2-mlx) by dgrauet (MIT), [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) by leejet (MIT), and Hugging Face diffusers.
- **Apps and skill:** the code of Local Image Studio, Local Video Studio, and the local-media-studio skill was generated by Claude (Anthropic's Claude Opus 5 and Claude Opus 5.5, through Claude Code) under my direction.
- **This article** was drafted by Claude Opus 5.5 under my direction, from our working sessions, and edited by me. The same applies to the December 4 update, and to the benchmark scripts behind it.
- **Submarine landing page:** made by the Hermes agent with Qwen3.8 27B running locally on Splash, from my one-line prompt.
- **Trigonometric equations simulator and its narrated video:** made by the Hermes agent with Qwen4-35B-A3B running locally on Splash, under my direction.
- **Projectile motion simulator and its narrated video:** made by the Hermes agent with Qwen4-35B-A3B running locally on Splash, under my direction. The `rovai-look-and-feel` skill was generated by Claude (Anthropic's Claude Opus 5.5) under my direction.
- **Nautilus attack, attempt 1:** made by the DeepSeek Harness agent with the local-media-studio skill.
- **Nautilus simulator:** my own, at [mjrovai.github.io/Vinte-Mil-Leguas](https://mjrovai.github.io/Vinte-Mil-Leguas/simulador/?lang=pt).

All images and videos in this article were generated on the Mac described above, offline, with the models listed here.
