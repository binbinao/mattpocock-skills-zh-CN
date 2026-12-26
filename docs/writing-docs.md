# 编写 docs 页面

本文件译自上游 `.agents/writing-docs.md`。本仓库的 docs 页面沿用同一结构约定；文中的发布站点（aihero.dev）与上游 repo 链接指向上游。

`engineering/` 和 `productivity/` 中的每个 skill 都有一个面向人的 **docs 页面**，位于 `docs/<bucket>/<skill-name>.md`。docs 目录镜像 `skills/` 下的这两个 bucket 文件夹。页面发布在上游的 `https://aihero.dev/skills-<skill-name>`；无论属于哪个 bucket，URL 始终是 `skills-<skill-name>`，所以 docs 路径只负责 repo 内部组织。页面不是 skill，也不是 `SKILL.md` 的副本。只有这两个 bucket 是推广的；其余（`misc/`、`in-progress/`、`deprecated/`）不随附 docs 页面。

这些 skills 大多是 **user-invoked**：agent 永远不会主动触发它们，所以*你*就是那个必须记住它们存在、并知道何时伸手去用它们的索引。这份记忆就是**认知负担**。docs 页面的职责是减轻它：围绕一个 skill 为一位读者定向，让他们能把它装进脑子里，知道何时伸手，并看清它在系统中的位置。这些页面共同构成分布式 router；每页是一个节点。

每当推广的 skill 被新增、重命名或行为发生变化时，就创建或重新同步它的 docs 页面。重命名会同时移动文件（`docs/<bucket>/<old>.md` → `docs/<bucket>/<new>.md`），因为发布 URL 跟随名称；在 `engineering/` 与 `productivity/` 之间迁移的 skill 也会把 docs 文件移到对应文件夹。`misc/`、`in-progress/`、`deprecated/` 中的 skills 没有页面，因为都不是推广 bucket。从这些 bucket 移入 `engineering/` 或 `productivity/` 的 skill 会获得页面；反向移动则失去页面。被彻底移除的推广 skill 保留其页面作为 **archived** 页面：正文保持原样，开头加一个引用块公告（`> **Archived.** ...`）注明版本。

因为这些页面发布在 `aihero.dev`，**每条链接都是绝对地址**：绝不使用 repo 相对路径。指向其他 skill 的链接使用 `https://aihero.dev/skills-<name>`；指向 repo 内容的链接使用完整的 `https://github.com/mattpocock/skills/...` URL。在 repo 里可用的相对链接，发布后就会失效。

页面没有 H1。发布页面的标题来自由 slug 决定。

## 页面结构

按下面的模板填写，并保持顺序。**固定框架**（`## 它做什么`、`## 何时使用`、`## 它在整体中的位置`）出现在每一页；`## 前置条件` 和自由发挥的实质章节只写这个 skill 真正需要的内容，其余删掉。

让页面值得一读的四个章节是：`它做什么`、`何时使用`、`常见问题`、`它正常工作的标志`。前两个为读者定向；后两个让页面不再只总结 skill，而是回答读者自己的处境。后两个各有一条达标线（见下文），但既没达到这两条中任何一条的页面，应算作未完成，而不是“完成且简短”。

**页面不写安装命令。** 发布页面的模板会在正文上方渲染安装组件（复制按钮、单 skill 命令、整套命令和更新行）。页面再写一遍，读者就会看到同一个命令两次，且两份会漂移：每个页面手写的这一对命令已经落后于旁边的组件。安装措辞属于站点，不属于页面。

<page-template>

## 它做什么

一到两段平实的说明。先讲这个 skill 的一句话职责，再说明**定义性约束**：这个事实让该 skill 与显而易见的默认做法不同（对 `to-spec` 来说，它不会再次访谈用户，而是综合已知内容）。用平实的陈述句表达，不要写成带标签的旁注，如“定义性约束：”或“关键点：”；这种公式读起来像填充。这一行是页面上最有价值的内容，绝不能省略。

## 何时使用

分两个几乎总是同时出现的节拍，说明你如何以及何时使用这个 skill：

- **调用方式。** 说明是你输入它，还是 agent 主动触发它。user-invoked skill：“你通过输入 `/<name>` 调用它，agent 不会主动伸手。”model-invoked skill：“输入 `/<name>`，或在任务匹配时由 agent 自动调用。”
- **触发边界。** 也就是索引条目：“当……时使用”。当它与同类 skill 容易混淆时，补上另一半：“如果要 <X>，使用 [<sibling>](https://aihero.dev/skills-<sibling>)”。

## 前置条件

可选：只有在 skill 需要某些前置条件才能工作时才包含；否则完全省略该标题。涵盖：**它写入的工作区**（像 `grill-with-docs` 这样有状态的 skill 会写 `GLOSSARY.md` 和 ADRs；`teach` 构建整个目录，所以说明写什么、写在哪里）、**先前的 setup**（`triage`/`to-spec`/`to-tickets` 需要 `setup-matt-pocock-skills` 配置 issue tracker），或 **repo 专用工具**。一个无状态、随处可运行的 skill 没有前置条件，直接删掉该章节。

## <自由发挥的中间部分>

一到三个短章节，使用该 skill *自己的词汇*，让它豁然开朗。标题随 skill 选择：它运行的循环、它产出的 artifact、它做的分叉、它消灭的某个反模式。标题没有规定；skills 差异太大，无法统一。

唯一不可协商的一点：**呈现该 skill 的 leading word / 定义性想法**（tight feedback loop、deep module、throwaway code 回答一个问题、red-green）。这件事有双重回报：读者明白这个 skill *是什么*，也学会以后用来*伸手去找它*的那个词。

## 常见问题

读者真正会问的问题，每个用粗体写，答案在下面几行。不使用子标题。

观察到的问题永远优于编造的问题，所以在写任何问题之前先去找：

- **Wiki。** 如果这台机器上存在 `~/repos/matt/personal-wiki`，它是最丰富的来源。它的 `wiki/audience/` 区域围绕受众想要什么、讨论什么、**困惑什么**组织：先读 `wiki/index.md` 获取页面登记表，再读与这个 skill 相关的页面。每个页面都有 `sources:` 回链，指向原始的 X、Discord、GitHub 和邮件线程；wiki 是二手来源，所以要引用提问者自己的问题，而不是 wiki 的总结。目录不存在时跳过本条。
- **这个 repo 的 issues。** `gh issue list --repo mattpocock/skills --search "<skill-name>" --state all`。一个被提交两次的问题，是页面欠读者一个回答的问题。
- **`CHANGELOG.md`。** 任何被重命名、移动或行为变化的东西，都会产生“它去哪了？”这类问题。

如果寻找结果很少，该章节也可以放一个读者显然会问的问题，但**数量要忠于证据**。讨论充分的 skill 值得六个问题；冷门的 skill 值得一两个，甚至一个都没有。把单薄的 skill 硬凑到和丰富页面一样的篇幅，是页面塞满没人有、而且编造的问题的方式，这样做教不会读者任何东西。

按出现频率排序，最尖锐的在前；该说不好听的实话时就说：一次非常长的 grilling session 通常意味着范围太大；一个被要求写自己 skill 的模型会产出冗长的内容。没有值得回答的内容时省略该标题。

## 它正常工作的标志

几条 bullet，点明这个 skill 正常发挥作用时读者能看到什么。每条的标准是：读者不打开 `SKILL.md` 就能检查。可以是你自己工作中的信号，也可以是你面前 trace 中的信号。“文档越改越短”达标；“library 章节与 `template.sh` 逐字节相同”只是披着本章节名字的、对 skill 内部实现的合规检查。凡是能给出清晰迹象的地方就包含该章节；仍然模糊的地方就省略。

## 它在整体中的位置

始终存在。用一两句话把这个 skill 放进系统中：

- **角色。** 点明它是什么：**chain step**（`grill-with-docs → to-spec → to-tickets → implement → code-review`）、**运行一次的 setup**（`setup-matt-pocock-skills`）、**周期性维护**（`improve-codebase-architecture`，“每隔几天”），还是 **随时可用的 standalone**（`diagnosing-bugs`、`prototype`、`handoff`）。standalone 的 map 就是一句诚实的话，远好于省略这个章节。
- **邻居。** 一到两个重要的兄弟 skill，每个说明为什么，并用绝对链接。
- **地图。** 指向 [ask-matt](https://aihero.dev/skills-ask-matt)，整个集合的 router，这样这个页面只是一个节点，永远不用重画整张图。

</page-template>

## 约定

- 解释**为什么**，不解释流程。页面负责定向和定位 skill；绝不复制 `SKILL.md` 的步骤或模板输出：人类选工具时不需要运行手册。
- **绝不点名作者。** 页面是技术文档，不是谁说了什么的记录。“Matt says”“Matt's own answer”“his position is”、引用回复：全部去掉。从问题寻找中得到的发现值得保留，归属不值得。把实质内容写成关于这个 skill 的平实陈述（“修复是一条直接指令：……”“拆分取决于 session 数量”），去掉外框。读者在判断是否使用一个工具；观点无论出自谁，份量相同，而归属于一旦立场变化就会过时。引用*用户*仍然没问题：“有用户报告……”是关于真实世界中 skill 的证据，保持匿名即可。
- 使用该 skill 的 **leading words**（_seam_、_deep module_、_tracer bullet_），让页面与 skill 说同一种语言。
- **有对应词时使用 [AI Coding Dictionary](https://www.aihero.dev/ai-coding-dictionary) 中的词，并在页面首次出现时链接。** 该词典是 AI coding 的常用词汇：_context window_、_subagent_、_harness_、_primary source_、_agent mode_。优先使用词典中的词，而不是自己造的同义词。把每个术语首次出现链接到 `https://www.aihero.dev/ai-coding-dictionary/<slug>`（slug 为术语小写并把非字母数字替换为连字符：_context window_ → `context-window`），后续出现不再链接。只在词语承载词典含义时链接：领域 *model*、background *context* 或 auth *token* 只是碰巧同词的另一个概念。绝不在 heading、代码 span 或链接内部链接。
- **分支用表格或列表，绝不写成段落。** 当页面呈现一个选择（skill 能产出的两个 artifact、触发它的四种情境、边界上的五个选项），读者在扫描匹配自己处境的那一行。段落会迫使他们读完才能找到。短 markdown 表格（左列条件，右列行动）或 bullet 列表能一眼给出答案。这适用于分支出现的任何地方，最常见于 `## 何时使用` 和自由发挥的中间部分。
- 保持页面本身低负担。它是关于低认知负担 skill 的文档；多余的陈设（备用标题、复述链接）正是它所反对的东西。

## 完成标准

- 页面存在于 `docs/<bucket>/<name>.md`，且重命名或 bucket 迁移后不留 stale 页面。
- 页面不带 source 链接，也不写自己的安装命令。
- `## 它做什么` 用平实叙述陈述定义性约束，而不是带标签的旁注。
- 页面不点名作者、不引用作者：每条说法都独立成立。
- `## 何时使用` 说明调用方式和触发边界。
- `## 它在整体中的位置` 点明角色并链接到 `ask-matt`。
- 存在前置条件（工作区、先前 setup、工具）时写出该章节；不存在时省略。
- 中间部分呈现 leading word。
- 页面使用的每个 AI Coding Dictionary 术语都采用词典拼法，并且只有首次出现（且仅首次）链接到词典条目。
- 每个多路分支都是表格或列表，而不是需要读者完整读完的段落。
- 对真实问题的寻找已经完成（wiki、issues、changelog），并且 `## 常见问题` 的数量与找到的证据相称，而不是硬凑到和更丰富的页面一样。
- `## 它正常工作的标志` 的每条 bullet 都能不打开 `SKILL.md` 就检查。
- 章节按模板顺序出现。
- 每条链接都是绝对地址，并且每条都能解析。
