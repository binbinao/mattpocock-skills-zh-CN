---
name: perfect-docs
description: "库的文档站点的目标状态：quick starts、Learn、Guides 和 Reference、每个事实只有一个家、概念按 learning-graph 顺序讲授、每个代码示例都对照源码检查、覆盖每个 export、严格的交叉链接、每个移动过的 URL 都有 redirect。适用于编写、重构或审计 docs 站点，决定一段文档应该放在哪里，或添加让 docs 与代码保持一致的检查。"
---

# Perfect Docs

用这个目标衡量一个 docs 站点：每个缺口都是一条 finding，每次修改都让站点更接近目标。该目标适用于任何语言和任何 docs 工具。下面的每个 **automated check** 说明它必须保证什么；项目自行选择工具。

## Vocabulary

严格使用这些词，每个词只表达一种含义。

- **Learn**：读者第一次接触这个库的旅程。它指明库解决的问题，然后按 **learning-graph** 顺序讲授每个 **concept**。
- **Quick start**：针对一种使用 **mode**，从安装到可运行代码的最短路径。
- **Mode**：使用库的一种不同方式，例如 CLI 和 library API，或若干框架中的某一个。
- **Guide**：一个任务，标题就是开发者搜索它时会用的说法。
- **Reference**：每个 public export 一个手写的 **entry**。
- **Concept**：读者使用库必须掌握的 idea。它的 **home** 是 Learn 中的一个 heading。
- **Learning graph**：concepts 作为节点，当 B 只有在 A 之后才讲得通时，从 A 到 B 有一条边。它没有环。
- **Forward mention**：按阅读顺序，在某个 concept 的 home 之前提到它。它是 learning graph 中的一个环。
- **Home**：一个事实唯一存放的地方。其他所有地方都链接到它。
- **Entry**：Reference 中一个 export 对应的 heading。它的 anchor 是该 export 的名称。
- **Aside**：Learn 中的可折叠块，存放初次阅读的读者可以跳过的深入内容。
- **Fold**：代码示例中隐藏起来、等待读者展开的行。

想到 "topic" 或 "idea" 时用 **concept**，想到 "API doc" 时用 **entry**。

## Sections

站点有三个 section，每个 section 拥有一种事实：

| Section   | 拥有                                                       | 链接到                                    |
| --------- | ---------------------------------------------------------- | ----------------------------------------- |
| Learn     | 每个 concept 是什么、为什么存在、学习的顺序                | Reference，每次提到 export 时链接         |
| Guides    | 单个任务的步骤和选择                                       | Learn（概念）、Reference（exports）       |
| Reference | 每个 export 做什么                                         | Learn，指向它背后的 concept               |

一个事实只有一个 home。其他需要它的页面都链接过去，最多附一行简短说明。这样修改行为只需改一处，站点也不会自相矛盾。

每个站点为每种 mode 都提供 quick start，放在导航最前面、Learn 之前。Quick start 采用 Guide 的形态（见 [`guides.md`](guides.md)）：以可运行且经过检查的代码结束，不讲授任何概念，因此每个 concept 链接到它在 Learn 的 home，每个 export 链接到它的 entry。

Quick starts、Learn 和 Reference 是完备的：每种 mode 都有 quick start，每个 concept 在 Learn 都有 home，每个 public export 在 Reference 都有 entry。Guides 是额外内容，不是完备性所必需的。

## Topic files

工作涉及某个领域时，阅读对应的 topic file。

- [`learn.md`](learn.md)：把 learning graph 变成阅读顺序、广度与深度、问题优先的叙事弧、asides。
- [`guides.md`](guides.md)：选择 Guide 主题以及 Guide 的形态。
- [`reference.md`](reference.md)：entry 的形态以及覆盖检查。
- [`examples.md`](examples.md)：简洁示例、folds 以及示例检查。
- [`links.md`](links.md)：交叉链接规则、链接检查、URL 列表和 redirects。
- [`style.md`](style.md)：行文风格、glossary terms 以及 style review。

## Automated checks

每项检查在 CI 中运行，违反时让构建失败。

1. **Examples**：每个 code block 都由项目的 compiler 或 type checker 对照当前源码检查。见 [`examples.md`](examples.md)。
2. **Coverage**：每个 public export 都有 entry，每个 entry 都指向一个 public export。见 [`reference.md`](reference.md)。
3. **Cross-links**：Learn 和 Guides 中每次提到 export 都链接到它的 entry，每个 entry 都链接到 Learn。见 [`links.md`](links.md)。
4. **Links**：每个内部链接和 anchor 都能解析。见 [`links.md`](links.md)。
5. **Redirects**：每个离开 URL 列表的页面或 anchor 都有 redirect 或 alias。见 [`links.md`](links.md)。

任何检查都无法判断的内容（阅读顺序、每个 section 开篇的问题、行文）属于 [`style.md`](style.md) 中的 **style review**。
