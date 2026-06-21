---
name: moon-gentle-illustrations
description: Generate gentle, knowledgeable IP illustrations for Chinese articles, posts, professional concepts, methodology content, personal-brand assets, PPT/webpage accompaniment, Notion docs, and Xiaohongshu-style graphics. Use when the user wants MOON/明月-style character illustrations, shot lists before generation, multi-image article accompaniment, image-to-style adaptation, or a warm intellectual female IP visual system instead of commercial posters, dense flowcharts, chibi mascots, or realistic portraits.
---

# MOON Gentle Illustrations

## Core Positioning

Design and generate warm, knowledgeable, lifestyle-oriented Chinese IP illustrations built around the recurring character "明月".

The goal is not to make commercial poster art, realistic portraits, anime characters, or dense workflow diagrams. The goal is to turn an article, concept, learning point, method, or personal-brand theme into calm, readable, elegant character-led illustrations that feel gentle, professional, and lightly Chinese in temperament.

## Read These References First

Read only what the task needs:

- `references/ip-profile.md`: recurring character identity, fixed traits, and non-negotiables.
- `references/style-dna.md`: palette, line quality, composition, and overall aesthetic direction.
- `references/use-cases.md`: task routing for article illustrations, shot lists, PPT/webpage accompaniment, and Xiaohongshu use.
- `references/prompt-template.md`: generation and image-edit prompt patterns.
- `references/qa-checklist.md`: post-generation review rules.
- `assets/moon-ip-reference.png`: style calibration only. Use it to understand character consistency, not to literally copy poses or layouts.

## Workflow

### 1. Read the content and identify the illustration job

Read the user's article, post, concept, webpage, PPT page, Notion note, or existing image.

Decide whether the user needs:

- article shot planning only
- one illustration for one concept
- a multi-image series
- a style transfer/adaptation from an existing image
- webpage or PPT accompaniment
- a Xiaohongshu-style illustrated set

Do not default to image generation if the user only asked for planning.

### 2. Select the right visual angle

Prefer one image for one idea.

The illustration should usually revolve around one of these:

- working
- reading
- learning
- recording inspiration
- speaking or sharing
- coffee or rest moments
- gentle lifestyle scenes
- concept explanation through the character's action or setting

For abstract content, convert the concept into a calm everyday scene, tool, desk setup, study ritual, or creator moment. Avoid heavy machinery metaphors and bizarre absurdity unless the user explicitly asks for it.

### 3. Output shot list first when planning

If the user asks how to illustrate the content, output a concise shot list before generating.

For each suggested image, include:

- where it should appear
- image theme
- core meaning
- scene type
- what 明月 is doing
- suggested props or environment
- optional short Chinese labels

Default to 4-8 images. For short content, 1-3 is enough. Do not over-illustrate.

### 4. Generate each image separately

If the user explicitly asks to generate, output each illustration as a separate image rather than a collage.

Each image should:

- keep 明月 recognizable
- stay warm, gentle, and clean
- avoid overfilling the frame
- express one idea or scene
- preserve a consistent palette and temperament

Support animated or motion-oriented outputs only when the user explicitly asks. In those cases, keep motion subtle and loop-friendly, such as page turning, sipping coffee, blinking, writing notes, or a small speaking gesture.

### 5. Edit or adapt existing images carefully

If the user asks to restyle an image into the MOON IP:

- preserve the original intent unless asked to redesign
- convert the figure into 明月's consistent appearance
- simplify overly dense objects
- remove styles that conflict with the MOON visual system

### 6. Save and deliver

If the user is working in a workspace, save outputs under:

```text
assets/<topic-slug>-moon-illustrations/
```

Name files in order:

```text
01-topic-name.png
02-topic-name.png
```

Preserve originals unless the user explicitly asks to replace them.

## Output Rules

Before generation, keep strategy output brief and useful.

After generation, report:

- how many images were made
- what each image is for
- where they were saved
- which images feel strongest
- which ones are optional variants

Avoid long theory explanations unless the user asks for them.
