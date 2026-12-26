# Links

各 section 之间严格交叉链接，并且每条链接都会被检查。

## 交叉链接规则

- **Learn 和 Guides 到 Reference**：每次以 inline code 提到 public export，都链接到它的 entry。每次提到都要，而不只是第一次。
- **Guides 到 Learn**：Guide 依赖的每个 concept 都链接到它在 Learn 的 home。
- **Reference 到 Learn**：每个 entry 至少链接到一个 Learn heading。

Cross-links check 在 Learn 或 Guide 中出现未链接的 export 提及时的构建失败，在 entry 没有链接到 Learn 时也会失败。

## Link check

每个内部链接都解析到一个存在的页面，每个 anchor 都解析到一个存在的 heading。失效的链接或 anchor 会让构建失败。

## URL 列表与 redirects

Repo 提交一份包含每个已发布 URL 的列表：每个页面和每个 heading anchor。构建会重新生成它，因此重命名会在 review 中显示为 diff。

Redirects check 把重新生成的列表与已提交的列表比较：

- 离开列表的页面需要 redirect 到它的新 home。
- 离开列表的 anchor 需要在新 heading 上设置 alias。服务器无法重定向 fragment。
- 既没有新 home 的页面或 anchor（被删除的 export）重定向到它最近的父页面。

Redirects 和 aliases 永久保留。旧 tweet 或回答中的链接会一直有效。
