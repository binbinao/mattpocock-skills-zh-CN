# 标准安装文案

一套安装叙事，一套措辞。`README.md` 和 `docs/` 下的每个页面都必须只说这里的内容，不能说别的。先修改这里，再同步出去。

## 托管安装优先

先介绍能自我更新的安装方式。只有当某个 agent 没有这种安装方式时，才退回 skills.sh 并标注为“手动更新”。只有当用户无需运行命令就能更新时，才算托管方式。一次性 opt-in 跟着它对应的安装命令写在一起。绝不承诺“立即生效”。

Claude Code 在本仓库使用本仓库自己的 marketplace：`.claude-plugin/marketplace.json` 与 `plugin.json`。其他托管路线也从该 marketplace 安装。这些路线只在 `plugin.json` 中的 `version` 变化时重装。

| Agent         | 路线                              | 自动更新？                                                      |
| ------------- | --------------------------------- | --------------------------------------------------------------- |
| Claude Code   | `@mattpocock` marketplace         | 是，默认开启。上游英文原版走 `@claude-plugins-official`         |
| Codex         | `@mattpocock` marketplace         | 是，启动时默认更新                                              |
| Copilot CLI   | `@mattpocock` marketplace         | 是，需要一次性设置 `autoUpdate: true`                           |
| VS Code       | Chat: Install Plugin From Source  | 是，默认每日更新                                                |
| Gemini CLI    | `gemini skills install`（复制）   | 否。Gemini extension 需要扁平的 `skills/<name>/` 布局           |
| 其他所有 agent | skills.sh                         | 否。运行 `npx skills update`，并重新运行 `add` 以获取新 skills  |

## Claude Code

<canonical-block name="claude-code">

```bash
claude plugin marketplace add vinvcn/mattpocock-skills-zh-CN
claude plugin install mattpocock-skills@mattpocock
```

默认自动更新。上游英文原版位于官方 marketplace（`claude plugin install mattpocock-skills@claude-plugins-official`）；中文版通过本仓库自己的 marketplace 安装。

</canonical-block>

## Codex

<canonical-block name="codex">

```bash
codex plugin marketplace add vinvcn/mattpocock-skills-zh-CN
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</canonical-block>

## GitHub Copilot（CLI 与 VS Code）

使用 marketplace，而不是 `copilot plugin install mattpocock/skills`。Copilot 已弃用直接从 repo 安装，因为这种方式无法自动更新。

<canonical-block name="copilot">

```bash
copilot plugin marketplace add vinvcn/mattpocock-skills-zh-CN
copilot plugin install mattpocock-skills@mattpocock
```

然后一次性把下面内容加进 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "vinvcn/mattpocock-skills-zh-CN" }, "autoUpdate": true }
  }
}
```

在 VS Code 中运行 **Chat: Install Plugin From Source**，并输入 `https://github.com/vinvcn/mattpocock-skills-zh-CN`。它会每日更新。

</canonical-block>

## Gemini CLI

Gemini 不读取 `.claude-plugin`，而且 `--path` 一次只接受一个 bucket。每个推广 bucket 安装一次，就能得到恰好推广的集合（27 个 skills，2026-10-07 验证）。

<canonical-block name="gemini">

```bash
gemini skills install https://github.com/vinvcn/mattpocock-skills-zh-CN.git --path skills/engineering
gemini skills install https://github.com/vinvcn/mattpocock-skills-zh-CN.git --path skills/productivity
```

重新运行这两条命令即可更新。

</canonical-block>

## 其他任何 agent，或想要可编辑文件（skills.sh）

`-a` 用于预选 agent。优先使用 skills.sh，而不是 agent 自带的 repo 安装器（例如 `amp skill add` 或 `pi install git:…`），因为后者还会拉取 `misc/` 和 `in-progress/`。`npx skills update` 会跳过 `add` 之后上游新增的 skills，所以这段文案提示用户重新运行 `add`。

<canonical-block name="other-agents">

```bash
npx skills@latest add vinvcn/mattpocock-skills-zh-CN -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

安装器询问要取哪些 skills 时，确保包含 `setup-matt-pocock-skills`。更新：运行 `npx skills@latest update`，并重新运行 `add` 以获取新增的 skills。

</canonical-block>

只要单独点名一个 skill，就使用单 skill 形式。`docs/` 页面不使用这个 block，因为发布站点会在页面正文上方渲染安装组件。见 [writing-docs.md](./writing-docs.md)。

<canonical-block name="skills-sh-one-skill">

```bash
npx skills@latest add vinvcn/mattpocock-skills-zh-CN --skill=<name>
```

```bash
npx skills@latest update <name>
```

</canonical-block>

`skills@latest` 在所有地方都写作固定拼法。

## 两条路线互斥

Plugin 是托管的只读集合，你订阅它；skills.sh 写入归你所有并可编辑的文件。两种都装会让用户拥有每个 skill 两份：始终告诉用户“只选一种”。
