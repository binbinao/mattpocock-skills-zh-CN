# Observability platforms

> 调研于 2026-10，不保证保持最新。用它获得方向，然后自行调研当前选项：产品、价格、限制和 beta 状态变化很快。

关于如何填充 observability platform 槽位，或如何明确选择 none 的方向说明。类型按 **人类需要看到一次 run 内部的什么** 划分：它的 log、它的 agent trace（每个 model call 和 tool call 作为 span），或该 trace 与用户系统其余部分关联后的视图。Self-hosted 与 SaaS 横跨最后三种类型。当 run 应该根据平台看到的内容采取行动时，把平台做成 ticket source：监控器提交 ticket，run 读取它。

## Runners 如何接入

每种类型通过五种 hook 之一接收数据。填充槽位时，把 hook 和产品一起写出来。

- **Harness OTel**：agent harness 自己导出 OpenTelemetry。Claude Code 和 Claude Agent SDK 接受 `CLAUDE_CODE_ENABLE_TELEMETRY=1` 加上 `OTEL_*` 变量，prompts 和 tool output 需要显式开启；Codex CLI 接受 `config.toml` 中的 `[otel]` 块。（[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/observability)、[Claude Code](https://code.claude.com/docs/en/monitoring-usage)、[Codex config](https://developers.openai.com/codex/config-advanced)）
- **Platform push**：模型平台替你发送 traces，例如 Claude Managed Agents 发往 Claude Console 中设置的 OTLP 目标。（[Claude docs](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)）
- **SDK wrapper**：在 runner 代码中调用一次，例如 LangSmith 的 `configure_claude_agent_sdk()`。
- **Hook plugin**：Claude Code hook 在每个 Stop 时读取 session transcript 并发送，例如 Langfuse 的 Claude Code plugin。
- **Gateway**：runner 的模型 base URL 指向一个 logging proxy。无需 runner 代码，但它只能看到 model calls：harness 内部的 tool calls 不可见。

OpenTelemetry 是共同线路：harness OTel 和 platform push 可以落到任何 OTLP 后端。GenAI semantic conventions（`invoke_agent`、`chat`、`execute_tool` spans）仍在演进，因此 span 名称可能会漂移。（[OTel GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans)）

## 类型 1：None（runner 或 orchestrator 产品已经展示得足够多）

**它是什么**：人类在 runner 或 orchestrator 已经展示 run 的地方阅读每次 run：CI run 页面、sandbox dashboard、保存为 run artifact 的 agent transcript。无需构建 hook，和 runner 一样可 self-host，且成本包含在内。

**软件工厂何时选择它**：每天 runs 很少、一个人观察，问题只是“它是否失败了，打印了什么？”。多数软件工厂从这里开始，当需要跨 runs 搜索、按 run 汇总 token 或成本，或需要比 runner 保留更久的日志时再升级。

**起点**：[GitHub Actions run logs](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization)、[E2B sandbox logs and metrics](https://e2b.dev/docs)、[Daytona sandbox telemetry](https://www.daytona.io/docs/en/observability/otel-collection/)、[OpenAI Agents SDK traces](https://openai.github.io/openai-agents-python/tracing/)。Sandbox 产品通常也通过 OTLP 转发同样的数据，这是升级到类型 2 的路径。

**验证**：每种 runner 产品的保留天数；部分 sandboxes 保留很少（Daytona 截至 2026-10 为 3 天）。

## 类型 2：LLM 与 agent tracing 平台

**它是什么**：围绕 agent trace 构建的后端：每次 run 是一棵 model calls 和 tool calls 构成的树，包含 token 成本、prompts 和 sessions，通常还叠加 evals 和 datasets。

**软件工厂何时选择它**：人类跨许多 runs 追问“agent 为什么那样做”；retro run 或人类比较 runs；需要按 run 汇总 token 开销。自托管开源方案可以把 transcripts 留在内部。

**类型特征**：接受 harness OTel、SDK wrapper 或 hook plugin，通常也支持 platform push。按量计费，而 agent runs 对 spans 的消耗很大（每次 tool call 一个 span），因此要按 run 而不是按请求做预算。

**起点**：[Langfuse](https://langfuse.com/pricing) 和 [Arize Phoenix](https://phoenix.arize.com)（开源、可 self-host）、[LangSmith](https://www.langchain.com/pricing-langsmith)、[Braintrust](https://www.braintrust.dev/pricing)。

**验证**：免费套餐限制、计费单位（trace、span、unit 或 GB；Braintrust 在 2026-03 改为 GB）、哪一档解锁 self-hosting，以及当前归属。

## 类型 3：通用 APM 与 logging 后端

**它是什么**：用户已有的 observability stack（每个服务的 logs、metrics、distributed traces），外加 agent 或 LLM 视图。

**软件工厂何时选择它**：团队已经在为它付费；runs 需要关联到应用自己的 traces（Agent SDK 会传播 `TRACEPARENT`，因此 run 嵌套在调用方的 trace 中）；或者一个 monitor ticket source 已经在从它读取。

**类型特征**：harness OTel 直接发往厂商的 OTLP endpoint。按 GB、事件或主机计价，因此软件工厂的流量对已有账单是零头，对新账单却可能是惊喜。

**起点**：[Datadog Agent Observability](https://www.datadoghq.com/product/llm-observability/)、[Grafana Cloud](https://grafana.com/pricing/)、[Honeycomb](https://www.honeycomb.io/pricing)、[SigNoz](https://signoz.io/pricing/)（开源）。

**验证**：agent 视图是 GA 还是 preview、哪些 harnesses 有配置指南，以及免费套餐额度。

## 类型 4：带 request logging 的 LLM gateway

**它是什么**：位于 runner 和模型提供方之间的 proxy，记录每个请求和响应，同时提供路由、keys、预算和缓存。

**软件工厂何时选择它**：用户想要按 run 的支出上限或一个供许多 runners 使用的 key vault，并顺带获得 logging；或者 harness 自身没有导出。它只能看到 model calls，因此需要与类型 2 或 3 搭配以覆盖 tool calls。

**起点**：[LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/logging)（开源，将 logs 转发到 Langfuse 或 OTel）、[Portkey](https://portkey.ai/pricing)。

**验证**：SaaS 的按请求定价，以及产品是否仍在积极开发（Helicone 在被收购后进入了维护模式，截至 2026-10）。

## 继续调研

用决定该槽位的问题检查每个候选：

1. **Runner 或 orchestrator 已经展示得足够多吗？** 把人类需要的内容（跨 run 搜索、按 run 成本、保留期）与 run 页面或 sandbox dashboard 提供的内容比较。答案为是意味着明确选择 none。
2. **Agent harness 如何导出 traces？** 找出 harness 支持五种 hook 中的哪些，以及产品接受哪些。确认 tool calls 以 spans 到达，以及 prompts 和 tool output 是否需要显式开启。
3. **能否 self-host？** 许可证、哪一档允许、运行在什么之上。当 transcripts 必须留在内部时这是决定性的。
4. **成本形态是什么？** 计费单位、免费套餐，以及给定每次 tool call 一个 span 时每次 run 的估算成本，再乘以每天 runs 数。
5. **保留期多长？** 各档保留天数，与 run 出错时人类回看多远比较。

**答案在哪里**：厂商的 pricing 页面（单位、档次、保留期）；针对具体 harness 的集成文档；harness 自己的 monitoring 文档（导出什么、哪些 flags 还是 beta）；OpenTelemetry GenAI semantic conventions；产品的 repo（许可证和发布活动）；厂商 changelog 或 blog（归属变化）。

**最快过时的内容**：免费套餐限制和价格；beta 与 preview 标记（Claude Code trace export、Console platform push、厂商 agent 视图）；归属和维护状态；计费单位；保留天数；GenAI span 名称。
