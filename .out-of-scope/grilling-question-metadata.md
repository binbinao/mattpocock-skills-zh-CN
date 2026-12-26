# Grilling 问题上的元数据

Grilling 问题只包含标题、正文和推荐答案，别无其他。以下请求不在范围内：给每个问题加上影响范围、范围大小、可逆性、优先级，或 agent 对推荐答案的置信度（以图标、标签或评分呈现）。

## 为什么这不在范围内

一轮问题是一小串供你阅读和回答的决策。给每个问题加上元数据会让每一轮变长，还多出需要权衡的东西；而 agent 对影响或置信度的猜测并不比它的推荐更可靠。如果某个决策更重要，问题的正文才是说明原因的地方。

当你想要一轮按重要程度排序时，直接提出请求："which of these are hard to undo?" 或 "how sure are you?" 就能得到那场 session 的答案；把它写进 `CLAUDE.md` / `AGENTS.md` 就能成为长期约定。

## 既往请求

- #1386: "grilling: every question looks equally important, so the high-stakes ones are hard to spot"
- #1430: "grilling: rounds don't show which decisions are high-impact or how sure the recommendation is"
