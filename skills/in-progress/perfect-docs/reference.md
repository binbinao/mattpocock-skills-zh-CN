# Reference

Reference 描述每个 public export 做什么，面向已经理解这个库的读者。它由手写完成，作为 docs 站点的原生页面：可以自由交叉链接，并采用任何最利于读者的形态。它从不从 doc comments 生成。

## Entries

每个 public export 恰好有一个 **entry**：一个 anchor 为该 export 名称的 heading。一个 entry 包含：

1. **签名**，作为经过检查的 code block（见 [`examples.md`](examples.md)）。签名变化时，构建会失败，直到 entry 更新。
2. **它做什么**：参数、返回值，以及它会抛出的错误。
3. **指向 Learn 的链接**：至少一个，指向该 export 背后的 concept。

Entry 负责描述。为什么以及教学都在 Learn 中，通过链接抵达。

没有 export 的东西（配置文件、CLI flags、环境变量）也需要手写 entries。每个都需要对照其选项定义位置的覆盖检查。

## Coverage check

检查双向运行：

- 使用语言自身的工具（compiler、module graph）列出包从 entry points 暴露的 public exports。任何没有 entry 的 export 都会失败。
- 列出每个 entry。名称不是 public export 的 entry 都会失败，因此重命名或删除不会留下 stale entry。

“Public” 指包暴露给使用者的内容，而不是源码中的每个 symbol。检查读取代码的 exports，从不读取 comments。
