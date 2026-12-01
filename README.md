# Stable Diffusion Anime Style Lab

**Myon_style · NeoForge SDXL Configuration & Visual Experiments**

A personal anime-style image generation project built around **Stable Diffusion WebUI NeoForge** and the **WAI-illustrious-SDX / Illustrious SDXL** model family. The focus is a clearly documented **generation configuration** for a consistent anime style.

> **Scope:** This repository documents a personal generation setup, LoRA training, and fixed-condition visual comparisons. Model weights are kept locally.

## 1. Myon_style — Visual Goal

**Myon_style** is the name I use for my preferred visual style: **cute anime portraits, soft cel shading, clean line art, expressive faces, and minimal graphic backgrounds**. I prioritize the character's face, silhouette, and cohesive shading over complex scenery.

<p align="center">
  <img src="examples/showcase/representative-result.png" alt="Myon_style representative anime illustration">
</p>

The visual style is produced using a Signature Style Preset combining artist-style tags and a LoRA. Detailed settings are documented in `style/signature-style.txt`.

`Myon_style` names my visual style. The showcase above uses the original artist-tag and `nyalia` preset. My separately trained Myonstyle_v1 LoRA series now uses the **v1.6 checkpoint at 2000 steps with an inference weight of 0.8** as its default. [LoRA training overview](lora-training/README.md)

## 2. NeoForge SDXL Configuration

| Setting | Current / recommended configuration |
| --- | --- |
| Interface | **Stable Diffusion WebUI NeoForge** |
| Checkpoint family | **WAI-illustrious-SDX / WAI-Illustrious (SDXL-based)** |
| Model compatibility | **WAI-Illustrious versions above 15.0** can be used |
| VAE | VAE configuration provided by the checkpoint |
| Base portrait resolution | **896 × 1152** |
| Sampler / Scheduler | **Kohaku LoNyu Yog / Karras** |
| Sampling steps | **15–30 recommended** |
| CFG scale | **Around 4.5 recommended; 3.5 personally preferred** |
| Prompt style | Six functional blocks separated with `BREAK` |
| Existing style LoRA | **nyalia**, weight `0.6` (not the separately trained Myonstyle_v1 LoRA) |
| ADetailer / Hires.fix | Optional refinement stages |

The full positive/negative prompt examples and six-part organization are documented in [`docs/prompt-structure.md`](docs/prompt-structure.md). Detailed settings and refinement notes are in [`docs/workflow.md`](docs/workflow.md).

For optional Hires.fix, my documented UI settings include **2× upscale**, **12 Hires steps**, **0.2 denoising**, and **Hires CFG 3**. They are preferences, not requirements for the Myon_style look.

The earlier Showcase/test configuration is archived in [`configs/baseline.yaml`](configs/baseline.yaml). My latest confirmed **896 × 1152** base resolution supersedes an earlier **832 × 1152** personal-settings screenshot; the exported Showcase image has no readable generation metadata, so its original base dimensions cannot be independently recovered from that export.

## 3. Visual Experiments

These are **personal visual comparisons**, not quantitative benchmarks. The published grids use the same author-confirmed reference setup except for the deliberately varied setting.

### Sampler — Euler / Euler a / Kohaku LoNyu Yog

![Sampler comparison](examples/comparisons/sampler-comparison.jpg)

Euler has color artifacts near hair edges and less distinct layering; Euler a produces less orderly hair shading. Both show some character-structure issues. **Kohaku LoNyu Yog** gives my preferred overall result in this example.

Sampler implementation: [Koishi-Star/Euler-Smea-Dyn-Sampler](https://github.com/Koishi-Star/Euler-Smea-Dyn-Sampler).

### Sampling Steps — 5 / 10 / 15 / 20 / 30 / 40

![Sampling steps comparison](examples/comparisons/steps-comparison.jpg)

Lower step counts look less resolved in parts of the image. **15–30 steps** is my recommended range.

### CFG Scale — 1.0 to 6.0

Below **3.5**, the image appears grayer and loses some characteristic detail. Higher CFG values strengthen the outlines. **Around 4.5** is recommended, while **3.5** is my personal preference.

![Myon_style CFG scale comparison: 1.0, 2.0, 3.0, 3.5, 4.0, 4.5, 5.0, and 6.0](examples/comparisons/cfg-comparison.jpg)

### ADetailer — Existing Initial Comparison

![Existing ADetailer comparison](examples/comparisons/adetailer-comparison.jpg)

An initial example is **already included**. It compares images labeled with detector `None` and `99coins_anime_girl_face_m_seg.pt`. Full detector, mask, and inpainting settings for a rigorously documented matched OFF/ON test are not yet recorded. ADetailer is an optional part of the workflow.

Further notes: [`docs/comparisons.md`](docs/comparisons.md).

## 4. Documentation

| File | Purpose |
| --- | --- |
| [`docs/workflow.md`](docs/workflow.md) | Full NeoForge SDXL generation sequence and configuration distinctions |
| [`docs/prompt-structure.md`](docs/prompt-structure.md) | Six-part prompt layout and original positive/negative examples |
| [`docs/comparisons.md`](docs/comparisons.md) | Detailed sampler, step, CFG, and ADetailer observations |
| [`style/signature-style.txt`](style/signature-style.txt) | Reusable current style preset (artist tags + nyalia) |
| [`configs/baseline.yaml`](configs/baseline.yaml) | Historical Showcase/comparison reference |
| [`configs/personal-preferences.md`](configs/personal-preferences.md) | Earlier recorded personal UI settings; see latest 896 × 1152 update above |
| [`lora-training/README.md`](lora-training/README.md) | **LoRA Training** — progress summary and Gura result comparison |
| [`lora-training/lora-dataset.md`](lora-training/lora-dataset.md) | Training dataset and captions |
| [`lora-training/lora-training.md`](lora-training/lora-training.md) | Training setup, checkpoints, and curves |
| [`lora-training/lora-evaluation.md`](lora-training/lora-evaluation.md) | Evaluation setup and initial observations |
| [`lora-training/lora-development-log.md`](lora-training/lora-development-log.md) | Problems and experiment decisions |
| [`configs/myonstyle-v1-initial.toml`](configs/myonstyle-v1-initial.toml) | First selected SDXL LoRA training settings (initial snapshot; local-specific values omitted) |

## 5. Project History & LoRA Training

I began putting this personal workflow into practice in **July 2025** and only **recently organized and uploaded** the material to GitHub.

The Myonstyle_v1 LoRA series began with a 1,125-step AI Toolkit run on 45 images on 2026-11-05. Later rounds expanded the dataset, tested a higher LoRA rank, and shortened captions to fit both SDXL text encoders. On 2026-12-01, I selected **v1.6 at 2,000 steps and inference weight 0.8** after visually reviewing 54 fixed-condition generations of Sanae, Yuuka, and Hoshino. This is my preferred configuration for the tested prompts. [Development history and evaluation result](lora-training/lora-development-log.md)
