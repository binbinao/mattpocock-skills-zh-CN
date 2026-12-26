# Git hosts

> 调研于 2026-10，不保证保持最新。用它获得方向，然后自行调研当前选项：产品、价格、限制和 beta 状态变化很快。

## 类型

### 一体化平台

把 git host、充当 orchestrator 的 CI 系统和托管 runners 打包在一起，共享同一个事件流和权限模型。一个产品填充 git host、ticket tracker、orchestrator 和 runner，其 CI run 页面通常也覆盖 observability platform。每个 PR、review、label 和 check 事件既是 webhook，也是原生 trigger，因此这种类型的 trigger 目录最丰富。

**选择它的时机**：软件工厂起步很小、代码已经托管在这里，或者用户希望只有一个账单和一个登录入口。这就是 [SKILL.md](SKILL.md) 中的 “All on GitHub” 设计。厂商也发布自己的 agents，它们可能与用户的 runs 竞争，或作为其中一个 run 接入。

- [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)：默认选择；Issues、Actions、Apps 以及最大的集成生态。
- [GitLab](https://about.gitlab.com/pricing/)：issues、merge requests、CI/CD 和 runners 集成在一个产品中，支持 SaaS 或 self-managed。

### Suite git hosts

作为更大套件的一个模块出售的 git host，其中 ticket tracker 是同级产品（Jira、Azure Boards），通过链接和 webhooks 连接。Tracker 事件到达第二个事件流，因此 orchestrator 需要合并两个事件源。

**选择它的时机**：组织已经在运行这套套件，而且人类生活在 Jira 或 Azure Boards 中。软件工厂继承该 tracker 作为人类界面。

- [Bitbucket Cloud](https://support.atlassian.com/bitbucket-cloud/docs/api-request-limits/)：Atlassian 的 git host，与 Jira 和 Bitbucket Pipelines 搭配。
- [Azure DevOps (Azure Repos)](https://learn.microsoft.com/en-us/azure/devops/integrate/concepts/rate-limits)：Repos、Boards、Pipelines 和 Entra identities 位于一个组织中，填充全部四个槽位。
- [AWS CodeCommit](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)：带 IAM identities 的裸 git host；与外部 tracker 和 CI 搭配使用。

### Self-hosted git hosts

用户在自己的基础设施上运行的 git host，通常与 orchestrator 和 runners 位于同一网络。运营者设定 rate limits，上限取决于硬件。填充的每个槽位的升级、备份和 uptime 都由用户负责。

**选择它的时机**：代码必须留在本地或 air-gapped 环境，用户希望零按席位成本，或 SaaS API 预算限制了一个繁忙的软件工厂。Forgejo 和 Gitea 适合小团队，捆绑 issues 和兼容 GitHub Actions 的 CI；GitLab self-managed 和 GitHub Enterprise Server 适合组织，并保留其 Apps 和 service accounts。

- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：社区治理、轻量，自带 Forgejo Actions。
- [Gitea](https://about.gitea.com/)：轻量，带 Gitea Actions；也以托管形式出售。
- [GitLab self-managed](https://about.gitlab.com/install/) 和 [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest)：运行在用户自己基础设施上的完整平台。

### Review-first 与去中心化 git hosts

review 模型偏离 branch-and-PR 形态的 git hosts：按 commit 组织 patchsets 并对 label 投票，或在用户运行的节点之间联邦的仓库。多数软件工厂工具假设使用 PRs，因此需要构建更多胶水。在 Gerrit 中，automated check run 由 bot 账号投 `Verified`，人类投 `Code-Review`。

**选择它的时机**：用户的团队已经这样 review，或更看重联邦而非生态。

- [Gerrit](https://www.gerritcodereview.com/)：带 label 投票的 patchset review；Android 和 Chromium 的模型。
- [Tangled](https://blog.tangled.org/ci/)：构建在 AT Protocol 上的 git hosting，支持 stacked PRs 和自己的 CI runner。

### Agent-native git hosts

围绕 agent 作为主要作者构建的新 git hosts：高 commit 吞吐、以服务端读取替代 clone、按 agent 归属。整个类型还很早期（截至 2026-10），门禁和 rate limits 可能未公开：询问厂商。

**选择它的时机**：软件工厂针对一个大仓库运行大量并发 runs，clone 时间或 API limits 占主导。在一个仓库的镜像上试点一个，保留 GitHub 作为回退。

- [Cursor Origin](https://cursor.com/origin)：来自 Graphite 团队，支持 GitHub 同步以及签名过的 PR、review 和 push webhooks。
- [GitLab next-gen SCM](https://about.gitlab.com/blog/gitlab-next-gen-scm/)：重建的 GitLab 后端，提供免 clone 的 agent APIs。

### 供 runs 使用的 git storage

以千为单位创建的无头、API-first git 仓库：branches、commits 和 diffs，没有 PRs、reviews 或门禁。它们填充半个槽位，每次 run 都会铸造短生命周期的按仓库 token。

**选择它的时机**：runs 需要便宜的按 run 临时仓库或 forks（每个 ticket 一个 fork、agent 的工作状态），而 PR 仍然落在上述类型中完整的 git host 上。

- [Cloudflare Artifacts](https://www.cloudflare.com/product/artifacts/)：运行在 Workers 上的 git 兼容 storage；每个 task 从 baseline fork 一份。
- [Pierre code.storage](https://code.storage/docs)：带临时 branches 的白标 git API。

## 继续调研

用以下问题检查每个候选：

1. **Triggers**：哪些事件（PR opened、push、review submitted、label added、check finished）以 webhooks 到达 orchestrator，投递是否签名？
2. **Identity**：一个 run 能否以专用 bot 或 app 身份行动？这能让 runs 可归属，让 automated review run 批准由另一个身份编写的 PR，并决定一个 run 自己的 push 是否会触发下一个 run。
3. **Gates**：用户所在套餐和仓库可见性是否支持 required checks、required approvals 和 branch protection，bot 能否进入 bypass list？
4. **Rate limits**：每个 runner 上的每个 run 共享多少 API 预算，按什么单位计算（installation、token、user、workspace），如何扩展？
5. **填充的槽位**：同一个产品覆盖 ticket tracker、orchestrator、runner 和 observability platform 中的哪些？

在 primary sources 中寻找答案：REST API 和 webhook 参考、rate-limit 页面、定价和套餐比较页面、access-token 或 app 文档，以及 changelog 或 release notes。

最容易过时的内容：beta 和 preview 状态（整个 agent-native 和 git-storage 类型）、rate-limit 数字、哪些套餐解锁门禁，以及收购、关停和重开之后的可用性。例如截至 2026-10，AWS CodeCommit 已重新向新客户开放，Bitbucket Data Center 只作为与 Cloud 搭配的混合许可出售。

## 长期成立的陷阱

在设计依赖它们之前，确认每条仍然成立。

- **GitHub `GITHUB_TOKEN` 会终止链条。** 内置 Actions token 引起的事件不会启动新的 workflow runs（`workflow_dispatch` 和 `repository_dispatch` 除外），因此用它 push 的 run 会悄悄停掉下一个 run。从第一天起就给 runs 一个 GitHub App 身份。
- **门禁通常需要付费套餐。** 截至 2026-10，私有仓库上的 GitHub rulesets 需要 Pro、Team 或 Enterprise，GitLab approval rules 需要 Premium，强制执行的 Bitbucket merge checks 需要 Premium。
- **Rate limits 按身份计算，bot 的类型会改变限额。** 截至 2026-10，GitHub App installation 获得每小时 5,000 次请求，而 `GITHUB_TOKEN` 为 1,000 次；Bitbucket user tokens 保持基础速率，access tokens 可扩展；Azure DevOps 会随访问级别提高 bot 的预算。
- **Suite trackers 意味着两个事件流。** Orchestrator 必须自己合并 git host 和 ticket tracker 的事件。
