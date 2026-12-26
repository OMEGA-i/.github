# Omni Embodied Generalist AI (OMEGA) Team

### In step with you.

We work to advance general-purpose embodied intelligence. We study how humanoids can understand people, act autonomously and learn through interaction.

[Vision](https://omega-i.github.io/en/#vision) · [Solutions](https://omega-i.github.io/en/#solutions) · [Reports](https://omega-i.github.io/en/#reports) · [中文主页](https://omega-i.github.io/zh/)

## BehaviorGPT · A Humanoid Behavior Foundation Model

**Behavior is the language of embodied intelligence.**

BehaviorGPT models human behavior as a whole. First-person vision, speech and dialogue history inform a shared plan for what to say and how to act across interaction, mobility and manipulation.

[![A humanoid holding a blue book as the plan changes from handover to placement by the sofa](./assets/a3.webp)](https://omega-i.github.io/en/#behaviorgpt)

> “Wait. Leave it by the sofa instead.”

In the concept film, the humanoid is already carrying the book. At **00:21**, the destination changes. At **00:33**, “a little softer” refers to the lamp it just switched on. Both requests depend on remembering what happened a moment earlier.

**OMEGA 研究人形机器人如何在行动中持续理解人的意图。** 在概念短片里，人形机器人捧着书，听到新指令后改变方向，再根据一句“暗一点”调节刚打开的灯。BehaviorGPT 让语音和全身动作共享同一份计划，研究机器人如何边听、边回应、边调整行动。

## Inside BehaviorGPT

| Report | Research and resources |
| --- | --- |
| 01 · [Why BehaviorGPT?](https://omega-i.github.io/en/blog/behaviorgpt/) | [Watch the 42-second concept film](https://omega-i.github.io/en/#behaviorgpt) |
| 02 · [Omni Thinker](https://omega-i.github.io/en/reports/omni-thinker/) | Multimodal reasoning and streaming responses |
| 03 · [Multimodal Parallel Generators](https://omega-i.github.io/en/reports/multimodal-parallel-generators/) | Speech · Qwen3-TTS / Motion · SeMoCo / Video · Cosmos 3 Edge (training only) |
| 04 · [SeMoCo](https://omega-i.github.io/en/blog/codec-and-generation/) | [Code](https://github.com/OMEGA-i/SeMoCo) · [Paper](https://arxiv.org/abs/2608.24334) · [Weights](https://huggingface.co/poisonousID/SeMoCo) |
| 05 · [Joystick](https://omega-i.github.io/en/reports/joystick/) | [Code](https://github.com/OMEGA-i/Joystick) · [Interactive demo](https://omega-i.github.io/Joystick/) |
| 06 · [SuperMimicKit](https://omega-i.github.io/en/reports/supermimickit/) | [Code](https://github.com/OMEGA-i/SuperMimicKit) · [Interactive demo](https://omega-i.github.io/SuperMimicKit/) · [UMR](https://github.com/OMEGA-i/UMR) · [MotionViewer](https://github.com/OMEGA-i/MotionViewer) |
| 07 · [OmegaPlayground](https://omega-i.github.io/en/blog/simulation-data/) | [Code](https://github.com/OMEGA-i/OmegaPlayground) · [Interactive demo](https://omega-i.github.io/OmegaPlayground/) |

## What we evaluated

We pretrained the motion model on **1,006 hours** of Ω-MotionVerse sequences and used approximately **910,000 text–motion pairs** for text-to-motion post-training.

| Text-to-motion benchmark | FID ↓ | R@1 ↑ |
| --- | ---: | ---: |
| HumanML3D | 0.0327 | 55.61% |
| Ω-MotionVerse | 0.0124 | 73.25% |

We retargeted motion to two humanoid platforms and validated motion on **G1 hardware**. The film visualizes the intended interaction. The scores above evaluate motion generation only.

[Website source](https://github.com/OMEGA-i/omega-i.github.io) · [SeMoCo project page source](https://github.com/OMEGA-i/SeMoCo-Page)
