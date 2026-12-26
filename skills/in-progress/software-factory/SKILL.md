---
name: software-factory
description: "设计软件工厂的共享语言：它运行的任务以及接入的服务。"
disable-model-invocation: true
---

**Software factory** 是一套由 agent 组成的系统，把 tickets、PRs 和定时计划变成已合并的代码，部署在用户选择的远程基础设施上。这个 skill 是设计软件工厂时使用的语言。讨论或白板设计软件工厂时，只使用这些术语；当用户使用 _Avoid_ 下的词时，指出对应的 canonical term。

## Tasks and runs

**Task**:
软件工厂执行的一类工作，定义一次、运行多次：review、explore、implement、ratchet。一个 task 可以作用于一个 ticket、一个 PR，或整个 codebase。
_Avoid_: 用 job、workflow、action 指代 task。CI 厂商的 workflow 文件和其中的 jobs 只是接入 task 的地方，不是 task 本身。

**Trigger**:
启动一次 run 的事件：ticket tracker 或 git host 中的变化、orchestrator 中的时钟，或另一个 run。

**Run**:
一次 task 在一个 runner 上的执行，从触发到结束，视为黑盒。一次 run 可以直接通过 orchestrator 中的逻辑触发后续 run，也可以通过修改 ticket tracker 或 git host 来触发。run 从不等待人类：它自己结束，之后人类对 ticket tracker 或 git host 的修改会触发新的 run。
_Avoid_: session

**Runner**:
run 执行时所在的一次性机器。即使机器本身长期存在，它上面也不会留下任何 run 的痕迹：run 对之前运行的唯一记忆来自 ticket tracker、git host 和 orchestrator。
_Avoid_: server、host、box、compute、sandbox

## Services

**Ticket tracker**:
tickets 存放的地方，也是软件工厂的人类界面：人类通过提交 tickets 安排工作，在 ticket 评论中与 agent 对话，他们对 ticket 的修改会触发 run。
_Avoid_: issue tracker、ticket manager、project board

**Ticket source**:
软件工厂之外任何会在 ticket tracker 中创建 ticket 的东西：反馈按钮、监控器、错误追踪器、收件箱。
_Avoid_: data source、trigger source、intake

**Git host**:
branches、PRs 和 reviews 存放的地方。
_Avoid_: code host、forge、repo

**Orchestrator**:
接收 triggers、在 runners 上启动 runs，并记录哪些 run 处于排队、运行中或已完成状态的组件。
_Avoid_: dispatcher、scheduler、control plane

**Observability platform**:
runners 发送 logs、traces 和状态的地方，人类可以通过它看到每次 run 内部发生了什么。可选：填充 runner 或 orchestrator 槽位的产品通常本身就展示得足够多。除非有东西把它写进 ticket tracker 或 git host，否则一次 run 从不依据它做决定。
_Avoid_: observability、logs、monitoring、dashboard

## 设计软件工厂

设计包含两半：**services**（每个槽位由一个产品填充）和 **tasks**（它们的 runs 推动工作流经这些 services）。

从用户的问题出发，而不是从软件工厂出发：无人处理的 tickets、等待自动 review 的 PRs、需要迁移到的更严格自动检查、没人看的 bugs。当用户说出问题，或不知道要建什么时，阅读 [EXAMPLE-TASKS.md](EXAMPLE-TASKS.md)，查看解决常见问题的 tasks。

### 慢起步

每个 trigger 都是加速器。没有刹车的加速器会变成 slop cannon。有三种刹车：

- **Automated checks**：每次 run 都必须通过的确定性门禁（类型、lint、测试）。
- **Automated review**：一次独立的 run，冷读 diff，对照 codebase 的标准和 ticket（如果有）。
- **Human review**：合并前由人类阅读 PR；它抓到的问题会变成新的 automated checks 和更敏锐的 automated review。

一次只增加一个自动 trigger，起始时先限流（每十条 bug report 处理一条、每天一次的时钟），每个 PR 都带 human review。随着刹车赢得信任再放开流量，并把每个 run 循环限制在几次尝试后交还人类。

### 填满每个槽位

每个 service 是一个槽位。一个产品可以填充多个槽位，一台服务器可以托管多个 services。三种设计并排比较：

| Service                | 全部在 GitHub 上               | Linear tickets                 | 自有 tracker             |
| ---------------------- | ------------------------------ | ------------------------------ | ------------------------ |
| Ticket tracker         | GitHub Issues                  | Linear                         | 自有应用                 |
| Ticket source          | 反馈按钮                       | 反馈按钮、监控器               | 反馈按钮、监控器         |
| Git host               | GitHub                         | GitHub                         | GitHub                   |
| Orchestrator           | GitHub Actions                 | 自有服务器 + 数据库            | 自有应用                 |
| Runner                 | Actions runner                 | Actions、E2B、Daytona 或 VPS   | 自有应用，或 sandboxes   |
| Observability platform | 无：Actions run 页面已足够     | LLM tracing 平台               | 自有应用                 |

当用户为某个槽位选产品时，先阅读该槽位的调研文档获得方向，然后自行调研当前选项；每份调研按类型对选项分组，并列出决定该槽位的问题：

- [TICKET-TRACKERS.md](TICKET-TRACKERS.md)
- [GIT-HOSTS.md](GIT-HOSTS.md)
- [RUNNERS.md](RUNNERS.md)
- [OBSERVABILITY-PLATFORMS.md](OBSERVABILITY-PLATFORMS.md)

购买 services，构建 tasks：tasks 承载用户的设计，services 是通用的。优先选择现成的 ticket tracker：它稳健，人们已经熟悉，也容易让外部用户加入。

### 追问每个 task

对每个 task，回答：

1. 什么触发它？
2. 它做什么，读写哪些 services？
3. 它接下来触发什么？
4. 人类从哪里重新介入？
5. 什么阻止两个 run 做同一件事？

对每个 ticket source，回答：什么阻止它重复提交同一个 ticket？

当每个槽位都指名了产品（observability platform 槽位可以明确选择 none），并且每个 task 和 ticket source 都回答了每个问题时，设计才算完成。
