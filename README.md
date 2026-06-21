# MOON Gentle Illustrations

A Codex skill for generating gentle, knowledgeable, warm-toned Chinese IP illustrations built around the recurring character `明月`.

This skill is designed for:

- Chinese articles
- Xiaohongshu graphics
- methodology and concept illustrations
- PPT / webpage accompaniment
- Notion and blog visuals
- personal-brand illustration systems

It focuses on a soft, elegant, lightly Chinese visual identity rather than commercial posters, dense diagrams, anime, 3D characters, or realistic portraits.

## What This Skill Does

- plans article illustration shot lists before generation
- generates one-scene-per-image MOON-style illustrations
- keeps a consistent recurring IP character
- supports restyling existing images into the MOON visual system
- supports personal-brand multi-scene illustration series

## Character System

The recurring IP is `明月`:

- long black hair
- glasses
- East Asian / Chinese woman
- warm brown-orange palette
- gentle, intelligent, calm temperament
- professional but approachable

## Repository Structure

```text
moon-gentle-illustrations/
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

## Install

Copy the `moon-gentle-illustrations/` folder into your Codex skills directory:

```powershell
Copy-Item .\moon-gentle-illustrations "$HOME\\.codex\\skills\\" -Recurse
```

## Example Use

```text
Use $moon-gentle-illustrations 为这篇中文文章设计并生成 4 张明月风格的温柔知性 IP 插图。
```

```text
Use $moon-gentle-illustrations 先不要生图。
请为这篇内容输出 5 张左右的 shot list。
```

## License

This repository is published under the MIT License. See [LICENSE](LICENSE).
