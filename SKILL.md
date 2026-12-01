---
name: storybook-page
description: Turn an idea into a finished storybook page — a short scene, a matching illustration and narration — with Pollinations models through the polli CLI. Use when asked for a children's story, picture-book page, illustrated scene, narrated story, or an illustrated artifact to share.
license: MIT
---

# Storybook Page

Make one complete page, not a pile of prompts: **text → illustration → voice → a viewable HTML page**. All generation goes through the `polli` CLI, so the user pays from their own Pollen and no key is written into the repository.

## 1. Check access

```bash
command -v polli || npm i -g @pollinations/cli@latest
polli auth status --json
```

If the user is not signed in, run `polli --json auth login --no-browser`, read the verification URL and user code from stderr, show them to the user, and wait for approval. Never ask the user to paste an `sk_` key into chat or into a file.

## 2. Write the scene

Ask for a one-sentence premise if the user did not give one. Then write a 60–100 word scene with three beats (setup, surprise, warm ending):

```bash
polli gen text "Write a 60-100 word picture-book scene about: <premise>. Three beats. Last line is a gentle closing line." \
  --model z-ai/glm-5.3-flash \
  --system "You write warm, concrete picture-book prose. No headings, no rhyming, no moral." \
  --output story.txt
```

Read `story.txt` back. If it has headings or exceeds 120 words, rewrite it once.

## 3. Draw the page

Turn the middle beat into one concrete visual sentence, then render it:

```bash
polli gen image "<concrete scene>, picture-book illustration, warm gouache, softEdges, no text" \
  --model tongyi-mai/z-image-turbo \
  --width 1280 --height 720 --output illustration.png
```

Use `--estimate` before generating if the user asked about cost. Inspect the file (`file illustration.png`) before continuing.

## 4. Narrate it

```bash
polli gen audio "$(cat story.txt)" --model microsoft/mai-voice-2.1 --output narration.mp3
```

Optional music bed, only when asked: `polli gen audio "gentle music box lullaby" --model elevenlabs/music-v2 --duration 20 --instrumental --output music.mp3`.

## 5. Assemble and show

Copy `preview.html` next to the three files, replace `{{TITLE}}`, `{{STORY}}`, `{{ILLUSTRATION}}`, `{{NARRATION}}` with the local file names, and open it in the browser. Escape `<`, `>` and `&` in the story before inserting it into HTML.

Report exactly four things: the finished page path, the illustration path, the narration path, and `polli usage` for the spend. Do not commit generated media or credentials.
