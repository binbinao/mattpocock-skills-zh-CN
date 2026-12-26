# Learn

Learn 把一张图变成一条线。Learning graph 中的每个 concept 都是一个节点，当 B 只有在 A 之后才讲得通时，从 A 到 B 有一条边。难点在于选择哪些 concepts 先出现，以及哪些放在同一个 section 中。

## 绘制 learning graph

在编写或重构 Learn 之前，先在 working notes 中画出 learning graph：每个 concept，以及每个 concept 首先需要哪些 concepts。这张图是思考工具。它留在你的 notes 中，从不提交或检查。

这张图没有环。一个 **forward mention** 就是一个环：它依赖读者稍后才遇到的 concept。安排 section 的顺序，让每个 concept 的 home 都出现在它第一次被使用之前。如果某个 forward mention 在任何排序下都无法避免，只保留一个名词和链接，并把它记作以后要移除的成本。

## 安排 section 顺序

- **把相关 concepts 分在一组。** 共享同一个问题或经常一起使用的 concepts 放在同一个 section。
- **先广后深。** 前面的 section 让读者对整体有感觉：用较浅的深度介绍若干 concepts。
- **后面再深入。** 后面的 section 再回到一个 concept 讲细节。
- **对解锁其余概念的 concept 提前深入。** 当一个 concept 解锁了大部分其余内容，就早一些深入讲授它。

第一个 section 指明库解决的问题以及读者为什么需要它。这是 docs 中唯一可以用力推销的地方。

## 问题优先的叙事弧

每个 section 都按这个叙事弧展开。它是一条弧线，不是模板：headings 自由，一个广阔的 section 也可以为一组 concepts 运行一次。

1. **问题。** 读者想做的某件事，用他们自己的话表达。用没有这个概念时会让人痛苦的代码展示它。问题也可以是概念性的，或是一个 **gap**：读者期待平台或其他工具补上、但实际上没有的部分。点明这个 gap。
2. **概念。** 把它作为解决方案引入，使用它的 glossary term。链接到它所建立在的 concepts。
3. **概念开始工作。** 一个解决该问题的简洁示例。见 [`examples.md`](examples.md)。
4. **它解锁了什么。** 一行文字，指向建立在它之上的 sections。

## Asides

初次阅读的读者可以跳过的深入内容放在 **aside** 中：一个可折叠块，默认关闭。Learning graph 的叶子和 edge cases 是典型的 asides。回访的读者会打开它；初次阅读的读者可以保持在主线中的位置。

## Homes

每个 concept 的 home 是 Learn 中的一个 heading。一个 concept 不需要自己的页面或章节，但它的 heading 必须有稳定的 anchor，因为 Reference、Guides 和 Learn 的其他部分都会链接到它。
