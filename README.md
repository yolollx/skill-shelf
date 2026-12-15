# Skill Shelf

English | [简体中文](README.zh-CN.md)

Three image creation skills for **Codex and Claude Code**. Install one or all three. The easiest way to start is to send an installation request to the agent you use.

[Ask your agent](#ask-your-agent-to-install) · [Try a skill](#try-a-skill) · [Git clone](#install-with-git) · [npx commands](#install-with-npx) · [Download ZIP](#install-from-a-zip)

| What you want to make | Skill | Examples in Chinese |
| --- | --- | --- |
| A brand poster or product ad with an approved brief | [Brand key visual](skills/brand-kv-generator/SKILL.md) | [Rough idea or complete brief](skills/brand-kv-generator/examples/requests.md) |
| A 3:4 Douyin thumbnail with an optional portrait | [Douyin AI cover](skills/douyin-ai-cover/SKILL.md) | [Titles, portraits, and aspect ratios](skills/douyin-ai-cover/examples/requests.md) |
| A visual explanation with sketches or annotations | [Hand-drawn tech cover](skills/tech-sketch-cover/SKILL.md) | [Hand-drawn tech cover gallery · three layouts](skills/tech-sketch-cover/examples/requests.md) |

## Ask your agent to install

Open a **Codex or Claude Code** session with internet access and permission to write local files. Paste one complete message below. Once the agent confirms installation, [try a skill](#try-a-skill).

**Brand key visual**

```text
Install this skill for my user account in the current tool. Skip it if already installed.
https://github.com/yolollx/skill-shelf/tree/main/skills/brand-kv-generator
```

**Douyin AI cover**

```text
Install this skill for my user account in the current tool. Skip it if already installed.
https://github.com/yolollx/skill-shelf/tree/main/skills/douyin-ai-cover
```

**Hand-drawn tech cover**

```text
Install this skill for my user account in the current tool. Skip it if already installed.
https://github.com/yolollx/skill-shelf/tree/main/skills/tech-sketch-cover
```

**All three**

```text
Install these three skills from https://github.com/yolollx/skill-shelf
in the current tool's personal skills directory. Keep each folder intact.
skills/brand-kv-generator
skills/douyin-ai-cover
skills/tech-sketch-cover
Skip any already installed and tell me where you installed them.
```

## Try a skill

Type `$` in Codex or `/` in Claude Code. Look for the installed name in the menu. Reopen the session if the list hasn't refreshed. Expand the examples for your tool and send one request.

<details>
<summary>Codex examples</summary>

```text
$brand-kv-generator Plan a cold brew poster for Mountain Mist Coffee. Suggest a tagline first.
```

```text
$douyin-ai-cover Make a tutorial cover titled “GitHub 入门”.
```

```text
$tech-sketch-cover Show how AI turns a recording into a task list.
```

</details>

<details>
<summary>Claude Code examples</summary>

```text
/brand-kv-generator Plan a cold brew poster for Mountain Mist Coffee. Suggest a tagline first.
```

```text
/douyin-ai-cover Make a tutorial cover titled “GitHub 入门”.
```

```text
/tech-sketch-cover Show how AI turns a recording into a task list.
```

</details>

Brand key visual waits for approval of the brief before generating an image. Both cover skills can choose a layout from a topic and use your own photo. To review the design first, add “Wait before generating.”

**Generating images requires an image tool.** Codex prefers its built-in image generation tool. Claude Code uses the image tool you have configured. Installing a skill does not enable a service or supply API keys. Without an image tool, you can still get a prompt and a list of input images.

## Install with Git

On macOS and Linux, clone the repository once and link the individual skill folders to the tools you use. Each tool looks for `SKILL.md` directly inside each skill folder.

**Step 1. Clone the repository.** Skip this step if you already have this repository at `~/skill-shelf`.

```bash
git clone --depth 1 https://github.com/yolollx/skill-shelf.git "$HOME/skill-shelf"
```

**Step 2. Link the skills.** The `*` selects all three. To link one, replace `*` with `brand-kv-generator`, `douyin-ai-cover`, or `tech-sketch-cover`. Run both blocks if you use both tools.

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

Keep `~/skill-shelf` in place so the links keep working. If you see `File exists`, check for an existing installation. To update the linked skills later, run the following command.

```bash
git -C "$HOME/skill-shelf" pull --ff-only
```

## Install with npx

On Windows, macOS, or Linux, use Git and Node.js 22.20.0 or newer. Run a command in a terminal or PowerShell. The first run may ask you to download the [Vercel Skills CLI](https://github.com/vercel-labs/skills).

<details>
<summary>Claude Code · install commands (~/.claude/skills/)</summary>

**Brand key visual**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill brand-kv-generator
```

**Douyin AI cover**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill douyin-ai-cover
```

**Hand-drawn tech cover**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill tech-sketch-cover
```

**All three**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a claude-code --copy --skill brand-kv-generator douyin-ai-cover tech-sketch-cover
```

**List installed skills**

```shell
npx skills@1.11.0 list -g -a claude-code
```

</details>

<details>
<summary>Codex · install commands (~/.agents/skills/)</summary>

**Brand key visual**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill brand-kv-generator
```

**Douyin AI cover**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill douyin-ai-cover
```

**Hand-drawn tech cover**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill tech-sketch-cover
```

**All three**

```shell
npx skills@1.11.0 add yolollx/skill-shelf -g -a codex --copy --skill brand-kv-generator douyin-ai-cover tech-sketch-cover
```

**List installed skills**

```shell
npx skills@1.11.0 list -g -a codex
```

</details>

`-g` installs for the current user across projects, `-a` selects your tool, `--copy` copies each complete folder, and `--skill` selects the names to install. This method uses `~/.agents/skills/` for Codex. If the list says `not linked`, type `$` in Codex to check for the skill.

## Install from a ZIP

1. [Download the repository ZIP](https://github.com/yolollx/skill-shelf/archive/refs/heads/main.zip), extract it, and open the `skills` folder.
2. Copy the entire folder for each skill you want, such as `tech-sketch-cover`, to the location below. Create the destination if needed. Check any existing copy for local edits before replacing it.
3. Verify the folder depth. For example, Claude Code should be able to open `~/.claude/skills/tech-sketch-cover/SKILL.md` directly.

| Tool | macOS / Linux | Windows File Explorer |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `%USERPROFILE%\.claude\skills` |
| Codex | `~/.codex/skills/` | `%USERPROFILE%\.codex\skills` |

For a custom `CODEX_HOME`, use its `skills` subfolder for manual installs. Pick one installation method per tool to avoid duplicate copies.

## Repository layout

| Path inside a skill | Contents |
| --- | --- |
| `SKILL.md` | Shared entry point, workflow, and deliverables for Codex and Claude Code |
| `agents/openai.yaml` | Display name, description, and default prompt in Codex |
| `references/` | Brief templates or layout guides loaded as needed |
| `examples/` | Sample requests and reusable visual references for that skill |

To add a skill, create a matching folder in `skills/` and update the installation guide in both languages. Keep routine image outputs in `output/`. Exclude temporary files, credentials, and unauthorized brand assets from commits.
