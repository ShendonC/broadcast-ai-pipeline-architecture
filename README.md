# Broadcast & Generative-AI Video Pipeline Architecture

System-design blueprints and engineering notes for deterministic broadcast post-production automation and end-to-end generative-AI video workflows.

> Public architectural reference only — zero proprietary client scripts, credentials, or raw broadcast footage.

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
- **[ffmpeg-broadcast-mastering](https://github.com/ShendonC/ffmpeg-broadcast-mastering)** — deterministic vocal DSP, sidechain ducking, and 2-pass linear EBU R128 (`-14 LUFS`) compiler.
- **[gsap-60fps-video-renderer](https://github.com/ShendonC/gsap-60fps-video-renderer)** — virtual-time 60fps HTML5/GSAP renderer with raw RGBA FFmpeg piping.
- **[vlm-video-qa-critic](https://github.com/ShendonC/vlm-video-qa-critic)** — closed-loop safe-zone, facial occlusion, caption pacing, and outro-tail QA validator.
