# Storybook Page

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

An [Agent Skills](https://agentskills.io) skill: give an agent one sentence, get back a finished storybook page — a short scene, a matching illustration, narration audio, and a viewable HTML page. Generation runs through the [polli CLI](https://www.npmjs.com/package/@pollinations/cli), so the user signs in with their own Pollen and no API key ever lands in the repository.

## Install

Point your coding agent at `SKILL.md`, or copy this folder into the skills directory of Claude Code, Codex or another Agent-Skills-compatible agent.

```
Read https://raw.githubusercontent.com/scalyxapp-jpg/storybook-skill/main/SKILL.md and follow the instructions to make a storybook page with Pollinations.
```

## What it produces

| File               | Made by                       |
| ------------------ | ----------------------------- |
| `story.txt`        | a Pollinations text model     |
| `illustration.png` | a Pollinations image model    |
| `narration.mp3`    | a Pollinations audio model    |
| `storybook.html`   | assembled from `preview.html` |

## Default models

`SKILL.md` passes every model explicitly, so nothing depends on CLI defaults:

| Step             | Model                      | Notes                                                  |
| ---------------- | -------------------------- | ------------------------------------------------------ |
| Scene text       | `z-ai/glm-5.3-flash`       | free, text endpoint                                    |
| Illustration     | `tongyi-mai/z-image-turbo` | free, 1280×720 image                                   |
| Narration        | `microsoft/mai-voice-2.1`  | free, default voice of the model                       |
| Music (optional) | `elevenlabs/music-v2`      | paid-only; generated only when the user asks for music |

See [`example/`](example/) for a finished page.

## Requirements

Node.js and `npm i -g @pollinations/cli@latest`. The agent signs the user in with `polli auth login`; no credential is stored by this skill.
