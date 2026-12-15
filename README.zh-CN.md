# Skill Shelf

[English](README.md) | 简体中文

给 **Codex 和 Claude Code** 用的三个图片创作 Skill。可以单独安装，也可以三个一起装。第一次使用，直接把安装请求发给正在用的 Agent。

[发消息安装](#让-agent-帮你安装) · [安装后试一下](#安装后试一下) · [Git 克隆](#用-git-安装) · [npx 命令](#用-npx-安装) · [下载 ZIP](#下载-zip-手动安装)

| 你想做什么 | 选哪个 Skill | 示例 |
| --- | --- | --- |
| 做品牌海报或产品广告图，先确认创意和文案 | [品牌 KV 海报](skills/brand-kv-generator/SKILL.md) | [初步想法和完整简报](skills/brand-kv-generator/examples/requests.md) |
| 给抖音视频配一张 3:4 封面，可附人像 | [抖音 AI 博主封面](skills/douyin-ai-cover/SKILL.md) | [指定标题、人像和比例](skills/douyin-ai-cover/examples/requests.md) |
| 用马克笔图解、圈注或插画讲解知识 | [手绘科技封面](skills/tech-sketch-cover/SKILL.md) | [手绘科技封面 · 三种构图预览](skills/tech-sketch-cover/examples/requests.md) |

## 让 Agent 帮你安装

在 **Codex 或 Claude Code** 中打开能联网和操作本机文件的会话。选下面一段完整复制到聊天框，等它报告安装结果。用这种方式装好后，就可以跳到[安装后试一下](#安装后试一下)。

**品牌 KV 海报**

```text
帮我把这个 Skill 安装到当前工具的个人 Skills 目录，已安装就跳过。
https://github.com/yolollx/skill-shelf/tree/main/skills/brand-kv-generator
```

**抖音 AI 博主封面**

```text
帮我把这个 Skill 安装到当前工具的个人 Skills 目录，已安装就跳过。
https://github.com/yolollx/skill-shelf/tree/main/skills/douyin-ai-cover
```

**手绘科技封面**

```text
帮我把这个 Skill 安装到当前工具的个人 Skills 目录，已安装就跳过。
https://github.com/yolollx/skill-shelf/tree/main/skills/tech-sketch-cover
```

**三个都装**

```text
请从 https://github.com/yolollx/skill-shelf 把以下三个 Skill
分别安装到当前工具的个人 Skills 目录，保留每个目录中的全部文件。
skills/brand-kv-generator
skills/douyin-ai-cover
skills/tech-sketch-cover
已安装的跳过，完成后列出安装位置。
```

## 安装后试一下

在聊天框输入 `$`（Codex）或 `/`（Claude Code），找到对应名称即可确认已识别。如果列表还没刷新，重新打开会话。展开下方对应工具的用法，任选一条发送。

<details>
<summary>Codex 用法</summary>

```text
$brand-kv-generator 为山岚咖啡做一张冷萃海报，先帮我想广告语。
```

```text
$douyin-ai-cover 做一张工具教程封面，标题写「GitHub 入门」。
```

```text
$tech-sketch-cover 画一张手绘封面，讲 AI 把会议录音变成待办清单。
```

</details>

<details>
<summary>Claude Code 用法</summary>

```text
/brand-kv-generator 为山岚咖啡做一张冷萃海报，先帮我想广告语。
```

```text
/douyin-ai-cover 做一张工具教程封面，标题写「GitHub 入门」。
```

```text
/tech-sketch-cover 画一张手绘封面，讲 AI 把会议录音变成待办清单。
```

</details>

品牌海报会先整理需求，等你确认再生图。两个封面 Skill 都能根据选题自动选版，也可以指定本人出镜。想先看方案时，在请求末尾加「暂时不生图」。

**出图需要生图工具。** Codex 优先使用内置生图能力，Claude Code 使用你已配置的生图工具。安装 Skill 不会自动开通服务或提供 API 密钥。没有生图工具时仍可拿到提示词和素材说明。

## 用 Git 安装

适用于 macOS 和 Linux。这个仓库里有三个独立的 Skill。先把仓库克隆到个人目录，再把所需 Skill 链接到对应工具下，让它能直接找到每个 `SKILL.md`。

**第一步，克隆一次。** 如果已在 `~/skill-shelf` 克隆本仓库，直接做第二步。

```bash
git clone --depth 1 https://github.com/yolollx/skill-shelf.git "$HOME/skill-shelf"
```

**第二步，按平台链接。** 下方的 `*` 会选中三个 Skill。只装一个时，把 `*` 换成 `brand-kv-generator`、`douyin-ai-cover` 或 `tech-sketch-cover`。两个平台都用时，两段都可以执行。

**Claude Code**

```bash
mkdir -p ~/.claude/skills
ln -s "$HOME/skill-shelf"/skills/* ~/.claude/skills/
```

**Codex**

```bash
dest="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$dest"
ln -s "$HOME/skill-shelf"/skills/* "$dest/"
```

保留 `~/skill-shelf`，链接会从这里读取文件。出现 `File exists` 时，先检查同名 Skill 是否已经安装。以后更新已链接的 Skill 只需运行下面一行。

```bash
git -C "$HOME/skill-shelf" pull --ff-only
```

## 用 npx 安装

适用于 Windows、macOS 和 Linux。需要 Git 和 Node.js 22.20.0 或更高版本。在终端或 PowerShell 中执行对应命令。首次使用可能会提示下载 [Vercel Skills CLI](https://github.com/vercel-labs/skills)。

<details>
<summary>Claude Code · 安装命令 (~/.claude/skills/)</summary>

**品牌 KV 海报**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill brand-kv-generator
```

**抖音 AI 博主封面**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill douyin-ai-cover
```

**手绘科技封面**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill tech-sketch-cover
```

**一次安装全部三个**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill brand-kv-generator douyin-ai-cover tech-sketch-cover
```

**查看安装列表**

```shell
npx skills@1.11.0 list -g -a claude-code
```

</details>

<details>
<summary>Codex · 安装命令 (~/.agents/skills/)</summary>

**品牌 KV 海报**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill brand-kv-generator
```

**抖音 AI 博主封面**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill douyin-ai-cover
```

**手绘科技封面**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill tech-sketch-cover
```

**一次安装全部三个**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill brand-kv-generator douyin-ai-cover tech-sketch-cover
```

**查看安装列表**

```shell
npx skills@1.11.0 list -g -a codex
```

</details>

`-g` 让当前用户跨项目使用，`-a` 选择工具，`--copy` 复制整个 Skill，`--skill` 指定名称。此方式给 Codex 安装到 `~/.agents/skills/`。若列表显示 `not linked`，在 Codex 中输入 `$` 验证是否能找到名称。

## 下载 ZIP 手动安装

1. [下载仓库 ZIP](https://github.com/yolollx/skill-shelf/archive/refs/heads/main.zip)，解压并打开其中的 `skills` 文件夹。
2. 复制要安装的整个子文件夹，例如 `tech-sketch-cover`，放入下表对应的目录。缺少目录时新建，同名目录已存在时先检查是否有自己的修改。
3. 核对层级。以 Claude Code 为例，安装后应能直接打开 `~/.claude/skills/tech-sketch-cover/SKILL.md`。

| 工具 | macOS / Linux | Windows 资源管理器地址栏 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `%USERPROFILE%\.claude\skills` |
| Codex | `~/.codex/skills/` | `%USERPROFILE%\.codex\skills` |

设置了 `CODEX_HOME` 时，手动安装到它下面的 `skills` 目录。每个平台选一种安装方式即可。

## 仓库结构

| 每个 Skill 内的路径 | 内容 |
| --- | --- |
| `SKILL.md` | Codex 和 Claude Code 共用的入口、流程和交付要求 |
| `agents/openai.yaml` | Codex 中显示的名称、简介和默认请求 |
| `references/` | 按需读取的简报模板或构图指南 |
| `examples/` | 请求示例和该 Skill 使用的固定样图 |

新增 Skill 时，在 `skills/` 下用 Skill 名称建目录，并同步更新中英文安装说明。日常出图放入 `output/`。临时文件、凭据和未授权的品牌素材不提交。
