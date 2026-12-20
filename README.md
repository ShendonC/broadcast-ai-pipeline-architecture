<p align="center">
  <img src="docs/assets/broadcast-ai-pipeline-architecture_header.png" alt="Broadcast & Generative-AI Video Pipeline Architecture" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Broadcast_Spec-1080p_29.97_%2F_60fps-FF5E7E?style=flat-square&labelColor=0D0F1A" alt="1080p 29.97/60fps" />
  <img src="https://img.shields.io/badge/Mastering-Rec.709_%2F_--14_LUFS-2BEEF6?style=flat-square&labelColor=0D0F1A" alt="Rec.709 / -14 LUFS" />
  <img src="https://img.shields.io/badge/Blueprints-Multi--Cam_%2B_GenAI_%2B_60fps-818CF8?style=flat-square&labelColor=0D0F1A" alt="3 Production Blueprints" />
  <img src="https://img.shields.io/badge/License-MIT-94A3B8?style=flat-square&labelColor=0D0F1A" alt="MIT License" />
</p>

<p align="center">
  System-design blueprints and engineering notes for deterministic broadcast post-production automation, end-to-end generative-AI narrative workflows, and closed-loop 60fps programmatic media pipelines.
</p>

> **Public architectural reference only** — zero proprietary client scripts, credentials, or raw broadcast footage.

---

## Production Architecture Overview

<p align="center">
  <img src="docs/assets/pipeline_architecture.png" alt="Production Architecture Blueprints (3 Reference Tracks)" width="100%" />
</p>

| Blueprint | Domain | Target Output & Standards | Core Stack | Public Reference |
|---|---|---|---|---|
| **01 · Multi-Cam Automation** | `Café com a Brisa` · Band FM 96.1 | `1920x1080`, `29.97fps`, Rec.709, `-14.0 LUFS / -1.5 dBTP`, 25–28 min EP + 35+ 9:16 Reels | Python, Whisper, ExtendScript, ProRes 4444, FFmpeg | [Full Episode](https://www.youtube.com/watch?v=RqbkGDTUceI) |
| **02 · Generative Short Drama** | `Quem Ama Não Esquece` · Band | Multi-platform broadcast (YouTube, Instagram, TikTok, BandPlay) | LLM Breakdown, Visual Bible, Google Flow (Veo), ComfyUI, Neural TTS, Premiere Pro / AE | [Trailer (01:18)](https://youtu.be/c7-9kNF8siw) · [Full Episode](https://youtu.be/AMpjfD5m5Vs) |
| **03 · Programmatic 60fps** | Autonomous Media Channels | 100% code-driven 60fps deliverables (>500k organic views in month 1) | HTML5/GSAP virtual-time renderer, 2-pass EBU R128 DSP, closed-loop VLM QA | [60fps Showreel](https://youtu.be/RDPoBO1ogxQ) |

---

## Blueprint 1 — Multi-Cam Broadcast Automation (`Café com a Brisa` · Band FM 96.1)

End-to-end post-production workflow converting raw 3-camera studio recordings into full broadcast episodes (`1920x1080`, `29.97fps`, Rec.709, `-14 LUFS`, 25–28 min) and clean 9:16 vertical Reels (35+ cuts across EP 1–5).

```mermaid
flowchart LR
    RAW["3-Camera Studio Raw Ingest"] --> WH["Whisper Word-Level Alignment"]
    WH --> ES["ExtendScript Timeline Assembly<br/>Multi-Cam Cuts · Comedy Zooms · 50/50 Split"]
    GFX["Brand & Motion Package<br/>8.4s Openings · ProRes 4444 Lower Thirds · Wipes"] --> ES
    ES --> CG["Adaptive Rec.709 Color Grading<br/>OLED / IPS-Safe Calibration"]
    CG --> FF["FFmpeg Broadcast Mastering<br/>EBU R128 -14.0 LUFS / -1.5 dBTP"]
    FF --> EP["16:9 Broadcast Episode (25–28 min)"]
    FF --> REELS["9:16 Vertical Reels (35+ Deliverables)"]
```

- **Reference Broadcast Episode:** [Watch Full Episode on YouTube](https://www.youtube.com/watch?v=RqbkGDTUceI)
- **Scope:** Custom logo & vector illustration, 8.4s Full HD openings, ProRes 4444 animated lower thirds, tricolor wipes, prank-call HUDs, paper-cutout thumbnails, and Python + FFmpeg + Whisper + ExtendScript automation.

---

## Blueprint 2 — End-to-End Generative-AI Short Drama (`Quem Ama Não Esquece` · Band)

Multi-scene narrative workflow orchestrating LLM breakdown, visual continuity, generative video synthesis, neural TTS, lip-sync, and broadcast finishing.

```mermaid
flowchart LR
    SC["LLM Narrative Scripting & Scene Breakdown"] --> VB["Visual Bible & Character Consistency"]
    VB --> GEN["Generative Video Synthesis<br/>Google Flow (Veo) · ComfyUI"]
    SC --> TTS["Neural TTS & Lip-Sync Alignment"]
    GEN --> EDIT["Premiere Pro / After Effects Finishing"]
    TTS --> EDIT
    EDIT --> OUT["Multi-Platform Broadcast Delivery<br/>YouTube · Instagram · TikTok · BandPlay"]
```

- **Reference Deliverables:** [Official Trailer (01:18)](https://youtu.be/c7-9kNF8siw) · [Full Episode Case](https://youtu.be/AMpjfD5m5Vs)

---

## Blueprint 3 — Programmatic 60fps Motion & Autonomous Media Channels

Code-driven motion rendering and closed-loop QA powering autonomous digital channels (>500k organic views in month 1) and a 100% programmatic 60fps showreel ([watch](https://youtu.be/RDPoBO1ogxQ)).

### Related Open-Source Implementations

| Repository | Stage | Capability |
|---|---|---|
| **[ffmpeg-broadcast-mastering](https://github.com/ShendonC/ffmpeg-broadcast-mastering)** | Audio DSP & Mastering | Deterministic vocal DSP, sidechain ducking, and 2-pass linear EBU R128 (`-14 LUFS`) compiler. |
| **[gsap-60fps-video-renderer](https://github.com/ShendonC/gsap-60fps-video-renderer)** | Programmatic Render | Virtual-time 60fps HTML5/GSAP renderer with raw RGBA FFmpeg piping. |
| **[vlm-video-qa-critic](https://github.com/ShendonC/vlm-video-qa-critic)** | Closed-Loop QA | Safe-zone, facial occlusion, caption pacing, and outro-tail visual QA validator. |
| **[video-ai-eval-rubrics](https://github.com/ShendonC/video-ai-eval-rubrics)** | Evaluation Contract | Vendor-neutral 6-axis generative video rubric and strict JSON Schema v1 taxonomy. |

---

## License

MIT License. See [LICENSE](LICENSE).
