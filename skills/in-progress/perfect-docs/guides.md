# Guides

一个 Guide 就是一个任务，标题采用开发者搜索时使用的说法："Add retries to a fetch call"、"Test code that uses X"。Guides 从搜索中带来读者，服务于已经知道自己想做什么的开发者。

## 选择主题

从真实问题中选取主题：issues、discussions、chat、搜索词。通过遍历 API 选出的主题属于 Reference，而不是 Guide。

## 形态

1. **最终结果**，用一两行说明。
2. **它假设了什么**：链接到读者需要的 Learn section。
3. **带代码的步骤。** 每一步是一个动作和对应的代码。
4. **完整结果**：完整且经过检查的示例，过长时使用 folds。

Quick start 采用相同的形态。它的最终结果是某一种 mode 下第一段可运行代码，并且不假设读者读过任何 Learn section。

Guide 不解释任何 concept。每个 concept 链接到它在 Learn 的 home，每次提到 export 都链接到它在 Reference 的 entry（见 [`links.md`](links.md)）。
