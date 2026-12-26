# Examples

Docs 以代码为主。每个示例都很简洁：只展示它解决的问题，别无其他。

## Folds

不是重点的行（imports、setup、读者已经见过的类型）折叠起来，而不是删除。读者能看到焦点，也可以展开其余部分。包含 folds 在内的完整示例，才是 examples check 编译检查的对象。

## Examples check

每个 code block 都在 CI 中由项目自己的 compiler 或 type checker 对照当前源码检查。这样代码中的重命名会让 docs 构建失败，而不是让读者踩坑。

Code block 通过检查的方式有两种：

- **就地检查**：docs 工具提取该 block 并检查它。
- **从文件引入**：该 block 是 repo 中真实文件的一个区域，而该文件已经被检查或测试。

检查是要求；运行是加分。如果示例还能像 doctest 那样运行，欢迎加上。

检查唯一跳过的 blocks 是明确标记为非代码的 blocks：shell commands、程序输出、pseudo-code。每个 block 上都要有明确标记。
