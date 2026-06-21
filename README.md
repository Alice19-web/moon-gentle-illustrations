# MOON Gentle Illustrations

MOON Gentle Illustrations is a Codex skill for generating warm, elegant, knowledgeable Chinese IP illustrations built around the recurring character `明月`.

It is designed for creators who want a stable personal illustration system for:

- Chinese articles and blog posts
- Xiaohongshu graphics
- concept and methodology content
- PPT and webpage accompaniment
- Notion pages and knowledge content
- personal-brand illustration systems

This skill does **not** aim at commercial posters, dense infographics, anime characters, 3D toy styling, or realistic portraits. Its purpose is to turn ideas, scenes, and content structures into a calm, reusable, character-led visual language.

## What This Skill Can Do

- plan article illustration shot lists before generating
- generate one-scene-per-image MOON-style illustrations
- keep a consistent recurring IP character across many scenes
- restyle existing visuals into the MOON illustration system
- support multi-image personal-brand content sets
- support content scenarios like work, reading, learning, note-taking, sharing, and soft lifestyle moments

## Visual Identity

The recurring IP is `明月`:

- long black hair
- glasses
- East Asian / Chinese woman
- warm brown-orange palette
- gentle, intelligent, calm temperament
- light professional feeling
- soft, elegant, lifestyle-oriented atmosphere

The overall style is:

- clean line art
- soft watercolor or gentle color wash
- breathable white space
- warm beige / cream backgrounds
- refined but approachable

## Best Use Cases

This skill works especially well when you want:

- a recurring character instead of random visual styles
- personal-brand illustration consistency
- article visuals that feel softer than PPT infographics
- warm, human-centered concept explanation images
- illustrated content for Xiaohongshu, blogs, and educational content

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
└── moon-gentle-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── moon-ip-reference.png
    └── references/
        ├── ip-profile.md
        ├── style-dna.md
        ├── use-cases.md
        ├── prompt-template.md
        └── qa-checklist.md
```

The folder you actually install into Codex is:

```text
moon-gentle-illustrations/
```

## Install

Copy the `moon-gentle-illustrations/` folder into your local Codex skills directory:

```powershell
Copy-Item .\moon-gentle-illustrations "$HOME\.codex\skills\" -Recurse
```

## Example Prompts

Generate article illustrations:

```text
Use $moon-gentle-illustrations 为这篇中文文章设计并生成 4 张明月风格的温柔知性 IP 插图。
```

Plan shot list first:

```text
Use $moon-gentle-illustrations 先不要生图。
请为这篇内容输出 5 张左右的 shot list。
```

Generate one concept image:

```text
Use $moon-gentle-illustrations 为“持续学习不是焦虑，而是一种温柔而长期的自我更新”生成一张插图。
```

Restyle an existing image:

```text
Use $moon-gentle-illustrations 把这张图改成明月风格的插图，保留原本主题。
```

More examples can be added under `examples/prompts.md` if you want to expand this repository later.

## Why This Skill Exists

Most AI-generated illustration workflows are either too generic or too unstable to serve as a personal visual system.

This skill is meant to provide:

- a reusable recurring character
- a stable visual tone
- a content-friendly illustration workflow
- a softer alternative to hard business graphics

## License

This repository is published under the MIT License. See [LICENSE](LICENSE).
