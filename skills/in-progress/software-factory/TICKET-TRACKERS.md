# Ticket trackers

> 调研于 2026-10，不保证保持最新。用它获得方向，然后自行调研当前选项：产品、价格、限制和 beta 状态变化很快。

Ticket tracker 是软件工厂的人类界面。下面每种类型都是起点：了解它是什么以及软件工厂何时选择它，然后对照 [继续调研](#继续调研) 中的问题检查示例。

## 类型

### 1. Git-host tracker

内置于 git host 的 tracker，因此 tickets、branches 和 PRs 共享一个产品、一个权限模型和一个身份。当软件工厂很小、团队已经生活在 git host 上，或仓库是公开的时，软件工厂会选择它。这就是 “All on GitHub” 设计：git host 的 CI 无需胶水就能填充 orchestrator 槽位。Labels 是可靠的 router，因为 statuses 位于单独的面板上。外部开发者提交到代码所在之处；非开发者需要账号，因此反馈按钮通过 API 提交。Self-hosted git hosts 自带其 tracker。

- [GitHub Issues](https://docs.github.com/en/copilot/concepts/agents/about-third-party-agents)：默认选择；支持为 Copilot、Claude 和 Codex assign-to-agent。
- [GitLab Issues](https://about.gitlab.com/blog/how-to-use-a-work-item-created-trigger/)：从 work items 触发的 Duo Agent Platform flows。
- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：self-hosted，兼容 Actions。

需要验证：哪些 assign-to-agent 功能仍在 preview、哪些套餐包含它们；原生 agent 是否会读取后续评论，还是只读取分配时的 ticket（截至 2026-10，Copilot 只在分配时读取）。

### 2. Agent-native dev tracker

为软件团队打造的独立 SaaS tracker，把 agents 当作一等 assignee，提供 agent API 和自己的 coding agent。当产品、支持或设计人员安排工作、团队已经生活在那里，或想要精良的 triage 和 planning 视图时，软件工厂会选择它。即 “Linear tickets” 设计。Statuses 和 workflows 是一等公民，因此 “moved to Ready” 是干净的 trigger。Agents 以人类可以委派的 app users 出现，runs 可以把进度流式写入 ticket。这里的原生 agents 是所有类型中最深的，因此也能部分填充 orchestrator 和 runner 槽位。

- [Linear](https://linear.app/developers/agents)：最像 agent 的 tracker。
- [Jira](https://support.atlassian.com/jira-software-cloud/docs/collaborate-on-work-items-with-ai-agents/)：状态触发的 agents；适合已经在 Atlassian 上的组织。
- [Shortcut](https://www.shortcut.com/help/integrations/using-ai-agents)：分配 story 或在评论中提及 agent。
- [YouTrack](https://www.jetbrains.com/youtrack/)：workflows-as-code；可 self-host。

需要验证：agent API 状态（截至 2026-10，Linear 的仍是 developer preview）；原生 agent runs 如何计量和定价；agent 席位成本；agent webhooks 的确认截止时间；哪个套餐解锁面向客户的表单；self-hosted 版本的停止支持日期。

### 3. 开源 dev tracker

可以在自己的基础设施上运行的 Linear 风格 tracker，旁边还有云版本。当数据必须留在内部（air-gapped、受监管），或用户想阅读并修补 tracker 源码同时又愿意付费时，软件工厂会选择它。按状态、labels 和 custom properties 路由的方式与类型 2 大致相同；原生 agents 更年轻。

- [Plane](https://developers.plane.so/dev-tools/agents/overview)：类 Linear；按 app 的 bot users；agents 在评论中回复。
- [Huly](https://github.com/hcengineering/huly-selfhost)：一体化 workspace，支持双向 GitHub 同步；运行栈较重。
- [OpenProject](https://www.openproject.org/)：成熟、经典的项目管理。

需要验证：agent 功能状态（截至 2026-10，Plane 的仍是 beta）；哪个版本提供 guest roles 和 intake forms；许可证；self-hosted 栈的运营成本。

### 4. 通用工作工具

其数据库或任务列表兼作 tracker 的工作管理或 docs 工具。当它服务于已经生活在其中的非工程团队，或 tickets 大多是内容、ops 或 research 而不是代码时，软件工厂会选择它。表单是强项：任何拿到链接的人都能提交 ticket。路由依靠灵活的数据库属性，因此每个软件工厂都会发明自己的 schema。开发者上下文（diffs、PRs）在 git host 上一键可达。仅 SaaS。

- [Notion](https://www.notion.com/help/custom-agents)：数据库即 tracker；agents 在数据库变化时触发。
- [Asana](https://asana.com/product/ai/ai-teammates)：AI Teammates 接受分配的任务。
- [ClickUp](https://clickup.com/brain/cloud-agents)：Cloud Agents 在任务线程中返回 PR。
- [Trello](https://developer.atlassian.com/cloud/trello/guides/rest-api/webhooks/)：boards 和 lists；webhooks 加上 Butler 自动化。

需要验证：webhook 延迟和粒度（截至 2026-10，Notion 批量处理内容更新，会晚一两分钟到达）；哪个套餐包含 agents。

### 5. Repo-native tracker

作为 files 存储在 repo 中的 tickets（JSONL、Markdown），由 agents 通过 CLI 或 MCP server 编辑，并像代码一样合并。当单个开发者本地驱动 agents 并希望计划纳入 git，或作为真实 tracker 旁的一次 run 的工作记忆时，软件工厂会选择它。向 git host 的 push 是唯一的 trigger，因此 orchestrator 对比 files 来找出变化。身份属于 git host。外部提交是一个 commit 或 PR，是所有类型中最弱的，因此当其他人开始提交 tickets 时，软件工厂会升级到 git-host tracker。

- [Beads](https://github.com/steveyegge/beads)：带依赖追踪的 JSONL，因此一次 run 可以挑选下一个 unblocked ticket。
- [Backlog.md](https://github.com/MrLesk/Backlog.md)：带 Kanban 视图和 MCP server 的 Markdown 任务。

### 6. Build-your-own

软件工厂自己的应用把 tickets 存在自己的数据库中，通常紧挨着 orchestrator。即 “Own tracker” 设计。当 tracker *就是* 产品（内部平台、面向客户的支持工厂），或没有现成模型适配时，软件工厂会选择它。Triggers 变成 function calls；下面问题中的每个特征都变成要编写和维护的代码，这就是这个 skill 偏爱购买现成产品的原因。带 webhooks 的 [Airtable](https://airtable.com/developers/web/api/webhooks-overview) base 是半成品中间态。

## 继续调研

用以下问题检查每个候选。它们决定槽位：

- **Triggers**：哪些 ticket 变化（created、labelled、status moved、assigned、commented、mentioned）会发出 orchestrator 能转为 run 的 webhook 或事件？多快、多细？
- **Routing**：run 能读取哪些 labels、statuses 或 fields 来知道自己的类型（explore、implement、rework）？
- **Thread**：人类能否在评论中回答 agent，这个回复是否会触发下一次 run？
- **Identity**：是否有 API 加 bot 身份，让 runs 以自己的身份行动，人类能区分 agent 和同事？Bot 是否占用席位？
- **Native agents**：能否直接把 ticket 分配给 agent？哪些 agents、哪个套餐、如何计量？它读取什么：分配时的 ticket，还是整个 thread？
- **Outside filing**：ticket source 或客户如何创建 tickets：forms、email、chat、API？哪个套餐解锁？
- **Hosting**：仅 SaaS 还是可 self-host，采用什么许可证？

答案存在于 primary sources：API 和 webhook 参考（事件列表、payloads、投递和重试规则）、agent 或 app 开发者文档、pricing 页面和套餐比较表，以及 changelog 或 release notes。优先于博客和比较网站。

最易过时：agent 功能及其 preview 或 beta 状态、agent 计量和 credit 价格、agents 和 forms 的套餐门禁、rate limits，以及 self-hosted 版本的收购、关停和停止支持日期。Webhook 事件列表和路由模型变化较慢。

## 长期成立的陷阱

在依赖它们之前，确认每条仍然成立：

- **GitHub 的 `GITHUB_TOKEN` 陷阱**：用默认 `GITHUB_TOKEN` 做出的修改不会触发新的 workflow runs。通过给 ticket 加 label 或评论来触发下一次 run 的 run 应使用 GitHub App token。
- **Assignment-time context**：部分原生 agents 只在分配时读取 ticket，因此后续上下文要写在 PR 上。
- **Agent webhooks 要求快速确认**：orchestrator 立即确认，然后再启动 run。
- **通用工作工具中的批量 webhooks** 到达较晚；需要及时 runs 的软件工厂应改为在属性变化时触发，或选择另一种类型。
