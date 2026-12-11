# Skill Shelf

English | [简体中文](README.zh-CN.md)

A curated collection of AI agent skills I use for creative and everyday workflows.

Each skill lives in its own directory under `skills/` and can be installed and updated individually.

## Available Skills

| Skill | Purpose | Requirements |
| --- | --- | --- |
| [brand-kv-generator](skills/brand-kv-generator/SKILL.md) | Create brand concept key visuals (KVs) and social media advertising visuals from a complete brief or guided intake | A Codex environment with `imagegen` available |
| [douyin-ai-cover](skills/douyin-ai-cover/SKILL.md) | Generate a Douyin AI creator's video cover from a topic and an optional presenter photo, using a scene, tutorial, or interview layout | Codex with built-in image generation |

## Repository Structure

```text
skill-shelf/
├── README.md
├── README.zh-CN.md
└── skills/
    ├── brand-kv-generator/
    │   ├── SKILL.md
    │   ├── agents/
    │   │   └── openai.yaml
    │   └── references/
    │       ├── brief-schema.md
    │       ├── guided-intake.md
    │       └── kv-prompt-template.md
    └── douyin-ai-cover/
        ├── SKILL.md
        └── agents/openai.yaml
```

## Using Skills in Codex

1. Clone or download this repository: `git clone https://github.com/yolollx/skill-shelf.git`.
2. Copy the entire directory of the skill you want to use into your Codex skills directory. The default is `~/.codex/skills/`; if `CODEX_HOME` is set, use its `skills/` subdirectory. Preserve the skill's internal directory structure.
3. In a session where the skill is loaded, invoke it with `$brand-kv-generator` or `$douyin-ai-cover`, or describe the image you want to create.

For example:

```text
Use $brand-kv-generator to create a 3:4 concept poster for my coffee brand on Xiaohongshu.
Start by helping me define the brief and visual direction.
```

`brand-kv-generator` provides guidance for gathering requirements, developing creative direction, writing image prompts, and reviewing results. Generating or editing images requires `imagegen` in your environment. Downloading this repository does not install image generation tools or provide API keys.

For a Douyin cover, give a topic. You can also choose a scene, tutorial, or interview layout and attach your own portrait.

```text
Use $douyin-ai-cover to make a cover about turning meeting recordings into a task list with AI.
Use $douyin-ai-cover with my attached portrait and the tutorial layout. Set the title to “GitHub 入门”.
```

## brand-kv-generator Workflow

Parse requirements → Fill in missing details → Check assets → Develop creative direction → Present the brief → Confirm generation → Review the image → Deliver.

- Collect ten fields: brand name, featured product, tagline, target audience, aspect ratio, visual strategy, execution technique, platform and placement, reference assets, and intended use.
- Support five visual strategies: product-led, brand-image-led, copy-led, people/lifestyle-led, and concept-led.
- Present the confirmation brief directly when requirements are complete; otherwise, ask focused questions in rounds.
- Treat work without official assets as unofficial concept visuals. Commercial delivery requires appropriate permissions and brand assets.
- When brand names, taglines, or logos cannot be rendered accurately, prioritize a text-free base image with space reserved for later layout.

## Adding a Skill

Create a directory under `skills/` that matches the skill's name. Include a `SKILL.md` with `name` and `description` in its frontmatter, add `agents/`, `references/`, `scripts/`, or `assets/` as needed, and update the table above.

Keep generated images, temporary files, local credentials, and brand assets without the required permissions out of skill commits.
