# Animation Pipelines — code-generated daily Shorts

I'm **Mohamed Hamdy**, a builder/creator running four animated YouTube channels with a small AI-assisted team. Every video is produced with code-generated animation (three.js, Remotion, Blender, FFmpeg) instead of stock templates, so each episode is built from scratch: original script, original characters, original voice direction, word-by-word captions, and a strict quality gate before anything is scheduled.

## The channels

| Channel | Format | Cadence |
|---|---|---|
| [One Rule Town](https://www.youtube.com/@OneRuleTownShow) | Blocky 3D story Shorts: a town with one strange rule, a hero who breaks it, a twist | Daily |
| [FossilFrame 3D](https://www.youtube.com/@FossilFrame3D) | 3D dinosaur Shorts: one impossible problem, one dinosaur solution | Daily |
| [Founder Files](https://www.youtube.com/@FounderFilesDocs) | 45–90s cartoon founder stories | Daily |
| [Simply Explained Daily](https://www.youtube.com/@SimplyExplainedDailyYT) | Stickman explainers with strong hooks | Daily |

## What I build

- **Story engines**: reusable scene/character systems (blocky 3D town, 2D card characters in painted 3D worlds, stickman studio) that render a full episode from a script and a beat sheet.
- **Quality gates**: every video passes five checks before publishing — title/hook vs. viral references, script, thumbnail/first frame, render quality, and platform compliance. A single FIX blocks the schedule.
- **Retention craft**: hooks that make a promise in the first line and start paying it off within 5–10 seconds; titles and thumbnails studied daily against competitors.
- **Tooling**: caption timing, voice pipelines, render splitting across machines, and asset libraries built once at high detail and reused.

## HookLab (in this repo)

`hooklab/` is a small standalone tool I use before scripting: paste a title or first line and it scores hook strength (specificity, stakes, curiosity gap, second-person pull) and generates variants plus a ready-to-paste research prompt. Open `hooklab/index.html` in any browser — no build step.

## How I use AI builders

I prototype pipeline improvements with AI coding agents, test them on real episodes, and keep only what visibly raises quality. I'm expanding this workflow with Grok Build and the Grok API for competitor research, hook/title generation, and script iteration across all four channels.

## Selected published work

- FossilFrame 3D — Ankylosaurus episode: https://youtube.com/shorts/SmAp-oyv6xA
- Simply Explained Daily — "3 Signs You're Breathing Wrong Right Now": https://youtube.com/shorts/2dfI9IfZI1c
