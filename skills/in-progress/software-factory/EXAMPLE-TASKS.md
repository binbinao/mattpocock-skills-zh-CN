# 示例 tasks

按所解决的问题分组的 tasks。每个 task 都会写明启动其 runs 的 trigger、一次 run 做什么，以及它接下来触发什么。多数软件工厂从其中某一个开始，再通过串联下一个来成长。

## 无人处理的 tickets 越积越多

**Explore task**
- Trigger：一个 ticket 被创建，或人类给它加了 label。
- 做什么：对照 codebase 验证 ticket 中的说法，尽量复现；将其归类（简单、可立即处理、需要人类、不是 bug），并把发现留在 ticket 上供 implementer 使用。它从不 push。
- 触发：对简单问题启动 implementer run。其他情况以给 ticket 打上 “等待人类” label 结束。

## Ready tickets 等待有人实现

**Implementer task**
- Trigger：一个 ticket 被人类或 explore run 标记为 ready。
- 做什么：实现 ticket 直到 automated checks 通过，并打开 draft PR。
- 触发：automated review run。

## PRs 等待 review

**Automated review task**
- Trigger：一个 PR 打开且还没有 automated review，或人类给它加了 label。
- 做什么：对照 codebase 的标准和它来源的 ticket review diff。
- 触发：失败时启动 rework run。通过时结束，PR 等待 human review，再由人类合并。

## 失败的 automated reviews 无人修复

**Rework task**
- Trigger：一次 automated review run 判定一个 PR 失败。
- 做什么：只修复 automated review 指出的问题，然后 push。
- 触发：automated review run。失败达到设定次数后，以给 PR 打上 “等待人类” label 结束。

## Specs 对一次 run 来说太大

**Decompose task**
- Trigger：一个 spec ticket 被加上 label。
- 做什么：把 spec 拆成 tickets，每个 ticket 记录它依赖哪些 tickets。
- 触发：implementer run。

这里的 implementer run 会挑出依赖都已关闭的下一个 ticket，并再次触发自己，直到没有 ticket 剩下。

## 迁移到更严格的 automated check

新的 lint rule（或更严格的 type setting）已开启，但只有部分 files 能通过。规则约束通过的 files，失败的 files 留在例外列表中。

**Ratchet task**
- Trigger：每日时钟。
- 做什么：从例外列表中取出一个 file，修复它直到通过更严格的检查，并打开一个 PR。
- 触发：automated review run。一旦例外列表清空，ratchet run 没有可取的 file，迁移完成。

每天一个小 PR 让 human review 保持低成本，检查只会越来越严格。

## 用户报告的 bugs 没人看

应用中的反馈按钮是一个 ticket source：它把每条报告作为已带 explore label 的 ticket 提交。explore run 负责其余工作。

## 生产问题发现得太晚

监控器（慢查询、错误率）是一个 ticket source。它为每个问题提交一个 ticket，之后再次看到同一个问题时改为在未关闭的 ticket 上发表评论。修复合并后，如果问题仍然存在，它重新打开该 ticket。

## 软件工厂自己的 runs 失败

**Fix task**
- Trigger：orchestrator 报告一次 run 失败。
- 做什么：把失败的日志作为一个 ticket 提交，如果失败可以修复，则把修复作为 PR 提出。
- 触发：automated review run。fix run 自身工作中的失败不会再触发任何东西，因此修复不会连锁。因为修复会修改软件工厂本身，它总是需要 human review。

## Codebase 发生漂移

**Architecture task**
- Trigger：夜间时钟。
- 做什么：扫描最近的变更，寻找重构候选项，并将它们作为一个 ticket 提交。
- 触发：无。人类挑选一个候选项并加上 label，启动通常的链条。

## 同样的错误反复出现

**Retro task**
- Trigger：一个 PR 合并，限流为每十个合并的 PR 一次。
- 做什么：阅读该 PR、它对应的 ticket、它的 automated reviews 和 run logs，并以 PR 形式提议修改软件工厂自己的 instructions。
- 触发：automated review run。
