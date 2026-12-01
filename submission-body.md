### App Name

Storybook Page

### App Description

An Agent Skill that turns one sentence into a finished storybook page: a short scene, a matching illustration and narration, all made with Pollinations models.

### App URL

### GitHub Repository URL

https://github.com/scalyxapp-jpg/storybook-skill

### Screenshot

![The finished storybook page with illustration, story and audio](https://raw.githubusercontent.com/scalyxapp-jpg/storybook-skill/main/screenshot.png)

### App Category

build

### Platform

library

### App Language

en

### Quest

#20020

### Notes for the pre-review

- `SKILL.md` uses the Agent Skills format (name + description frontmatter) and can be copied into Claude Code, Codex or another compatible agent.
- The skill generates a 60–100 word scene with a Pollinations text model, a 1280×720 illustration with a Pollinations image model and narration with a Pollinations audio model; assembly is a local HTML file.
- Sign-in uses `polli auth login` (device flow from the official `@pollinations/cli`). No API key is requested, stored or committed by the skill.
- `example/` contains a finished page made during development: `story.txt`, `illustration.jpg`, `narration.mp3` and `storybook.html`. The screenshot is that page in a browser.
- The README carries the Made with pollinations.ai badge; the example page links to pollinations.ai.
