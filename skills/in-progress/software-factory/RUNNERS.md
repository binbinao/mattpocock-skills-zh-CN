# Runners

> 调研于 2026-10，不保证保持最新。用它获得方向，然后自行调研当前选项：产品、价格、限制和 beta 状态变化很快。

Runner 是 **disposable** 的：每次 run 都在全新机器上启动，不留下任何东西。五种类型填充这个槽位。它们的区别主要在于谁拥有 agent loop，以及谁拥有机器：

| 类型 | Agent loop | 机器 | 也填充 |
| --- | --- | --- | --- |
| CI runner | 你的，在 CI job 内 | CI 厂商的，或你的 | orchestrator、observability platform |
| MicroVM API | 你的，在 orchestrator 中或 runner 上 | 提供方的 | 无 |
| Bundled agent platform | 厂商的 | 厂商的 | 部分 orchestrator、observability platform |
| Bring-your-own worker | 厂商的 | 你的 | 部分 orchestrator、observability platform |
| 自有 VPS 或 containers | 你的 | 你的 | 无 |

Runner 的选择按 run 进行：review runs 用便宜的 CI runner，implementer runs 用 microVM，是常见设计。

## CI runners

每个 CI job 使用全新的 VM 或 pod，由 git host 自己的 workflow engine 启动；agent CLI 是 job 中的一个 step。Orchestrator 用 workflow trigger（issue、PR、schedule、manual dispatch）启动 run，concurrency group 防止两个 runs 同时处理同一个 ticket。托管 runners 天生 disposable；self-hosted runners 通过 ephemeral 模式实现这一点，每个 job 一个 pod，结束后删除。成本按分钟计。

**选择它的时机**：git host 是 GitHub 或 GitLab，并且所有 trigger 都是 git host 事件或时钟：workflow 文件是 orchestrator，run 页面是 observability platform，一个产品填充三个槽位。

起点：
- [GitHub Actions](https://docs.github.com/en/actions/reference/limits)：全 GitHub 软件工厂的默认选择；[pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing)。
- [Claude Code GitHub Action](https://code.claude.com/docs/en/github-actions)：把 Claude Code 作为 workflow step。
- [GitLab hosted runners](https://docs.gitlab.com/ci/runners/hosted_runners/linux/)：每个 job 一个 ephemeral VM。
- [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller)：self-hosted，在用户的 Kubernetes 上每个 job 一个 ephemeral pod。

## MicroVM APIs

一次 SDK 调用大约一秒内创建隔离的 microVM（厂商称为 “sandbox”）；orchestrator 在其中执行命令，或在其中启动 agent CLI。成本按 vCPU 和 RAM 的秒数计。Orchestrator 为每次 run 创建一个，结束时销毁，并设置 timeout 作为兜底。提供方也出售持久化能力（pause/resume、snapshots、drives）；软件工厂把它当作缓存，并把 runs 之间的记忆保存在 ticket tracker、git host 和 orchestrator 中。

**选择它的时机**：软件工厂有自己的 orchestrator（服务器、队列），想要大量短生命周期、并行的 runs，并且不想管理机器。比较最大 run 时长、并发上限，以及等待模型的时间是否计费：截至 2026-10，Vercel 只对活跃 CPU 计费，因此在它上面等待模型的时间几乎免费。

起点：[E2B](https://e2b.dev/pricing)、[Daytona](https://www.daytona.io/pricing)、[Modal Sandboxes](https://modal.com/docs/guide/sandboxes)、[Vercel Sandbox](https://vercel.com/docs/vercel-sandbox/pricing)。

## Bundled agent platforms

自带 runner 的托管 coding agent：厂商为每次 run 提供全新的 VM 或 container，在其中运行自己的 agent loop，并推送 branch 或 PR。只有 branch 留存。Runs 从 git host 或 ticket tracker 中的 @-mention 或 assignment、聊天消息、计划或 HTTP 调用启动，因此该平台填充了大部分 orchestrator；它的 transcript 视图填充 observability platform。成本包含在席位或订阅中，或按 run 收费。

**选择它的时机**：用户想要最少的活动部件，并且满意该厂商的 agent。确认它的 triggers 覆盖用户的 ticket tracker。

起点：
- [Claude Code cloud](https://code.claude.com/docs/en/claude-code-on-the-web)，配合 [scheduled tasks](https://code.claude.com/docs/en/routines) 支持 cron、API 和 GitHub event triggers。
- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)：API-first；针对一个 environment 创建 run 并流式接收事件。
- [Codex cloud](https://developers.openai.com/codex/cloud)：每个 task 一个 container。
- [Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)：把 issue 分配给 Copilot；它的 runner 是 GitHub Actions runner。

## Bring-your-own worker

Bundled platform 保留自己的 agent loop 和 runs 队列，但 tool calls 在用户托管的 worker 上执行。Worker 以出站方式轮询厂商，认领 run、执行并退出：形状与 self-hosted CI runner 相同。Disposability 由用户负责：在 Kubernetes 或 microVM API 下运行 worker，让每次 run 都得到全新的磁盘。成本是厂商的席位或用量加上用户的机器。

**选择它的时机**：用户想要 bundled agent，但 runs 需要访问私有网络、把数据留在用户机器上，或使用自定义硬件。

起点：[Claude Code self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)、[Cursor self-hosted pool](https://cursor.com/docs/cloud-agent/self-hosted-pool)、[Copilot coding agent on ARC](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)。

## 自有 VPS 或 containers

用户租用或运行的机器，每次 run 使用全新的 container（或机器）：机器可能存活数月，container 只存活一次 run。最大 run 时长取决于 orchestrator 设置的 deadline。Disposability 来自 `docker run --rm`、带 `ttlSecondsAfterFinished: 0` 的 Kubernetes Job，或在结束时销毁的机器；每个缓存都位于下一次 run 视为可选的路径上。成本为固定月费，或运行时的按秒计费。

**选择它的时机**：runs 很长、稳定或繁重，每小时成本占主导，或者服务器已经托管 orchestrator。

起点：[Fly Machines](https://docs.fly.io/machines/overview)（[pricing](https://docs.fly.io/about/pricing)）、[Hetzner Cloud](https://www.hetzner.com/cloud/) 加 Docker、[Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)。

## 继续调研

### 决定槽位的问题

结合软件工厂的 runs 检查每个候选：

1. **Orchestrator 如何启动它？** Workflow trigger、SDK 调用、@-mention、HTTP 调用，还是 worker 认领的厂商队列。这是否符合设计已经指名的 orchestrator？
2. **最大 run 时长和并发上限是多少？** 找到各套餐的默认 timeout 和上限，以及达到上限时会发生什么。拿它们与设计中最长的 run 和最繁忙的突发比较。
3. **成本形态是什么？** 按分钟、按 vCPU 与 RAM 秒数、仅活跃 CPU、按 run、按席位，还是固定月费。等待模型的时间是否计费？模型 tokens 包含在价格内还是另计？
4. **如何实现 disposability？** 默认全新、ephemeral flag，或 orchestrator 自己负责清理。存在哪些持久化功能，设计能否把它们限制为缓存？
5. **一次 run 能访问什么？** 私有网络访问、出站防火墙或 allowlist、secrets 如何到达 runner，以及还有谁能读取它们。
6. **它还填充哪些槽位？** 把它读取的 triggers 计为 orchestrator 覆盖，把 run 页面或 transcript 计为 observability platform 覆盖。

### 答案在哪里

- 厂商的 **limits 或 quotas 页面** 和 **pricing 页面**，优先于 landing page。
- **SDK 或 API 参考** 中的 create 调用：timeout、lifecycle 和 network 参数。
- **security 或 networking 文档**：防火墙、allowlists 和 secret 处理。
- **changelog 或 release notes**：beta、preview 和 GA 状态，以及套餐门禁（Team、Enterprise）。
- 对 CI runners，查看 git host 的 **billing 文档**。

### 最快过时的内容

- **价格和免费额度。** 截至 2026-10，GitHub 曾宣布对 self-hosted runners 收取每分钟费用，随后推迟。
- **Beta、preview 和 early-access 状态**，以及哪些套餐解锁功能。截至 2026-10，Claude Managed Agents 和 Claude Code self-hosted environments 都处于 beta。
- **各档默认 timeout 和最大 run 时长**。
- **Bundled platforms 的 trigger 集成**：哪些 ticket trackers 和聊天工具能启动 run。
- **启动时间**，这些是厂商声明；如果重要就自行测量。

上述类型特征（谁拥有 loop、谁拥有机器、填充哪些槽位）变化较慢；相信它们，而不是这里的任何数字。
