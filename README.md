# Skill Shelf

A curated collection of AI agent skills I use for creative and everyday workflows.

收集和维护我自己使用的 AI Agent Skills，涵盖日常创作与工作流程。

每个 Skill 独立存放在 `skills/` 下，按需安装和更新。

## Skills 目录

| Skill | 用途 | 依赖 |
| --- | --- | --- |
| [brand-kv-generator](skills/brand-kv-generator/SKILL.md) | 将品牌需求整理成创意简报，通过完整简报或引导问答制作品牌概念 KV 海报、社交平台广告主视觉 | 支持 `imagegen` 的 Codex 环境 |

## 仓库结构

```text
skill-shelf/
├── README.md
└── skills/
    └── brand-kv-generator/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── brief-schema.md
            ├── guided-intake.md
            └── kv-prompt-template.md
```

## 在 Codex 中使用

1. 克隆或下载本仓库：`git clone https://github.com/yolollx/skill-shelf.git`。
2. 将需要使用的 Skill 完整目录复制到 Codex 的 Skills 目录，默认是 `~/.codex/skills/`；如果设置了 `CODEX_HOME`，则使用其下的 `skills/` 目录。保留 Skill 内部的相对路径。
3. 在加载了该 Skill 的会话中，使用 `$brand-kv-generator` 调用，也可以直接描述品牌 KV 需求。

例如：

```text
使用 $brand-kv-generator，为我的咖啡品牌制作一张 3:4 的小红书概念海报。
请先帮我整理需求和视觉方向。
```

`brand-kv-generator` 包含需求采集、创意整理、生图提示词和验收规则，实际生成或编辑图片需要环境提供 `imagegen`。仅下载本仓库不会安装生图工具，也不包含 API Key。

## brand-kv-generator 工作流程

需求解析 → 补齐缺项 → 素材检查 → 创意整理 → 展示确认单 → 确认生图 → 图片验收 → 交付。

- 采集品牌、产品、广告语、人群、比例、主视觉策略、表现手法、平台用途、参考素材和使用意图十个字段。
- 支持产品、品牌形象、文案、人物或生活方式、概念创意五种主视觉策略。
- 信息完整时直接整理确认单；信息不完整时分轮补问。
- 无官方素材时按非官方概念视觉处理；商业交付需要相应授权和品牌资产。
- 品牌名、广告语或 Logo 无法准确呈现时，优先交付无字底图并预留排版空间。

## 添加新的 Skill

在 `skills/` 下创建与 Skill 名称一致的目录，提供包含 `name` 和 `description` 的 `SKILL.md`，按需添加 `agents/`、`references/`、`scripts/` 或 `assets/`，然后更新上方目录表。

生成的图片、临时文件、本地凭据和未获授权的品牌素材不随 Skill 一起提交。
